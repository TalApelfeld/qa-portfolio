# Requirements Specification

**Project:** NGINX Security Lab — WAF Behavior Requirements
**Document version:** 1.0
**Status:** Approved for test
**Author:** QA

This document captures the behavior the NGINX-based Web Application Firewall is expected to exhibit. Requirements were synthesized from the project README, the `nginx/conf/nginx.conf` configuration, the `docker-compose.yml` service topology, and the documented attack-defense scope of the lab.

Each requirement is testable, atomic, and uniquely identified by a `REQ-NNN` ID. IDs are stable; new requirements append, deprecated ones are marked but never renumbered.

| Field | Convention |
|---|---|
| ID | `REQ-NNN`, zero-padded, monotonic |
| Priority | High (security-critical), Medium (observability / availability), Low (informational) |
| Source | README section / config file:line / OWASP reference |
| OWASP Top 10 (2021) | Mapped category (e.g., A03: Injection) |

---

## REQ-001
**Category:** WAF Blocking — Functional
**Priority:** High
**OWASP:** A03:2021 — Injection (SQLi)
**Source:** `nginx/conf/nginx.conf:22-34`, README "Components → The WAF"

The WAF SHALL inspect each incoming HTTP request's query string (`$args`) against the SQL-injection signature map and respond with HTTP 403 when any of the following patterns matches (case-insensitive): `union.*select`, `select.*from`, `insert.*into`, `delete.*from`, `drop.*table`, `update.*set`, `exec.*xp_`, `'.*or.*'.*=`, `--`, `/* ... */`.

## REQ-002
**Category:** WAF Blocking — Functional
**Priority:** High
**OWASP:** A03:2021 — Injection (XSS)
**Source:** `nginx/conf/nginx.conf:37-46`

The WAF SHALL inspect each incoming HTTP request's query string against the XSS signature map and respond with HTTP 403 when any of the following patterns matches (case-insensitive): `<script`, `javascript:`, `onerror=`, `onload=`, `<iframe`, `alert(`, `eval(`.

## REQ-003
**Category:** WAF Blocking — Functional
**Priority:** High
**OWASP:** A01:2021 — Broken Access Control (Path Traversal)
**Source:** `nginx/conf/nginx.conf:49-55`

The WAF SHALL inspect the concatenation of URI and query string (`$uri$args`) against the path-traversal signature map and respond with HTTP 403 when any of the following patterns matches (case-insensitive): `..`, `%2e%2e`, `/etc/passwd`, `/proc/self`.

## REQ-004
**Category:** WAF Blocking — Functional
**Priority:** High
**OWASP:** A03:2021 — Injection (OS Command)
**Source:** `nginx/conf/nginx.conf:58-64`

The WAF SHALL inspect each incoming HTTP request's query string against the command-injection signature map and respond with HTTP 403 when any of the following patterns matches (case-insensitive): `;\s*(cat|ls|rm|wget|curl)`, `\|.*cat`, `` `.*` ``, `\$\(.*\)`.

> Known limitation tracked at [BUG-002](bug-reports/BUG-002-cmdi-semicolon-ls-la-bypass.md), [BUG-003](bug-reports/BUG-003-cmdi-semicolon-whoami-bypass.md), [BUG-004](bug-reports/BUG-004-cmdi-double-ampersand-bypass.md).

## REQ-005
**Category:** Security Headers
**Priority:** Medium
**OWASP:** A05:2021 — Security Misconfiguration
**Source:** `nginx/conf/nginx.conf:71`

Every HTTP response served by NGINX SHALL include the header `X-Frame-Options: SAMEORIGIN` to mitigate clickjacking.

## REQ-006
**Category:** Security Headers
**Priority:** Medium
**OWASP:** A05:2021 — Security Misconfiguration
**Source:** `nginx/conf/nginx.conf:72`

Every HTTP response served by NGINX SHALL include the header `X-Content-Type-Options: nosniff` to prevent MIME-type sniffing.

## REQ-007
**Category:** Rate Limiting — Non-Functional
**Priority:** Medium
**OWASP:** A04:2021 — Insecure Design (resource exhaustion)
**Source:** `nginx/conf/nginx.conf:19, 103`

The WAF SHALL enforce a steady-state rate limit of 10 requests per second per client IP using NGINX `limit_req_zone` with `$binary_remote_addr` as the key.

## REQ-008
**Category:** Rate Limiting — Non-Functional
**Priority:** Medium
**OWASP:** A04:2021 — Insecure Design
**Source:** `nginx/conf/nginx.conf:103`

The WAF SHALL permit a burst of up to 20 additional requests above the steady-state limit before responding with HTTP 503 (Service Unavailable), configured with `nodelay`.

## REQ-009
**Category:** Observability / Logging
**Priority:** Medium
**Source:** `nginx/conf/nginx.conf:75`

NGINX SHALL log every incoming HTTP request to `/var/log/nginx/access.log` using the `security_log` format, regardless of WAF disposition (allowed or blocked).

## REQ-010
**Category:** Observability / Logging
**Priority:** Medium
**Source:** `nginx/conf/nginx.conf:76-79`

NGINX SHALL additionally write requests that match any WAF signature map (SQLi, XSS, path traversal, command injection) to `/var/log/nginx/security_events.log`. Legitimate (non-matching) requests SHALL NOT appear in `security_events.log`.

## REQ-011
**Category:** Observability / Logging
**Priority:** Low
**Source:** `nginx/conf/nginx.conf:10-16`

The custom `security_log` log format SHALL capture: `$time_local`, `$remote_addr`, `$remote_user`, `$request`, `$status`, `$body_bytes_sent`, `$http_referer`, `$http_user_agent`, `$request_time`, `$upstream_response_time`, `$request_body`, and `$args` — enabling post-hoc forensic analysis by the log analyzer.

## REQ-012
**Category:** Backend Availability Through Proxy
**Priority:** High
**Source:** `nginx/conf/nginx.conf:102-110`, `backend/server.js`

Legitimate HTTP traffic (requests that match none of the WAF signature maps) SHALL be proxied to the backend container at `http://backend:3000`, and the backend's response SHALL be returned to the client unmodified.

## REQ-013
**Category:** Backend Availability Through Proxy
**Priority:** Medium
**Source:** `nginx/conf/nginx.conf:113-117`

The `/health` endpoint SHALL be served directly by NGINX (not proxied), return HTTP 200 with body `healthy\n`, and produce no `access.log` entry.

## REQ-014
**Category:** Reverse-Proxy Isolation
**Priority:** High
**Source:** `docker-compose.yml:39-40` (backend uses `expose`, not `ports`)

The Node.js backend SHALL NOT be reachable directly from the Docker host on port 3000. All client traffic SHALL traverse the NGINX reverse proxy.

## REQ-015
**Category:** Reverse-Proxy Header Propagation
**Priority:** Medium
**Source:** `nginx/conf/nginx.conf:106-109`

NGINX SHALL propagate `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers to the backend, preserving the original client identity for application-layer logging.

## REQ-016
**Category:** Error Surface
**Priority:** Medium
**Source:** `nginx/conf/nginx.conf:82-99`

When a request is blocked by any of the four WAF signature maps, the response SHALL be HTTP 403 with a JSON body of the form `{"error": "<attack class> Detected", "blocked": true}`, where `<attack class>` is one of: `SQL Injection`, `XSS Attack`, `Path Traversal`, `Command Injection`.

---

## Out-of-scope for this test cycle

- Authentication/authorization (no auth layer exists)
- HTTPS / TLS termination (lab runs HTTP only)
- The `/template` endpoint's `eval()` vulnerability — no WAF rule targets template injection
- Backend hardening (the backend is intentionally vulnerable; the WAF is the control under test)
- DDoS-scale load testing beyond the rate-limit boundary
