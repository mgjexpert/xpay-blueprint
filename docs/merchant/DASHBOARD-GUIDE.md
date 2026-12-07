# Merchant Dashboard Guide

The XPay Merchant Dashboard (`https://app.xpay.expert`) provides a single workspace to manage stores, payment gateways, API keys, webhooks, transactions, wallets, analytics, and financial reporting.

---

## 1. Navigation & Workspace Views

After signing in at `https://app.xpay.expert`, merchants have access to the following modules backed by authenticated `/api/v1/*` APIs:

| Section | Backing Endpoints | What You Can Do |
|---|---|---|
| **Overview & Analytics** | `GET /api/v1/analytics/overview`, `GET /api/v1/transactions/stats` | Monitor transaction counts, approval rate, volume, and recent activity |
| **Stores** | `GET/POST /api/v1/merchant/stores`, `GET/PUT /api/v1/merchant/stores/:id` | Create stores, activate/pause stores, configure `routingRules`, branding, and `successUrl` |
| **Transactions / Payments** | `GET /api/v1/transactions`, `GET /api/v1/transactions/:id` | Filter payments by status, method, currency, gateway, reference, customer email, or date range; inspect full transaction details and webhook delivery logs |
| **Customers & Products** | `GET /api/v1/customers`, `GET/POST/DELETE /api/v1/products` | View customer read-models derived from merchant activity and manage merchant product items |
| **Wallets & Treasury** | `GET /api/v1/wallets`, `GET /api/v1/wallets/movements`, `GET /api/v1/treasury/overview` | Inspect per-currency balances (`balance`, `available`, `reserved`) and ledger movements (`wallet_movements`) |
| **Finance & Releases** | `GET /api/v1/finance/overview`, `GET /api/v1/finance/stores`, `GET /api/v1/finance/releases`, `GET /api/v1/payout-statements` | Review daily/weekly/monthly/all-time gross, fees, net amounts (in `Europe/Lisbon` timezone), per-store breakdowns, and payout statements |
| **Gateway Vault** | `GET/POST /api/v1/gateway-vault`, `PATCH/DELETE /api/v1/gateway-vault/:id` | Connect, toggle, rotate, or remove encrypted provider vaults (credentials are never displayed after saving) |
| **Developers (API Keys & Webhooks)** | `/api/v1/api-keys*`, `/api/v1/webhooks*` | Create, rotate, and revoke Store API keys (`xp_test_` / `xp_live_`); create, edit, pause, rotate secrets for, and delete webhooks |
| **Risk & KYC** | `GET /api/v1/risk/profile`, `GET /api/v1/risk/kyc/status` | Check current KYC verification status and risk profile |
| **Documentation & Support** | `/doc`, `/doc/checkout`, `/doc/s2s`, `/doc/stripe`, `/support` | Access interactive integration docs, support contacts, and the XpIA widget (when enabled) |

---

## 2. Platform Admin Console (`/admin`)

Accounts with `role: "ADMIN"` (`tier: "TIER_A_PLATFORM"`) have access to an additional **Admin Console** at `https://app.xpay.expert/admin`, backed by `requireAdmin`-protected `/api/v1/admin/*` endpoints:

- **Platform Overview**: Global volume, fees, merchant/store counts, pending settlements, wallet aggregates, and health status.
- **Merchants & KYC**: Search/filter merchants, inspect merchant detail, update status/tier/KYC status, and approve/reject KYC reviews.
- **Global Transactions**: Cross-merchant transaction search and filtering.
- **Wallets & Settlements**: Platform wallet overview and manual settlement release (`POST /api/v1/admin/settlements/release`).
- **Gateways (Redacted)**: Platform-wide view of gateway vault configurations with key mode (`test`/`live`) and boolean flags (`hasCredentials`, `hasPublicKey`, `hasWebhookSecret`) — **never** exposing plaintext secrets.

Standard merchant accounts attempting to call `/api/v1/admin/*` receive `HTTP 403 Forbidden`.

---

## 3. Multi-Tenant Data Visibility

Every merchant dashboard query is scoped server-side to the authenticated JWT's `merchantId`. It is impossible for one merchant to inspect another merchant's stores, transactions, API keys, webhooks, or wallets through the dashboard or API.

---

## 4. Related Guides

- [Store Management](STORE-MANAGEMENT.md)
- [Transaction Management](TRANSACTION-MANAGEMENT.md)
- [API Keys](API-KEYS.md)
- [Webhook Configuration](WEBHOOK-CONFIGURATION.md)
