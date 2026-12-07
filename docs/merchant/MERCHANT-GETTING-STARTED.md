# Merchant Getting Started

This guide walks merchants through setting up XPay from initial account access to running controlled sandbox tests and preparing for live payment acceptance.

---

## 1. How XPay Works for Merchants

XPay acts as a unified payment orchestration layer between your online store/application and underlying payment providers (initially **Stripe**).

You configure everything inside the **Merchant Dashboard** (`https://app.xpay.expert`) and connect your store via:

- **Hosted Checkout** (`https://checkout.xpay.expert/pay/{sessionId}`) — zero card-handling scope; redirect customers or share a payment link.
- **Embedded Checkout** (`https://checkout.xpay.expert/embed/{sessionId}` via `xpay.js`) — modal iframe checkout inside your site.
- **Server-to-Server (S2S) Direct API** (`POST /api/v1/payments/charge`) — programmatic payment initiation for supported methods.

---

## 2. Merchant Setup Roadmap

Follow these 7 steps in order:

| Step | Action | Guide |
|---|---|---|
| **1. Account & Access** | Register at `https://app.xpay.expert` or sign in to a provisioned account (and replace temporary password if `mustChangePassword` is enabled) | [Account Registration](../customer/ACCOUNT-REGISTRATION.md) · [Merchant Onboarding](MERCHANT-ONBOARDING.md) |
| **2. Create & Configure Store** | Create a Store (`POST /api/v1/merchant/stores`), set currency, branding (`logoUrl`, `theme`, `primaryColor`), and `successUrl` | [Store Management](STORE-MANAGEMENT.md) |
| **3. Connect Payment Provider** | Configure an active Stripe Gateway Vault (`POST /api/v1/gateway-vault`) — start with **Test** keys (`sk_test_` / `pk_test_`) | [Merchant Onboarding](MERCHANT-ONBOARDING.md) |
| **4. Enable Payment Methods** | Configure `routingRules` on your Store to expose only verified, operational methods | [Payment Methods](PAYMENT-METHODS.md) |
| **5. Generate API Key** | Issue a Store-scoped Sandbox API key (`xp_test_...`) and save it securely (shown once) | [API Keys](API-KEYS.md) |
| **6. Configure Webhook** | Register your HTTPS webhook receiver URL and store the `whsec_...` signing secret for HMAC-SHA256 verification | [Webhook Configuration](WEBHOOK-CONFIGURATION.md) |
| **7. Test & Activate Live** | Run end-to-end sandbox scenarios, complete KYC/compliance requirements, switch to Live vault + `xp_live_` key, and complete the Go-Live Checklist | [Sandbox Testing](SANDBOX-TESTING.md) · [Go-Live Checklist](GO-LIVE-CHECKLIST.md) |

---

## 3. Operating Modes

XPay's architecture distinguishes two operating modes:

- **Observer / Merchant-Owned Vault Mode**: You connect your own Stripe credentials inside an encrypted `GatewayVault` (`AES-256-GCM` at rest). Your commercial relationship and payouts remain directly with Stripe.
- **Orchestrated Mode**: XPay routes payments through platform-managed provider infrastructure (`stripe_platform`) on behalf of authorized merchants, subject to completed KYC, commercial agreement, and compliance sign-off.

---

## 4. Next Steps

- Start with [Merchant Onboarding](MERCHANT-ONBOARDING.md).
- Explore the dashboard screens in [Dashboard Guide](DASHBOARD-GUIDE.md).
- Ready to integrate? See [Checkout Integration](CHECKOUT-INTEGRATION.md) or the [Developer Quickstart](../developer/QUICKSTART.md).
