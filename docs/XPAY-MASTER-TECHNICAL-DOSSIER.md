# XPAY — Master Technical Dossier

| | |
|---|---|
| **Platform** | XPAY (`xpay.expert`) — Unified Payment Orchestration Infrastructure |
| **Document Version** | 2.0 (Mission 002 Production-Grounded Baseline) |
| **Date** | 2026-12-07 |
| **Production Surfaces** | API: `https://api.xpay.expert` · Dashboard: `https://app.xpay.expert` · Checkout: `https://checkout.xpay.expert` |
| **Primary Provider** | Stripe (Live Account Verified Read-Only; Sandbox & `stripe-mock` Supported) |
| **Pilot Merchant / Store** | `LuanBusiness` (`lb@xpay.expert`) · `VivaChurch` (`storeCode: vivachurch`) |

> **Truthfulness & Security Charter**: Every endpoint, database table, security control, payment method, and deployment artifact documented in this dossier reflects verified implementation across `xpay-backend`, `xpay-frontend`, `xpay-checkout`, and `xpay-blueprint`. Zero secrets, API keys, passwords, invented fees, or fabricated legal/KYC details appear in this document.

---

## Table of Contents

1. [Executive Overview](#1-executive-overview)
2. [Product Purpose & Scope](#2-product-purpose--scope)
3. [Final Architecture](#3-final-architecture)
4. [Repository Responsibilities](#4-repository-responsibilities)
5. [Infrastructure Architecture](#5-infrastructure-architecture)
6. [Application Components](#6-application-components)
7. [Database Schema & Relationships](#7-database-schema--relationships)
8. [Authentication & Authorization](#8-authentication--authorization)
9. [Merchant & Store Isolation](#9-merchant--store-isolation)
10. [API Architecture & Endpoint Inventory](#10-api-architecture--endpoint-inventory)
11. [Payment Lifecycle](#11-payment-lifecycle)
12. [Provider Integration Architecture](#12-provider-integration-architecture)
13. [MB WAY Integration](#13-mb-way-integration)
14. [Multibanco Integration](#14-multibanco-integration)
15. [Card Payment Integration](#15-card-payment-integration)
16. [Stripe Integration](#16-stripe-integration)
17. [Webhook Architecture](#17-webhook-architecture)
18. [Idempotency](#18-idempotency)
19. [Checkout Architecture](#19-checkout-architecture)
20. [Security Controls](#20-security-controls)
21. [Logging & Monitoring](#21-logging--monitoring)
22. [Error Handling](#22-error-handling)
23. [Environment Configuration](#23-environment-configuration)
24. [Deployment & CI/CD](#24-deployment--cicd)
25. [Sandbox & Live Environments](#25-sandbox--live-environments)
26. [Testing & Evidence](#26-testing--evidence)
27. [Operational Procedures & Pilot Onboarding](#27-operational-procedures--pilot-onboarding)
28. [Backup & Recovery](#28-backup--recovery)
29. [Known Limitations & Risks](#29-known-limitations--risks)
30. [Roadmap](#30-roadmap)

---

## 1. Executive Overview

XPAY (`xpay.expert`) is a production-deployed payment orchestration platform providing merchants with a single REST API (`/api/v1`), a multi-tenant merchant & platform admin dashboard (`app.xpay.expert`), and a hosted/embedded checkout surface (`checkout.xpay.expert`).

Following Mission 001 (clean rebuild & security remediation) and Mission 002 (backend security hardening, live provider capability verification, institutional fintech UI transformation, checkout live-method gating, and pilot merchant provisioning):

- **Core API (`xpay-backend` v3.1.0)** is live on VPS behind Caddy TLS (`https://api.xpay.expert`) connected to Supabase PostgreSQL.
- **Live Stripe Provider Capabilities** have been factually verified read-only (`GB` account, default currency `GBP`, `charges_enabled: true`, `payouts_enabled: true`, `details_submitted: true`): **Card**, **Multibanco (EUR)**, **MB WAY (EUR)**, **Bizum (EUR)**, **Apple Pay**, **Google Pay**, **Klarna**, and **PIX** are active in the default Payment Method Configuration (`SEPA Direct Debit` is inactive).
- **Pilot Merchant & Store (`LuanBusiness` / `VivaChurch`)** are securely provisioned in production PostgreSQL with `mustChangePassword = true`, strict merchant isolation verified (`403` on `/api/v1/admin/*`), and live checkout session rendering verified with **zero unauthorized live card charges**.
- **Remaining External Launch Blockers** are transparently tracked in §27 & §29: Stripe Live webhook registration (`STRIPE_WEBHOOK_SECRET`), Apple Pay domain verification (`checkout.xpay.expert`), and merchant-supplied legal/KYC/IBAN onboarding + first-login password rotation.

---

## 2. Product Purpose & Scope

### Purpose
Connect merchants, hosted/embedded checkout flows, financial visibility, and payment service providers behind one unified, provider-independent API contract.

### Operating Modes
1. **Merchant-Owned Vault (Observer / BYO Gateway)**: Merchants store encrypted provider credentials in `gateway_vaults` (AES-256-GCM at rest). Commercial settlement and payouts remain directly with the merchant's Stripe account.
2. **Orchestrated Platform Mode (`stripe_platform`)**: Authorized active stores route payments through the platform's encrypted Stripe vault, with per-merchant wallet ledger tracking (`wallets` and `wallet_movements`) and controlled settlement release, subject to completed KYC and commercial sign-off.

### Explicit Scope Boundaries
- XPAY does **not** store raw card numbers (PAN) or CVV codes; card entry is tokenized directly in the browser via Stripe Elements (`@stripe/react-stripe-js`).
- Technical capability does not substitute for legal/compliance approval; live commercial volume requires verified merchant KYC, written commercial terms, and active provider webhook confirmation.

---

## 3. Final Architecture

XPAY uses a decoupled four-repository architecture separating the public web dashboard, hosted checkout surface, stateless API/payment engine, and persistent PostgreSQL data plane.

```mermaid
flowchart TB
    subgraph Clients["External Clients & Surfaces"]
        MerchantBrowser["Merchant / Admin Browser"]
        CustomerBrowser["Customer Browser"]
        MerchantServer["Merchant Backend Server"]
    end

    subgraph Vercel["Vercel Edge & Next.js Hosting"]
        Frontend["xpay-frontend<br/>app.xpay.expert<br/>Next.js 16 + Motion"]
        Checkout["xpay-checkout<br/>checkout.xpay.expert<br/>Next.js 16 + Stripe Elements"]
    end

    subgraph VPS["Production VPS (Docker)"]
        Caddy["gwd-caddy Reverse Proxy<br/>TLS 1.3 (Let's Encrypt)<br/>api.xpay.expert"]
        API["xpay-api (xpay-backend)<br/>Node.js 20 + Express 5<br/>127.0.0.1:8084"]
    end

    subgraph Data["Managed Data Plane"]
        Supabase["Supabase PostgreSQL<br/>Pooler :6543 / Direct :5432"]
    end

    subgraph External["External Providers"]
        Stripe["Stripe API & Webhooks"]
        Resend["Resend Email API"]
        OpenRouter["OpenRouter (Optional XpIA)"]
    end

    MerchantBrowser -->|HTTPS| Frontend
    CustomerBrowser -->|HTTPS /pay or /embed| Checkout
    Frontend -->|REST JWT /api/v1| Caddy
    Checkout -->|REST Session/Initiate /api/v1| Caddy
    MerchantServer -->|REST x-api-key /api/v1| Caddy
    Caddy -->|HTTP internal docker net| API
    API -->|Prisma PgBouncer| Supabase
    API -->|Stripe SDK v22| Stripe
    CustomerBrowser -->|Card Tokenization / 3DS| Stripe
    Stripe -->|Signed Webhook HMAC| Caddy
    API -->|Signed Outbound Webhook| MerchantServer
    API -->|Password Reset Email| Resend
    API -.->|Optional AI Chat| OpenRouter
```

---

## 4. Repository Responsibilities

| Repository | Domain / Runtime | Primary Responsibility | Verified Mission 002 Commits |
|---|---|---|---|
| `xpay-backend` | `https://api.xpay.expert` (Docker on VPS) | Core REST API, JWT & API key auth, rate limiting, AES-256-GCM vault encryption, Stripe adapter, webhook verification/dispatch, Prisma schema & migrations, Admin API | `feat/mission-002-backend-audit` (`a1ce1c3`) · `main` (`226dd41`) |
| `xpay-frontend` | `https://app.xpay.expert` (Vercel) | Institutional fintech marketing site, Merchant Dashboard, forced password change flow, Admin Console (`/admin`), developer docs (`/doc/*`), support portal (`/support`), MB WAY & Bizum update modal | `feat/visual-transformation-m001` (`aeb776c`) · `main` (`0057cce`) |
| `xpay-checkout` | `https://checkout.xpay.expert` (Vercel) | Hosted (`/pay/[sessionId]`) & embedded (`/embed/[sessionId]`) checkout, `public/xpay.js` modal SDK, Stripe Elements card flow, Multibanco voucher UI, MB WAY & Bizum phone flows, live-method gating, polling | `feat/mission-002-vivachurch-checkout` (`75e86d4`) · `main` (`ca3d758`) |
| `xpay-blueprint` | Documentation Repository | Master Blueprint, Customer/Merchant/Developer documentation suites (31 guides), Master Technical Dossier, ADRs, recovery & audit reports | `feat/mission-002-docs` & `main` |

---

## 5. Infrastructure Architecture

- **Backend Compute**: Ubuntu VPS running Docker Engine + Docker Compose at `/opt/xpay/backend`.
  - Container: `xpay-api` (multi-stage `node:20-slim`, non-root `node` user, port `8084` bound strictly to `127.0.0.1:8084:8084`).
  - Internal Docker healthcheck polls `http://127.0.0.1:8084/api/health` every 30s (`timeout: 5s`, `start_period: 20s`, `retries: 3`).
- **Reverse Proxy & TLS**: Shared Docker container `gwd-caddy` (`/opt/gwd/Caddyfile`, external Docker network `gwd_gwd-net`) terminates HTTPS with automated Let's Encrypt TLS certificates for `api.xpay.expert` and reverse-proxies internally to `xpay-api:8084`.
- **Database**: Managed Supabase PostgreSQL in EU (`aws-0-eu-west-1.pooler.supabase.com`).
  - Runtime queries use PgBouncer transaction pooler on port `6543` (`?pgbouncer=true&connection_limit=10`).
  - Schema migrations (`prisma migrate deploy`) use direct session connection on port `5432` (`DIRECT_URL`).
- **Frontend & Checkout Hosting**: Vercel projects auto-deploying from `main` for `xpay-frontend` (`app.xpay.expert`) and `xpay-checkout` (`checkout.xpay.expert`), communicating with `NEXT_PUBLIC_API_URL=https://api.xpay.expert`.
- **Secrets Storage on VPS**: `/opt/xpay/backend/.env`, `/opt/xpay/.secrets.backup`, and `/opt/xpay/.luanbusiness-onboarding.secret` stored strictly with `chmod 600` (never committed to Git).

---

## 6. Application Components

### Backend (`xpay-backend`)
- **Core (`src/core/`)**: `app.ts` (Express 5 boot, helmet, CORS allowlist, raw Stripe webhook mount, structured logging, graceful SIGTERM/SIGINT shutdown, optional D+3 settlement cron), `env.ts` (fail-fast env validator), `prisma.ts` (singleton PrismaClient), `utils/` (`api-key.ts`, `vault-crypto.ts`, `stripe-client.ts`, `webhook-dispatcher.ts`, `logger.ts`, `safe-query.ts`).
- **Middleware (`src/middleware/`)**: `auth.middleware.ts` (`authMiddleware`, `requireAdmin`, `resolveMerchantRole`), `rate-limit.middleware.ts` (`authRateLimiter`, `checkoutRateLimiter`, `paymentsRateLimiter`, `publicAiRateLimiter`).
- **Domain Modules (`src/modules/`)**: `auth`, `checkout`, `payments`, `merchant`, `gateway`, `developer`, `transactions`, `wallet`, `finance`, `payout-statements`, `treasury`, `analytics`, `commerce`, `risk`, `routing`, `admin`, `ai`.

### Frontend (`xpay-frontend` — Next.js 16.1 + React 19 + Tailwind CSS v4 + `motion/react`)
- **Design System (`docs/DESIGN-SYSTEM.md`)**: Institutional fintech aesthetic ("XPAY — Modern Financial Infrastructure") using `Geist` + `Geist Mono`, `tabular-nums`, crisp 1px hairline borders, light/dark OKLCH tokens (`#F8FAFC`/`#090D16` canvas, `#059669`/`#10B981` emerald primary, `#65A30D`/`#A3E635` lime accent), wrapped globally in `<MotionConfig reducedMotion="user">`.
- **Key Routes**: `/` (Landing + authenticated Merchant Dashboard shell + `ForcePasswordChange` guard), `/admin` (Platform Admin Console), `/doc`, `/doc/checkout`, `/doc/s2s`, `/doc/stripe`, `/doc/pix`, `/doc/ai`, `/support`, `/services/dedicated`.
- **Partner Brand Assets**: Official SVG vector marks in `public/brands/` (`mbway.svg`, `mbway-dark.svg`, `bizum.svg`) rendered in the `PlatformUpdateNotice` modal (`localStorage` key `xpay:modal:mbway-bizum:v1`).

### Checkout (`xpay-checkout` — Next.js 16 + Stripe Elements + `motion/react`)
- **Key Routes**: `/` (overview), `/pay/[sessionId]` (hosted full-page checkout), `/embed/[sessionId]` (iframe modal checkout), `/dashboard`, `/api` (health), `/api/checkout/initiate`, `/api/payment-links/[urlCode]`.
- **Components**: `OrderBlock`, `CustomerBlock`, `PaymentWall` (strict live-method gating), `CardPayment` (Stripe Elements), `AsyncPayment` (Multibanco voucher card), `PhonePayment` (MB WAY & Bizum), `StatusScreen`, `MotionProvider`, `use-polling.ts`.
- **Embed SDK**: `public/xpay.js` (`window.XPay.open({ sessionId, theme, onSuccess, onClose })`).

---

## 7. Database Schema & Relationships

Managed by Prisma (`prisma/schema.prisma`) with two production migrations (`0_init` + `20261207_add_must_change_password`), defining **11 core PostgreSQL tables**:

| Table (`@@map`) | Primary Key | Key Columns & Constraints | Relationships |
|---|---|---|---|
| `merchants` | UUID | `email` (`@unique`), `name`, `company`, `tier` (`TIER_A_PLATFORM` \| `TIER_B_ENTERPRISE` \| `TIER_C_STANDARD`), `status`, `kyc_status`, `risk_score`, `must_change_password` (bool), `password_hash` | 1:N `wallets`, `stores`, `transactions`, `customers`, `products`, `checkout_sessions`, `gateway_vaults` |
| `stores` | UUID | `merchant_id`, `store_code` (`@unique`), `name`, `domain`, `status`, `revenue`, `currency`, `routing_rules` (JSON), `logo_url`, `theme` | N:1 `merchants`; 1:N `api_keys`, `webhooks`, `checkout_sessions`, `transactions`, `gateway_vaults` |
| `gateway_vaults` | UUID | `merchant_id`, `store_id` (nullable), `provider`, `credentials_cipher` (AES-256-GCM), `is_active` | N:1 `merchants`, `stores`; 1:N `transactions`, `checkout_sessions` |
| `api_keys` | UUID | `store_id`, `name`, `key_hash` (`@unique`, SHA-256), `key_prefix`, `scopes` (text[]), `environment` (`test`\|`live`), `last_used_at` | N:1 `stores` (Cascade) |
| `webhooks` | UUID | `store_id`, `url`, `events` (text[]), `status`, `secret` (`whsec_...`), `success_rate`, `last_delivery_at` | N:1 `stores` (Cascade) |
| `checkout_sessions` | UUID | `merchant_id`, `store_id`, `gateway_vault_id`, `amount` (Decimal 18,2), `checkout_url`, `currency`, `status`, `reference`, `customer_email`, `metadata`, `expires_at` | N:1 `merchants`, `stores`, `gateway_vaults` |
| `transactions` | UUID | `merchant_id`, `store_id`, `gateway_vault_id`, `provider_id`, `reference` (`@unique`), `customer`, `customer_email`, `amount`, `currency`, `status`, `method`, `gateway`, `fee`, `raw_request`, `raw_response`, `webhook_sent_log`; indexed on `merchant_id`, `store_id`, `status`, `created_at DESC` | N:1 `merchants`, `stores`, `gateway_vaults` |
| `wallets` | UUID | `merchant_id`, `currency`, `label`, `balance`, `available`, `reserved`, `type`; `@@unique([merchant_id, currency])` | N:1 `merchants`; 1:N `wallet_movements` |
| `wallet_movements` | UUID | `wallet_id`, `merchant_id`, `currency`, `type`, `direction`, `amount`, `status`, `reference`, `metadata` | N:1 `wallets` (Cascade) |
| `customers` | UUID | `merchant_id`, `name`, `email`, `country`, `ltv`, `avg_order`, `orders`, `segment`, `status` | N:1 `merchants` (Cascade) |
| `products` | UUID | `merchant_id`, `name`, `description`, `price`, `currency`, `active`, `sales`, `stock` | N:1 `merchants` (Cascade) |

---

## 8. Authentication & Authorization

| Mechanism | Scope | Storage / Verification | TTL / Rotation |
|---|---|---|---|
| **Merchant / Admin JWT** | Private dashboard & Admin API (`/api/v1/*`) | Signed with `JWT_SECRET` (>= 32 chars, fail-fast at boot); header `Authorization: Bearer <jwt>` | 24h TTL; renewable via `POST /api/v1/auth/refresh` |
| **Role-Based Access (`requireAdmin`)** | `/api/v1/admin/*` | Queries live `merchants` row on every request: requires `status === 'active'` and `tier === 'TIER_A_PLATFORM'` -> `ADMIN`; others get `403 FORBIDDEN` | Live DB authoritative |
| **Forced First-Login Rotation** | Admin-provisioned accounts | `merchants.must_change_password = true`; cleared via `POST /api/v1/auth/change-password` (10–128 chars, bcrypt cost 12) | Enforced by UI (`ForcePasswordChange`) & API |
| **Password Recovery JWT** | `POST /api/v1/auth/forgot` & `/reset` | Signed JWT (`issuer: xpay.expert`, `audience: password-reset`) embedding SHA-256 fingerprint of current `passwordHash` | 30m TTL; automatically invalidated after use |
| **Store API Keys** | `/checkout/session`, `/payments/charge`, `/payments/transactions/:id` | Stored ONLY as SHA-256 `key_hash`; prefix `xp_test_` or `xp_live_` + 48 hex chars; requires `store.status === 'active'` | Show-once; instant rotation (`POST /api-keys/:id/rotate`) |
| **Stripe Webhook HMAC** | `POST /api/v1/payments/webhooks/stripe` | `stripe.webhooks.constructEvent(rawBody, stripe-signature, secret)` against platform & vault secrets | 300s timestamp tolerance |

---

## 9. Merchant & Store Isolation

Multi-tenancy is strictly enforced at the application and query layer across every module:

- **Merchant Scoping**: Every private controller reads `merchantId` exclusively from the verified JWT (`req.user.id`), never trusting client-supplied `merchantId` parameters. Backward-compatible `/:merchantId/stores` aliases explicitly assert `pathMerchantId === jwtMerchantId` (`403 FORBIDDEN` otherwise).
- **Store & Resource Ownership**:
  - `gateway.controller.ts` checks `{ id, merchantId }` before read/update/delete and whitelists mutable fields (preventing IDOR and mass assignment).
  - `developer.controller.ts` & `developer-secrets.controller.ts` scope all API key and webhook lookups to stores owned by `merchantId`.
  - `transactions.controller.ts`, `wallet.controller.ts`, `finance.controller.ts`, `commerce.controller.ts`, and `risk.controller.ts` filter every query by `merchantId`.
- **API-Key Store Scoping**: `GET /api/v1/payments/transactions/:id` queries `{ id, storeId: keyRecord.store.id, merchantId: keyRecord.store.merchantId }` — Store A cannot inspect Store B's transactions even within the same merchant.
- **Verified Live Isolation Evidence**: Authenticated as `lb@xpay.expert` (`LuanBusiness`), `GET /api/v1/merchant/stores` returns ONLY `["vivachurch"]`, and `GET /api/v1/admin/overview` returns `HTTP 403 FORBIDDEN`.

---

## 10. API Architecture & Endpoint Inventory

Base URL: `https://api.xpay.expert` · Payload limit: `256kb` · Full audit classification in `xpay-backend/docs/MISSION-002-BACKEND-AUDIT.md`.

| Domain | Endpoints | Auth | Audit Status |
|---|---|---|---|
| **Health** | `GET /api/health` | Public | `WORKING` |
| **Auth** | `POST /api/v1/auth/{login,register,refresh,forgot,reset,change-password,logout}`, `GET /api/v1/auth/me` | Public (RL) / JWT | `WORKING` |
| **Checkout** | `POST /api/v1/checkout/session`, `GET /api/v1/checkout/session/:sessionId`, `POST /api/v1/checkout/initiate` | API Key / Public (RL) | `WORKING` |
| **Payments** | `POST /api/v1/payments/charge`, `GET /api/v1/payments/transactions/:id` | API Key (RL) | `WORKING` |
| **Stripe Webhook** | `POST /api/v1/payments/webhooks/stripe` | Stripe Signature | Code `WORKING`; awaits `STRIPE_WEBHOOK_SECRET` in VPS `.env` |
| **Merchant & Stores** | `GET /api/v1/merchant/profile`, `GET/POST /api/v1/merchant/stores`, `GET/PUT /api/v1/merchant/stores/:id` | JWT + Owner | `WORKING` |
| **Gateway Vault** | `GET/POST /api/v1/gateway-vault`, `GET/PATCH/DELETE /api/v1/gateway-vault/:id` | JWT + Owner | `WORKING` |
| **Developer** | `GET/POST/DELETE /api/v1/api-keys`, `/:id/{reveal,rotate}`, `GET/POST/PUT/PATCH/DELETE /api/v1/webhooks`, `/:id/{reveal,rotate-secret}` | JWT + Owner | `WORKING` |
| **Transactions** | `GET /api/v1/transactions`, `/stats`, `/:id` | JWT + Owner | `WORKING` |
| **Wallets & Treasury** | `GET /api/v1/wallets`, `/movements`, `/payouts`, `/deposits`, `/treasury/overview`, `GET /api/v1/treasury/overview` | JWT + Owner | `WORKING` |
| **Finance & Analytics** | `GET /api/v1/analytics/overview`, `GET /api/v1/finance/{overview,stores,releases}`, `GET /api/v1/payout-statements` | JWT + Owner | `WORKING` (`releases` partial on base schema, handled gracefully) |
| **Commerce & Risk** | `GET/POST/DELETE /api/v1/products`, `GET /api/v1/customers`, `GET /api/v1/risk/{profile,kyc/status}` | JWT + Owner | `WORKING` (`/payment-links`, `/invoices`, `/subscriptions` return `[]`) |
| **Platform Admin** | `GET /api/v1/admin/{overview,revenue,health,merchants,merchants/:id,kyc,transactions,wallets,treasury/overview,settlements,gateways}`, `PATCH /admin/{merchants/:id,stores/:id}`, `POST /admin/{kyc/:id/approved,kyc/:id/rejected,settlements/release,keys/generate}` | JWT + `requireAdmin` | `WORKING` |
| **AI (XpIA)** | `GET /api/v1/ai/status`, `POST /api/v1/ai/chat` | Public (RL) | Optional; requires `OPENROUTER_API_KEY` + `OPENROUTER_MODEL` |

---

## 11. Payment Lifecycle

Every payment moves through explicit, monotonic states across `checkout_sessions` and `transactions`, with Stripe webhooks acting as the sole authority for transitioning a transaction to `succeeded` and crediting the merchant wallet.

```mermaid
sequenceDiagram
    autonumber
    participant M as Merchant Server
    participant API as XPay API
    participant DB as Supabase PostgreSQL
    participant CHK as XPay Checkout
    participant C as Customer Browser
    participant ST as Stripe

    M->>API: POST /api/v1/checkout/session (x-api-key, Idempotency-Key)
    API->>DB: Validate active store & routingRules; insert checkout_session (30m TTL)
    API-->>M: 201 { sessionId, checkoutUrl, paymentMethods }

    M->>C: Redirect to /pay/{sessionId} or XPay.open({ sessionId })
    C->>CHK: Open checkout page
    CHK->>API: GET /api/v1/checkout/session/{sessionId}
    API-->>CHK: Amount, currency, branding, enabled paymentMethods ONLY

    C->>CHK: Select method & submit (inFlightRef lock)
    CHK->>API: POST /api/v1/checkout/initiate (Idempotency-Key)
    API->>DB: Verify method in store.routingRules; resolve encrypted Stripe vault
    API->>ST: paymentIntents.create(metadata.xpay_transaction_id, idempotencyKey)
    ST-->>API: PaymentIntent (client_secret / next_action)
    API->>DB: Persist providerId; session -> processing
    API-->>CHK: { transactionId, gateway: "STRIPE", checkoutData }

    C->>ST: Confirm payment (Stripe Elements Card/3DS, Multibanco voucher, MB WAY/Bizum)
    ST->>API: POST /api/v1/payments/webhooks/stripe (stripe-signature)
    API->>API: constructEvent(rawBody, sig, secret)
    API->>DB: Atomic TX: claim status != succeeded -> succeeded; align session; credit Wallet + WalletMovement
    API->>M: POST merchant webhook (x-xpay-signature HMAC-SHA256)
    CHK->>API: Poll session status -> succeeded
    CHK-->>C: Confirmation screen / successUrl
```

---

## 12. Provider Integration Architecture

- **Encrypted Credential Vault (`gateway_vaults`)**: Every provider connection stores JSON credentials (`secretKey`, `publicKey`, `webhookSecret`) encrypted via **AES-256-GCM** (`iv:ciphertext:authTag`, unique 16-byte random IV per write) using `ENCRYPTION_MASTER_KEY` (64 hex chars).
- **Redaction Guarantee**: `redactVault()` strips `credentialsCipher` and returns only `{ id, merchantId, storeId, provider, hasCredentials, isActive, createdAt }` (Admin API additionally surfaces `keyMode: test|live` and boolean flags `hasPublicKey`, `hasWebhookSecret`).
- **Vault Resolution Order (`payment.service.ts`)**:
  1. Store-specific active vault owned by the merchant (`storeId = store.id`).
  2. Merchant-wide active vault (`storeId = null`).
  3. Platform-managed `stripe_platform` vault owned by an active `TIER_A_PLATFORM` account (only when `store.routingRules[method] === "stripe_platform"`).
- **Routing Validation**: `PUT /api/v1/merchant/stores/:id` verifies that every payment method code is known and mapped to an active vault; `POST /api/v1/checkout/initiate` rejects unconfigured methods with `400 METHOD_NOT_ENABLED`.

---

## 13. MB WAY Integration

- **Live Stripe Availability**: Verified `active` (`mb_way_payments`, `available: true`, `display_preference: on`) on the live Stripe account for `EUR`.
- **VivaChurch Enablement**: Mapped to `stripe_platform` in `vivachurch` `routingRules`.
- **Technical Contract**:
  - Normalized method code: `mb_way` (accepts `mbway` / `mb-way` on S2S).
  - Phone validation: Accepts Portuguese numbers (`911111111`, `351911111111`, `00351911111111`, `+351911111111`) normalized to E.164 `+351\d{9}`; invalid values return `400 INVALID_MBWAY_PHONE`.
  - Checkout UI (`PhonePayment.tsx`) collects the mobile number with double-submit locking and polls session status while the customer authorizes in the MB WAY mobile app.
  - Official SIBS MB WAY vector marks are maintained in `xpay-frontend/public/brands/mbway.svg` and `mbway-dark.svg` (`#DC291E` / `#111111`).

---

## 14. Multibanco Integration

- **Live Stripe Availability**: Verified `active` (`multibanco_payments`, `available: true`, `display_preference: on`) on the live Stripe account for `EUR`.
- **VivaChurch Enablement**: Mapped to `stripe_platform` in `vivachurch` `routingRules`.
- **Technical Contract**:
  - `payment.service.ts` (`extractMultibancoDetails`) and `direct.controller.ts` parse Stripe's `next_action.multibanco_display_details` into `{ entity, reference, expiresAt, hostedVoucherUrl }`.
  - `xpay-checkout` (`AsyncPayment.tsx` & `api-client.ts`) renders formatted **Entidade**, **Referência** (`XXX XXX XXX`), **Montante** (`tabular-nums`), **Validade**, one-click copy controls, external **"Abrir Comprovativo"** voucher link, live polling, and full voucher recovery across page reload.
  - Settlement occurs asynchronously when the customer pays via Portuguese ATM/homebanking and Stripe sends `payment_intent.succeeded`.

---

## 15. Card Payment Integration

- **Live Stripe Availability**: Verified `active` (`card_payments`, `available: true`) across multi-currency processing, with `Apple Pay` and `Google Pay` enabled in Stripe PMC (Apple Pay requires registering `checkout.xpay.expert` in Stripe Payment Method Domains).
- **Zero-PAN Backend Architecture**:
  1. `POST /api/v1/checkout/initiate` returns `{ clientSecret, providerTxId, publicKey }`.
  2. `xpay-checkout` (`CardPayment.tsx`) mounts `@stripe/react-stripe-js` Elements directly in the customer browser.
  3. Card entry, tokenization, and 3D Secure (SCA) challenges occur strictly between the customer browser and Stripe.
  4. Final payment confirmation arrives server-side via signed Stripe webhook.

---

## 16. Stripe Integration

- **SDK & Version**: `stripe@^22.3.1`, pinned to API version `2026-06-24.dahlia` in `src/core/utils/stripe-client.ts`.
- **Live Account Discovery (Read-Only Verified)**:
  - Country: `GB` · Default Currency: `GBP` · `charges_enabled: true` · `payouts_enabled: true` · `details_submitted: true`.
  - Active in default PMC: Card, Multibanco (EUR), MB WAY (EUR), Bizum (EUR), Apple Pay, Google Pay, Klarna, Link, PIX.
  - Inactive: SEPA Direct Debit (`available: false`).
- **Metadata Contract**: Every Stripe PaymentIntent embeds `metadata.xpay_transaction_id`, `metadata.xpay_reference` / `merchant_reference`, `metadata.xpay_method`, and `metadata.xpay_store_code`.
- **Sanitization**: `sanitizePaymentIntent()` strips extraneous fields before storing `raw_response` in PostgreSQL, preserving diagnostic `failureCode`, `declineCode`, `failureMessage`, `latestCharge`, and `nextActionType`.
- **Test Transport Override**: `STRIPE_API_BASE` (test-only, never set in production) redirects Stripe SDK requests to `stripe-mock` without altering application logic.

---

## 17. Webhook Architecture

XPAY maintains strict separation between inbound provider webhooks and outbound merchant notifications.

```mermaid
flowchart LR
    Stripe["Stripe Platform"] -->|"POST /api/v1/payments/webhooks/stripe<br/>Raw Body + stripe-signature"| RawMW["express.raw(256kb)<br/>(Mounted before express.json)"]
    RawMW --> Verify{"Verify HMAC against<br/>STRIPE_WEBHOOK_SECRET +<br/>Active Vault Secrets"}
    Verify -->|"Missing / Invalid"| Reject["HTTP 400 Rejected<br/>(Zero DB Mutation)"]
    Verify -->|"Valid Event"| Supported{"Supported Event?<br/>succeeded / failed /<br/>processing / canceled"}
    Supported -->|"No / Unknown TX"| AckIgnore["HTTP 200 Ignored"]
    Supported -->|"Yes"| AtomicDB["Prisma $transaction:<br/>UPDATE transactions WHERE status != 'succeeded'<br/>Align checkout_sessions<br/>Credit Wallet + WalletMovement (if claim == 1)"]
    AtomicDB --> Dispatch["dispatchMerchantWebhook()<br/>HMAC-SHA256 x-xpay-signature<br/>8s timeout, Retries: 0 / 750ms / 2000ms"]
    Dispatch -->|"POST JSON"| MerchantWH["Merchant HTTPS Endpoint"]
    Dispatch --> AuditLog["Record webhook_sent_log<br/>on transactions row"]
    AtomicDB --> Ack200["HTTP 200 to Stripe"]
```

### Key Properties
- **Inbound Security**: Raw body verified before JSON parsing; missing/forged/tampered/expired signatures rejected with `HTTP 400`.
- **Atomic Financial Idempotency**: Conditional claim prevents double-crediting wallets on duplicate `payment_intent.succeeded` deliveries and prevents late `failed`/`canceled` events from reverting a `succeeded` transaction.
- **Outbound Signing & Retries**: Signed with store webhook secret (`x-xpay-signature` hex HMAC-SHA256); retries up to 3 times (`0ms`, `750ms`, `2000ms`) on network/5xx errors only (never on 4xx); logs outcome in `transactions.webhook_sent_log`.

---

## 18. Idempotency

XPAY enforces four concentric idempotency layers:

1. **Checkout Session Idempotency (`Idempotency-Key`)**: `POST /api/v1/checkout/session` checks for an existing unexpired `pending`/`processing` session for `(storeId, resolvedReference)` and returns `200 { idempotent: true }` instead of duplicating the session.
2. **UI Double-Submit Lock**: `xpay-checkout` guards all submission triggers with synchronous `inFlightRef` locks and sends deterministic `Idempotency-Key` headers (`xpay_chk_<sessionId>_<method>_a<attempt>`).
3. **Database Reference & Provider Key Uniqueness**: `transactions.reference` is `@unique`; `executePayment` reuses existing `providerId` when present and passes `idempotencyKey` (`xpay_pi_<txId>_<method>`) to Stripe; `direct.controller.ts` passes `xpay:<storeId>:<reference>:<method>` to Stripe and rejects retries on paid references with `409 TRANSACTION_ALREADY_PAID`.
4. **Atomic Webhook Claim**: `stripe.webhook.ts` uses `updateMany({ where: { id, status: { not: 'succeeded' } } })` inside `prisma.$transaction`, guaranteeing exactly-once wallet credit.

---

## 19. Checkout Architecture

`xpay-checkout` (`https://checkout.xpay.expert`) is a stateless Next.js 16 application that delegates all payment authority to `xpay-backend`:

- **No Mock Fallbacks**: All legacy mock gateways, fake Stripe client secrets, and demo store links were audited and removed in Mission 002.
- **Strict Live-Method Gating**: `normalizeSession()` renders ONLY payment methods returned by `GET /api/v1/checkout/session/:sessionId` (which itself filters strictly to `store.routingRules`). If no methods are active, `PaymentWall` shows an honest empty state.
- **Dual Modes**:
  - Hosted: `/pay/[sessionId]`
  - Embedded iframe: `/embed/[sessionId]?parent_origin=...` launched by `public/xpay.js` (`window.XPay.open`), emitting origin-validated `XPAY_STATUS` `postMessage` events (`SUCCESS`, `CLOSED`, `CANCELLED`).
- **Complete State Coverage**: `pending`, `processing`, `requires_action` (with Multibanco voucher reload recovery), `succeeded`, `failed` (real provider decline message + retry), `canceled`, and `expired`.
- **Visual & Accessibility Alignment**: Institutional fintech slate/white surfaces (`#F8FAFC` / `#FFFFFF`), `tabular-nums`, restrained `#059669` emerald primary accent, and `<MotionConfig reducedMotion="user">` via `motion/react`.

---

## 20. Security Controls

| Control ID | Area | Implemented Enforcement | Verification |
|---|---|---|---|
| **S1** | Inbound Webhook Verification | Raw body HMAC verification (`constructEvent`) against platform + active vault secrets | Smoke tests T5–T7b + live 400 negative test |
| **S2** | JWT Secret Integrity | `JWT_SECRET` required & >= 32 chars; fail-fast exit at startup | Verified in `env.ts` |
| **S3** | Vault Encryption at Rest | AES-256-GCM (`iv:cipher:authTag`, random 16-byte IV) with `ENCRYPTION_MASTER_KEY`; API responses redacted | Smoke tests T1–T3b |
| **S4** | IDOR & Mass Assignment | Ownership checks on every merchant/store/vault/key/webhook query; strict field whitelisting | Audited across all 17 modules + live `lb@xpay.expert` isolation test |
| **S5** | Password Hash Protection | bcrypt hashing (cost 10 on register, cost 12 on reset/change); `passwordHash` stripped from responses | Verified in `merchant.controller.ts` & `auth.controller.ts` |
| **S7** | API Key Hashing | SHA-256 hash stored (`key_hash`); full key shown once; `/reveal` returns `409 KEY_NOT_REVEALABLE` | Smoke tests T4–T4b |
| **M2-RL** | Rate Limiting | Fixed-window per-IP rate limiter (`rate-limit.middleware.ts`): `/auth/*` 25/15m, `/checkout/*` 60/1m, `/payments/*` 60/1m, `/ai/*` 30/1m -> `429 RATE_LIMITED` + `Retry-After` | Smoke test T9 |
| **M2-PW** | Forced Password Rotation | `must_change_password` flag + `POST /api/v1/auth/change-password` + UI `ForcePasswordChange` | Verified on `lb@xpay.expert` login |
| **M2-GATE** | Live-Method Gating | `POST /api/v1/checkout/initiate` rejects methods absent from `store.routingRules` with `400 METHOD_NOT_ENABLED` | Smoke test T10 + live `pix` negative test on VivaChurch |
| **HTTP** | Transport & Headers | `helmet()`, strict `CORS_ORIGINS` allowlist in production, `trust proxy = 1`, `256kb` body limit, TLS 1.3 via Caddy | Verified on `https://api.xpay.expert` |

---

## 21. Logging & Monitoring

- **Structured JSON Logging (`src/core/utils/logger.ts`)**: Every HTTP request emits a JSON `http_request` event with `{ method, path, status, durationMs }`. Lifecycle events (`server_started`, `server_shutdown_started`, `stripe_webhook_processed`, `stripe_webhook_rejected`, `merchant_webhook_dispatch_failed`) log structured metadata without emitting secrets or card data.
- **Health Endpoint (`GET /api/health`)**: Executes `SELECT 1` against Supabase PostgreSQL and reports `{ success, version: "3.1.0", engine: "XPAY", status: "ONLINE"|"DEGRADED", checks: { database: { status, latencyMs } }, uptimeSeconds }` (`HTTP 200` healthy, `HTTP 503` degraded).
- **Admin Health Endpoint (`GET /api/v1/admin/health`)**: Authenticated operational health & platform metrics for administrators.
- **Container Logs**: `docker compose logs -f xpay-api` on VPS; Docker native `HEALTHCHECK` restarts unhealthy containers automatically (`restart: unless-stopped`).

---

## 22. Error Handling

- **Fail-Fast Boot Validation**: Missing `DATABASE_URL`, weak/missing `JWT_SECRET` (<32 chars), or missing/malformed `ENCRYPTION_MASTER_KEY` (not 64 hex chars in production) immediately logs a `fatal` JSON event and terminates with exit code `1`.
- **Normalized API Errors**: Standard `{ success: false, error: { code, message } }` JSON envelope with explicit HTTP semantics (`400` validation/method-not-enabled, `401` auth, `402` provider payment decline with `declineCode`, `403` forbidden/inactive store, `404` not found/isolated, `409` already paid / env mismatch / key not revealable, `410` expired session, `429` rate limited with `retryAfterSeconds`, `500`/`502`/`503` server/upstream errors).
- **Resilient Webhook Isolation**: Outbound merchant webhook failures never cause inbound Stripe webhooks to return `500`, preventing duplicate financial replay loops.
- **Safe Database Fallbacks**: `safeQueryRaw` protects optional/extended finance views from crashing when legacy SQL extensions are absent.

---

## 23. Environment Configuration

Reference template: `xpay-backend/.env.example`.

| Variable | Required? | Purpose |
|---|---|---|
| `NODE_ENV`, `PORT`, `LOG_LEVEL` | Required (`8084`) | Runtime mode, listening port, log verbosity |
| `DATABASE_URL` | **Required** | Supabase pooled PostgreSQL URI (`:6543?pgbouncer=true&connection_limit=10`) |
| `DIRECT_URL` | Required for migrations | Supabase direct session PostgreSQL URI (`:5432`) |
| `JWT_SECRET` | **Required** (>=32 chars) | Signs merchant/admin JWTs and password-reset tokens |
| `ENCRYPTION_MASTER_KEY` | **Required in prod** (64 hex) | AES-256-GCM master key for `gateway_vaults` (losing it makes vaults unrecoverable) |
| `CHECKOUT_BASE_URL` | **Required** | Public checkout origin (`https://checkout.xpay.expert`) |
| `CORS_ORIGINS` | **Recommended in prod** | Comma-separated allowed browser origins (`app.xpay.expert`, `checkout.xpay.expert`, etc.) |
| `STRIPE_SECRET_KEY`, `STRIPE_PUBLIC_KEY` | Seed / Platform Vault | Stripe credentials (`sk_test_`/`pk_test_` in sandbox; `sk_live_`/`pk_live_` in live) |
| `STRIPE_WEBHOOK_SECRET` | **Required for live settlement** | Stripe endpoint signing secret (`whsec_...`) |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_STORE_CODE` | First boot seed | Initial platform admin bootstrap |
| `RESEND_API_KEY`, `XPAYMENTS_MAIL_FROM`, `XPAYMENTS_APP_URL` | Optional (Email) | Transactional password recovery emails via Resend (`no-reply@xpay.expert`) |
| `XPIA_ENABLED`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `XPIA_RATE_LIMIT_PER_MINUTE` | Optional (AI) | Controls XpIA assistant availability (disabled if unset) |
| `XPAYMENTS_SETTLEMENT_CRON_ENABLED` | Optional (`false` default) | Enables automatic daily D+3 settlement release cron when `true`; `false` = manual admin release |
| `STRIPE_API_BASE` | **Test ONLY** | Overrides Stripe base URL for `stripe-mock`; **never set in production** |

Frontend & Checkout (`xpay-frontend`, `xpay-checkout`): `NEXT_PUBLIC_API_URL=https://api.xpay.expert` (normalized cleanly with or without `/api/v1` suffix).

---

## 24. Deployment & CI/CD

```mermaid
flowchart LR
    Dev["Feature Branch<br/>(feat/mission-002-*)"] -->|"PR / Merge"| Main["GitHub main<br/>(mgjexpert/*)"]
    Main -->|"xpay-backend CI<br/>GitHub Actions"| CI["npm ci -> prisma generate<br/>tsc build -> npm test (15/15)<br/>docker build"]
    Main -->|"VPS Deploy<br/>scripts/deploy-vps.sh"| VPSDeploy["git reset origin/main<br/>docker compose build<br/>prisma migrate deploy<br/>docker compose up -d<br/>Health Gate /api/health"]
    Main -->|"Auto-Deploy"| VercelFE["Vercel: xpay-frontend<br/>app.xpay.expert"]
    Main -->|"Auto-Deploy"| VercelCHK["Vercel: xpay-checkout<br/>checkout.xpay.expert"]
```

- **Backend CI (`.github/workflows/ci.yml`)**: Runs on push/PR to `main` on `ubuntu-latest` (Node 20): `npm ci` -> `npx prisma generate` -> `npm run build` (`tsc`) -> `npm test` (15/15 smoke tests) -> `docker build`.
- **VPS Deployment (`scripts/deploy-vps.sh`)**: Idempotent script verifying `.env` invariants (without echoing secrets), building the Docker image, running `npx prisma migrate deploy` (plus `db:seed` on first boot), restarting `xpay-api`, and polling `http://127.0.0.1:8084/api/health` for HTTP `200 ONLINE`.
- **Frontend & Checkout CD**: Vercel Git integration auto-builds and deploys `main` for both Next.js apps.

---

## 25. Sandbox & Live Environments

| Dimension | Sandbox (Test Mode) | Live (Production Mode) |
|---|---|---|
| **Store API Key Prefix** | `xp_test_` | `xp_live_` |
| **Stripe Vault Credentials** | `sk_test_` / `pk_test_` | `sk_live_` / `pk_live_` |
| **Cross-Environment Guard** | `xp_test_` + `sk_live_` -> `409 TEST_KEY_LIVE_GATEWAY_MISMATCH` | `xp_live_` + `sk_test_` -> `409 LIVE_KEY_TEST_GATEWAY_MISMATCH` |
| **Money Movement** | Simulated only; zero real charges | Real funds; requires approved KYC, commercial agreement, and active `STRIPE_WEBHOOK_SECRET` |
| **Automated Testing** | Full E2E (`stripe-mock` or Stripe Test cards) | Read-only checks & checkout session rendering ONLY (zero unauthorized live charges) |

---

## 26. Testing & Evidence

### Verified Mission 002 Test & Build Matrix
- **`xpay-backend` (`226dd41`)**:
  - `npm run build` (`tsc`): **PASS (0 errors)**
  - `npm test` (`scripts/test-smoke.ts`): **15 passed, 0 failed** (AES-256-GCM encryption/IV uniqueness, vault redaction, SHA-256 API key hashing, Stripe webhook signature negative/positive/replay tests, rate-limit `429` test T9, method gating & idempotency test T10)
  - Live VPS checks: `GET https://api.xpay.expert/api/health` -> `200 ONLINE` (`database: up`); `lb@xpay.expert` login -> `200`, `mustChangePassword: true`, `GET /api/v1/admin/overview` -> `403`, `GET /api/v1/merchant/stores` -> `["vivachurch"]`; VivaChurch live session creation -> `201` with `["card","mb_way","multibanco","bizum"]`; disabled method `pix` -> `400 METHOD_NOT_ENABLED`; forged Stripe webhook -> `400`; **zero live card charges executed**.
- **`xpay-frontend` (`0057cce`)**:
  - `npx next build` (Next.js 16.1.3 Turbopack + TS): **PASS (0 errors, 16/16 routes)**
  - Zero dead buttons, zero fabricated mock metrics/notifications, `<MotionConfig reducedMotion="user">`, official MB WAY & Bizum SVGs in `public/brands/`.
- **`xpay-checkout` (`ca3d758`)**:
  - `npx next build` (Next.js 16.1.3 Turbopack + TS): **PASS (0 errors, 8/8 routes)**
  - Zero mock fallbacks, strict live-method gating, Multibanco voucher rendering & reload recovery, `inFlightRef` double-submit protection + `Idempotency-Key` headers.

---

## 27. Operational Procedures & Pilot Onboarding

```mermaid
flowchart TD
    Start["1. Account Provisioning<br/>(Self-Register or Admin Provision)"] --> PW{"mustChangePassword<br/>== true?"}
    PW -->|Yes| ChangePW["2. Mandatory First-Login<br/>Password Change<br/>POST /auth/change-password"]
    PW -->|No| KYC
    ChangePW --> KYC["3. Legal / KYC & Commercial<br/>Document Submission<br/>(Merchant Supplied — Never Invented)"]
    KYC --> AdminKYC["4. Admin KYC Review<br/>POST /admin/kyc/:id/approved"]
    AdminKYC --> StoreSetup["5. Store, Vault & Routing Setup<br/>(Only Verified Active Methods)"]
    StoreSetup --> Webhook["6. Stripe Live Webhook +<br/>Merchant HTTPS Webhook +<br/>API Key Provisioning"]
    Webhook --> SandboxCheck["7. Sandbox E2E &<br/>Live Checkout Visual Check"]
    SandboxCheck --> GoLive["8. Authorized Live Traffic"]
```

### Factual LuanBusiness / VivaChurch Onboarding Checklist

| Category | Item | Current Status | Owner |
|---|---|---|---|
| **Provisioned** | Merchant `LuanBusiness` (`lb@xpay.expert`, `TIER_C_STANDARD`, `MERCHANT`, `status: active`) | Complete (Production DB) | Platform Ops |
| **Provisioned** | Cryptographically random temporary password + VivaChurch API key in `/opt/xpay/.luanbusiness-onboarding.secret` (`chmod 600`) | Complete (VPS only) | Platform Ops |
| **Provisioned** | `mustChangePassword = true` enforced on login & dashboard | Complete | Platform Ops |
| **Provisioned** | EUR fiat Wallet + Store `VivaChurch` (`storeCode: vivachurch`, `status: active`, `currency: EUR`, `routingRules: { card, multibanco, mb_way, bizum -> stripe_platform }`) | Complete (Production DB) | Platform Ops |
| **Pending Input** | First-login password rotation via `POST /api/v1/auth/change-password` | Pending | LuanBusiness |
| **Pending Input** | Legal entity details, tax ID (NIF/VAT), registered address, UBO & KYC docs (`kycStatus` currently `not_submitted`) | Pending | LuanBusiness / VivaChurch |
| **Pending Input** | Commercial agreement, applicable fee terms, and payout bank account (IBAN) | Pending | LuanBusiness + XPay Ops |
| **Pending Input** | Register `https://api.xpay.expert/api/v1/payments/webhooks/stripe` in Stripe Live Dashboard & set `STRIPE_WEBHOOK_SECRET` in VPS `.env` | Pending (Blocks live auto-settlement) | XPay Ops |
| **Pending Input** | Register `checkout.xpay.expert` in Stripe Live Payment Method Domains (for Apple Pay) | Pending | XPay Ops |

### Routine VPS Operations
- **View logs**: `cd /opt/xpay/backend && docker compose logs -f xpay-api`
- **Restart service**: `cd /opt/xpay/backend && docker compose restart xpay-api`
- **Deploy latest `main`**: `cd /opt/xpay/backend && bash scripts/deploy-vps.sh`
- **Release pending settlements manually**: `POST /api/v1/admin/settlements/release` (Admin JWT)

---

## 28. Backup & Recovery

- **Database Backups**: Managed by Supabase PostgreSQL automated backups; schema is fully reproducible from Prisma migrations (`0_init` + `20261207_add_must_change_password`).
- **Critical Key Backup (`ENCRYPTION_MASTER_KEY`)**: Backed up on VPS in `/opt/xpay/.secrets.backup` (`chmod 600`). **Operational warning**: Losing `ENCRYPTION_MASTER_KEY` renders all `gateway_vaults.credentials_cipher` rows unrecoverable and requires re-entering provider credentials into every vault. Maintain an offline encrypted copy in the organization's password/secret vault.
- **Reverse Proxy Recovery**: `/opt/gwd/Caddyfile` is backed up before every edit; validate any change with `docker exec gwd-caddy caddy validate --config /etc/caddy/Caddyfile` before reloading.
- **Stateless Compute Recovery**: `xpay-api`, `xpay-frontend`, and `xpay-checkout` hold zero local durable state and can be redeployed cleanly from GitHub `main` + environment secrets.

---

## 29. Known Limitations & Risks

| # | Limitation / Risk | Current Mitigation | Action Required |
|---|---|---|---|
| 1 | **`STRIPE_WEBHOOK_SECRET` unset in VPS `.env`** | Backend strictly rejects unverified webhooks (`400`); no unverified payment can credit a wallet | Register webhook URL in Stripe Live Dashboard and set `STRIPE_WEBHOOK_SECRET` before live traffic |
| 2 | **In-memory Rate Limiter** | Adequate for single-instance Docker deployment (`xpay-api`) with periodic bucket cleanup | Migrate rate-limit state to Redis before horizontal multi-replica scaling |
| 3 | **Finance Releases Extended Columns** | `finance-releases-v2` handles missing legacy SQL columns gracefully via `safeQueryRaw` | Align Prisma schema with formal release/payout ledger tables in Phase 2 |
| 4 | **Merchant Self-Service Refunds** | Not yet exposed via public REST API | Coordinate refunds through Stripe Dashboard until `POST /api/v1/refunds` is implemented |
| 5 | **Commerce Placeholders** | `/api/v1/payment-links`, `/invoices`, `/subscriptions` currently return `[]` | Implement backing Prisma models & controllers per roadmap |
| 6 | **Optional XpIA Assistant** | Gracefully reports `available: false` when unconfigured | Supply `OPENROUTER_API_KEY` + `OPENROUTER_MODEL` if activating AI support |
| 7 | **Database Row-Level Security (RLS)** | All production access goes strictly through the Express backend (Supabase PostgREST not exposed to clients) | Enforce explicit RLS policies if any direct Supabase client access is ever introduced |
| 8 | **Webhook Signing Secret Storage** | Outbound `webhooks.secret` is stored to compute outgoing HMAC; protected via tenant-scoped reveal (`Cache-Control: no-store`) | Encrypt `webhooks.secret` with `ENCRYPTION_MASTER_KEY` (matching `gateway_vaults`) in next hardening cycle |

---

## 30. Roadmap

1. **Immediate Pre-Launch Cutover**:
   - Configure `STRIPE_WEBHOOK_SECRET` in VPS `.env` and verify end-to-end live webhook signature delivery.
   - Register `checkout.xpay.expert` for Apple Pay domain verification in Stripe Live.
   - Complete LuanBusiness / VivaChurch KYC verification, commercial terms, IBAN onboarding, and first-login password rotation.
2. **Near-Term Core Capabilities**:
   - Normalized Refunds API (`POST /api/v1/refunds`, `GET /api/v1/refunds/:id`) and chargeback/dispute webhook ingestion.
   - Persistent Payment Links, Invoices, and Subscriptions modules.
   - Encrypt outbound `webhooks.secret` at rest with AES-256-GCM and add durable webhook delivery queue/replay UI.
   - Formal double-entry financial ledger and automated payout statement schema alignment.
3. **Scale & Multi-Provider Orchestration**:
   - Redis-backed distributed rate limiting and idempotency cache for multi-instance HA backend deployments.
   - Additional regional payment provider adapters (e.g., SIBS direct, Adyen, Eupago/IfThenPay) behind the unified provider adapter interface with health-based failover routing.
   - Controlled XPAY Agent Gateway with human-in-the-loop approval workflows.
