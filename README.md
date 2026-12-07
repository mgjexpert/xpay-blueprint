# XPAY — Official Documentation & Technical Blueprint

Welcome to the authoritative documentation repository (`xpay-blueprint`) for **XPAY (`xpay.expert`)** — a unified payment orchestration platform spanning:

- **Core API (`xpay-backend`)**: `https://api.xpay.expert`
- **Web Application & Dashboard (`xpay-frontend`)**: `https://app.xpay.expert`
- **Hosted & Embedded Checkout (`xpay-checkout`)**: `https://checkout.xpay.expert`

All guides below are grounded in the verified Mission 002 implementation across all four XPAY repositories.

---

## Master Technical Dossier

- **[XPAY Master Technical Dossier](docs/XPAY-MASTER-TECHNICAL-DOSSIER.md)** — Complete 30-section engineering, architecture, security, provider, deployment, operational, and VivaChurch onboarding reference with Mermaid diagrams (architecture, payment flow, webhook pipeline, onboarding, and deployment).

---

## 1. Customer Documentation (`/docs/customer/`)

Guides for end customers, payers, and account holders:

- [Getting Started](docs/customer/GETTING-STARTED.md) — Overview of XPay surfaces, checkout experience, and Sandbox vs. Live
- [Account Registration](docs/customer/ACCOUNT-REGISTRATION.md) — Self-service registration and administrator-provisioned accounts
- [Account Access](docs/customer/ACCOUNT-ACCESS.md) — Sign-in, 24h JWT sessions, mandatory first-login password rotation, and password recovery
- [Account Security](docs/customer/ACCOUNT-SECURITY.md) — Built-in platform protections and account hygiene
- [Frequently Asked Questions (FAQ)](docs/customer/FAQ.md) — Common payer and account holder questions
- [Support](docs/customer/SUPPORT.md) — Official support channels, escalation guidelines, and live health checks

---

## 2. Merchant Documentation (`/docs/merchant/`)

Guides for merchants operating stores on XPay:

- [Merchant Getting Started](docs/merchant/MERCHANT-GETTING-STARTED.md) — End-to-end 7-step setup roadmap and operating modes
- [Merchant Onboarding](docs/merchant/MERCHANT-ONBOARDING.md) — KYC lifecycle, provider setup, and the factual **LuanBusiness / VivaChurch Onboarding Checklist**
- [Store Management](docs/merchant/STORE-MANAGEMENT.md) — Creating, configuring, activating, and pausing stores & `routingRules`
- [Dashboard Guide](docs/merchant/DASHBOARD-GUIDE.md) — Merchant Dashboard modules and Platform Admin Console (`/admin`)
- [Payment Methods](docs/merchant/PAYMENT-METHODS.md) — Verified Stripe Live capability matrix (Card, Multibanco, MB WAY, Bizum, Apple Pay, Google Pay) and method gating
- [API Keys](docs/merchant/API-KEYS.md) — `xp_test_` / `xp_live_` key lifecycle, SHA-256 show-once storage, rotation, and revocation
- [Checkout Integration](docs/merchant/CHECKOUT-INTEGRATION.md) — Hosted Checkout (`/pay/{sessionId}`) and Embedded Modal SDK (`xpay.js`)
- [Webhook Configuration](docs/merchant/WEBHOOK-CONFIGURATION.md) — Registering merchant webhooks, `x-xpay-signature` HMAC verification, retries, and secret rotation
- [Transaction Management](docs/merchant/TRANSACTION-MANAGEMENT.md) — Filtering, S2S reconciliation, wallets, and ledger movements
- [Payment Statuses](docs/merchant/PAYMENT-STATUSES.md) — Canonical transaction & checkout session state transitions and Stripe event mapping
- [Sandbox Testing](docs/merchant/SANDBOX-TESTING.md) — Pre-launch test scenarios and environment isolation
- [Live Activation](docs/merchant/LIVE-ACTIVATION.md) — Technical, provider, and compliance prerequisites for real-money processing
- [Security Best Practices](docs/merchant/SECURITY-BEST-PRACTICES.md) — Secret storage, webhook verification, server-side pricing, and operational security
- [Troubleshooting](docs/merchant/TROUBLESHOOTING.md) — Diagnosing common auth, store, routing, checkout, and webhook errors
- [Go-Live Checklist](docs/merchant/GO-LIVE-CHECKLIST.md) — Release-blocking pre-launch sign-off checklist

---

## 3. Developer Documentation (`/docs/developer/`)

API contracts, cryptographic specifications, and integration code for engineers:

- [Quickstart](docs/developer/QUICKSTART.md) — Health check, checkout session creation, embed, webhook verification, and reconciliation
- [API Overview](docs/developer/API-OVERVIEW.md) — Base URLs, envelopes, complete endpoint surface, and monetary unit contract
- [Authentication](docs/developer/AUTHENTICATION.md) — Merchant/Admin JWTs, forced password rotation, rate limiting, Store API keys, and webhook HMAC
- [Payment Flow](docs/developer/PAYMENT-FLOW.md) — Sequence diagram and technical lifecycle for Hosted/Embedded Checkout and S2S Direct Charges
- [Payment Methods](docs/developer/PAYMENT-METHODS.md) — Method codes, phone/amount validation rules, Stripe API version, and Multibanco/MB WAY/Bizum payloads
- [Webhooks](docs/developer/WEBHOOKS.md) — Inbound Stripe webhook verification and outbound `x-xpay-signature` verification (Node.js & Python)
- [Idempotency](docs/developer/IDEMPOTENCY.md) — `Idempotency-Key` headers, UI double-submit locks, Stripe idempotency keys, and atomic webhook claims
- [Error Codes](docs/developer/ERROR-CODES.md) — Complete HTTP status and machine-readable error code catalog
- [Code Examples](docs/developer/CODE-EXAMPLES.md) — Copy-ready TypeScript/Node.js, Browser (`xpay.js`), Python, and cURL examples
- [Testing](docs/developer/TESTING.md) — 15-test backend smoke suite (`npm test`), `stripe-mock` E2E, rate-limit & tenant isolation checks

---

## 4. Foundational Blueprint, Specifications, ADRs & Recovery Evidence

Historical architecture charter, ADRs, and Mission 000 / Mission 001 evidence reports:

- [Documentation Directory Map](docs/README.md)
- [Product Definition](docs/01-product/PRODUCT-DEFINITION.md)
- [System Architecture](docs/02-architecture/SYSTEM-ARCHITECTURE.md)
- [API Contract (Baseline)](docs/03-api/API-CONTRACT.md)
- [Payment Lifecycle (Baseline)](docs/04-payment-engine/PAYMENT-LIFECYCLE.md)
- [Security Baseline](docs/05-security/SECURITY-BASELINE.md)
- [ADR-0001: Partial Rebuild](docs/adr/ADR-0001-partial-rebuild.md)
- [Legacy Inventory](docs/10-recovery/LEGACY-INVENTORY.md)
- [Database Recovery Report](docs/10-recovery/DATABASE-RECOVERY-REPORT.md)
- [Branch Reconciliation](docs/10-recovery/BRANCH-RECONCILIATION.md)
- [Recovery Decisions](docs/10-recovery/RECOVERY-DECISIONS.md)
- [Legacy Recovery Plan](docs/10-recovery/LEGACY-RECOVERY-PLAN.md)
- [M0 Technical Baseline](docs/10-recovery/M0-TECHNICAL-BASELINE.md)
- [M0 Final Report](docs/10-recovery/M0-FINAL-REPORT.md)
- [Mission 001 Execution Report](docs/10-recovery/MISSION-001-REPORT.md)
