# Test Cases — Login

**Module:** Authentication
**Feature:** User login (email + password)
**Build:** v2.4.0-qa
**Designed by:** *(your name)*
**Last updated:** 2026-05-12

## Preconditions (apply to all cases unless overridden)

- Browser cache and cookies cleared, or use Incognito/Private window
- Test account exists: `qa+returning@shopeasy.test` / `Test1234!`
- App URL: `https://qa.shopeasy.test/login`

---

## TC-LOG-001 — Login with valid credentials (happy path)

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional, Smoke |
| Test design technique | Equivalence partitioning (valid class) |

**Steps**

1. Navigate to the login page
2. Enter email: `qa+returning@shopeasy.test`
3. Enter password: `Test1234!`
4. Click **Sign in**

**Expected result**

- User is redirected to `/account` within 3 seconds
- Header shows "Hi, [first name]"
- Auth cookie `seid` is set with `HttpOnly` and `Secure` flags

---

## TC-LOG-002 — Login with invalid password

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Functional, Negative |
| Test design technique | Equivalence partitioning (invalid class) |

**Steps**

1. Navigate to the login page
2. Enter email: `qa+returning@shopeasy.test`
3. Enter password: `WrongPassword!`
4. Click **Sign in**

**Expected result**

- User remains on the login page
- Inline error displays: "Email or password is incorrect."
- Error message does **not** disclose which field is wrong (security)
- Password field is cleared; email field retains value

---

## TC-LOG-003 — Login with non-existent email

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional, Negative |

**Steps**

1. Navigate to the login page
2. Enter email: `noone@shopeasy.test`
3. Enter password: `Test1234!`
4. Click **Sign in**

**Expected result**

- Same generic error as TC-LOG-002: "Email or password is incorrect."
- No indication that the account doesn't exist (user enumeration protection)

---

## TC-LOG-004 — Email field validation: malformed email

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Field validation |
| Test design technique | Boundary value / format validation |

**Test data (run once per row)**

| Input | Expected behavior |
| --- | --- |
| `plainaddress` | Inline error: "Enter a valid email address" |
| `@missinglocal.com` | Inline error: "Enter a valid email address" |
| `missingdomain@` | Inline error: "Enter a valid email address" |
| `spaces in@email.com` | Inline error: "Enter a valid email address" |
| `valid@email.com` | No error |
| (empty) | Inline error: "Email is required" |

**Expected result**

- Errors appear on blur, not on every keystroke
- **Sign in** button remains enabled (errors only block on submit, per spec)

---

## TC-LOG-005 — Password field: minimum length boundary

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Boundary value analysis |

Spec: password must be 8–64 characters.

| Length | Input | Expected |
| --- | --- | --- |
| 7 | `Test12!` | Inline error: "Password must be at least 8 characters" |
| 8 | `Test123!` | No error (boundary — valid) |
| 64 | 64-char string | No error (boundary — valid) |
| 65 | 65-char string | Input truncated to 64 OR inline error per spec |

---

## TC-LOG-006 — Show/hide password toggle

| Field | Value |
| --- | --- |
| Priority | P3 |
| Type | UI / Usability |

**Steps**

1. Type `Secret1234!` into the password field
2. Click the eye icon next to the password field
3. Observe the field
4. Click the eye icon again

**Expected result**

- Step 3: characters are displayed in plain text; icon changes to "eye-off"
- Step 4: characters are masked again; icon returns to "eye"
- Toggle state does not persist across page reloads (security)

---

## TC-LOG-007 — Account lockout after 5 failed attempts

| Field | Value |
| --- | --- |
| Priority | P1 |
| Type | Security / Functional |

**Preconditions**

- Use a dedicated lockout test account (`qa+lockout@shopeasy.test`) so other tests aren't affected
- Reset lockout counter via the QA admin tool before running

**Steps**

1. Submit the login form with the correct email and an incorrect password
2. Repeat step 1 four more times (total of 5 failed attempts)
3. On the 6th attempt, submit the **correct** password

**Expected result**

- After the 5th failure: error message changes to "Too many attempts. Your account is locked for 15 minutes."
- 6th attempt with correct password is also rejected with the lockout message
- A password reset email is automatically sent to the account holder
- The lockout is lifted automatically after 15 minutes (verify with separate test cycle)

---

## TC-LOG-008 — "Remember me" persists session across browser restarts

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Functional |

**Steps**

1. Log in with valid credentials and tick **Remember me**
2. Close the browser entirely
3. Reopen the browser and navigate to `https://qa.shopeasy.test`

**Expected result**

- User is still logged in (no redirect to /login)
- Session cookie `seid` has a `Max-Age` of 30 days (verify in DevTools → Application → Cookies)

---

## TC-LOG-009 — Login form on mobile viewport (375×667)

| Field | Value |
| --- | --- |
| Priority | P2 |
| Type | Responsive / UI |

**Steps**

1. Open Chrome DevTools → device toolbar → iPhone SE (375×667)
2. Navigate to `/login`
3. Tap into the email field
4. Tap into the password field

**Expected result**

- Form is fully visible without horizontal scroll
- Email field triggers the email keyboard (`inputmode="email"`)
- Password field uses the default keyboard with masked input
- No element overlap when the on-screen keyboard appears
- Tap targets are at least 44×44 px

---

## TC-LOG-010 — Logged-in user is redirected away from /login

| Field | Value |
| --- | --- |
| Priority | P3 |
| Type | Navigation |

**Preconditions:** User is already logged in.

**Steps**

1. Manually navigate to `https://qa.shopeasy.test/login`

**Expected result**

- User is redirected to `/account` immediately; the login form is never rendered
