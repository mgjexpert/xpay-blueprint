# Webhooks (Developer Specification)

XPay operates two strictly separated webhook pipelines:

1. **Inbound Provider Webhooks (`Stripe -> XPay`)** — Authoritative financial state intake at `POST /api/v1/payments/webhooks/stripe`.
2. **Outbound Merchant Webhooks (`XPay -> Merchant`)** — Signed event notifications dispatched to the store's registered HTTPS endpoint.

---

## 1. Inbound Provider Webhooks (`Stripe -> XPay`)

### Endpoint & Raw Body Requirement
`POST /api/v1/payments/webhooks/stripe`

Mounted in `src/core/app.ts` **before** `express.json()` using `express.raw({ type: 'application/json', limit: '256kb' })` so signature verification runs on unmodified raw bytes.

### Cryptographic Verification
1. Rejects missing `stripe-signature` header with `HTTP 400 { "received": false, "error": "missing_signature_header" }`.
2. Collects candidate signing secrets from:
   - `process.env.STRIPE_WEBHOOK_SECRET` (platform secret)
   - Decrypted `webhookSecret` fields from every active Stripe `GatewayVault`
3. If zero secrets are configured, rejects with `HTTP 400 { "received": false, "error": "no_signing_secret_configured" }`.
4. Calls `stripe.webhooks.constructEvent(rawBody, signature, secret)` across candidates. If none validate, rejects with `HTTP 400 { "received": false, "error": "invalid_signature" }`.

### Supported Inbound Events
- `payment_intent.succeeded` -> `succeeded`
- `payment_intent.payment_failed` -> `failed`
- `payment_intent.processing` -> `processing`
- `payment_intent.canceled` -> `canceled`

Other Stripe event types return `HTTP 200 { "received": true, "ignored": true }`. Events lacking `metadata.xpay_transaction_id` or referencing an unknown transaction also return `HTTP 200` (with `ignored: true`) so Stripe does not infinitely retry unrelated objects.

---

## 2. Outbound Merchant Webhooks (`XPay -> Merchant`)

Implemented in `src/core/utils/webhook-dispatcher.ts` (`dispatchMerchantWebhook`).

### HTTP Request Format
- **Method**: `POST`
- **Headers**:
  - `Content-Type: application/json`
  - `x-xpay-signature: <hex-hmac-sha256>` (present when the webhook has a configured `secret`)
- **Timeout**: `8,000 ms` per attempt
- **Body**:

```json
{
  "event": "payment_intent.succeeded",
  "transaction_id": "uuid",
  "reference": "ORD-2026-0001",
  "amount": 2500,
  "currency": "EUR",
  "status": "succeeded",
  "method": "card",
  "timestamp": "2026-12-07T04:15:22.140Z"
}
```

### Retry Policy & Delivery Audit
- **Attempts**: Up to 3 attempts with delays `0 ms`, `750 ms`, `2,000 ms`.
- **Retry condition**: Retries on network timeout/error or HTTP `5xx`. Stops immediately on HTTP `2xx` or `4xx`.
- **Audit persistence**: Updates `transactions.webhook_sent_log` with `{ url, status, attempts, delivered, time }`.
- **Failure isolation**: Outbound merchant webhook failures are caught and logged (`merchant_webhook_dispatch_failed`) without failing the inbound Stripe webhook response (`200`), preventing Stripe from replaying already-settled events.

---

## 3. Verifying `x-xpay-signature`

### Node.js (Express)
```ts
import crypto from 'node:crypto';
import express from 'express';

const app = express();

app.post(
  '/webhooks/xpay',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    const sig = String(req.headers['x-xpay-signature'] ?? '');
    const rawBody = req.body.toString('utf8');
    const expected = crypto
      .createHmac('sha256', process.env.XPAY_WEBHOOK_SECRET!)
      .update(rawBody, 'utf8')
      .digest('hex');

    const a = Buffer.from(expected, 'utf8');
    const b = Buffer.from(sig, 'utf8');

    if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
      return res.status(401).json({ error: 'invalid_signature' });
    }

    const event = JSON.parse(rawBody);
    // Process idempotently using (event.transaction_id, event.event)
    return res.status(200).json({ received: true });
  }
);
```

### Python (FastAPI / Flask)
```python
import hmac
import hashlib

def verify_xpay_signature(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = hmac.new(secret.encode("utf-8"), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header or "")
```

---

## 4. Webhook Management API (Merchant JWT)

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/v1/webhooks` | List webhooks for merchant's stores (redacted; never includes `secret`) |
| `POST` | `/api/v1/webhooks` | Create webhook; returns `whsec_...` secret in response |
| `PUT` / `PATCH` | `/api/v1/webhooks/:id` | Update `url`, `events`, `status` (`active`, `paused`, `inactive`, `disabled`), or `storeId` |
| `POST` | `/api/v1/webhooks/:id/reveal` | Reveal current `whsec_...` (`Cache-Control: no-store`, logged) |
| `POST` | `/api/v1/webhooks/:id/rotate-secret` | Requires `{ "confirm": true }`; replaces secret immediately |
| `DELETE` | `/api/v1/webhooks/:id` | Delete webhook |
