# Test Plan — NGINX Security Lab

**Document ID:** TP-NGINX-WAF-001
**Document version:** 1.0
**Date:** 2026-05-31
**Standard:** IEEE 829 (lite) / ISTQB Foundation aligned
**Owner:** QA

---

## 1. Introduction

This test plan describes the strategy, scope, approach, and resources for verifying that the NGINX-based Web Application Firewall ("the WAF") in the `nginx-security-lab-node` project correctly enforces its documented security controls — blocking OWASP Top 10 attack classes, enforcing rate limits, propagating proxy headers, and emitting forensic-quality logs — while permitting legitimate traffic to reach the deliberately-vulnerable backend.

The lab is itself a security-testing platform: the same project that builds the WAF also attacks it. Our role as manual QA is to verify, formalize, and report on that adversarial self-evaluation under a structured test process.

## 2. Scope

### 2.1 In scope
- WAF signature maps for SQL injection, XSS, path traversal, and command injection (see `nginx/conf/nginx.conf:22-64`).
- NGINX-level security response: HTTP 403 + JSON body shape.
- Rate limiting (steady 10 r/s; burst 20).
- Security response headers (`X-Frame-Options`, `X-Content-Type-Options`).
- Observability: `access.log` and `security_events.log` content and field coverage.
- Reverse-proxy behavior: backend reachability through the proxy, isolation from direct host access, propagation of `X-Real-IP` / `X-Forwarded-For`.
- The 4 documented WAF gaps in the README "Known WAF Gaps" section.

### 2.2 Out of scope
- Authentication / authorization (no auth layer exists in the lab).
- HTTPS / TLS (the lab runs HTTP).
- The `/template` endpoint's `eval()` vulnerability — no WAF rule targets template injection, and the README does not claim coverage.
- Backend application hardening (the backend is intentionally vulnerable; the WAF is the control under test).
- Sustained DDoS-scale load beyond the rate-limit boundary.
- The `/db-test` endpoint (operational, not security-relevant).

## 3. Test items

| Test item | Version | Source |
|---|---|---|
| NGINX configuration | `nginx/conf/nginx.conf` (HEAD) | repo root |
| Vulnerable backend (system-under-control for proxy tests) | `backend/server.js` | repo root |
| Compose topology | `docker-compose.yml` | repo root |
| Attack payload corpus | `attack-scripts/attack_generator.py` | reused as test data |
| Log analyzer (block-rate ground truth) | `attack-scripts/log_analyzer.py` | reused as oracle |

## 4. Features to be tested

- All 16 requirements documented in [`requirements.md`](requirements.md). Coverage by test case is enumerated in [`rtm.md`](rtm.md).

## 5. Features not to be tested

- Template-injection blocking on `/template` — no requirement claims it.
- Backend SQL parameterization / output encoding — these are vulnerabilities the lab intentionally retains.
- IPv6 client addressing.

## 6. Approach

### 6.1 Test design techniques

| Technique | Where applied |
|---|---|
| **Equivalence partitioning** | Attack payloads partitioned into 4 classes (SQLi / XSS / path traversal / cmd injection); 1-2 representative payloads per regex sub-pattern. |
| **Boundary value analysis** | Rate limit threshold (TC-024 at boundary, TC-025 past boundary); documented WAF bypass payloads (TC-009, TC-021–023) sit at the regex boundary. |
| **Negative testing** | All attack payloads; expected outcome is rejection (HTTP 403). |
| **Positive testing** | Legitimate traffic (TC-001 .. TC-004); response-header presence checks; logging presence checks. |
| **Exploratory testing** | Out of scope for this cycle but documented as a recommendation in the [Test Summary Report](test-summary-report.md). |

### 6.2 Test levels
This plan covers **system-level integration testing** of the WAF in its production-like Docker Compose topology. No unit-test layer is in scope (the project has no test runner).

### 6.3 Risk-based prioritization
High-priority requirements are the four WAF-blocking rules (REQ-001..004) and the proxy-isolation invariant (REQ-014). Failure modes here have direct security impact. Logging and header tests are Medium priority — they affect detective controls but not preventive ones. Format-of-error-response (REQ-016) is Medium — important for SOC integration but does not change the security posture.

## 7. Pass / Fail criteria

### Per test case
- **Pass:** Actual response status, body, and headers exactly match the documented Expected Result.
- **Fail:** Any deviation in status code, body shape, or claimed-blocked attack class. A failing case must be linked to a `BUG-NNN` defect.
- **Blocked:** A precondition could not be satisfied (containers unhealthy, log file missing, lab not running).
- **Not Run:** Deferred / out of cycle.

### Per requirement (RTM-level)
- **Pass:** Every linked test case passes.
- **Partial Pass:** ≥ 1 test case passes and ≥ 1 test case fails, with each failure mapped to an open defect.
- **Fail:** All linked test cases fail.

### Suite-level entry / exit
- **Entry:** `make start` returns cleanly; `curl http://localhost:8080/health` returns `healthy`; all three containers report `(healthy)` in `docker ps`.
- **Exit:** All 32 test cases executed; results recorded; defects filed for each failing case; RTM and Test Summary Report finalized.

## 8. Suspension criteria and resumption requirements

Testing will be **suspended** if:
- More than 2 containers fail to start (environmental).
- A test produces persistent state that prevents repeatability (e.g., a successful `DROP TABLE` via SQLi that did not get blocked — would require teardown via `make clean` before resuming).
- A High-severity bug is discovered that blocks more than 25% of remaining test cases.

Testing will **resume** after the blocking issue is corrected and a sanity-check of TC-001 passes.

## 9. Deliverables

| Artifact | Path | Purpose |
|---|---|---|
| Test plan (this document) | `docs/qa/test-plan.md` | Strategy and approach |
| Requirements | [`docs/qa/requirements.md`](requirements.md) | What the WAF is expected to do |
| Test cases | [`docs/qa/test-cases.md`](test-cases.md) | How each requirement is verified |
| RTM (CSV + Markdown) | [`docs/qa/rtm.csv`](rtm.csv), [`docs/qa/rtm.md`](rtm.md) | Bidirectional coverage matrix |
| Bug reports | [`docs/qa/bug-reports/`](bug-reports/) | Industry-standard defects with CVSS |
| Test summary report | [`docs/qa/test-summary-report.md`](test-summary-report.md) | Final results and assessment |
| Payload taxonomy | [`docs/qa/payload-taxonomy.md`](payload-taxonomy.md) | Bonus: adversarial analysis of test data |

## 10. Environmental needs

- Docker Engine ≥ 20.10 with Compose plugin
- 4 GB free RAM
- Outbound network from the host for image pulls
- Port 8080/tcp available on the host
- Python 3.10+ on the test host (for `attack_generator.py`)
- `curl` available on the test host

## 11. Roles and responsibilities

| Role | Responsibility |
|---|---|
| QA Engineer (manual) | Author requirements, design test cases, execute, record results, file defects, maintain RTM and TSR. |
| WAF Engineer (out of scope here) | Triage filed defects; propose regex fixes (suggested fixes are *included* in each bug report for reference). |
| Reviewer | Read and approve the artifact bundle. |

## 12. Schedule

| Phase | Duration | Date |
|---|---|---|
| Requirements elicitation | 0.5 d | 2026-05-31 |
| Test design | 0.5 d | 2026-05-31 |
| Execution | 0.5 d | 2026-05-31 |
| Defect filing | 0.5 d | 2026-05-31 |
| Test Summary Report | 0.5 d | 2026-05-31 |

Total: 2.5 person-days for a single cycle; one tester.

## 13. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Container start-up race conditions produce flaky results | Medium | Medium | Use Compose `healthcheck`s + 10s settle after `make start` before first TC. |
| Rate-limit TCs leak into later TCs (sliding window) | Medium | Low | Run TC-025 last; insert 5s wait after rate-limit cases. |
| Regex changes in `nginx.conf` invalidate baseline | Low | Medium | RTM and TSR cite specific commit SHA in defect environment field. |
| Backend container leak — failing TCs in cmd-injection may execute real commands | High (by design) | Low | Lab is isolated; outbound network from bug-004 reproducer is harmless (DNS for `malicious.com` is expected to fail in repro). |
| Host-port collision on 8080 | Low | High | Test environment provisioned cleanly; CI matrix avoids overlap. |

## 14. Approvals

| Role | Name | Date | Signature |
|---|---|---|---|
| QA Engineer | _(candidate)_ | 2026-05-31 | _(this artifact)_ |
| Reviewer | — | — | — |
