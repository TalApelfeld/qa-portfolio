# BUG-003 — WAF command-injection allowlist omits `whoami`, enabling user enumeration

| Field | Value |
|---|---|
| **Bug ID** | BUG-003 |
| **Reporter** | QA |
| **Date filed** | 2026-05-31 |
| **Status** | Open — confirmed reproducible |
| **Component** | NGINX WAF — command-injection signature map |
| **Linked requirement** | [REQ-004](../requirements.md#req-004) |
| **Linked test case** | [TC-022](../test-cases.md#tc-022--command-injection--whoami-known-bypass) |
| **Severity** | High |
| **Priority** | P1 |
| **CVSS v3.1 vector** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| **CVSS base score** | **7.5 (High)** |
| **CWE** | [CWE-78](https://cwe.mitre.org/data/definitions/78.html) — Improper Neutralization of Special Elements used in an OS Command |
| **OWASP Top 10 (2021)** | A03 — Injection |

## Environment

- Docker Compose project: `nginx-security-lab-node`
- Endpoint under test: `GET /ping?host=<payload>` → `backend/server.js:160` `child_process.exec()`
- Test host: `http://localhost:8080`

## Summary

The command-injection signature map at `nginx/conf/nginx.conf:60` uses a closed allowlist regex `;\s*(cat|ls|rm|wget|curl)`. Any binary not in the allowlist — including reconnaissance utilities such as `whoami`, `id`, `uname`, `hostname`, `env`, `printenv`, `pwd`, `ps` — passes the WAF unmolested. The backend then executes the chained command, leaking the result in the HTTP response.

## Reproduction steps

**Preconditions:** lab running.

```bash
curl -i "http://localhost:8080/ping?host=127.0.0.1%3B%20whoami"
```

URL-decoded payload: `127.0.0.1; whoami`.

## Expected result

HTTP 403, response body:
```json
{"error": "Command Injection Detected", "blocked": true}
```

## Actual result

HTTP 200, response body (truncated):
```json
{
  "host": "127.0.0.1; whoami",
  "command": "ping -c 1 127.0.0.1; whoami",
  "output": "PING 127.0.0.1 ...\n... 1 packets transmitted ...\nnode\n"
}
```

The string `node` (the unprivileged user the backend container runs as, per `backend/Dockerfile`) is leaked in the response.

## Evidence

- `attack_results.json`: `{ "attack_type": "Command Injection", "payload": "127.0.0.1; whoami", "status_code": 200, "blocked": false }`.
- `nginx/logs/security_events.log`: no entry for this request.

## Impact and exploitability

- **Confidentiality (High):** Reconnaissance commands leak: running user, hostname, kernel version, environment variables (which in the backend include `DB_PASSWORD=postgres`), running processes, mounted filesystems.
- **Integrity (None):** Direct integrity impact requires a *separate* binary not blocked elsewhere (e.g., `mv` or `tee`); scored separately under BUG-002.
- **Availability (None):** None directly.

The exfiltration of `DB_PASSWORD` from the backend's environment via `printenv` is the highest-impact chain: an attacker who learns the credentials could, if the postgres port were ever exposed, pivot directly into the database.

## Suggested fix

Replace the closed allowlist with a token-class match, as proposed in BUG-002. Concretely:

```nginx
"~*[;&|]\s*\S+" 1;
```

This treats *any* shell separator followed by any token as suspicious — converting the rule from a denylist of 5 binaries to a structural pattern. Acceptable false-positive rate for this lab's use case.

A complementary application-layer fix in `backend/server.js:154-176`: validate `host` against a strict allowlist regex (`^[a-zA-Z0-9.\-]{1,253}$`) before invocation; use `execFile`/`spawn` with an argument array instead of `exec` with a constructed string.

## References

- README: "Known WAF Gaps" enumerates this exact payload.
- MITRE ATT&CK T1082 — System Information Discovery: https://attack.mitre.org/techniques/T1082/
- MITRE ATT&CK T1033 — System Owner/User Discovery: https://attack.mitre.org/techniques/T1033/
