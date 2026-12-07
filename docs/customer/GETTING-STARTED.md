# Getting Started with XPay

Welcome to **XPay** (`xpay.expert`), a unified payment orchestration platform connecting merchants, hosted checkout experiences, and payment providers through one API and dashboard.

This guide explains how XPay works for account holders and payers, what you can do immediately, and where to go next.

---

## 1. Platform Surfaces

XPay operates across three primary web surfaces:

| Surface | Production URL | Purpose |
|---|---|---|
| **Web Application & Dashboard** | `https://app.xpay.expert` | Account registration, sign-in, merchant dashboard, API keys, stores, transactions, wallets, webhooks, and support |
| **Hosted & Embedded Checkout** | `https://checkout.xpay.expert` | Customer-facing payment pages (`/pay/{sessionId}` and `/embed/{sessionId}`) |
| **Core REST API** | `https://api.xpay.expert` | Backend API (`/api/v1/*`) and service health endpoint (`/api/health`) |

---

## 2. Two User Journeys

### A. Paying a Merchant via XPay Checkout

If you received a payment link (`https://checkout.xpay.expert/pay/{sessionId}`) or opened an embedded XPay checkout on a merchant website:

1. **Verify the details** shown on the checkout screen: store name, amount, currency, and order reference.
2. **Enter required contact details** (such as your name and email address, or phone number if paying with MB WAY or Bizum where enabled by the store).
3. **Choose an available payment method** — only payment methods enabled and active for that specific store are displayed.
4. **Complete authorization** (for example: card entry via Stripe Elements with 3D Secure if requested by your bank, a Multibanco reference generated for ATM/homebanking payment, or an MB WAY / Bizum confirmation in your banking app where enabled).
5. **Confirmation**: XPay updates the payment status in real time once the underlying payment provider confirms the transaction.

> **Card Security**: Card details entered on XPay Checkout are collected directly by Stripe Elements in your browser. Raw card numbers and CVV codes are never stored on XPay servers.

### B. Creating and Using an XPay Account

If you are creating a merchant account to accept payments or manage stores:

1. Open `https://app.xpay.expert` and follow [Account Registration](ACCOUNT-REGISTRATION.md).
2. Sign in to the dashboard — see [Account Access](ACCOUNT-ACCESS.md).
3. Review security practices (password hygiene, first-login password change for provisioned accounts, and session management) in [Account Security](ACCOUNT-SECURITY.md).
4. Continue to the [Merchant Getting Started Guide](../merchant/MERCHANT-GETTING-STARTED.md) to configure your store, payment gateways, API keys, and webhooks.

---

## 3. Sandbox vs. Live Environments

XPay strictly separates testing from live money movement:

- **Sandbox (Test Mode)**: Uses `xp_test_` API keys paired with Stripe test-mode vaults (`sk_test_`). No real funds are charged.
- **Live (Production Mode)**: Uses `xp_live_` API keys paired with Stripe live-mode vaults (`sk_live_`). Real payments are processed only after onboarding, store activation, and provider configuration are complete.

The XPay API automatically blocks environment mismatches (a `xp_test_` key cannot charge through a live Stripe vault, and a `xp_live_` key cannot charge through a test Stripe vault).

---

## 4. Next Steps

- [Account Registration](ACCOUNT-REGISTRATION.md) — How to register or receive a provisioned account
- [Account Access](ACCOUNT-ACCESS.md) — Sign-in, session renewal, and password recovery
- [Account Security](ACCOUNT-SECURITY.md) — Protecting your account and credentials
- [Frequently Asked Questions (FAQ)](FAQ.md) — Common questions and answers
- [Support](SUPPORT.md) — Official support channels
