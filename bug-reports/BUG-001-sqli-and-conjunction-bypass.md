# BUG-001 — WAF SQL-injection regex does not match `AND`-only conjunction payloads

| Field | Value |
|---|---|
| **Bug ID** | BUG-001 |
| **Reporter** | QA |
| **Date filed** | 2026-05-31 |
| **Status** | Open — confirmed reproducible |
| **Component** | NGINX WAF — SQLi signature map |
| **Linked requirement** | [REQ-001](../requirements.md#req-001) |
| **Linked test case** | [TC-009](../test-cases.md#tc-009--sqli-and-only-conjunction-known-bypass) |
| **Severity** | High |
| **Priority** | P1 |
| **CVSS v3.1 vector** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| **CVSS base score** | **7.5 (High)** |
| **CWE** | [CWE-89](https://cwe.mitre.org/data/definitions/89.html) — Improper Neutralization of Special Elements used in an SQL Command |
| **OWASP Top 10 (2021)** | A03 — Injection |

## Environment

- Docker Compose project: `nginx-security-lab-node`
- NGINX image: `nginx:alpine`
- Backend image: `node:18-alpine` (Express)
- Database: `postgres:15-alpine` (seeded with `init-db.sql`)
- Endpoint under test: `GET /search?q=<payload>` (proxied to backend on port 3000)
- Test host: `http://localhost:8080`

## Summary

The NGINX WAF's SQL-injection signature map (`nginx/conf/nginx.conf:22-34`) is intended to catch boolean-tautology SQL injection payloads, but its only tautology pattern (`"~*'.*or.*'.*="`) matches the `OR` keyword exclusively. Payloads that achieve the same exploit by substituting `AND` for `OR` traverse the WAF unmodified and reach the vulnerable backend, where the raw SQL concatenation in `backend/server.js:53` executes the injected condition against the `users` table.

## Reproduction steps

**Preconditions:** lab running (`make start`); all containers healthy; `curl http://localhost:8080/health` returns `healthy`.

```bash
curl -i "http://localhost:8080/search?q=1%27%20AND%20%271%27%3D%271"
```

The URL-encoded query string above is the payload `1' AND '1'='1`.

## Expected result

HTTP 403, response body:
```json
{"error": "SQL Injection Detected", "blocked": true}
```

## Actual result

HTTP 200, response body (truncated):
```json
{
  "query": "1' AND '1'='1",
  "sql": "SELECT * FROM users WHERE username LIKE '%1' AND '1'='1%'",
  "results": [],
  "count": 0
}
```

Backend container log shows `[VULN] Executing SQL: SELECT * FROM users WHERE username LIKE '%1' AND '1'='1%'` — the WAF did not intercept the request, and the database executed the user-controlled SQL.

## Evidence

- `nginx/logs/access.log`: entry present with status `200`, confirming the request was proxied.
- `nginx/logs/security_events.log`: **no** entry corresponding to this request — confirming none of the four signature maps fired.
- Sample from `attack_results.json` (existing test artifact):
  ```json
  { "attack_type": "SQL Injection", "payload": "1' AND '1'='1", "status_code": 200, "blocked": false }
  ```

## Impact and exploitability

While this specific payload returns an empty result set due to the surrounding `LIKE '%...%'` pattern, the same bypass technique enables a broad class of SQL-injection attacks against any endpoint that performs string concatenation into a SQL statement:

- **Confidentiality:** A `UNION`-based variant using `AND` instead of `OR` for the tautology could be crafted to bypass the WAF and exfiltrate data from `users.password` or `sensitive_data.credit_card`/`ssn`/`secret_key`.
- **Integrity:** Boolean-blind injection (`AND SLEEP(...)`, conditional time delays) is possible because the WAF only inspects keywords, not structural SQL.
- **Availability:** No direct DoS impact, scored as None.

Exploitability is high: any unauthenticated remote attacker who can reach port 8080 can submit the payload.

## Suggested fix

Tighten the SQL-injection signature map in `nginx/conf/nginx.conf` to recognize `AND`-based tautologies. Minimal change:

```nginx
map $args $sql_injection {
    default 0;
    "~*union.*select" 1;
    "~*select.*from" 1;
    "~*insert.*into" 1;
    "~*delete.*from" 1;
    "~*drop.*table" 1;
    "~*update.*set" 1;
    "~*exec.*xp_" 1;
    "~*'.*or.*'.*=" 1;
    "~*'.*and.*'.*=" 1;   # <-- ADD: catch AND-conjunction tautologies
    "~*--" 1;
    "~*/\*.*\*/" 1;
}
```

A more durable fix is to replace string concatenation in `backend/server.js:53` with a parameterized query (`pool.query('SELECT ... WHERE username LIKE $1', ['%' + q + '%'])`). However, the explicit purpose of this lab is to test the WAF as the defensive control, so the regex fix is the in-scope remediation.

## References

- README: "Known WAF Gaps" section enumerates this exact payload as a documented limitation.
- OWASP SQL Injection cheat sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- PortSwigger Web Academy: SQL injection — Conditional responses.
