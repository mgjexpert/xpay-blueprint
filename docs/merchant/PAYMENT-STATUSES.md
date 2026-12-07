# Payment Statuses

XPay tracks statuses across two linked records: **Checkout Sessions** (the customer-facing payment session) and **Transactions** (the provider payment attempt and financial ledger trigger).

---

## 1. Transaction Statuses

| Status | Meaning | Terminal? | Wallet Credited? | Merchant Action |
|---|---|---|---|---|
| `pending` | Transaction created; awaiting customer action (e.g., card confirmation, 3DS, Multibanco voucher payment, MB WAY/Bizum approval) | No | No | Wait for webhook or poll status |
| `processing` | Provider reported `payment_intent.processing`; payment is clearing asynchronously | No | No | Do not fulfill yet; wait for `succeeded` or `failed` |
| `succeeded` | Provider webhook confirmed `payment_intent.succeeded` with verified signature | **Yes** | **Yes** (once, atomically) | Fulfill order / issue receipt |
| `failed` | Provider declined or failed the payment (`payment_intent.payment_failed` or immediate decline) | No (merchant may retry with a new attempt) | No | Prompt customer to retry or choose another method |
| `canceled` | Payment intent canceled (`payment_intent.canceled`) | **Yes** | No | Close or allow a new checkout session |

### Immutability Guard
Once a transaction reaches `succeeded`, XPay's webhook processor enforces an atomic guard (`WHERE status != 'succeeded'`) so that:
- Duplicate `payment_intent.succeeded` webhooks never double-credit the merchant wallet.
- Late out-of-order `failed` or `canceled` events can **never** revert an already-`succeeded` transaction.

---

## 2. Checkout Session Statuses

| Session Status | Meaning |
|---|---|
| `pending` | Session created (`POST /api/v1/checkout/session`); customer has not yet initiated a payment attempt |
| `processing` | Customer initiated a payment method (`POST /api/v1/checkout/initiate`); waiting for final confirmation |
| `succeeded` | Linked transaction succeeded (updated atomically inside the Stripe webhook DB transaction) |
| `failed` | Payment attempt failed; customer may retry while the session has not expired |
| `canceled` | Payment intent was canceled |
| `expired` | Current time exceeded `expiresAt` (30 minutes after session creation); `POST /api/v1/checkout/initiate` returns `HTTP 410 Gone` |

---

## 3. Stripe-to-XPay Status Mapping

| Inbound Stripe Webhook Event | Mapped XPay Status | Outbound Merchant Webhook Event |
|---|---|---|
| `payment_intent.processing` | `processing` | `payment_intent.processing` |
| `payment_intent.succeeded` | `succeeded` | `payment_intent.succeeded` |
| `payment_intent.payment_failed` | `failed` | `payment_intent.payment_failed` |
| `payment_intent.canceled` | `canceled` | `payment_intent.canceled` |

For direct S2S charges (`POST /api/v1/payments/charge`), synchronous Stripe `PaymentIntent` statuses also map cleanly:
- `requires_action` -> Transaction remains `pending` and response includes `action` (`multibanco_reference`, `bank_app`, or `redirect`).
- `requires_payment_method` -> Immediate status `failed`.
- `canceled` -> Immediate status `canceled`.

---

## 4. Related Guides

- [Transaction Management](TRANSACTION-MANAGEMENT.md)
- [Developer Payment Flow](../developer/PAYMENT-FLOW.md)
- [Troubleshooting](TROUBLESHOOTING.md)
