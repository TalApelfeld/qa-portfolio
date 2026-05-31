# Cross-Browser & Cross-Device Checklist

Run on each supported browser/device combo before sign-off. The list is intentionally short — it's not a full regression run on every browser, only the things most likely to differ between browsers.

## Supported matrix

| Browser | OS | Priority |
| --- | --- | --- |
| Chrome (latest) | Windows 11, macOS | P1 |
| Safari (latest) | macOS, iOS 17 | P1 |
| Firefox (latest) | Windows 11 | P2 |
| Edge (latest) | Windows 11 | P2 |
| Samsung Internet | Android 14 | P3 |

## Per-browser checklist

### Visual / layout

- [ ] Home page hero renders without overflow on viewports 320, 375, 768, 1280, 1920 px wide
- [ ] Webfonts load (no FOUT / wrong fallback visible)
- [ ] No misaligned grids or overlapping elements on product detail page
- [ ] Modal overlays (cart drawer, login modal) center correctly
- [ ] CSS animations (cart drawer slide-in, button hover) are smooth

### Forms

- [ ] Email field triggers email keyboard on mobile (`inputmode="email"`)
- [ ] Numeric fields (quantity, ZIP) trigger numeric keyboard on mobile
- [ ] Date picker (if used) opens native picker on mobile
- [ ] Autocomplete-disabled fields (CVV) do not show browser autofill
- [ ] Browser autofill for shipping address fills the correct fields (Chrome and Safari handle this differently — verify both)

### Payment

- [ ] Apple Pay button appears **only** in Safari (macOS/iOS)
- [ ] Apple Pay sheet opens and closes correctly
- [ ] Stripe Elements iframes load and accept input
- [ ] Klarna redirect flow completes and returns to the app

### Storage

- [ ] LocalStorage cart persists across reloads on each browser
- [ ] Cookies set with `Secure` and `HttpOnly` flags (verify in DevTools)
- [ ] Safari ITP does not break the session within the same browsing session

### Performance (eyeball, not formal)

- [ ] Home page interactive within ~3 s on a fast connection
- [ ] No noticeable lag when typing in search bar (autocomplete should debounce, not block)
- [ ] No layout shift after page becomes interactive

### Known-bad / device-specific gotchas

- [ ] iOS Safari: viewport unit `100vh` does not cause the footer to hide behind the URL bar
- [ ] Mobile Safari: tapping a label correctly focuses the associated input (`for` attribute)
- [ ] Android Chrome: long-press on price/cart count does not trigger text selection in a way that breaks the UI
- [ ] Firefox: number input spinners do not break the quantity stepper styling
