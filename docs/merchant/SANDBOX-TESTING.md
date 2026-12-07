# Sandbox Testing

Before activating live payments on any store, validate your complete integration in **Sandbox (Test Mode)** so zero real funds are charged.

---

## 1. Sandbox Prerequisites

To run sandbox tests against XPay, ensure you have:

1. **A Sandbox Gateway Vault**: A Stripe vault configured with **Test-mode** credentials (`sk_test_...`, `pk_test_...`, and optional test `webhookSecret`).
2. **An Active Store**: Store `status` set to `active`, with `routingRules` pointing to your test Stripe vault (e.g., `{ "card": "stripe_test" }`).
3. **A Test API Key**: Generated via `POST /api/v1/api-keys` with `environment: "test"` (prefix `xp_test_`).
4. **A Webhook Receiver**: An HTTPS endpoint (or local tunnel during development) registered via `POST /api/v1/webhooks` to verify `x-xpay-signature`.

> **Environment Guard**: XPay explicitly enforces environment parity. Attempting to use an `xp_test_` API key with a `sk_live_` gateway vault is blocked with `HTTP 409 TEST_KEY_LIVE_GATEWAY_MISMATCH`.

---

## 2. Recommended Sandbox Test Scenarios

Run and verify all 6 scenarios before moving to Live:

| # | Scenario | How to Test | Expected Result |
|---|---|---|---|
| **1** | **Session Creation & Load** | Call `POST /api/v1/checkout/session` with `xp_test_` key, then open `checkoutUrl` | Returns `201`, session loads with exact store name, amount, currency, and ONLY enabled `routingRules` methods |
| **2** | **Successful Card Payment** | Complete checkout with a Stripe test card (e.g., Visa test card `4242...`) | Stripe emits `payment_intent.succeeded` -> transaction & session become `succeeded`, wallet credited once, merchant webhook delivered (`200`) |
| **3** | **Declined Card Payment** | Complete checkout with a Stripe test decline card | Transaction transitions to `failed` with provider `declineCode`/`failureCode`; wallet balance unchanged; customer can retry |
| **4** | **Webhook Signature Verification** | Send a forged/tampered `x-xpay-signature` to your webhook receiver | Your receiver rejects with `400`/`401`; valid HMAC-SHA256 signature accepted with `200` |
| **5** | **Duplicate Event / Idempotency** | Replay the same `reference` or webhook payload | No duplicate charge; no duplicate order fulfillment on your side; wallet credited only once |
| **6** | **Expired Session Handling** | Wait >30 minutes (or test against an expired session) | Checkout shows expired state; `POST /api/v1/checkout/initiate` returns `HTTP 410` |

---

## 3. Automated Local Testing (Engineering Reference)

For automated CI and local verification without hitting external Stripe servers, `xpay-backend` supports:
- `npm test` (`tsx scripts/test-smoke.ts`) — Cryptographic roundtrip, redaction, API key hashing, and Stripe webhook signature positive/negative tests.
- `STRIPE_API_BASE` — Test-only environment variable pointing the Stripe SDK to `stripe-mock` (never set in production).

See [Developer Testing Guide](../developer/TESTING.md) for full details.

---

## 4. Related Guides

- [Live Activation](LIVE-ACTIVATION.md)
- [Go-Live Checklist](GO-LIVE-CHECKLIST.md)
- [Developer Testing Guide](../developer/TESTING.md)
