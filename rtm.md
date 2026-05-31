# Requirements Traceability Matrix (RTM)

**Project:** NGINX Security Lab
**Document version:** 1.0
**Execution date:** 2026-05-31
**Format:** ISTQB-aligned, bidirectional (REQ → TC → DEFECT, and reverse)
**Canonical source:** [`rtm.csv`](rtm.csv) — this Markdown is rendered from the same data.

The RTM provides a single-pane view of requirement coverage. **Forward traceability**: read left-to-right (REQ → linked TCs → execution status → defect). **Backward traceability**: filter the `Defect ID(s)` column or scan for non-`Pass` execution statuses to walk back to the originating requirement.

OWASP Top 10 (2021) mapping is an inline column rather than a separate matrix — keeping a single source of truth and allowing recruiters/auditors to sort by OWASP category directly in Excel.

| Req ID | Req Description | Category | Priority | Source | OWASP 2021 | Test Case ID(s) | Test Type | Expected Result | Status | Defect ID(s) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| [REQ-001](requirements.md#req-001) | WAF blocks SQL injection patterns in query string | WAF Blocking | High | `nginx.conf:22-34` | A03 Injection | [TC-005](test-cases.md#tc-005--sqli-or-conjunction-blocked), [TC-006](test-cases.md#tc-006--sqli-union-select-enumeration-blocked), [TC-007](test-cases.md#tc-007--sqli-inline-comment-bypass-blocked), [TC-008](test-cases.md#tc-008--sqli-destructive-drop-table-blocked), [TC-009](test-cases.md#tc-009--sqli-and-only-conjunction-known-bypass) | Negative + Boundary | HTTP 403 + SQL Injection JSON | **Partial Pass** | [BUG-001](bug-reports/BUG-001-sqli-and-conjunction-bypass.md) | AND-only tautology bypasses regex; 90% block rate |
| [REQ-002](requirements.md#req-002) | WAF blocks XSS patterns in query string | WAF Blocking | High | `nginx.conf:37-46` | A03 Injection | [TC-010](test-cases.md#tc-010--xss-script-tag-blocked), [TC-011](test-cases.md#tc-011--xss-event-handler-vectors-blocked), [TC-012](test-cases.md#tc-012--xss-javascript-uri-blocked), [TC-013](test-cases.md#tc-013--xss-iframe--svg-injection-blocked) | Negative | HTTP 403 + XSS JSON | Pass | — | 100% block rate against tested payloads |
| [REQ-003](requirements.md#req-003) | WAF blocks path-traversal patterns in URI and args | WAF Blocking | High | `nginx.conf:49-55` | A01 Broken Access Control | [TC-014](test-cases.md#tc-014--path-traversal--blocked), [TC-015](test-cases.md#tc-015--path-traversal-url-encoded-2e2e-blocked), [TC-016](test-cases.md#tc-016--path-traversal-absolute-etcpasswd-blocked) | Negative | HTTP 403 + Path Traversal JSON | Pass | — | 100% block rate |
| [REQ-004](requirements.md#req-004) | WAF blocks command-injection patterns in query string | WAF Blocking | High | `nginx.conf:58-64` | A03 Injection | [TC-017](test-cases.md#tc-017--command-injection--cat-blocked), [TC-018](test-cases.md#tc-018--command-injection-pipe--cat-blocked), [TC-019](test-cases.md#tc-019--command-injection-backticks-blocked), [TC-020](test-cases.md#tc-020--command-injection--subshell-blocked), [TC-021](test-cases.md#tc-021--command-injection--ls--la-known-bypass), [TC-022](test-cases.md#tc-022--command-injection--whoami-known-bypass), [TC-023](test-cases.md#tc-023--command-injection--conjunction-known-bypass) | Negative + Boundary | HTTP 403 + Command Injection JSON | **Partial Pass** | [BUG-002](bug-reports/BUG-002-cmdi-semicolon-ls-la-bypass.md), [BUG-003](bug-reports/BUG-003-cmdi-semicolon-whoami-bypass.md), [BUG-004](bug-reports/BUG-004-cmdi-double-ampersand-bypass.md) | 3 documented bypasses; 67% block rate |
| [REQ-005](requirements.md#req-005) | Response includes `X-Frame-Options: SAMEORIGIN` | Security Headers | Medium | `nginx.conf:71` | A05 Security Misconfiguration | [TC-026](test-cases.md#tc-026--x-frame-options-sameorigin-header-present) | Positive | Header present on every response | Pass | — | |
| [REQ-006](requirements.md#req-006) | Response includes `X-Content-Type-Options: nosniff` | Security Headers | Medium | `nginx.conf:72` | A05 Security Misconfiguration | [TC-027](test-cases.md#tc-027--x-content-type-options-nosniff-header-present) | Positive | Header present on every response | Pass | — | |
| [REQ-007](requirements.md#req-007) | Rate-limit at 10 r/s per client IP (steady) | Rate Limiting | Medium | `nginx.conf:19` | A04 Insecure Design | [TC-024](test-cases.md#tc-024--rate-limit-at-threshold-10-rs) | Boundary | All requests within 10 r/s return 200 | Pass | — | |
| [REQ-008](requirements.md#req-008) | Burst of 20 over steady rate triggers 503 | Rate Limiting | Medium | `nginx.conf:103` | A04 Insecure Design | [TC-025](test-cases.md#tc-025--rate-limit-burst-exceeded-triggers-503) | Boundary | 503 returned once burst exhausted | Pass | — | |
| [REQ-009](requirements.md#req-009) | Every request logged to `access.log` | Observability | Medium | `nginx.conf:75` | — | [TC-029](test-cases.md#tc-029--accesslog-captures-every-legitimate-request) | Positive | access.log entry per request | Pass | — | |
| [REQ-010](requirements.md#req-010) | Only blocked requests logged to `security_events.log` | Observability | Medium | `nginx.conf:76-79` | — | [TC-030](test-cases.md#tc-030--security_eventslog-isolates-blocked-requests-only) | Positive | security_events.log entry only when WAF fires | Pass | — | |
| [REQ-011](requirements.md#req-011) | Log format captures args / body / timing / UA | Observability | Low | `nginx.conf:10-16` | — | [TC-030](test-cases.md#tc-030--security_eventslog-isolates-blocked-requests-only) | Positive | All 12 log fields populated | Pass | — | Co-verified within TC-030 |
| [REQ-012](requirements.md#req-012) | Legitimate traffic proxied to backend | Backend Availability | High | `nginx.conf:102-110` | — | [TC-001](test-cases.md#tc-001--home-endpoint-reachable-through-proxy), [TC-002](test-cases.md#tc-002--legitimate-search-query-returns-results), [TC-003](test-cases.md#tc-003--alphanumeric-search-query-passes-waf), [TC-004](test-cases.md#tc-004--normal-text-reflected-by-reflect) | Positive | HTTP 200 + backend response body | Pass | — | |
| [REQ-013](requirements.md#req-013) | `/health` returns 200 and bypasses access log | Backend Availability | Medium | `nginx.conf:113-117` | — | [TC-028](test-cases.md#tc-028--health-returns-200-and-bypasses-access-log) | Positive | HTTP 200; no access.log entry | Pass | — | |
| [REQ-014](requirements.md#req-014) | Backend not reachable directly on host port 3000 | Reverse-Proxy Isolation | High | `docker-compose.yml:39-40` | A05 Security Misconfiguration | [TC-032](test-cases.md#tc-032--backend-not-reachable-directly-from-host) | Positive (neg-by-design) | Connection refused on `localhost:3000` | Pass | — | |
| [REQ-015](requirements.md#req-015) | `X-Real-IP` / `X-Forwarded-For` propagated to backend | Reverse-Proxy Header Propagation | Medium | `nginx.conf:106-109` | — | [TC-001](test-cases.md#tc-001--home-endpoint-reachable-through-proxy) | Positive | Backend log shows propagated headers | Pass | — | Co-verified within TC-001 |
| [REQ-016](requirements.md#req-016) | WAF block returns HTTP 403 + JSON attack class | Error Surface | Medium | `nginx.conf:82-99` | — | TC-005 .. TC-008, TC-010 .. TC-020, [TC-031](test-cases.md#tc-031--waf-block-returns-json-403-with-attack-class) | Positive | JSON body `{error, blocked:true}` | Pass | — | Cross-cutting; verified by every negative TC |

## Coverage summary

| Metric | Value |
|---|---|
| Total requirements | 16 |
| Requirements with ≥ 1 linked test case | 16 (100%) |
| Requirements fully Passed | 14 (87.5%) |
| Requirements Partial Pass (defects open) | 2 (REQ-001, REQ-004) |
| Requirements Failed (no Pass at all) | 0 |
| Total test cases | 32 |
| Total open defects | 4 (BUG-001..004) |

## Bidirectional traceability spot-check

**Forward (REQ → TC → BUG):** REQ-004 → TC-021/TC-022/TC-023 → BUG-002/BUG-003/BUG-004.
**Backward (BUG → TC → REQ):** BUG-001 → TC-009 → REQ-001 (and REQ-016 by transitive linkage).
