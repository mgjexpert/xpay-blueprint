# Merchant Troubleshooting Guide

Quick resolutions for the most common issues encountered during XPay onboarding, checkout integration, API requests, and webhook processing.

---

## 1. Authentication & Access Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `401 Token não fornecido ou formato inválido` | Missing `Authorization: Bearer <jwt>` header on a private dashboard endpoint | Include a valid JWT obtained from `POST /api/v1/auth/login` |
| `401 Token inválido ou expirado` | 24-hour JWT expired or signed with an old secret | Call `POST /api/v1/auth/refresh` before expiry or sign in again |
| `401 ACCESS_DENIED` on checkout/S2S calls | API key invalid, revoked, or Store `status` is not `active` (still `draft` or `paused`) | Confirm the key matches the store and set store `status` to `active` via `PUT /api/v1/merchant/stores/:id` |
| `403 FORBIDDEN` on `/api/v1/admin/*` | Standard merchant account (`MERCHANT`) attempting to call platform admin routes | Expected isolation behavior; use merchant endpoints (`/api/v1/merchant/*`, `/api/v1/transactions/*`, etc.) |
| `429 RATE_LIMIT_EXCEEDED` | Rate-limit threshold exceeded on auth, checkout, or payment endpoint | Wait for the retry window (check `Retry-After` / rate-limit headers) and reduce request burst frequency |

---

## 2. Store & Payment Method Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Checkout shows **no payment methods** or missing expected method | Store `routingRules` is empty or does not map the method to an active vault | Update `routingRules` via `PUT /api/v1/merchant/stores/:id` mapping only verified active methods (e.g., `card`, `multibanco`, `mb_way`, `bizum`) |
| `400 PROVIDER_NOT_ACTIVE` when saving `routingRules` | Referenced provider string does not match any active `GatewayVault` owned by your merchant | Create/activate a `GatewayVault` (`POST /api/v1/gateway-vault`) with the matching `provider` name first |
| `409 TEST_KEY_LIVE_GATEWAY_MISMATCH` | Using an `xp_test_` key against a `sk_live_` Stripe vault | Use a test Stripe vault for sandbox, or issue an `xp_live_` key for production |
| `409 LIVE_KEY_TEST_GATEWAY_MISMATCH` | Using an `xp_live_` key against a `sk_test_` Stripe vault | Attach a live Stripe vault before using `xp_live_` keys |
| `400 BIZUM_EUR_REQUIRED` or `BIZUM_AMOUNT_OUT_OF_RANGE` | Bizum attempted in non-EUR currency or outside €0.50–€5,000.00 | Ensure `currency: "EUR"` and `50 <= amount <= 500000` (minor units) |
| `400 INVALID_MBWAY_PHONE` / `INVALID_BIZUM_PHONE` | Phone number does not match `+351` (9 digits) for MB WAY or `+34` (9 digits) for Bizum | Validate and pass full country-coded mobile numbers |

---

## 3. Checkout & Payment Flow Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `410 Sessão expirada` | Checkout session is older than 30 minutes (`expiresAt` passed) | Create a fresh session via `POST /api/v1/checkout/session` |
| `409 TRANSACTION_ALREADY_PAID` or `Esta sessão já foi paga` | Duplicate payment attempt against an already-succeeded reference/session | Check transaction status (`GET /api/v1/payments/transactions/:id`) and treat as already paid |
| Payment succeeded in Stripe but stays `pending` in XPay | Stripe Live/Test webhook not registered or `STRIPE_WEBHOOK_SECRET` missing/mismatched on backend | Register `https://api.xpay.expert/api/v1/payments/webhooks/stripe` in Stripe Dashboard and ensure the `whsec_...` secret is configured in backend `.env` or vault |
| `402 PAYMENT_FAILED` | Issuing bank declined the charge | Inspect `error.code` and `error.declineCode`; allow customer to retry with another card/method |

---

## 4. Outbound Merchant Webhook Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Webhook not received by merchant server | Webhook status is `paused`/`inactive`, URL unreachable over HTTPS, or timed out (>8s) | Check `GET /api/v1/webhooks` status and inspect `webhookSentLog` on `GET /api/v1/transactions/:id` |
| Signature verification fails on merchant server | Computing HMAC over re-serialized JSON instead of exact raw request body, or using rotated secret | Compute `HMAC-SHA256` on the raw UTF-8 request body using your current `whsec_...` secret |
| `409 KEY_NOT_REVEALABLE` when trying to view API key | API keys are hashed (SHA-256) and shown only once at creation | Rotate the key (`POST /api/v1/api-keys/:id/rotate` with `{ "confirm": true }`) to obtain a new full key |

---

## 5. Escalating to Support

If an issue persists, contact [Support](../customer/SUPPORT.md) (`contact@xpay.expert`) with your store code, transaction/session ID, UTC timestamp, and error code. Never send raw passwords or secret keys.
