# Error Codes

This reference lists the verified HTTP status codes and machine-readable error codes returned by `xpay-backend`.

---

## 1. Error Response Format

Standard JSON error envelope:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_AMOUNT",
    "message": "O amount deve ser um inteiro positivo em cêntimos."
  }
}
```

For declined S2S payments (`HTTP 402`), additional context is included:

```json
{
  "success": false,
  "transactionId": "uuid",
  "reference": "ORD-1001",
  "providerId": "pi_...",
  "status": "failed",
  "providerStatus": "requires_payment_method",
  "method": "card",
  "error": {
    "code": "card_declined",
    "declineCode": "insufficient_funds",
    "message": "O pagamento não foi autorizado."
  }
}
```

---

## 2. Authentication, Authorization & Rate-Limit Errors

| HTTP | Code | Cause |
|---|---|---|
| `401` | `UNAUTHORIZED` / `UNAUTHENTICATED` | Missing, malformed, or expired Bearer JWT |
| `401` | `INVALID_CURRENT_PASSWORD` | Current password supplied to `POST /api/v1/auth/change-password` does not match |
| `401` | `API_KEY_REQUIRED` | Missing `x-api-key` or `Authorization: Bearer` header on API-key endpoint |
| `401` | `ACCESS_DENIED` | Unknown/revoked API key, or associated Store is not `active` |
| `403` | `FORBIDDEN` | Authenticated merchant lacks permission (e.g., calling `/api/v1/admin/*` without `ADMIN` role, or addressing another merchant's path) |
| `403` | `STORE_INACTIVE` | Store associated with the API key is not `active` during checkout session creation |
| `429` | `RATE_LIMITED` / `RATE_LIMIT_EXCEEDED` | Rate-limit threshold exceeded on `/auth/*` (25/15m), `/checkout/*` (60/1m), `/payments/*` (60/1m), or `/ai/*` (30/1m); includes `Retry-After` and `retryAfterSeconds` |

---

## 3. Validation & Request Errors

| HTTP | Code | Cause |
|---|---|---|
| `400` | `BAD_REQUEST` | Missing required fields (e.g., registration `email`, `password`, `name`) |
| `400` | `INVALID_AMOUNT` | `amount` is not a positive integer in minor units (cents) |
| `400` | `INVALID_CURRENCY` | `currency` is not a valid 3-letter ISO code |
| `400` | `INVALID_ID` / `INVALID_TRANSACTION_ID` | Invalid UUID or missing ID parameter |
| `400` | `INVALID_NAME` / `INVALID_COLOR` / `INVALID_URL` / `INVALID_SUCCESS_URL` / `INVALID_WEBHOOK_URL` / `INVALID_LOGO_URL` | Store or webhook field failed format validation |
| `400` | `INVALID_ROUTING_RULES` / `UNKNOWN_METHOD` / `PROVIDER_NOT_ACTIVE` | Store `routingRules` invalid, unknown payment method code, or references an inactive/missing vault |
| `400` | `METHOD_NOT_ENABLED` | Checkout payment initiation requested a payment method not enabled in `store.routingRules` |
| `400` | `SAME_PASSWORD` | New password matches the current password in `POST /api/v1/auth/change-password` |
| `400` | `BIZUM_EUR_REQUIRED` | Bizum attempted in a currency other than `EUR` |
| `400` | `BIZUM_AMOUNT_OUT_OF_RANGE` | Bizum amount outside `50`–`500000` minor units (€0.50–€5,000.00) |
| `400` | `INVALID_MBWAY_PHONE` | Phone number failed Portuguese `+351XXXXXXXXX` validation |
| `400` | `INVALID_BIZUM_PHONE` | Phone number failed Spanish `+34XXXXXXXXX` validation |
| `400` | `GATEWAY_NOT_CONFIGURED` / `PROVIDER_NOT_SUPPORTED` | No active Stripe gateway vault configured for the requested method |
| `400` | `CONFIRMATION_REQUIRED` | Key or webhook secret rotation called without `{ "confirm": true }` |
| `400` | `RESET_TOKEN_REQUIRED` / `RESET_TOKEN_INVALID_OR_EXPIRED` / `INVALID_PASSWORD` | Password reset token missing/invalid/expired or password outside 8–128 characters |
| `400` | `missing_signature_header` / `no_signing_secret_configured` / `invalid_signature` | Inbound Stripe webhook rejected during signature verification |

---

## 4. State, Conflict & Resource Errors

| HTTP | Code | Cause |
|---|---|---|
| `402` | `PAYMENT_FAILED` (or Stripe error code) | Provider declined the payment attempt |
| `404` | `NOT_FOUND` / `STORE_NOT_FOUND` / `TRANSACTION_NOT_FOUND` | Resource does not exist or does not belong to the authenticated merchant/store |
| `409` | `CONFLICT` | Email already registered |
| `409` | `TRANSACTION_ALREADY_PAID` / `ALREADY_PAID` | Reference or checkout session already has status `succeeded` |
| `409` | `TEST_KEY_LIVE_GATEWAY_MISMATCH` | `xp_test_` key attempted to use a `sk_live_` Stripe vault |
| `409` | `LIVE_KEY_TEST_GATEWAY_MISMATCH` | `xp_live_` key attempted to use a `sk_test_` Stripe vault |
| `409` | `KEY_NOT_REVEALABLE` | Attempted to re-reveal a SHA-256-hashed API key (show-once by design) |
| `409` | `WEBHOOK_SECRET_NOT_CONFIGURED` | Webhook has no signing secret stored |
| `410` | `SESSION_EXPIRED` | Checkout session exceeded its 30-minute `expiresAt` window |

---

## 5. Server & Upstream Errors

| HTTP | Code | Cause |
|---|---|---|
| `500` | `SERVER_ERROR` / `STRIPE_NOT_CONFIGURED` / `PAYMENT_PROCESSING_ERROR` | Unexpected server error or unconfigured Stripe credentials in vault |
| `502` | `XPIA_PROVIDER_ERROR` | Upstream AI provider error (only on `/api/v1/ai/chat`) |
| `503` | `XPIA_DISABLED` / *(DEGRADED health)* | Optional XpIA disabled, or database unreachable on `/api/health` |
