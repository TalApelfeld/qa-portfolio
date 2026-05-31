# BUG-### — Short, specific title (state the symptom, not the cause)

| Field | Value |
| --- | --- |
| **ID** | BUG-### |
| **Reporter** | (your name) |
| **Date** | YYYY-MM-DD |
| **Status** | Open / In Progress / Resolved / Closed |
| **Severity** | Critical / High / Medium / Low |
| **Priority** | P1 / P2 / P3 |
| **Component** | (module/area, e.g., Checkout / Payment) |
| **Build** | (version + commit hash if known) |
| **Environment** | (URL, e.g., qa.shopeasy.test) |
| **Browser / Device** | (e.g., Chrome 125 on Windows 11) |

## Summary

(One or two sentences describing the defect in plain language. State the symptom, not a hypothesis.)

## Steps to reproduce

1. (start state)
2. (action)
3. (action)
4. (...)

## Expected result

(What should happen, based on spec, common sense, or comparison with another flow.)

## Actual result

(What actually happens. Be specific — exact error text, exact UI state.)

## Reproducibility

(e.g., "5 / 5 attempts", "intermittent — 2 / 10", "happens only after step X")

## Evidence

- Screenshot(s): (filename or link)
- Screen recording: (filename or link)
- Console logs: (paste relevant lines)
- Network requests: (note any failed/unexpected calls)

## Impact

- (User impact — how many users affected, what they lose)
- (Business impact — revenue, trust, compliance)

## Severity vs. Priority rationale (optional but valuable)

- **Severity** = how broken (data loss, crash, cosmetic)
- **Priority** = how urgent to fix (ship-blocker, next sprint, backlog)
- (Brief one-line justification of the values chosen above)

## Suggested fix area (optional)

- (If you have a hypothesis from DevTools / log inspection, share it. Don't insist on a fix — leave that to dev.)

## Workaround

- (Any user-facing workaround, or "None")

## Related

- Linked test case: TC-XXX-###
- Linked requirement / spec: (ID or URL)
- Related bugs: (BUG-###)
