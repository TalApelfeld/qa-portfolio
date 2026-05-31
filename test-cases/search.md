# Test Cases — Product Search

**Module:** Search
**Feature:** Header search bar + results page
**Build:** v2.4.0-qa

## Preconditions

- Catalog seeded with products including `Blue T-Shirt`, `Blue Jeans`, `Red T-Shirt`, `Wireless Headphones`
- One out-of-stock product seeded: `Vintage Mug` (status = `out_of_stock`)
- Search service is up (verify `GET /api/search?q=test` returns 200 from a quick smoke)

---

## TC-SRH-001 — Search returns matching products (happy path)

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional, Smoke |

**Steps**

1. Click into the header search bar
2. Type `blue t-shirt`
3. Press **Enter**

**Expected result**

- Navigates to `/search?q=blue+t-shirt`
- "Blue T-Shirt" appears as the first result
- Total result count is displayed (e.g., "3 results")
- Page title and `<h1>` reflect the query

---

## TC-SRH-002 — Case-insensitive matching

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional |

**Test data**

| Query | Expected first result |
| --- | --- |
| `BLUE T-SHIRT` | Blue T-Shirt |
| `Blue t-shirt` | Blue T-Shirt |
| `BlUe T-sHiRt` | Blue T-Shirt |

---

## TC-SRH-003 — Partial / prefix matching

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional |

| Query | Expected |
| --- | --- |
| `blu` | Blue T-Shirt and Blue Jeans appear in results |
| `head` | Wireless Headphones appears in results |
| `wir` | Wireless Headphones appears in results |

---

## TC-SRH-004 — No results state

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional, UI |

**Steps**

1. Search for `xqzpd123` (gibberish)

**Expected result**

- Empty state shows: "No results found for 'xqzpd123'"
- Suggestion text: "Check your spelling or try a different keyword"
- Popular categories or "Browse all products" CTA is displayed below
- Page does not show a stale list from a prior search

---

## TC-SRH-005 — Empty search submission

| Field | Value |
| --- | --- |
| Priority | P3 |
| Type | Edge case |

**Steps**

1. Click into the search bar, leave empty
2. Press **Enter**

**Expected result**

- Either: form does not submit (no navigation), or page navigates to `/search` and shows a "Type something to search" empty state
- Behavior must be consistent (check spec; if undocumented, raise to PO)

---

## TC-SRH-006 — Whitespace-only query is treated as empty

| Field | Value |
| --- | --- |
| Priority | P3 |
| Type | Edge case |

**Steps**

1. Enter `   ` (3 spaces) and submit

**Expected result**

- Same behavior as TC-SRH-005 (empty submission)

---

## TC-SRH-007 — Search bar autocomplete suggestions

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional, UI |

**Steps**

1. Click into the search bar
2. Slowly type `bl`

**Expected result**

- Dropdown appears below the search bar after the 2nd character
- Top 5 matching suggestions display
- Each suggestion is keyboard-navigable (Down arrow highlights, Enter selects)
- ESC key dismisses the dropdown
- Clicking outside dismisses the dropdown

---

## TC-SRH-008 — Special character handling

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Security / Functional |

**Test data**

| Query | Expected |
| --- | --- |
| `<script>alert(1)</script>` | Results page renders the query as escaped text in the heading. No alert dialog appears. (XSS protection) |
| `'; DROP TABLE products;--` | Either no results or normal results behavior. No 500 error. (SQL injection protection — sanity check) |
| `t-shirt & jeans` | Either both terms match or normal behavior; no server error |
| `🔥` (emoji) | No 500 error; "no results" is acceptable |

---

## TC-SRH-009 — Out-of-stock items are still findable but marked

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional |

**Steps**

1. Search for `Vintage Mug`

**Expected result**

- Product appears in results
- Product card displays "Out of stock" badge
- "Add to cart" button is disabled or replaced with "Notify me"

---

## TC-SRH-010 — Result count matches API response

| Field | Value |
| --- | --- |
| Priority | P3 |
| Type | Functional / Integration |

**Steps**

1. Open DevTools → Network tab → filter on `search`
2. Search for `blue`
3. Inspect the `/api/search` response

**Expected result**

- UI "X results" count exactly matches the `total` field in the JSON response
- No discrepancy across pagination
