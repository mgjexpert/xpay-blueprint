# Webhook Configuration

Webhooks notify your server automatically when a payment changes state (for example, when a Card payment succeeds, a Multibanco reference is paid, or a charge fails). Always use webhooks — not browser redirects — as the authoritative trigger for order fulfillment, receipts, or accounting updates.

---

## 1. Creating a Webhook Endpoint

Configure a webhook in the Merchant Dashboard (**Developers → Webhooks**) or via API (`POST /api/v1/webhooks` with Merchant JWT):

```json
{
  "storeId": "<your-store-uuid>",
  "url": "https://your-site.example.com/api/webhooks/xpay",
  "events": [
    "payment_intent.succeeded",
    "payment_intent.payment_failed",
    "payment_intent.processing",
    "payment_intent.canceled"
  ]
}
```

### Response (`201 Created`)
XPay creates the webhook with `status: "active"` and generates a signing secret prefixed with `whsec_` (48 random hex characters). Save this secret securely to verify incoming webhook signatures.

> **Store Dispatch Note**: When dispatching outbound webhooks for a transaction, XPay looks up the active webhook (`status === "active"`) registered for that transaction's Store. Keep one active endpoint per store to guarantee deterministic delivery.

---

## 2. Outbound Webhook Payload Format

XPay sends an HTTP `POST` request with `Content-Type: application/json` and an 8-second timeout:

```json
{
  "event": "payment_intent.succeeded",
  "transaction_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "reference": "ORD-2026-0001",
  "amount": 2500,
  "currency": "EUR",
  "status": "succeeded",
  "method": "card",
  "timestamp": "2026-12-07T04:15:22.140Z"
}
```

### Signature Verification (`x-xpay-signature`)
When a signing secret is configured on your webhook, XPay signs the exact JSON body string using **HMAC-SHA256** and sends the hex digest in the `x-xpay-signature` header:

```
x-xpay-signature: <hex(HMAC-SHA256(webhook_secret, raw_json_body))>
```

Your receiver MUST compute the expected HMAC-SHA256 over the raw request body using your stored `whsec_...` secret and compare it using a constant-time comparison function (e.g., `crypto.timingSafeEqual` in Node.js). Reject any request whose signature does not match with `HTTP 400` or `401`.

---

## 3. Delivery Retries & Audit Logs

- **Timeout**: `8,000 ms` per delivery attempt.
- **Retry Policy**: Up to **3 attempts** with backoff delays of `0 ms`, `750 ms`, and `2,000 ms`.
  - Retries occur on network failures or HTTP `5xx` responses.
  - HTTP `4xx` responses are **not** retried (to avoid hammering misconfigured endpoints).
- **Delivery Audit Log**: The final attempt outcome (`url`, `status`, `attempts`, `delivered`, `time`) is saved on the transaction's `webhook_sent_log` field for inspection.

---

## 4. Managing & Rotating Webhook Secrets

| Action | Endpoint | Notes |
|---|---|---|
| **List Webhooks** | `GET /api/v1/webhooks` | Returns metadata (never returns raw `secret`) |
| **Update URL / Events / Status** | `PUT` or `PATCH /api/v1/webhooks/:id` | Allowed statuses: `active`, `paused`, `inactive`, `disabled` |
| **Reveal Signing Secret** | `POST /api/v1/webhooks/:id/reveal` | Returns the signing secret with `Cache-Control: no-store` and logs the audit event |
| **Rotate Signing Secret** | `POST /api/v1/webhooks/:id/rotate-secret` | Requires `{ "confirm": true }`; invalidates the previous secret immediately |
| **Delete Webhook** | `DELETE /api/v1/webhooks/:id` | Permanently removes the endpoint |

---

## 5. Handling Duplicate Events (Idempotency)

Because webhook networks guarantee *at-least-once* delivery, your receiver may occasionally receive the same `(transaction_id, event)` more than once. Design your webhook handler to be **idempotent**: record processed `(transaction_id, event)` pairs and return `HTTP 200 OK` immediately if already processed.

---

## 6. Related Guides

- [Developer Webhooks Specification & Verification Code](../developer/WEBHOOKS.md)
- [Payment Statuses](PAYMENT-STATUSES.md)
- [Troubleshooting](TROUBLESHOOTING.md)
