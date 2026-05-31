# API Test Cases — ShopEasy Public API

Manual API tests executed via **Postman**. These tests demonstrate familiarity with REST concepts, status codes, request/response inspection, and basic security verification — common expectations for junior QA who'll work with developers on API-backed features.

**Base URL:** `https://qa.shopeasy.test/api/v1`
**Auth:** Bearer token from `POST /auth/login`

A companion Postman collection (`shopeasy-qa.postman_collection.json`) is referenced but not included in this portfolio — it contains live tokens and is kept out of source control.

---

## TC-API-001 — Login returns a valid JWT

| Field | Value |
| --- | --- |
| Endpoint | `POST /auth/login` |
| Priority | P1 |
| Type | Functional, Smoke |

**Request body**
```json
{ "email": "qa+returning@shopeasy.test", "password": "Test1234!" }
```

**Expected**

- Status: `200 OK`
- Response body contains `token` (non-empty string) and `expiresAt` (ISO 8601, in the future)
- `Content-Type: application/json`
- Response time < 500 ms
- Decoded JWT (jwt.io) has `sub`, `email`, and `exp` claims; `exp` is within 24 hours of `iat`

---

## TC-API-002 — Login with wrong password returns 401

| Field | Value |
| --- | --- |
| Endpoint | `POST /auth/login` |
| Priority | P1 |
| Type | Negative |

**Request body**
```json
{ "email": "qa+returning@shopeasy.test", "password": "WrongPassword!" }
```

**Expected**

- Status: `401 Unauthorized`
- Body: `{ "error": "invalid_credentials" }`
- No `token` field in response
- Response message does **not** indicate which field is wrong (security — links to BUG-003)

---

## TC-API-003 — Missing fields return 400 with helpful errors

| Field | Value |
| --- | --- |
| Endpoint | `POST /auth/login` |
| Priority | P2 |
| Type | Validation |

**Test data**

| Request body | Expected status | Expected error key |
| --- | --- | --- |
| `{}` | 400 | `email_required`, `password_required` |
| `{ "email": "x@x.com" }` | 400 | `password_required` |
| `{ "password": "x" }` | 400 | `email_required` |
| `{ "email": "notanemail", "password": "x" }` | 400 | `email_format` |

---

## TC-API-004 — Get current user requires a valid token

| Field | Value |
| --- | --- |
| Endpoint | `GET /me` |
| Priority | P1 |
| Type | Auth |

| Case | `Authorization` header | Expected status |
| --- | --- | --- |
| No header | (absent) | 401 |
| Malformed | `Bearer abc` | 401 |
| Expired token | `Bearer <expired>` | 401, body `{ "error": "token_expired" }` |
| Valid token | `Bearer <valid>` | 200, body includes `id`, `email`, `firstName` |

---

## TC-API-005 — Create order: happy path

| Field | Value |
| --- | --- |
| Endpoint | `POST /orders` |
| Priority | P1 |
| Type | Functional |

**Headers:** `Authorization: Bearer <valid>`, `Content-Type: application/json`

**Request body**
```json
{
  "items": [{ "sku": "BLU-TSHIRT-M", "quantity": 1 }],
  "shippingAddressId": "addr_12345",
  "paymentMethodId": "pm_card_visa"
}
```

**Expected**

- Status: `201 Created`
- Response body includes `orderId` matching `/^ORD-[A-Z0-9]{8}$/`
- `Location` header points to `/api/v1/orders/{orderId}`
- Order is retrievable via `GET /orders/{orderId}` with status `paid`
- Response time < 2 s

---

## TC-API-006 — Create order: out-of-stock SKU returns 409

| Field | Value |
| --- | --- |
| Endpoint | `POST /orders` |
| Priority | P2 |
| Type | Negative |

**Preconditions:** Stock for `OUT-OF-STOCK-SKU` is 0.

**Expected**

- Status: `409 Conflict`
- Body: `{ "error": "out_of_stock", "sku": "OUT-OF-STOCK-SKU" }`
- No order is created (verify via admin tool)
- Idempotency key (if sent) is **not** consumed — retry should still be allowed

---

## TC-API-007 — Get order is scoped to the requesting user

| Field | Value |
| --- | --- |
| Endpoint | `GET /orders/{orderId}` |
| Priority | P1 |
| Type | Security (authorization) |

**Steps**

1. Log in as user A, place an order, note `orderId`
2. Log in as user B, request `GET /orders/{orderId}` (user A's order)

**Expected**

- Status: `404 Not Found` (NOT `403`, to avoid leaking that the resource exists)
- Body: `{ "error": "not_found" }`

---

## TC-API-008 — Rate limiting on login

| Field | Value |
| --- | --- |
| Endpoint | `POST /auth/login` |
| Priority | P2 |
| Type | Security |

**Steps**

1. Send 20 invalid login attempts in rapid succession from the same IP

**Expected**

- The first ~5 return `401`
- Subsequent requests return `429 Too Many Requests`
- Response includes `Retry-After` header (seconds)
- Body: `{ "error": "rate_limited" }`

---

## TC-API-009 — Response schema sanity (smoke)

| Field | Value |
| --- | --- |
| Endpoint | `GET /products?limit=10` |
| Priority | P2 |
| Type | Contract |

**Expected**

- Status: `200`
- Body is an object with `items` (array of length ≤ 10) and `total` (integer)
- Each item has at least: `sku` (string), `name` (string), `price` (number ≥ 0), `inStock` (boolean)
- No item has a `null` `sku` or `name`

(Validated in Postman with a small `pm.test` script — even though this is "manual" QA, knowing how to add a one-line schema check is a useful skill to demonstrate.)

```javascript
pm.test("Each product has required fields", () => {
  const items = pm.response.json().items;
  items.forEach(p => {
    pm.expect(p.sku).to.be.a("string").and.not.empty;
    pm.expect(p.name).to.be.a("string").and.not.empty;
    pm.expect(p.price).to.be.a("number").and.at.least(0);
    pm.expect(p.inStock).to.be.a("boolean");
  });
});
```
