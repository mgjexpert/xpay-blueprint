# Transaction Management

This guide explains how merchants view, filter, reconcile, and audit transactions across their XPay stores.

---

## 1. Viewing & Filtering Transactions

### Merchant Dashboard & API (`GET /api/v1/transactions`)
Authenticated merchants can list and filter transactions strictly scoped to their `merchantId`.

Supported query parameters:

| Parameter | Type | Description |
|---|---|---|
| `page` | Integer (default `1`) | Page number |
| `limit` / `pageSize` | Integer (default `20`, max `100`) | Items per page |
| `status` | String | Filter by status (`pending`, `processing`, `succeeded`, `failed`, `canceled`) |
| `method` | String | Filter by method (`card`, `multibanco`, `mb_way`, `bizum`, etc.) |
| `currency` | String | 3-letter ISO code (e.g., `EUR`) |
| `gateway` | String | Provider name (e.g., `stripe_platform`) |
| `country` | String | Country code |
| `search` / `reference` | String | Case-insensitive partial match against `reference`, `customer`, or `customerEmail` |
| `from` / `to` | ISO Date / Timestamp | Filter by `createdAt` date range |
| `sortBy` | String | Allowed: `createdAt` (default), `amount`, `status`, `reference` |
| `sortDir` | String | `desc` (default) or `asc` |

### Transaction Statistics (`GET /api/v1/transactions/stats`)
Returns aggregated merchant metrics: `total`, `approved`, `failed`, `pending`, `successRate`, and `volume`.

### Single Transaction Inspection (`GET /api/v1/transactions/:id`)
Returns the full merchant-scoped transaction record, including:
- `reference` (merchant order ID)
- `providerId` (e.g., Stripe PaymentIntent ID `pi_...`)
- `status`, `method`, `currency`, `amount`, `fee`
- `rawResponse` (sanitized provider summary — never raw card details or secrets)
- `webhookSentLog` (last outbound merchant webhook delivery result: `url`, `status`, `attempts`, `delivered`, `time`)
- `events` (lifecycle timeline)

---

## 2. Server-to-Server Reconciliation (`GET /api/v1/payments/transactions/:id`)

Your backend can also query the real-time status of an individual transaction using your **Store API Key** (`x-api-key` or `Authorization: Bearer`):

```bash
curl -sS https://api.xpay.expert/api/v1/payments/transactions/<transactionId> \
  -H "x-api-key: xp_test_YOUR_KEY"
```

Queries are strictly scoped to the Store and Merchant owning the API key; requesting a transaction belonging to another store returns `404 TRANSACTION_NOT_FOUND`.

---

## 3. Wallets & Ledger Movements

When a payment succeeds via verified Stripe webhook (`payment_intent.succeeded`):

1. XPay atomically transitions the transaction to `succeeded` (guarded against duplicate webhooks via `UPDATE ... WHERE status != 'succeeded'`).
2. XPay updates the corresponding `checkout_sessions` record to `succeeded` in the same database transaction.
3. XPay upserts the merchant's currency `Wallet` and creates an immutable `WalletMovement` entry (`type: "payment"`, `direction: "in"`, `status: "pendente"`, `reference: transaction.id`) with gross, fee, and net breakdown metadata.
4. Funds remain `pendente` until released to `available` (`disponivel`) through the configured settlement release process (manual admin release via `POST /api/v1/admin/settlements/release` when `XPAYMENTS_SETTLEMENT_CRON_ENABLED=false`, which is the production default).

> **Commercial Note**: Applicable commercial fees, settlement schedules, and payout rules are governed by your merchant agreement and provider configuration, not fixed by public technical docs.

---

## 4. Refunds & Disputes

Automated self-service refund endpoints are tracked on the XPay roadmap. Until merchant-initiated refund endpoints are exposed via the public API, refunds and dispute responses for Stripe-processed payments are coordinated through the underlying Stripe Dashboard and XPay Operations (`contact@xpay.expert`).

---

## 5. Related Guides

- [Payment Statuses](PAYMENT-STATUSES.md)
- [Dashboard Guide](DASHBOARD-GUIDE.md)
- [Webhook Configuration](WEBHOOK-CONFIGURATION.md)
