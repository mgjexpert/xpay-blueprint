# Go-Live Checklist

Complete every item in this checklist before enabling live customer traffic on an XPay store.

---

## 1. Account, Legal & Compliance

- [ ] Merchant account `status` is `active`.
- [ ] Temporary onboarding password replaced (`mustChangePassword === false`).
- [ ] Legal entity details, tax ID, registered address, and authorized representative/UBO documentation submitted and verified (`kycStatus === "approved"`).
- [ ] Commercial agreement, fee terms, and payout bank details confirmed with XPay Operations.

---

## 2. Provider & Infrastructure Verification

- [ ] `GET https://api.xpay.expert/api/health` returns HTTP `200`, `status: "ONLINE"`, `checks.database.status: "up"`.
- [ ] Active Live `GatewayVault` (`isActive: true`) configured with live Stripe credentials (encrypted via AES-256-GCM; never exposed in API responses).
- [ ] Live Stripe account verified (`charges_enabled: true`, `payouts_enabled: true`, `details_submitted: true`).
- [ ] Stripe Live webhook endpoint `https://api.xpay.expert/api/v1/payments/webhooks/stripe` created for `payment_intent.succeeded`, `payment_intent.payment_failed`, `payment_intent.processing`, and `payment_intent.canceled`, and signing secret (`STRIPE_WEBHOOK_SECRET`) configured on backend.
- [ ] Verified that forged/unsigned requests to `/api/v1/payments/webhooks/stripe` are rejected with HTTP `400`.

---

## 3. Store & Checkout Configuration

- [ ] Store `status` set to `active`.
- [ ] Store `currency` matches the intended settlement/display currency (e.g., `EUR` for Multibanco, MB WAY, Bizum).
- [ ] Store `routingRules` maps **only** payment methods verified active on the live Stripe account and tested end-to-end.
- [ ] Store branding verified (`name`, `logoUrl`, `theme`, `primaryColor`, `successUrl`).
- [ ] Live checkout session created via `POST /api/v1/checkout/session` (using `xp_live_` key) and visually inspected on desktop and mobile (`https://checkout.xpay.expert/pay/{sessionId}`) — confirming accurate amount, store name, and enabled methods.

---

## 4. Integration & Security Controls

- [ ] Production server uses `xp_live_...` API key stored exclusively in a secret manager (zero keys in frontend code or Git).
- [ ] Amounts are calculated server-side in integer minor units (cents).
- [ ] Unique, deterministic order `reference` values are sent on every payment request.
- [ ] Production HTTPS merchant webhook registered (`status: "active"`) with `x-xpay-signature` HMAC-SHA256 verification tested against valid and invalid signatures.
- [ ] Merchant webhook handler is idempotent across duplicate deliveries.
- [ ] Sandbox E2E tests passed (success, decline, duplicate webhook, expired session).

---

## 5. Launch Monitoring

- [ ] Support escalation contacts saved (`contact@xpay.expert`, `@XPay_Manager`).
- [ ] Post-launch monitoring ready: verify first authorized live transaction in `GET /api/v1/transactions`, wallet movement in `GET /api/v1/wallets/movements`, and outbound webhook delivery in `webhookSentLog`.
