# API Overview

The XPay REST API is a JSON-over-HTTPS service built on Node.js 20, Express 5, TypeScript, and Prisma (PostgreSQL).

---

## 1. Base URLs & Versioning

| Environment | Base URL | Health Endpoint |
|---|---|---|
| **Production** | `https://api.xpay.expert/api/v1` | `GET https://api.xpay.expert/api/health` |
| **Local Dev** | `http://localhost:8084/api/v1` | `GET http://localhost:8084/api/health` |

- Request body size limit: `256kb` (`express.json` and `express.raw` for Stripe webhooks).
- Content type: `application/json` (except inbound Stripe webhook which verifies raw UTF-8 bytes).
- CORS: Enforced via `CORS_ORIGINS` allowlist in production (`credentials: true`, allowed headers: `Authorization`, `Content-Type`, `x-api-key`, `Accept`).

---

## 2. Response Envelope Conventions

### Success Response
```json
{
  "success": true,
  "data": { ... }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description"
  }
}
```

*(Some legacy checkout/auth middleware responses return `{ "success": false, "message": "..." }` — clients should check `error?.message || message`.)*

---

## 3. Complete Endpoint Surface

### Public & Health
| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/health` | None | Engine status, version (`3.1.0`), DB connectivity & latency, uptime |
| `GET` | `/api/v1/ai/status` | None | XpIA assistant availability status |
| `POST` | `/api/v1/ai/chat` | Public (rate-limited) | XpIA support chat (active only when `XPIA_ENABLED=true`) |

### Authentication (`/api/v1/auth`)
| Method | Path | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public (rate-limited) | Register a merchant account + default EUR wallet |
| `POST` | `/api/v1/auth/login` | Public (rate-limited) | Authenticate merchant/admin and receive 24h JWT |
| `POST` | `/api/v1/auth/refresh` | Valid JWT in body | Renew 24h JWT session |
| `POST` | `/api/v1/auth/forgot` | Public (rate-limited) | Request 30-minute password reset email (Resend) |
| `POST` | `/api/v1/auth/reset` | Reset token | Complete password reset with signed token |
| `POST` | `/api/v1/auth/change-password` | Bearer JWT | Change password (clears `mustChangePassword` flag) |
| `POST` | `/api/v1/auth/logout` | Public | Terminate session |
| `GET` | `/api/v1/auth/me` | Bearer JWT | Return current authenticated merchant profile |

### Checkout & Payments (`/api/v1/checkout`, `/api/v1/payments`)
| Method | Path | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/checkout/session` | Store API Key | Create a 30-minute hosted/embedded checkout session |
| `GET` | `/api/v1/checkout/session/:sessionId` | Public (UUID) | Load public session summary & enabled store methods |
| `POST` | `/api/v1/checkout/initiate` | Public (Session UUID) | Initiate payment for a checkout session |
| `POST` | `/api/v1/payments/charge` | Store API Key | Server-to-server direct payment initiation |
| `GET` | `/api/v1/payments/transactions/:id` | Store API Key | Store-scoped S2S transaction status lookup |
| `POST` | `/api/v1/payments/webhooks/stripe` | `stripe-signature` HMAC | Inbound Stripe webhook receiver (raw body) |

### Merchant Private API (`/api/v1/*` — Bearer JWT Required)
| Module | Endpoints |
|---|---|
| **Merchant & Stores** | `GET /merchant/profile`, `GET/POST /merchant/stores`, `GET/PUT /merchant/stores/:id`, `GET/POST /merchant/:merchantId/stores` |
| **Gateway Vault** | `GET/POST /gateway-vault`, `GET/PATCH/DELETE /gateway-vault/:id` (AES-256-GCM encrypted, redacted) |
| **API Keys** | `GET/POST /api-keys`, `POST /api-keys/:id/reveal` (409), `POST /api-keys/:id/rotate`, `DELETE /api-keys/:id` |
| **Webhooks** | `GET/POST /webhooks`, `PUT/PATCH/DELETE /webhooks/:id`, `POST /webhooks/:id/reveal`, `POST /webhooks/:id/rotate-secret` |
| **Transactions** | `GET /transactions`, `GET /transactions/stats`, `GET /transactions/:id` |
| **Wallets & Treasury** | `GET /wallets`, `GET /wallets/movements`, `GET /wallets/payouts`, `GET /wallets/deposits`, `GET /wallets/treasury/overview`, `GET /treasury/overview` |
| **Finance & Analytics** | `GET /analytics/overview`, `GET /finance/overview`, `GET /finance/stores`, `GET /finance/releases`, `GET /payout-statements` |
| **Commerce** | `GET /stores`, `GET /products`, `POST /products`, `DELETE /products/:id`, `GET /customers`, `GET /payment-links`, `GET /invoices`, `GET /subscriptions` |
| **Risk** | `GET /risk/profile`, `GET /risk/kyc/status` |

### Platform Admin API (`/api/v1/admin/*` — Bearer JWT + `ADMIN` Role Required)
- `GET /admin/overview`, `GET /admin/revenue`, `GET /admin/health`
- `GET /admin/merchants`, `GET /admin/merchants/:id`, `PATCH /admin/merchants/:id`, `POST /admin/merchants/:id/status`
- `PATCH /admin/stores/:id`
- `GET /admin/kyc`, `POST /admin/kyc/:id/approved`, `POST /admin/kyc/:id/rejected`
- `GET /admin/transactions`
- `GET /admin/wallets`, `GET /admin/treasury/overview`, `GET /admin/settlements`, `POST /admin/settlements/release`
- `GET /admin/gateways` (redacted metadata only)
- `POST /admin/keys/generate`

---

## 4. Monetary Unit Contract

- **Payment requests (`POST /checkout/session`, `POST /payments/charge`)**: Integer **minor units** (cents). Example: `€10.50` = `1050`.
- **Checkout session display (`GET /checkout/session/:sessionId`)**: Major decimal units (e.g., `10.5`).
- **Wallets & movements (`wallets`, `wallet_movements`, `/finance/overview`)**: Major decimal units (e.g., `10.50`).

---

## 5. Related References

- [Authentication](AUTHENTICATION.md)
- [Error Codes](ERROR-CODES.md)
- [Payment Flow](PAYMENT-FLOW.md)
