# BUG-001 — "Place order" button stays disabled after a valid card is re-entered

| Field | Value |
| --- | --- |
| **ID** | BUG-001 |
| **Reporter** | *(your name)* |
| **Date** | 2026-05-19 |
| **Status** | Open |
| **Severity** | High |
| **Priority** | P1 |
| **Component** | Checkout / Payment |
| **Build** | v2.4.0-qa, commit `a7b9f1c` |
| **Environment** | qa.shopeasy.test |
| **Browser** | Chrome 125.0.6422.142 on Windows 11 |

## Summary

After a payment is rejected due to a declined card, the **Place order** button remains disabled even after the user enters a new, valid card and a valid CVV. The user is stuck on the payment step.

## Steps to reproduce

1. Sign in as `qa+returning@shopeasy.test`
2. Add SKU `BLU-TSHIRT-M` to the cart
3. Proceed to checkout, complete the shipping step
4. On the payment step, enter Stripe decline card `4000 0000 0000 9995`, exp `12/30`, CVC `123`
5. Click **Place order**
6. Observe the "Your card was declined" banner
7. Clear the card fields and enter the valid Stripe test card `4242 4242 4242 4242`, exp `12/30`, CVC `123`
8. Click **Place order**

## Expected result

After step 7, the **Place order** button should re-enable and the new card should be charged successfully (matches the behavior of clearing/re-entering on the first attempt).

## Actual result

The **Place order** button remains greyed out and is non-interactive. Clicking it produces no response. The banner from step 6 also remains visible. The only way to recover is a full page refresh, which causes the cart and shipping address to need re-entry.

## Reproducibility

5 / 5 attempts. Reproducible on Chrome and Firefox; not yet tested on Safari.

## Evidence

- Screenshot: `bug-001-disabled-button.png` *(would be attached in Jira)*
- Screen recording: `bug-001-repro.mp4`
- Console: no errors logged
- Network: the second `/api/checkout/charge` request is never sent (button click does not trigger it)

## Hypothesis (from quick DevTools poke)

The `<button>` retains `disabled` attribute set during the first submission. The decline handler appears to flip the button state back, but only when an inline error is shown; the **banner-style** error path does not reset the disabled flag.

## Impact

A user who gets a card decline (a real-world scenario — ~5% of attempts per industry averages) cannot retry on the same page. They must refresh and re-enter shipping info, which is high friction at the highest-intent moment. Likely abandoned-cart cause if shipped.

## Suggested fix area

`src/checkout/PaymentStep.tsx` — the error banner branch in the `handleSubmit` rejection path likely needs to call `setIsSubmitting(false)` like the inline-error branch does.

## Workaround for users

Refresh the page and re-enter the shipping address.
