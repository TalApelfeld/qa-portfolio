# Test Cases — Checkout Flow

**Module:** Checkout
**Feature:** Guest & authenticated checkout
**Build:** v2.4.0-qa
**Designed by:** *(your name)*

## Preconditions

- Test product in stock (SKU `BLU-TSHIRT-M`, price $24.99)
- Sandbox payment cards available (Stripe test cards)
- Coupon `SAVE10` (10% off, valid) and `EXPIRED20` (expired) seeded
- Test addresses seeded for US, UK, DE

---

## TC-CHK-001 — Guest checkout, single item, credit card (happy path)

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional, Smoke, End-to-end |

**Steps**

1. Open `qa.shopeasy.test` in an Incognito window
2. Add SKU `BLU-TSHIRT-M` to the cart
3. Click the cart icon → **Proceed to checkout**
4. Select **Continue as guest**
5. Enter email: `guest@example.test`
6. Enter shipping address (US address from seed data)
7. Select shipping method: **Standard ($5)**
8. Enter card `4242 4242 4242 4242`, exp `12/30`, CVC `123`, ZIP `10001`
9. Verify order summary: subtotal $24.99 + shipping $5.00 + tax = $32.24
10. Click **Place order**

**Expected result**

- Order confirmation page loads within 5 seconds, showing an order number in the format `ORD-XXXXXXXX`
- Confirmation email is received at `guest@example.test` within 2 minutes
- Order is visible in the admin panel under "Recent orders" with status "Paid"

---

## TC-CHK-002 — Authenticated checkout uses saved address

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional |

**Preconditions:** Logged in as `qa+returning@shopeasy.test` who has 1 saved address.

**Steps**

1. Add SKU `BLU-TSHIRT-M` to cart
2. Click **Proceed to checkout**
3. Observe the shipping step

**Expected result**

- Saved address is pre-selected
- "Use a different address" link is visible
- Email field is pre-filled with the logged-in user's email and disabled

---

## TC-CHK-003 — Cart total updates when quantity is changed at checkout

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional |

**Steps**

1. Begin checkout with 1× `BLU-TSHIRT-M` in cart
2. On the checkout page, change quantity from 1 to 3 using the stepper
3. Observe the order summary

**Expected result**

- Subtotal updates to $74.97 (3 × $24.99) without a page reload
- Tax and total update accordingly
- No flicker or stale value visible during the update

---

## TC-CHK-004 — Valid coupon applies discount

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional |

**Steps**

1. Add SKU `BLU-TSHIRT-M` (qty 1) to cart and proceed to checkout
2. In the **Promo code** field, enter `SAVE10` and click **Apply**

**Expected result**

- Order summary displays a new line: "Discount (SAVE10): −$2.50"
- New total reflects 10% off subtotal: $24.99 − $2.50 = $22.49 + shipping + recalculated tax
- "Remove" link is shown next to the applied code

---

## TC-CHK-005 — Expired coupon is rejected

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional, Negative |

**Steps**

1. Begin checkout with any item
2. Enter coupon `EXPIRED20` and click **Apply**

**Expected result**

- Inline error: "This promo code has expired."
- No discount line is added to the order summary
- Total remains unchanged

---

## TC-CHK-006 — Card declined: out-of-funds

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional, Negative |

Use Stripe decline card: `4000 0000 0000 9995`

**Steps**

1. Complete checkout up to payment step
2. Enter the decline card, exp `12/30`, CVC `123`
3. Click **Place order**

**Expected result**

- User remains on the payment step
- Banner displays: "Your card was declined. Please try a different payment method."
- Order is **not** created in the admin panel
- Cart contents are preserved

---

## TC-CHK-007 — Inventory check at payment: item goes out of stock mid-checkout

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional, Edge case |

**Preconditions:** Set `BLU-TSHIRT-M` stock to 1 via admin tool.

**Steps**

1. User A adds `BLU-TSHIRT-M` to cart and proceeds to checkout (does not place order yet)
2. User B (different incognito window) adds the same SKU, completes checkout, places order
3. User A clicks **Place order**

**Expected result**

- User A sees error: "Sorry, this item just went out of stock."
- User A is redirected back to the cart with the item marked unavailable
- User A's card is **not** charged
- User A's cart subtotal updates to exclude the unavailable item

---

## TC-CHK-008 — Form validation: required shipping fields

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Field validation |

**Steps**

1. Begin guest checkout, reach the shipping step
2. Leave all fields blank and click **Continue**

**Expected result**

- Each required field shows an inline error beneath it
- The first invalid field receives focus
- Page does not advance to payment

---

## TC-CHK-009 — Browser back button after order placed

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Edge case |

**Steps**

1. Complete a checkout (TC-CHK-001)
2. On the confirmation page, press the browser back button

**Expected result**

- User is **not** taken back to a state where they could re-submit the order
- Either redirected to `/account/orders` or shown a "Your order is complete" page
- No duplicate order is created in the admin panel

---

## TC-CHK-010 — Checkout on mobile (375×667)

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Responsive |

**Steps**

1. DevTools → iPhone SE (375×667)
2. Complete TC-CHK-001 end-to-end

**Expected result**

- All steps fit the viewport without horizontal scrolling
- Card input fields don't get covered by the on-screen keyboard
- "Place order" CTA remains tappable (not behind the keyboard)
