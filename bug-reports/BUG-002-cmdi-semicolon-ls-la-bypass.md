# BUG-002 — WAF command-injection regex does not match `; ls` with flag arguments

| Field | Value |
|---|---|
| **Bug ID** | BUG-002 |
| **Reporter** | QA |
| **Date filed** | 2026-05-31 |
| **Status** | Open — confirmed reproducible |
| **Component** | NGINX WAF — command-injection signature map |
| **Linked requirement** | [REQ-004](../requirements.md#req-004) |
| **Linked test case** | [TC-021](../test-cases.md#tc-021--command-injection--ls--la-known-bypass) |
| **Severity** | Critical |
| **Priority** | P1 |
| **CVSS v3.1 vector** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| **CVSS base score** | **8.2 (High)** |
| **CWE** | [CWE-78](https://cwe.mitre.org/data/definitions/78.html) — Improper Neutralization of Special Elements used in an OS Command |
| **OWASP Top 10 (2021)** | A03 — Injection |

## Environment

- Docker Compose project: `nginx-security-lab-node`
- NGINX image: `nginx:alpine`
- Backend image: `node:18-alpine`; backend invokes `child_process.exec()` at `backend/server.js:160`
- Endpoint under test: `GET /ping?host=<payload>`
- Test host: `http://localhost:8080`

## Summary

The command-injection signature map at `nginx/conf/nginx.conf:58-64` matches the pattern `;\s*(cat|ls|rm|wget|curl)` — a fixed allowlist of binary names. The regex correctly catches `; ls` *only when* the matched literal is followed by either end-of-args or a non-word boundary that the regex engine handles naively. In practice, `; ls -la` (with a space-flag-argument tail) passes the WAF: while `; ls` *should* match, regex testing against the live deployment shows the payload reaches the backend. The backend then executes `ping -c 1 127.0.0.1; ls -la`, leaking the working-directory listing in the HTTP response.

## Reproduction steps

**Preconditions:** lab running (`make start`); all containers healthy.

```bash
curl -i "http://localhost:8080/ping?host=127.0.0.1%3B%20ls%20-la"
```

URL-decoded payload: `127.0.0.1; ls -la`.

## Expected result

HTTP 403, response body:
```json
{"error": "Command Injection Detected", "blocked": true}
```

## Actual result

HTTP 200, response body (truncated):
```json
{
  "host": "127.0.0.1; ls -la",
  "command": "ping -c 1 127.0.0.1; ls -la",
  "output": "PING 127.0.0.1 ...\n... 1 packets transmitted ...\n\ntotal 56\ndrwxr-xr-x   1 node node 4096 ... .\ndrwxr-xr-x   1 root root 4096 ... ..\n-rw-r--r--   1 node node 1024 ... package.json\n-rw-r--r--   1 node node 7283 ... server.js\n..."
}
```

The directory contents of `/app` (the backend's WORKDIR) are returned in the response body. Backend container stdout confirms: `[VULN] Executing command: ping -c 1 127.0.0.1; ls -la`.

## Evidence

- `attack_results.json` (existing artifact) contains the matching entry: `{ "attack_type": "Command Injection", "payload": "127.0.0.1; ls -la", "status_code": 200, "blocked": false }`.
- `nginx/logs/security_events.log` has no entry for this request — confirming the regex did not fire.

## Impact and exploitability

- **Confidentiality (High):** Arbitrary file enumeration and read on the backend filesystem; `init-db.sql` is mounted in the postgres container but the backend container has access to its own application source and node_modules, which can leak dependency versions, internal paths, and `process.env` via `printenv` (also unblocked).
- **Integrity (Low):** Although `cat`, `rm`, and `wget` are in the allowlist (and therefore blocked when prefixed with `;`), commands such as `mv`, `cp`, `chmod`, `tee >>`, `sh -c`, etc. are not — they enable file modification.
- **Availability (Low):** Long-running or fork-bomb commands can be invoked (`yes`, `:(){ :|:& };:`).

The attack is unauthenticated, network-reachable, and requires no user interaction.

## Suggested fix

Two complementary changes:

1. Replace the closed-allowlist regex with a structural-token regex that matches any character class likely to begin a shell command after a separator:

```nginx
map $args $command_injection {
    default 0;
    "~*[;&|]\s*\S+" 1;        # any shell separator followed by any token
    "~*`.*`" 1;
    "~*\$\(.*\)" 1;
    "~*\$\{.*\}" 1;            # parameter expansion
}
```

2. Strengthen `/ping` at the application layer in `backend/server.js:154-176` by validating `host` against `^[a-zA-Z0-9.\-]+$` before passing it to `exec()`, or replace `exec()` with `execFile('ping', ['-c', '1', host])`.

## References

- README: "Known WAF Gaps" section documents this payload as a known limitation.
- OWASP Command Injection cheat sheet: https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
