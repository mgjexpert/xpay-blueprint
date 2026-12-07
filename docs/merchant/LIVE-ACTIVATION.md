# Live Activation

Moving from Sandbox to Live payment processing requires completing **technical**, **provider**, and **compliance** requirements. Technical connectivity alone does not authorize live commercial processing.

---

## 1. Prerequisites for Live Activation

| Category | Requirement | Verification |
|---|---|---|
| **Account Security** | Account `status: "active"`; if provisioned by admin, `mustChangePassword` has been cleared via password change | Verified in `GET /api/v1/auth/me` |
| **KYC & Legal Compliance** | Legal entity details, tax ID, registered address, and authorized representative/UBO verification submitted and approved (`kycStatus: "approved"`) | Approved by XPay admin via `/api/v1/admin/kyc/:id/approved` |
| **Commercial Terms** | Written commercial agreement, applicable fee structure, and payout bank details confirmed with XPay Operations | Signed off out-of-band |
| **Live Gateway Vault** | Active `GatewayVault` encrypted at rest (AES-256-GCM) containing live Stripe credentials (`sk_live_` / `pk_live_`) | `GET /api/v1/gateway-vault` shows `isActive: true`, `hasCredentials: true` |
| **Stripe Live Webhook** | Stripe Live Dashboard webhook pointing to `https://api.xpay.expert/api/v1/payments/webhooks/stripe` with signing secret configured in backend (`STRIPE_WEBHOOK_SECRET` or vault `webhookSecret`) | Invalid signature test returns `400`; signed Stripe events return `200` |
| **Store Activation** | Store `status: "active"`, verified `routingRules` listing ONLY payment methods active on the live Stripe account, and HTTPS `successUrl` | Verified via `GET /api/v1/merchant/stores/:id` |
| **Live API Key** | Store-scoped API key generated with `environment: "live"` (`xp_live_...`), stored in production secret manager | Verified via `POST /api/v1/checkout/session` |
| **Merchant Webhook** | Production HTTPS webhook URL registered (`status: "active"`) and verifying `x-xpay-signature` HMAC-SHA256 | Verified in `webhookSentLog` |

---

## 2. Switching Your Integration from Sandbox to Live

1. **Generate a Live API Key** (`POST /api/v1/api-keys` with `"environment": "live"`). Replace `xp_test_...` with `xp_live_...` in your production server environment variables only.
2. **Verify Store Routing**: Ensure your store's `routingRules` points to the live provider vault (not a test vault) and includes only methods verified active on Stripe Live.
3. **Update Webhook Endpoint**: Register your production HTTPS webhook URL and store its `whsec_...` secret in your production server.
4. **Verify Checkout URL**: Confirm `CHECKOUT_BASE_URL` resolves to `https://checkout.xpay.expert` and `API_BASE_URL` resolves to `https://api.xpay.expert/api/v1`.
5. **Run a Controlled Verification**:
   - First, create a live checkout session (`POST /api/v1/checkout/session`) and inspect the rendered checkout page **without** submitting a real card to confirm branding, currency, amount, and visible payment methods.
   - Only after merchant + compliance sign-off, perform an authorized low-value verification transaction if required by your launch runbook.

---

## 3. Environment Mismatch Protection

XPay prevents accidental cross-environment charges:
- Sending a `xp_live_` key against a `sk_test_` vault returns `HTTP 409 LIVE_KEY_TEST_GATEWAY_MISMATCH`.
- Sending a `xp_test_` key against a `sk_live_` vault returns `HTTP 409 TEST_KEY_LIVE_GATEWAY_MISMATCH`.

---

## 4. Related Guides

- [Go-Live Checklist](GO-LIVE-CHECKLIST.md)
- [Merchant Onboarding](MERCHANT-ONBOARDING.md)
- [Security Best Practices](SECURITY-BEST-PRACTICES.md)
