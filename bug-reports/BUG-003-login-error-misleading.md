# BUG-003 — Login error message leaks whether an email is registered

| Field | Value |
| --- | --- |
| **ID** | BUG-003 |
| **Reporter** | *(your name)* |
| **Date** | 2026-05-21 |
| **Status** | Open |
| **Severity** | Medium (security) |
| **Priority** | P2 |
| **Component** | Authentication |
| **Build** | v2.4.0-qa, commit `a7b9f1c` |
| **Environment** | qa.shopeasy.test |
| **Browser** | Chrome 125, Safari 17 (both reproduce) |

## Summary

The login form displays different error messages depending on whether the entered email belongs to a registered account. This allows an attacker to enumerate valid user emails by submitting a list and reading the response — a known account-enumeration vulnerability (OWASP ASVS V3.2.3).

## Steps to reproduce

1. Navigate to `https://qa.shopeasy.test/login`
2. Enter email `qa+returning@shopeasy.test` (a known registered address) with password `WrongPassword!`
3. Click **Sign in** and record the error
4. Reload the page
5. Enter email `noone@example.test` (an email not registered) with password `WrongPassword!`
6. Click **Sign in** and record the error

## Expected result

Both step 3 and step 6 should show the same generic error message:

> "Email or password is incorrect."

This prevents an attacker from learning whether an account exists.

## Actual result

- Step 3 returns: **"Password is incorrect."**
- Step 6 returns: **"No account found with that email."**

The two distinct messages confirm or deny the existence of any email an attacker tries.

## Reproducibility

5 / 5 attempts on Chrome, 3 / 3 attempts on Safari.

## Evidence

- Screenshots: `bug-003-known-email.png`, `bug-003-unknown-email.png`
- Network: `POST /api/auth/login` returns HTTP 401 with `{"error": "invalid_password"}` vs `{"error": "user_not_found"}`. The frontend maps these into the two distinct messages.

## Impact

- Attackers can build a verified list of user emails for targeted phishing, credential stuffing against other sites, or password-reset abuse
- Listed in the project's own security requirements (`SEC-AUTH-04: login responses must not disclose account existence`)
- Likely also fails the company's annual compliance review

## References

- OWASP ASVS 4.0, requirement V3.2.3
- Spec ticket `SEC-AUTH-04`
- Test case `TC-LOG-003` (which this bug fails)

## Suggested fix area

- Backend: `auth_service.login()` should return a single error code (`invalid_credentials`) for both "user not found" and "wrong password" branches
- Frontend: simplify the error mapping to the single generic string

## Workaround

None for end users. The vulnerability exists server-side.
