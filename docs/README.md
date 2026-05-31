# /docs

Reference material that supports the rest of the portfolio.

| File | Purpose |
| --- | --- |
| [stlc-overview.md](stlc-overview.md) | Walkthrough of the six STLC phases, entry/exit criteria, deliverables, and the bug lifecycle |
| [traceability-matrix.csv](traceability-matrix.csv) | Requirements ↔ test cases ↔ bug reports mapping. Open in Excel/Google Sheets/VS Code. |

## How to read the traceability matrix

Each row links one **requirement** to the **test case** that verifies it, to the **bug(s)** found while testing it, and to the final pass/fail **status**. A few things to notice:

- Failed rows trace cleanly to a filed bug in [`../bug-reports/`](../bug-reports/). For example, `REQ-CHK-06` → `TC-CHK-006` → `BUG-001`.
- Every P1 requirement has at least one test case (this is the bare minimum for entering test execution).
- The matrix is the primary tool for QA sign-off conversations: "we tested everything we said we would, and here is the exact evidence."
