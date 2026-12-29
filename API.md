# PayGuard API Specification (v0.1.0)

> **Mock environment notice:** PayGuard uses a **mock bank** and **mock seller** only. No real money is moved.
> In **Step 1**, the SQLite database tables are created automatically on backend startup, and all endpoints below return **sample data** (`"is_sample": true`). Real persistence, policy enforcement, and ECDSA P-256 signature verification will be wired up in the next step.

- **Base URL (Backend):** `http://127.0.0.1:8000`
- **Interactive Docs (Swagger):** `http://127.0.0.1:8000/docs`
- **Content-Type:** `application/json`

---

## Mandate Fields

| Field | Type | Description |
| --- | --- | --- |
| `user_id` | `string` | Identifier of the user granting the mandate |
| `max_amount` | `number` | Maximum allowed amount per mandate/payment (`> 0`) |
| `purpose` | `string` | Human-readable purpose of the delegated spending |
| `allowed_merchants` | `string[]` | Non-empty list of permitted mock merchant IDs |
| `expires_at` | `string` | ISO-8601 UTC expiration timestamp |
| `max_uses` | `integer` | Maximum number of permitted uses (`> 0`) |
| `nonce` | `string` | Unique replay-protection value (min 8 chars) |
| `signature` | `string` | Base64-encoded **ECDSA P-256** signature over canonical mandate fields |

## Payment Decisions

Every payment evaluation returns a `decision` and a human-readable `reason`:

| Decision | Meaning | Status |
| --- | --- | --- |
| `ALLOW` | Satisfies mandate policy; mock bank settles immediately | `COMPLETED` |
| `ASK_USER` | Requires explicit user approval before mock settlement | `PENDING_APPROVAL` |
| `BLOCK` | Violates mandate rules (e.g. disallowed merchant or over limit) | `BLOCKED` |

---

## Database Tables (SQLite: `backend/payguard.db`)

Created automatically on server startup via `init_db()`:

- `users` — mock user profiles, `public_key_pem`, and `mock_balance`
- `mandates` — ECDSA P-256 signed mandates with `nonce` (`UNIQUE`) and `status` (`ACTIVE`, `REVOKED`, `EXPIRED`, `EXHAUSTED`)
- `quotes` — mock seller quotes
- `payment_requests` — payment requests with `decision` (`ALLOW` / `ASK_USER` / `BLOCK`), `reason`, and `status`
- `receipts` — mock bank settlement receipts linked to `payment_requests` and `mandates`

---

## Endpoints

### 1. Health Check

`GET /health`

**Response `200 OK`**

```json
{
  "status": "ok",
  "service": "payguard-backend",
  "mode": "sample"
}
```

---

### 2. Create Mandate

`POST /api/mandates`

Creates a delegated spending mandate signed with ECDSA P-256.

**Request Body**

```json
{
  "user_id": "user_alice",
  "max_amount": 100.0,
  "currency": "USD",
  "purpose": "Monthly books and coffee",
  "allowed_merchants": ["mock-bookstore", "mock-coffee"],
  "expires_at": "2027-01-31T23:59:59Z",
  "max_uses": 5,
  "nonce": "9f8e7d6c5b4a3210",
  "signature": "MEUCIQDf...sampleBase64Signature...=="
}
```

**Response `201 Created`**

```json
{
  "id": "mnd_sample_001",
  "user_id": "user_alice",
  "max_amount": 100.0,
  "currency": "USD",
  "purpose": "Monthly books and coffee",
  "allowed_merchants": ["mock-bookstore", "mock-coffee"],
  "expires_at": "2027-01-31T23:59:59Z",
  "max_uses": 5,
  "uses_count": 0,
  "nonce": "9f8e7d6c5b4a3210",
  "signature": "MEUCIQDf...sampleBase64Signature...==",
  "signature_algorithm": "ECDSA_P256",
  "signature_verified": false,
  "status": "ACTIVE",
  "created_at": "2026-12-29T13:30:00Z",
  "revoked_at": null,
  "revoke_reason": null,
  "is_sample": true
}
```

---

### 3. Get Seller Quote

`GET /api/seller/quote`

Returns a quote from the mock seller.

**Query Parameters**

| Param | Required | Default | Description |
| --- | --- | --- | --- |
| `merchant_id` | No | `mock-bookstore` | Mock merchant ID (`mock-bookstore`, `mock-coffee`, `mock-electronics`) |
| `item_name` | No | Merchant default | Optional override item description |
| `amount` | No | Merchant default | Optional override price (`> 0`) |
| `currency` | No | `USD` | Currency code (mock money only) |

**Example Request**

`GET /api/seller/quote?merchant_id=mock-bookstore`

**Response `200 OK`**

```json
{
  "id": "qt_sample_001",
  "merchant_id": "mock-bookstore",
  "merchant_name": "Mock Bookstore",
  "item_name": "Hands-On FastAPI Guide",
  "item_category": "books",
  "amount": 35.0,
  "currency": "USD",
  "expires_at": "2026-12-29T14:00:00Z",
  "created_at": "2026-12-29T13:30:00Z",
  "is_sample": true
}
```

---

### 4. Request Payment

`POST /api/payments/request`

Evaluates a payment request against the mandate and returns `ALLOW`, `ASK_USER`, or `BLOCK` along with a `reason`.

In Step 1, a simple sample rule lets you preview all three outcomes:
- `amount <= 50.0` at `mock-bookstore` or `mock-coffee` → `ALLOW`
- `50.0 < amount <= 100.0` at `mock-bookstore` or `mock-coffee` → `ASK_USER`
- Any other merchant or `amount > 100.0` → `BLOCK`

**Request Body**

```json
{
  "mandate_id": "mnd_sample_001",
  "quote_id": "qt_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-bookstore",
  "amount": 35.0,
  "currency": "USD",
  "purpose": "Buy Hands-On FastAPI Guide"
}
```

**Response `200 OK` — `ALLOW` example**

```json
{
  "id": "pay_sample_003",
  "mandate_id": "mnd_sample_001",
  "quote_id": "qt_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-bookstore",
  "amount": 35.0,
  "currency": "USD",
  "purpose": "Buy Hands-On FastAPI Guide",
  "decision": "ALLOW",
  "reason": "Sample rule: amount (USD 35.00) is within auto-allow limit for 'mock-bookstore'.",
  "status": "COMPLETED",
  "receipt_id": "rcpt_sample_001",
  "created_at": "2026-12-29T13:30:00Z",
  "is_sample": true
}
```

**Response `200 OK` — `ASK_USER` example** (`amount: 68.0`, `merchant_id: "mock-coffee"`)

```json
{
  "id": "pay_sample_003",
  "mandate_id": "mnd_sample_001",
  "quote_id": "qt_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-coffee",
  "amount": 68.0,
  "currency": "USD",
  "purpose": "Bulk coffee order",
  "decision": "ASK_USER",
  "reason": "Sample rule: amount (USD 68.00) requires explicit user approval before mock bank settlement.",
  "status": "PENDING_APPROVAL",
  "receipt_id": null,
  "created_at": "2026-12-29T13:30:00Z",
  "is_sample": true
}
```

**Response `200 OK` — `BLOCK` example** (`merchant_id: "mock-electronics"`, `amount: 149.0`)

```json
{
  "id": "pay_sample_003",
  "mandate_id": "mnd_sample_001",
  "quote_id": "qt_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-electronics",
  "amount": 149.0,
  "currency": "USD",
  "purpose": "Buy mechanical keyboard",
  "decision": "BLOCK",
  "reason": "Sample rule: merchant 'mock-electronics' is not allowed or amount (USD 149.00) exceeds sample mandate max (USD 100.00).",
  "status": "BLOCKED",
  "receipt_id": null,
  "created_at": "2026-12-29T13:30:00Z",
  "is_sample": true
}
```

---

### 5. Approve (or Reject) Payment

`POST /api/payments/{payment_id}/approve`

Allows the user to approve or reject a pending `ASK_USER` payment.

**Request Body**

```json
{
  "user_id": "user_alice",
  "approved": true,
  "comment": "Confirmed purchase",
  "signature": "MEQCIB...optionalApprovalSignature...=="
}
```

**Response `200 OK` (when `approved: true`)**

```json
{
  "id": "pay_sample_003",
  "mandate_id": "mnd_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-coffee",
  "amount": 68.0,
  "currency": "USD",
  "decision": "ASK_USER",
  "reason": "Confirmed purchase",
  "status": "APPROVED",
  "receipt_id": "rcpt_sample_002",
  "bank_reference": "MOCKBANK-20261229-9999",
  "resolved_at": "2026-12-29T13:45:00Z",
  "is_sample": true
}
```

**Response `200 OK` (when `approved: false`)**

```json
{
  "id": "pay_sample_003",
  "mandate_id": "mnd_sample_001",
  "user_id": "user_alice",
  "merchant_id": "mock-coffee",
  "amount": 68.0,
  "currency": "USD",
  "decision": "ASK_USER",
  "reason": "Rejected by user; no mock funds settled.",
  "status": "REJECTED",
  "receipt_id": null,
  "bank_reference": null,
  "resolved_at": "2026-12-29T13:45:00Z",
  "is_sample": true
}
```

---

### 6. Revoke Mandate

`POST /api/mandates/{mandate_id}/revoke`

Revokes an active mandate so it can no longer authorize payments.

**Request Body**

```json
{
  "user_id": "user_alice",
  "reason": "No longer needed"
}
```

**Response `200 OK`**

```json
{
  "id": "mnd_sample_001",
  "user_id": "user_alice",
  "max_amount": 100.0,
  "currency": "USD",
  "purpose": "Monthly books and coffee",
  "allowed_merchants": ["mock-bookstore", "mock-coffee"],
  "expires_at": "2027-01-31T23:59:59Z",
  "max_uses": 5,
  "uses_count": 1,
  "nonce": "9f8e7d6c5b4a3210",
  "signature": "MEUCIQDf...sampleBase64Signature...==",
  "signature_algorithm": "ECDSA_P256",
  "signature_verified": false,
  "status": "REVOKED",
  "created_at": "2026-12-29T13:30:00Z",
  "revoked_at": "2026-12-29T13:50:00Z",
  "revoke_reason": "No longer needed",
  "is_sample": true
}
```

---

### 7. List Receipts

`GET /api/receipts`

Lists mock bank settlement receipts.

**Query Parameters**

| Param | Required | Default | Description |
| --- | --- | --- | --- |
| `user_id` | No | — | Filter by user ID |
| `mandate_id` | No | — | Filter by mandate ID |
| `decision` | No | — | Filter by decision (`ALLOW`, `ASK_USER`, `BLOCK`) |
| `limit` | No | `20` | Max records to return (`1`–`100`) |

**Example Request**

`GET /api/receipts?user_id=user_alice`

**Response `200 OK`**

```json
{
  "items": [
    {
      "id": "rcpt_sample_001",
      "payment_request_id": "pay_sample_001",
      "mandate_id": "mnd_sample_001",
      "user_id": "user_alice",
      "merchant_id": "mock-bookstore",
      "merchant_name": "Mock Bookstore",
      "amount": 35.0,
      "currency": "USD",
      "decision": "ALLOW",
      "reason": "Within mandate limit ($100.00), allowed merchant, valid expiry and remaining uses.",
      "bank_reference": "MOCKBANK-20261229-0001",
      "status": "SETTLED",
      "settled_at": "2026-12-29T13:35:00Z",
      "is_sample": true
    },
    {
      "id": "rcpt_sample_002",
      "payment_request_id": "pay_sample_002",
      "mandate_id": "mnd_sample_001",
      "user_id": "user_alice",
      "merchant_id": "mock-coffee",
      "merchant_name": "Mock Coffee Shop",
      "amount": 68.0,
      "currency": "USD",
      "decision": "ASK_USER",
      "reason": "Amount ($68.00) exceeds auto-allow threshold; settled after explicit user approval.",
      "bank_reference": "MOCKBANK-20261229-0002",
      "status": "SETTLED",
      "settled_at": "2026-12-29T13:42:00Z",
      "is_sample": true
    }
  ],
  "total": 2,
  "is_sample": true
}
```
