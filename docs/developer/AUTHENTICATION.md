# Authentication

XPay enforces two distinct authentication mechanisms depending on the caller: **Merchant/Admin JWTs** (for dashboard and management operations) and **Store API Keys** (for server-to-server payment integration).

---

## 1. Merchant & Admin JWT Authentication

Used by `app.xpay.expert` and all private management endpoints under `/api/v1/*`.

### Obtaining a Token
`POST /api/v1/auth/login`

```json
{
  "email": "merchant@example.com",
  "password": "your-password"
}
```

Response (`200 OK`):

```json
{
  "success": true,
  "data": {
    "token": "<jwt>",
    "merchant": {
      "id": "uuid",
      "name": "Merchant Name",
      "email": "merchant@example.com",
      "role": "MERCHANT",
      "tier": "TIER_C_STANDARD",
      "status": "active",
      "kycStatus": "not_submitted",
      "mustChangePassword": false
    }
  }
}
```

### Token Characteristics
- **Algorithm**: HMAC-SHA256 signed with `JWT_SECRET` (minimum 32 characters; server fails fast at startup if missing or too short).
- **TTL**: `24h`.
- **Header**: `Authorization: Bearer <jwt>`.
- **Role Resolution**: Derived dynamically from `merchant.tier`: `TIER_A_PLATFORM` -> `ADMIN`; all other tiers -> `MERCHANT`.
- **Admin Enforcement (`requireAdmin`)**: Queries PostgreSQL on every `/api/v1/admin/*` request to confirm `merchant.status === 'active'` and `role === 'ADMIN'`. Non-admins receive `HTTP 403 FORBIDDEN`.

### Mandatory First-Login Password Rotation (`POST /api/v1/auth/change-password`)
If `merchant.mustChangePassword === true`, the dashboard (`ForcePasswordChange`) requires the user to call `POST /api/v1/auth/change-password` (authenticated with Bearer JWT, rate-limited at 25 req/15m per IP):

```json
{
  "currentPassword": "<temporary-password>",
  "newPassword": "<10-to-128-character-password>"
}
```

Validation rules:
- `newPassword` must be **10 to 128 characters** (`400 INVALID_PASSWORD`) and different from `currentPassword` (`400 SAME_PASSWORD`).
- `currentPassword` must match the stored bcrypt hash (`401 INVALID_CURRENT_PASSWORD`).
- On success (`200 OK`), hashes the new password with bcrypt (cost 12), clears `mustChangePassword = false`, and issues a fresh 24-hour JWT.

### Rate Limiting on Authentication & Public Routes
`src/middleware/rate-limit.middleware.ts` applies fixed-window per-IP rate limiting with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` headers (HTTP `429 RATE_LIMITED`):
- `/api/v1/auth/*` (`login`, `register`, `forgot`, `reset`, `change-password`): **25 requests / 15 minutes**
- `/api/v1/checkout/*`: **60 requests / 1 minute**
- `/api/v1/payments/*`: **60 requests / 1 minute**
- `/api/v1/ai/*`: **30 requests / 1 minute**

---

## 2. Store API Key Authentication

Used by merchant backend servers for:
- `POST /api/v1/checkout/session`
- `POST /api/v1/payments/charge`
- `GET /api/v1/payments/transactions/:id`

### Supported Headers
Either header is accepted:

```http
x-api-key: xp_test_0123456789abcdef...
```
or
```http
Authorization: Bearer xp_test_0123456789abcdef...
```

### Validation Behavior
1. The backend computes `SHA-256(presentedKey)` and looks up `api_keys.key_hash`.
2. The linked Store MUST have `status === 'active'`. Keys for `draft`, `paused`, or `suspended` stores are rejected with `401`.
3. `lastUsedAt` is updated asynchronously without blocking the request path.
4. For direct charges (`POST /api/v1/payments/charge`), environment parity is enforced:
   - `xp_test_` + live Stripe key -> `409 TEST_KEY_LIVE_GATEWAY_MISMATCH`
   - `xp_live_` + test Stripe key -> `409 LIVE_KEY_TEST_GATEWAY_MISMATCH`

---

## 3. Inbound Provider Webhook Authentication

`POST /api/v1/payments/webhooks/stripe` does **not** use JWT or Store API Keys. It authenticates requests via Stripe's `stripe-signature` header using `stripe.webhooks.constructEvent(rawBody, signature, secret)` against:
1. Platform `STRIPE_WEBHOOK_SECRET` (from environment)
2. Every active Stripe `GatewayVault`'s decrypted `webhookSecret`

Requests missing `stripe-signature` or failing cryptographic verification are rejected immediately with `HTTP 400`.

---

## 4. Outbound Merchant Webhook Authentication

When XPay dispatches events to your webhook URL, it signs the JSON payload using your webhook's `whsec_...` secret and passes `x-xpay-signature` (hex HMAC-SHA256). See [Webhooks](WEBHOOKS.md).
