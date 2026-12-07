# Merchant Onboarding

This guide explains the complete merchant onboarding lifecycle on XPay — including technical provisioning, KYC/compliance requirements, provider vault configuration, and the factual onboarding checklist for XPay's first real pilot merchant (**LuanBusiness / VivaChurch**).

---

## 1. Onboarding Phases

### Phase 1 — Account Creation & Initial Security
- **Self-service**: Register at `https://app.xpay.expert` (`POST /api/v1/auth/register`). A default EUR wallet (`Conta Principal (EUR)`) is created automatically.
- **Admin-provisioned**: An XPay administrator creates the Merchant record with a cryptographically random temporary password and sets `mustChangePassword = true`. The merchant must rotate the temporary password on first sign-in (`POST /api/v1/auth/change-password`).

### Phase 2 — Business Verification (KYC)
Every merchant record carries a `kycStatus` field tracked in PostgreSQL:
- `not_submitted` — Initial state upon creation
- `pending` — Verification documents submitted and awaiting review
- `approved` — Reviewed and approved by platform admin (`POST /api/v1/admin/kyc/:id/approved`)
- `rejected` — Rejected by platform admin (`POST /api/v1/admin/kyc/:id/rejected`); requires remediation

> **Important**: XPay never fabricates or auto-fills legal identity, tax identification numbers (NIF/VAT/EIN), registered addresses, UBO details, or bank payout accounts (IBAN). All legal and compliance information must be provided directly by the authorized merchant representative.

### Phase 3 — Store & Gateway Vault Setup
1. Create a Store (starts in `draft` status until configured and activated).
2. Configure a `GatewayVault` (provider credentials encrypted at rest using AES-256-GCM).
3. Configure `routingRules` mapping only verified, active payment methods to an active vault provider.
4. Generate Store-scoped API keys (`xp_test_` for sandbox, `xp_live_` for production).
5. Register an HTTPS merchant webhook endpoint and verify HMAC-SHA256 signatures.

---

## 2. Factual Onboarding Checklist: LuanBusiness / VivaChurch

This checklist records the exact factual status of XPay's pilot merchant (**LuanBusiness**) and store (**VivaChurch**), separating what is **technically provisioned** from what **requires human, merchant, or external provider input**.

### A. Technically Provisioned on Production Infrastructure

| Item | Status | Factual Notes |
|---|---|---|
| **Merchant Account (`LuanBusiness`)** | Provisioned | Account email: `lb@xpay.expert`; `status: active`, `tier: TIER_C_STANDARD`, `role: MERCHANT`, `kycStatus: not_submitted`; isolated from `/api/v1/admin/*` (verified `403 Forbidden`) and all other merchants' records |
| **Initial Password Security** | Enforced | Provisioned with a cryptographically random temporary password stored only in restricted VPS secret storage (`/opt/xpay/.luanbusiness-onboarding.secret`, `chmod 600`, never in git/logs/docs); `mustChangePassword = true` enforced on first login |
| **EUR Wallet** | Provisioned | Connected EUR fiat wallet belonging to `LuanBusiness` |
| **Store (`VivaChurch`)** | Provisioned | Owned by `LuanBusiness`, `storeCode: vivachurch`, `status: active`, `currency: EUR`, `routingRules` enabling `{ card, multibanco, mb_way, bizum -> stripe_platform }` (all 4 verified `active` on Stripe Live) |
| **Provider Capabilities Check (Stripe Live)** | Verified (Read-Only) | Connected Stripe Live account (`GB`, default currency `GBP`, `charges_enabled: true`, `payouts_enabled: true`, `details_submitted: true`) has `Card`, `Multibanco` (EUR), `MB WAY` (EUR), `Bizum` (EUR), `Apple Pay`, and `Google Pay` active in default PMC (`SEPA Direct Debit` inactive) |
| **Checkout Surface** | Deployed & Verified | Hosted checkout (`https://checkout.xpay.expert/pay/{sessionId}`) renders only the verified payment methods enabled in the VivaChurch session (`card`, `mb_way`, `multibanco`, `bizum`); disabled methods (e.g., `pix`) rejected with `400 METHOD_NOT_ENABLED` |

### B. Pending Human, Merchant & External Provider Inputs

| # | Requirement | Owner | Why It Is Required |
|---|---|---|---|
| 1 | **First-Login Password Rotation** | LuanBusiness (`lb@xpay.expert`) | Sign in with temporary credentials delivered out-of-band and immediately set a private password (10–128 chars) via `POST /api/v1/auth/change-password` |
| 2 | **Legal Entity & KYC Documentation** | LuanBusiness / VivaChurch | Provide verified legal name, registration number, tax ID (NIF/VAT), registered address, and authorized representative/UBO documentation for `kycStatus` approval (currently `not_submitted`; never invented by platform engineering) |
| 3 | **Commercial Agreement & Payout Bank Details** | LuanBusiness + XPay Ops | Confirm written commercial terms, applicable fee schedule, settlement cadence, and verified IBAN/bank account details |
| 4 | **Stripe Live Webhook Endpoint Registration** | XPay Ops (Stripe Dashboard) | Register `https://api.xpay.expert/api/v1/payments/webhooks/stripe` in Stripe Live Dashboard (events: `payment_intent.succeeded`, `payment_intent.payment_failed`, `payment_intent.processing`, `payment_intent.canceled`) and configure `STRIPE_WEBHOOK_SECRET` in VPS `.env` so live payment confirmations settle automatically |
| 5 | **Apple Pay Domain Verification** | XPay Ops (Stripe Dashboard) | Register `checkout.xpay.expert` under Stripe Live Dashboard → Payment Method Domains to enable Apple Pay on Safari/iOS |
| 6 | **Store Branding & Return URLs** | LuanBusiness / VivaChurch | Confirm final VivaChurch logo URL, brand accent color (`primaryColor`), post-payment `successUrl`, and merchant webhook endpoint URL (if receiving automated notifications) |
| 7 | **Controlled Live Verification** | LuanBusiness + XPay Ops | After items 1–6 are complete, perform one authorized low-value live verification transaction (if required by launch sign-off) |

---

## 3. Related Guides

- [Store Management](STORE-MANAGEMENT.md)
- [Live Activation](LIVE-ACTIVATION.md)
- [Go-Live Checklist](GO-LIVE-CHECKLIST.md)
