# Exploratory Session — Product Search (SBTM)

Session-Based Test Management format. The goal of an exploratory session is to learn the system, design tests on the fly, and surface defects that scripted cases miss.

---

## Charter

> **Explore** the product search feature
> **With** various query types (short, long, special chars, foreign characters, edge punctuation) on Chrome desktop and Pixel 7 mobile
> **To discover** quality issues — especially around result relevance, performance, autocomplete behavior, and accessibility

| Field | Value |
| --- | --- |
| **Tester** | *(your name)* |
| **Date** | 2026-05-20 |
| **Duration (timeboxed)** | 60 minutes |
| **Build** | v2.4.0-qa |
| **Environment** | qa.shopeasy.test |

## Time breakdown

| Activity | % |
| --- | --- |
| Test design & execution | 65% |
| Bug investigation & reporting | 25% |
| Setup, note-taking, distractions | 10% |

## Areas covered

- Header search bar (desktop and mobile)
- Search results page
- Autocomplete dropdown
- "No results" empty state
- Query string handling in URLs

## Test ideas explored

1. Single-character queries (`a`, `z`)
2. Very long queries (200+ characters)
3. Queries with leading/trailing spaces, double spaces
4. Mixed-case queries (`bLuE TsHiRt`)
5. Non-ASCII / unicode (`café`, `日本`, `🔥`)
6. Punctuation-only queries (`!!!`, `?`)
7. Common typos for popular products (`tshirt` vs `t-shirt`)
8. Boolean-like operators (`blue AND red`, `blue OR red`)
9. Search → back button → search again
10. Rapid typing (autocomplete debounce)
11. Browser back/forward navigating between searches
12. Search submission with the Enter key vs. clicking the magnifying glass
13. Tab order and keyboard-only navigation
14. Screen-reader announcement of result count (NVDA quick check)
15. Mobile: search bar focus + on-screen keyboard interaction

## Bugs found

### B1 — `Tshirt` (no hyphen) returns zero results, but `t-shirt` returns 14

Severity: Medium. Likely customer-impacting since most users won't type the hyphen. Logged as `BUG-014` in tracker. Suggested fix: search service should normalize hyphens during indexing and query.

### B2 — Autocomplete dropdown stays open after submitting search via Enter key

Severity: Low. The dropdown should close once the search submits. Currently it remains visible on top of the results page, blocking the first result. Logged as `BUG-015`.

### B3 — Result count not announced to screen readers

Severity: Medium (accessibility). The "14 results" text appears visually but is not in an ARIA live region, so NVDA stays silent after a search. WCAG 4.1.3 issue. Logged as `BUG-016`.

### B4 — Trailing space changes the result set

Severity: Low. `blue` returns 8 results; `blue ` (trailing space) returns 0. The query is being sent literally to the search service. Logged as `BUG-017`.

## Questions raised (need PO clarification)

- **Q1:** What's the intended behavior for emoji queries? Currently they go through but always return zero results. Should we strip emoji client-side or display a helpful empty state?
- **Q2:** Should search history persist across sessions for logged-in users? It currently doesn't; spec doesn't say either way.
- **Q3:** Maximum query length — currently capped at 256 chars server-side with a 500 error if exceeded. Should be client-side validated or truncated gracefully.

## Areas NOT covered (suggested for follow-up sessions)

- Faceted search / filter combinations
- Search analytics / tracking events firing correctly
- Search SEO (URL structure, indexable)
- High-volume catalog performance (need staging data set)
- Tablet form factors

## Heuristics & oracles applied

- **CRUSSPIC STMPL** mnemonic (Capability, Reliability, Usability, Security, Scalability, Performance, Installability, Compatibility — Supportability, Testability, Maintainability, Portability, Localizability)
- **Goldilocks heuristic** (too small, too big, just right) — applied to query length
- **Boundary conditions** — single char, max length, off-by-one
- Consistency oracle — does `Tshirt` behave like `t-shirt`? (No → bug)

## Notes for the next session

- Get the PO clarifications on Q1–Q3 before scripting test cases against this area
- Coordinate with the search team to get staging access — current data set is too thin to find ranking issues
- Build a small "popular queries" oracle list from production analytics
