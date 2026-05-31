# Software Testing Life Cycle (STLC) — Overview

The STLC is the structured set of activities QA performs across a project or release. It runs in parallel with the SDLC (Software Development Life Cycle) — developers write code, testers plan and verify it, both feed back into each other.

This document is a short reference showing I understand the phases, the **entry/exit criteria** that gate each one, and the **deliverables** produced. The artifacts in this portfolio map onto these phases.

## The six phases

```
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ 1. Requirements │ → │ 2. Test         │ → │ 3. Test Case    │
│    Analysis     │   │    Planning     │   │    Development  │
└─────────────────┘   └─────────────────┘   └─────────────────┘
                                                     │
                                                     ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ 6. Test Cycle   │ ← │ 5. Test         │ ← │ 4. Environment  │
│    Closure      │   │    Execution    │   │    Setup        │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

---

### 1. Requirements analysis

Reading specs, acceptance criteria, designs, and any open questions to understand **what needs testing** and **what "done" looks like**.

| | |
| --- | --- |
| **Entry criteria** | Requirements / user stories / designs are shared with QA |
| **Activities** | Read specs, list ambiguities, raise questions to PO/dev, identify testable vs. untestable requirements, decide what's in/out of scope |
| **Exit criteria** | All requirement-level questions are answered or knowingly accepted as risk |
| **Deliverables** | Clarification notes, list of testable requirements, draft risk list |

In this portfolio: see the "Scope" and "Risks" sections of [`../test-plans/ecommerce-test-plan.md`](../test-plans/ecommerce-test-plan.md).

---

### 2. Test planning

Decide the **approach, scope, schedule, and resources**. The output is a test plan document.

| | |
| --- | --- |
| **Entry criteria** | Requirements analysis complete |
| **Activities** | Define scope, choose test types (functional, regression, exploratory, etc.), estimate effort, identify environments and test data, build risk matrix, assign roles |
| **Exit criteria** | Test plan reviewed and signed off by QA Lead and Product |
| **Deliverables** | Test plan, browser/device matrix, schedule |

In this portfolio: [`../test-plans/ecommerce-test-plan.md`](../test-plans/ecommerce-test-plan.md).

---

### 3. Test case development

Write the actual test cases and gather/seed the test data.

| | |
| --- | --- |
| **Entry criteria** | Test plan signed off |
| **Activities** | Apply test design techniques (equivalence partitioning, BVA, decision tables, state transitions, error guessing) to derive test cases; review with peers; identify automation candidates; build the traceability matrix |
| **Exit criteria** | Test cases peer-reviewed; traceability shows every P1/P2 requirement has at least one test case |
| **Deliverables** | Test cases, test data, traceability matrix |

In this portfolio: [`../test-cases/`](../test-cases/) and [`./traceability-matrix.csv`](./traceability-matrix.csv).

---

### 4. Test environment setup

Stand up (or verify) the environment QA will test against.

| | |
| --- | --- |
| **Entry criteria** | Build deployed to QA environment |
| **Activities** | Deploy build, seed test data, verify environment with a smoke test, confirm third-party sandboxes (payments, email) are reachable, prepare devices/browsers |
| **Exit criteria** | Smoke test passes |
| **Deliverables** | Smoke test result, environment-readiness sign-off |

In this portfolio: [`../checklists/smoke-test.md`](../checklists/smoke-test.md).

---

### 5. Test execution

Run the tests, log defects, retest fixes, run regression.

| | |
| --- | --- |
| **Entry criteria** | Environment ready; smoke passes; test cases ready |
| **Activities** | Execute test cases, capture results (pass/fail/blocked), log defects with reproducible steps, verify fixes, run regression on the release candidate, perform exploratory sessions to find gaps |
| **Exit criteria** | All exit criteria from the test plan met (typically: 100% of P1/P2 cases executed, ≥95% pass rate, zero open P1 defects) |
| **Deliverables** | Test execution report, bug reports, exploratory session notes |

In this portfolio: [`../bug-reports/`](../bug-reports/), [`../exploratory-testing/`](../exploratory-testing/), [`../checklists/regression.md`](../checklists/regression.md).

---

### 6. Test cycle closure

Wrap up the cycle and feed lessons forward.

| | |
| --- | --- |
| **Entry criteria** | Test execution complete; sign-off given |
| **Activities** | Produce test summary report, conduct retrospective, capture lessons learned, archive artifacts, update regression checklist for next cycle |
| **Exit criteria** | Report shared with stakeholders; retro action items recorded |
| **Deliverables** | Test summary report, lessons-learned doc, updated checklists |

---

## Bug lifecycle (mini)

Within phase 5, every defect follows its own loop:

```
   New ──► Assigned ──► In Progress ──► Resolved ──► Verified ──► Closed
    ▲                                         │
    │                                         ▼
    └──────────── Reopened ◄─── Rejected / Not a bug
```

- **New** — I just filed the report
- **Assigned** — dev triaged and owns it
- **In Progress** — dev is working on a fix
- **Resolved** — fix is in QA; awaiting my retest
- **Verified** — I confirmed the fix on the QA build
- **Closed** — release that contains the fix has shipped
- **Reopened** — defect came back (regression) or the fix was incomplete

See [`../bug-reports/`](../bug-reports/) for sample reports written for this lifecycle.

## Severity vs. Priority (quick reference)

| | Severity | Priority |
| --- | --- | --- |
| **Question it answers** | How broken is it? | How urgently must we fix it? |
| **Owner** | QA proposes | Product Owner decides |
| **Examples** | Critical: data loss, crash, blocker. Cosmetic: small visual issue with no functional impact. | P1: ship-blocker. P3: nice-to-fix-in-backlog. |

A defect can be **High severity, Low priority** (e.g., crash in a feature no real user uses yet) or **Low severity, High priority** (e.g., a typo in the company name on the homepage — cosmetic but embarrassing on launch day).
