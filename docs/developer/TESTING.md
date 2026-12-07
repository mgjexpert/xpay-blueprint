# Testing Guide

This guide covers how developers test XPay integrations locally, in CI, and in Sandbox without ever touching live funds.

---

## 1. Golden Rule: Never Charge Real Cards in Automated Tests

- Always use **Sandbox (`xp_test_` + `sk_test_`)** or **`stripe-mock`** for automated tests.
- On live production deployments (`sk_live_`), limit smoke checks strictly to **read-only checks** (`/api/health`, `/auth/login`, `/merchant/stores`, `/admin/*`) and **checkout session creation / UI rendering** without submitting real card charges.

---

## 2. Backend Automated Smoke Tests (`xpay-backend`)

Run the built-in security & crypto smoke suite (`scripts/test-smoke.ts`) in `xpay-backend`:

```bash
npm test
```

Verified test assertions (`T1`–`T10`, **15 passed, 0 failed**):
- **T1 / T2 / T2b**: AES-256-GCM vault encryption roundtrip, unique IVs per call, zero plaintext leakage in ciphertext.
- **T3 / T3b**: `redactVault` strips `credentialsCipher` and secrets, returns `hasCredentials: true`; `tryDecryptCredentials` handles malformed input safely.
- **T4 / T4b**: API key SHA-256 hashing is deterministic, non-reversible, and extracts keys from both `x-api-key` and `Authorization: Bearer`.
- **T5 / T6 / T6b / T7 / T7b**: Stripe webhook signature verification rejects missing header, forged secret, tampered body, and expired timestamps (>300s tolerance), and accepts valid HMAC-SHA256 signatures.
- **T8**: Static contract check ensuring `stripe.webhook.ts` reads `xpay_transaction_id`, calls `constructEvent`, and reads `credentialsCipher`.
- **T9**: Rate limiter returns HTTP `429` (`RATE_LIMITED`) with `Retry-After` and `X-RateLimit-*` headers once the per-IP threshold is exceeded.
- **T10**: Checkout method gating (`METHOD_NOT_ENABLED`) and deterministic Stripe idempotency-key contract checks.

---

## 3. Local E2E Testing with `stripe-mock`

`xpay-backend` includes a test-only transport override in `src/core/utils/stripe-client.ts`:

```env
# TEST ONLY — NEVER set in production
STRIPE_API_BASE=http://127.0.0.1:12111
```

When `STRIPE_API_BASE` points to the official `stripe-mock` server:
1. Run migrations (`npx prisma migrate deploy`) and seed (`npm run db:seed`) against a local PostgreSQL database.
2. Boot the backend (`npm run dev`).
3. Execute full lifecycle checks:
   - Login -> Create API key -> `POST /api/v1/checkout/session` -> `POST /api/v1/checkout/initiate`
   - Send a locally signed `payment_intent.succeeded` webhook -> verify transaction & session transition to `succeeded` and wallet credits once
   - Replay the exact same webhook -> verify `financialProcessingDone: false` and wallet balance unchanged
   - Send a forged `stripe-signature` -> verify `HTTP 400 invalid_signature`
   - Send `payment_intent.payment_failed` on a fresh transaction -> verify `status: "failed"` and wallet untouched
   - Verify outbound signed merchant webhook delivery in `webhookSentLog`

---

## 4. Testing Rate Limiting & Tenant Isolation

### Rate Limiting Verification
- Send rapid repeated requests to `/api/v1/auth/login` or public checkout routes beyond the configured threshold -> confirm `HTTP 429` JSON response.

### Tenant Isolation Verification
- Authenticate as Merchant A and Merchant B (`role: "MERCHANT"`).
- Confirm Merchant A receives `403 FORBIDDEN` on `GET /api/v1/admin/overview`.
- Confirm Merchant A receives `404 NOT_FOUND` when requesting Merchant B's store (`GET /api/v1/merchant/stores/:storeBId`), gateway vault (`GET /api/v1/gateway-vault/:vaultBId`), or transaction (`GET /api/v1/transactions/:txBId`).

---

## 5. Build Verification Across All Repositories

| Repository | Build Command | Verification Target |
|---|---|---|
| `xpay-backend` | `npm run build && npm test` | Zero TypeScript errors, all smoke tests green, Docker build passes in CI |
| `xpay-frontend` | `npx next build` | Zero TypeScript/Next.js errors across all routes |
| `xpay-checkout` | `npx next build` | Zero TypeScript/Next.js errors across `/pay/[sessionId]`, `/embed/[sessionId]`, and API routes |
