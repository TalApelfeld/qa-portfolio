# Test Plan — ShopEasy Checkout Module (v2.4)

**Author:** *(your name)*
**Date:** 2026-05-15
**Status:** Approved
**Reviewers:** QA Lead, Product Owner, Tech Lead

---

## 1. Introduction

This document describes the test approach for the **Checkout Module** of the ShopEasy e-commerce web application, release v2.4. The release introduces a new "Guest Checkout" flow alongside the existing authenticated checkout, plus support for two new payment methods (Apple Pay, Klarna).

## 2. Scope

### 2.1 In scope

- Guest checkout flow (cart → shipping → payment → confirmation)
- Authenticated checkout flow (regression)
- Apple Pay integration (Safari/iOS only)
- Klarna integration (all supported browsers)
- Order confirmation email
- Coupon/discount code application at checkout
- Cross-browser testing on supported browser matrix
- Mobile responsiveness (viewport widths 320px–768px)

### 2.2 Out of scope

- Backend payment gateway internals (covered by the payments team's own tests)
- Load/performance testing (handled by the performance team)
- Penetration testing (handled by security team — separate engagement)
- Inventory/stock management (no changes in this release)

## 3. Test approach

A risk-based approach is used. Highest test coverage is allocated to:

1. **Payment processing paths** — financial impact if defects reach production
2. **Guest checkout** — new feature, no prior production exposure
3. **Order confirmation** — last user-facing touchpoint; defects here erode trust

The following test types will be executed:

| Test type | Purpose | When |
| --- | --- | --- |
| Smoke | Verify build is testable | At each new build deployment to QA |
| Functional | Verify feature behavior against acceptance criteria | After smoke passes |
| Regression | Verify no existing functionality is broken | Before release candidate |
| Exploratory | Find issues outside written cases | Throughout |
| Cross-browser | Verify consistency across supported browsers | Before release candidate |
| Usability (light) | Surface friction in new flows | During exploratory sessions |

## 4. Environments

| Environment | Purpose | URL |
| --- | --- | --- |
| DEV | Developer integration | dev.shopeasy.test |
| QA | Functional & regression testing | qa.shopeasy.test |
| STAGING | UAT & release candidate verification | staging.shopeasy.test |
| PROD | Live (post-release smoke only) | shopeasy.com |

**Test data:** Seeded test accounts (`qa+guest@shopeasy.test`, `qa+returning@shopeasy.test`), sandbox payment credentials provided by the payments team, fixture orders pre-loaded via the QA data-reset script.

## 5. Browser & device matrix

| Browser | Versions | Priority |
| --- | --- | --- |
| Chrome | latest, latest-1 | P1 |
| Safari | latest (macOS + iOS) | P1 |
| Firefox | latest | P2 |
| Edge | latest | P2 |
| Samsung Internet | latest | P3 |

Mobile: iPhone 14 (iOS 17), Pixel 7 (Android 14), iPad (Safari).

## 6. Entry criteria

- Build is deployed to QA environment
- Smoke test pass rate ≥ 95%
- All P1 defects from the prior cycle are closed or have a documented workaround
- Test data is seeded
- Test cases are reviewed and approved

## 7. Exit criteria

- 100% of P1 and P2 test cases executed
- ≥ 95% pass rate overall
- Zero open P1 (critical/blocker) defects
- No more than 2 open P2 (major) defects, each with a documented workaround and sign-off from the PO
- Regression suite passed on the release candidate build
- Test summary report shared with stakeholders

## 8. Risks & mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Apple Pay only testable on real iOS devices | High | Medium | Reserve loaner device early; book BrowserStack as backup |
| Klarna sandbox flakiness (known third-party issue) | Medium | Medium | Retry policy; capture HAR file on failure; report upstream |
| Limited test data variety for international addresses | Medium | High | Coordinate with PM to seed addresses for top 5 markets before test start |
| Tight window between code freeze and release | High | High | Start regression in parallel with feature testing; pair test the riskiest flows |

## 9. Deliverables

- Test cases (linked in [`../test-cases/`](../test-cases/))
- Bug reports filed in Jira, mirrored in [`../bug-reports/`](../bug-reports/) for portfolio reference
- Daily test execution status update
- Final test summary report at end of cycle

## 10. Roles & responsibilities

| Role | Name | Responsibility |
| --- | --- | --- |
| QA Lead | *(name)* | Sign-off, escalation, daily standups |
| Manual QA | *(your name)* | Test execution, defect reporting, exploratory sessions |
| Dev Lead | *(name)* | Defect triage, build deployment to QA |
| Product Owner | *(name)* | Acceptance criteria clarification, P2 sign-off |

## 11. Schedule

| Phase | Start | End |
| --- | --- | --- |
| Test planning & case design | 2026-05-04 | 2026-05-15 |
| Test execution (cycle 1) | 2026-05-18 | 2026-05-22 |
| Bug fix & retest | 2026-05-25 | 2026-05-28 |
| Regression on RC | 2026-05-29 | 2026-06-01 |
| Sign-off | 2026-06-02 | 2026-06-02 |
