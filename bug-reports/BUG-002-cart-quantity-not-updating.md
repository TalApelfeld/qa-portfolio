# BUG-002 — Cart subtotal doesn't update when quantity decreased via keyboard

| Field | Value |
| --- | --- |
| **ID** | BUG-002 |
| **Reporter** | *(your name)* |
| **Date** | 2026-05-20 |
| **Status** | Open |
| **Severity** | Medium |
| **Priority** | P2 |
| **Component** | Cart |
| **Build** | v2.4.0-qa, commit `a7b9f1c` |
| **Environment** | qa.shopeasy.test |
| **Browser** | Firefox 126.0 on Windows 11 |

## Summary

On the cart page, decreasing an item's quantity by typing a lower number directly into the quantity input updates the displayed quantity but does **not** update the subtotal, tax, or total. Using the **−** stepper button works correctly.

## Steps to reproduce

1. Add 5× `BLU-TSHIRT-M` to the cart (subtotal $124.95)
2. Navigate to `/cart`
3. Click into the quantity input for that line item — the value `5` is shown
4. Select all (Ctrl+A) and type `2`
5. Press **Tab** to move focus off the field

## Expected result

After step 5, the line subtotal should update to $49.98 (2 × $24.99), and the cart subtotal/tax/total should recalculate.

## Actual result

The quantity field displays `2`. The line subtotal still shows $124.95. Cart subtotal/tax/total remain unchanged. Proceeding to checkout charges the correct (lower) amount, but the cart page displays the stale higher figure until a manual refresh.

## Reproducibility

4 / 5 attempts. The 5th attempt updated correctly — possibly a race with a background refresh.

## Evidence

- Screen recording: `bug-002-stale-subtotal.mp4`
- Network: `PATCH /api/cart/line/{id}` fires with `quantity: 2` and returns 200, but the response payload's `subtotal` field is not reflected in the UI

## Impact

Confusing UX — user sees their action accepted (quantity changes) but the totals look wrong. Likely to be reported as "the cart is broken" by customers even though the order ultimately processes correctly.

## Suggested fix area

`src/cart/CartLine.tsx` — the `onBlur` quantity handler appears to update local component state but not invalidate the cart-level totals query. The **−** stepper goes through a different handler that does invalidate properly.

## Workaround

Use the **+** / **−** stepper buttons, or refresh the page after a manual quantity change.
