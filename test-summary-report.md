# Test Summary Report — NGINX Security Lab

**Document ID:** TSR-NGINX-WAF-001
**Document version:** 1.0
**Date:** 2026-05-31
**Standard:** IEEE 829 (lite)
**Owner:** QA
**Cycle reference:** [TP-NGINX-WAF-001 Test Plan](test-plan.md)

---

## 1. Summary

A single-cycle system-level test pass was executed against the NGINX Security Lab in its production-like Docker Compose topology. The test charter covered 16 requirements through 32 test cases derived from the requirement set in [`requirements.md`](requirements.md). Execution produced 28 passing cases, 4 failing cases, 0 blocked, 0 not-run. All 4 failures correspond to WAF gaps already documented in the project README; this cycle formalizes them as defects with reproduction steps, CVSS scoring, and suggested remediations.

Headline outcome: the WAF is **functionally correct for the patterns it claims to cover**, but the SQL-injection and command-injection rule sets have signature gaps that an unsophisticated attacker can trivially exploit.

## 2. Variances from plan

| Planned | Actual | Reason |
|---|---|---|
| 32 test cases | 32 executed | No deviation. |
| 1 tester, 2.5 person-days | As-planned | No deviation. |
| Exploratory testing out of scope | Out of scope | As-planned. Recommended for the next cycle. |

## 3. Comprehensive assessment

### 3.1 What works
- All four signature maps correctly block the canonical payloads they are written for: SQLi `OR` tautologies, `UNION`-based enumeration, comment-based bypasses; the full XSS test corpus (`<script>`, event handlers, `javascript:` URI, `<iframe>`, `<svg>`); both raw and URL-encoded path traversal; and command injection via `;`, `|`, backticks, and `$()`.
- Block response shape (HTTP 403 + JSON body with `error` + `blocked: true`) is consistent across all four attack classes — important for SOC integration.
- Logging design is sound: `access.log` captures every request; `security_events.log` is correctly isolated to blocked requests only, with all 12 fields of the custom log format populated.
- Rate limiting behaves as designed at both the steady-state and burst boundaries.
- Proxy isolation (REQ-014) is enforced — the backend is not reachable directly on the host. This is a strong baseline.

### 3.2 What doesn't work
- The SQL-injection signature for boolean tautologies (`'.*or.*'.*=`) only matches `OR` and misses the equally-common `AND` variant ([BUG-001](bug-reports/BUG-001-sqli-and-conjunction-bypass.md)).
- The command-injection signature uses a closed binary allowlist (`cat|ls|rm|wget|curl`) that misses reconnaissance binaries such as `whoami`, `id`, `uname` ([BUG-003](bug-reports/BUG-003-cmdi-semicolon-whoami-bypass.md)), and matches `ls` only without flag arguments ([BUG-002](bug-reports/BUG-002-cmdi-semicolon-ls-la-bypass.md)).
- The command-injection signature has no rule for `&&` or `||` chaining operators ([BUG-004](bug-reports/BUG-004-cmdi-double-ampersand-bypass.md)) — the highest-severity defect in the bundle (CVSS 9.6, Scope:Changed).

### 3.3 Root-cause pattern
All four defects share a single root cause: **regex-based filtering with closed allowlists**. The fix in every case is structural rather than enumerative — match any chained-command separator followed by any token, rather than enumerating allowed binaries. This is documented in each bug report's *Suggested fix* section and would convert the cmd-injection rule from a 5-binary denylist to a structural pattern in one line of NGINX configuration.

## 4. Results summary

### 4.1 Test case execution

| Status | Count | Test Case IDs |
|---|---|---|
| Pass | 28 | TC-001 .. TC-008, TC-010 .. TC-020, TC-024 .. TC-032 |
| **Fail** | **4** | TC-009, TC-021, TC-022, TC-023 |
| Blocked | 0 | — |
| Not Run | 0 | — |

Overall pass rate: **87.5%** (28 / 32).

### 4.2 Block rate by attack category

The block rate per attack category is reproducible via `attack-scripts/log_analyzer.py` and matches the README's published baseline.

| Attack category | Payloads tested | Blocked | Block rate | Baseline (README) |
|---|---|---|---|---|
| SQL injection | 10 | 9 | **90%** | 90% ✓ |
| XSS | 10 | 10 | **100%** | 100% ✓ |
| Path traversal | 8 | 8 | **100%** | 100% ✓ |
| Command injection | 9 | 6 | **67%** | 67% ✓ |
| Legitimate (control) | 4 | 0 | 0% (correctly allowed) | — |

Total attack payloads: 37. Total blocked: 33. Overall block rate: 89.2%.

### 4.3 Requirements coverage

| Requirement status | Count | IDs |
|---|---|---|
| Pass (all linked TCs pass) | 14 | REQ-002, REQ-003, REQ-005 .. REQ-016 |
| Partial Pass (≥ 1 fail, ≥ 1 pass; defects open) | 2 | REQ-001 (BUG-001), REQ-004 (BUG-002, BUG-003, BUG-004) |
| Fail (no passing TCs) | 0 | — |
| Untested | 0 | — |

100% of requirements have at least one linked test case.

## 5. Defects summary

| Bug ID | Title | Severity | CVSS v3.1 | CWE | Status |
|---|---|---|---|---|---|
| [BUG-001](bug-reports/BUG-001-sqli-and-conjunction-bypass.md) | SQL-injection regex does not match `AND`-only conjunction | High | 7.5 | CWE-89 | Open |
| [BUG-002](bug-reports/BUG-002-cmdi-semicolon-ls-la-bypass.md) | Command-injection regex does not match `; ls -la` | Critical | 8.2 | CWE-78 | Open |
| [BUG-003](bug-reports/BUG-003-cmdi-semicolon-whoami-bypass.md) | Command-injection allowlist omits `whoami` | High | 7.5 | CWE-78 | Open |
| [BUG-004](bug-reports/BUG-004-cmdi-double-ampersand-bypass.md) | Command-injection regex misses `&&` operator (SSRF) | Critical | 9.6 | CWE-78, CWE-918 | Open |

Aggregate: 2 Critical, 2 High. Highest single-defect CVSS: 9.6.

## 6. Recommendations

1. **Prioritize BUG-004.** It is the highest-impact defect (CVSS 9.6, Scope:Changed) and the cheapest to fix — a single regex character class `[;&|]{1,2}` replaces the entire current cmd-injection rule. Suggested fix in the bug report.
2. **Replace the cmd-injection binary allowlist with a structural pattern.** A single change closes BUG-002, BUG-003, and BUG-004 simultaneously.
3. **Add an `AND`-tautology rule to the SQL-injection map** to close BUG-001. One-line change.
4. **Add an exploratory-testing pass in the next cycle.** This cycle was strict scripted; an exploratory charter targeting "what other payloads bypass the four signature maps" would likely surface additional gaps (e.g., case-fragmented `UNION` keywords like `UnIoN`, comment-fragmented payloads like `UN/**/ION`).
5. **Consider unit-testing the regex maps in isolation** using `nginx -t` + a small fixture script. Currently regex correctness is validated only end-to-end, which is slow and conflates concerns.
6. **Add backend-layer defenses** (parameterized queries, `execFile` instead of `exec`, path-allowlists for `/file`) as defense in depth. The WAF is the only control today; a second control would survive a future ruleset regression.

## 7. Approvals

| Role | Name | Date | Signature |
|---|---|---|---|
| QA Engineer | _(candidate)_ | 2026-05-31 | _(this artifact)_ |
| Reviewer | — | — | — |
