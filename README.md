# Manual QA Portfolio — Tal Apelfeld

A portfolio of manual QA work — test plans, test cases, bug reports, exploratory testing notes, API testing, and checklists. Sample artifacts are written against a fictional e-commerce web application and follow the formats commonly seen in industry tooling (Jira, Postman, Confluence).

## About me

Hi, I'm **Tal Apelfeld** — a B.Sc. Computer Science student at **Holon Institute of Technology (HIT)** in my final year (expected graduation **October 2026**). I'm looking for a **junior manual QA role** where I can apply the testing instincts I've already been using day-to-day — reproducing user issues under real go-live pressure, writing functional and integration test cases on a startup product, and building an automated security-testing pipeline that scored my own work and reported the gaps honestly.

### What I've actually done that's QA-shaped

- **SAP End-User Trainer & Go-Live Support — Sheba Medical Center (2025 – April 2026).** Worked on one of Israel's largest healthcare SAP rollouts (migration from Tafnit to SAP). In the hypercare phase I reproduced end-user issues against the live system, triaged them under time pressure, and worked with developers to get them fixed before the next clinical shift relied on the affected workflow.
- **Synclable (2023–2024) — startup developer with embedded test responsibilities.** Built full-stack features for a recycling-rewards platform (React + Node.js + MongoDB) and ran **functional and integration testing across the development lifecycle**, reducing regression bugs before release.
- **NGINX Security Lab — solo personal project.** Built a Python automated test suite (~37 payloads across SQLi, XSS, path traversal, command injection) that fires at a containerized target, parses the NGINX logs, and reports per-category block rates. Measured my own WAF ruleset at SQLi 90% / XSS 100% / path traversal 100% / command injection 67% — and documented the specific payloads that bypassed each rule as known limitations. The "test your own work and honestly report what fails" habit is what I want to bring to a QA role.
- **Smart Crosswalk (Nov 2025 – Jun 2026) — HIT industry-partnered project, 3-person team, real pilot with Holon Municipality.** Worked across all three layers (Python AI service, Node.js backend, React frontend) of an AI pedestrian-safety system deployed at two intersections in Holon. Integration-tested the cross-layer event flow (camera → Python detection → backend alert → Socket.IO broadcast → React UI patch → LoRaWAN LED trigger) end-to-end.

### Why manual QA

I'm naturally the person who notices when things don't add up. I like reproducing odd behavior, narrowing it to a minimal repro, and writing it up so a developer can fix it without needing to come back to me for clarification. The SAP go-live taught me that a clearly-written defect with steps, environment, and impact is the single highest-leverage thing a QA person produces — it determines whether the bug gets fixed today or sits in the backlog for a quarter.

I'm pursuing manual QA as the role where I can be most useful day one, while growing into automation over the next 1–2 years (I've already done structured Python test automation in the NGINX Security Lab — I just want the manual side first to build the domain instincts).

### What's next on my learning path

- ISTQB Foundation Level — planned
- Stronger SQL for test data verification (currently working tier — PostgreSQL)
- Hands-on with Playwright / Selenium for browser automation
- Deeper API contract testing — schema validation, Postman test scripts at scale

## Contact

- **Email:** talapelfeld@gmail.com
- **Phone:** +972-50-471-8882
- **LinkedIn:** [linkedin.com/in/tal-apelfeld](https://www.linkedin.com/in/tal-apelfeld/)
- **GitHub:** [github.com/TalApelfeld](https://github.com/TalApelfeld)
- **Location:** Nes Ziona, Israel — open to Central District / Tel Aviv, hybrid or remote

## What's inside this repo

| Folder | What it shows |
| --- | --- |
| [test-plans/](test-plans/) | High-level test plans — scope, approach, risks, entry/exit criteria |
| [test-cases/](test-cases/) | Step-by-step manual test cases with preconditions, steps, expected results |
| [bug-reports/](bug-reports/) | Realistic bug reports with severity, repro steps, environment, evidence |
| [exploratory-testing/](exploratory-testing/) | Session-based testing charters and notes (SBTM-style) |
| [api-testing/](api-testing/) | Manual API test cases designed for Postman |
| [checklists/](checklists/) | Smoke, regression, and cross-browser checklists |
| [templates/](templates/) | Reusable test case and bug report templates |
| [docs/](docs/) | STLC overview and requirements traceability matrix |

## Skills demonstrated in this portfolio

- **Test design techniques:** equivalence partitioning, boundary value analysis, decision tables, state transitions, error guessing
- **Test types:** functional, negative, regression, smoke, sanity, exploratory, cross-browser, manual API, usability spot-checks, basic security (XSS / SQLi / account enumeration)
- **Test documentation:** test plans, test cases, bug reports, requirements traceability
- **Tools I work in:** Postman, Chrome DevTools, Git / GitHub, JIRA, VS Code, Docker (for spinning up test environments)
- **Methodologies:** STLC, SDLC, Agile/Scrum, risk-based testing
- **Bug lifecycle:** triage, prioritization, severity vs. priority, verification, regression after fix

## How to read this portfolio

Start with [`test-plans/ecommerce-test-plan.md`](test-plans/ecommerce-test-plan.md) for the overall approach. From there the test cases, bug reports, and exploratory notes are written against the same fictional product so the artifacts hang together as one coherent body of work. The [`docs/traceability-matrix.csv`](docs/traceability-matrix.csv) file ties requirements → test cases → bugs in one place — it's the easiest way to see how the pieces connect.

## Education & background

- **B.Sc. Computer Science** — Holon Institute of Technology (HIT). Expected graduation October 2026.
- **CompTIA Security+ (SY0-701)** — certified. Background in the OWASP Top 10 directly informs the security-leaning test cases in this portfolio (account enumeration in `BUG-003`, XSS/SQLi handling in `TC-SRH-008`, authorization scoping in `TC-API-007`).
- **Military service:** Fighter Commander, Paratroopers Brigade (2017–2019), led a 15-soldier team. Translates to pressure tolerance, ownership of outcomes, and clear written communication under stress — all useful at a go-live or release-day standup.
- **Languages:** Hebrew (native), English (fluent), Russian (fluent).
