# Regression Checklist

The regression checklist verifies that previously-working functionality still works after new changes. Run before a release candidate is promoted.

Target run time: **~1 day for a single tester**, or 2–3 hours when split across the QA team.

## How this is built

This list is **risk-prioritized**, not feature-complete. Every item is here because either:

1. It broke at least once in a prior release, or
2. It sits on a payment, auth, or data-loss path where a regression would be a P1

New items are added when a bug ships to production; items are removed when a feature is deprecated or a more reliable automated test exists.

---

## Authentication & accounts

- [ ] Login with valid credentials
- [ ] Login with wrong password (generic error, no enumeration)
- [ ] Password reset email is sent and link works
- [ ] Lockout after 5 failed attempts; unlocks after 15 minutes
- [ ] "Remember me" persists session for 30 days
- [ ] Logout clears the session cookie
- [ ] Update account email triggers re-verification
- [ ] Update password requires the current password
- [ ] Logged-in user is redirected away from `/login`

## Catalog & search

- [ ] Catalog page paginates correctly (page 1, last page, single page)
- [ ] Product filter (size, color, price) returns expected counts
- [ ] Filter combinations work (size + color)
- [ ] Sort by "price low to high" and "newest"
- [ ] Search returns relevant results for popular queries
- [ ] Search autocomplete shows after 2 characters
- [ ] No-results state displays correctly
- [ ] Out-of-stock products show "Out of stock" badge

## Cart

- [ ] Add to cart from catalog and from product detail page
- [ ] Increase / decrease quantity via stepper updates totals immediately
- [ ] Increase / decrease quantity via direct input updates totals (regression vs. BUG-002)
- [ ] Remove item from cart
- [ ] Cart persists across browser refresh
- [ ] Cart persists across login (guest cart merges with user cart)
- [ ] Empty-cart state displays correctly

## Checkout

- [ ] Guest checkout end-to-end
- [ ] Authenticated checkout end-to-end
- [ ] Saved address is pre-selected for returning users
- [ ] Can add a new shipping address during checkout
- [ ] Valid coupon applies discount
- [ ] Expired coupon is rejected
- [ ] Tax is recalculated when address changes
- [ ] Shipping method change updates total
- [ ] Card decline shows banner and allows retry (regression vs. BUG-001)
- [ ] Apple Pay button appears on Safari/iOS
- [ ] Klarna option is available
- [ ] Browser back button after order does not re-submit

## Order confirmation & history

- [ ] Confirmation page shows correct order details
- [ ] Confirmation email arrives within 2 minutes
- [ ] Confirmation email contains the order number
- [ ] Order appears in `/account/orders` immediately
- [ ] Order details page is accessible by URL only to the order owner

## Cross-cutting

- [ ] No console errors on any of the above pages
- [ ] No 4xx/5xx responses in the Network tab during the flows above (other than expected, e.g., 401 on negative auth tests)
- [ ] All flows work on Chrome, Firefox, Safari, and Edge (spot-check the most critical only on each)
- [ ] All flows work on iPhone (iOS Safari) and Pixel (Android Chrome)

---

## Exit criteria

- ≥ 95% of items pass
- Zero P1 regressions
- All P2 regressions have a documented workaround and PO sign-off
