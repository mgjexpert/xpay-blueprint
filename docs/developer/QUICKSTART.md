# Developer Quickstart

Integrate XPay in minutes using the verified REST API at `https://api.xpay.expert/api/v1` and Hosted/Embedded Checkout at `https://checkout.xpay.expert`.

---

## 1. Prerequisites

- An active XPay Merchant account (`https://app.xpay.expert`)
- An active Store (`status: "active"`) with at least one verified payment method in `routingRules` and an active Stripe `GatewayVault`
- A Store-scoped API key (`xp_test_...` for Sandbox, `xp_live_...` for Live)

---

## 2. Step 1 — Verify API Health

```bash
curl -sS https://api.xpay.expert/api/health
```

Expected (`200 OK`):

```json
{
  "success": true,
  "version": "3.1.0",
  "engine": "XPAY",
  "status": "ONLINE",
  "checks": {
    "database": {
      "status": "up",
      "latencyMs": 12
    }
  },
  "uptimeSeconds": 1024
}
```

---

## 3. Step 2 — Create a Checkout Session (Server-Side)

Amounts are always integer **minor units (cents)** — e.g., `1500` = `15.00 EUR`.

```bash
curl -sS -X POST https://api.xpay.expert/api/v1/checkout/session \
  -H "Content-Type: application/json" \
  -H "x-api-key: xp_test_YOUR_STORE_KEY" \
  -d '{
    "amount": 1500,
    "currency": "EUR",
    "reference": "ORDER-1001",
    "customerEmail": "buyer@example.com",
    "metadata": {
      "customerName": "Ana Costa"
    }
  }'
```

Response (`201 Created`):

```json
{
  "success": true,
  "data": {
    "sessionId": "8f14e45f-ea9a-4c32-8c9d-0e4d6c4b3a11",
    "checkoutUrl": "https://checkout.xpay.expert/pay/8f14e45f-ea9a-4c32-8c9d-0e4d6c4b3a11",
    "storeCode": "MAIN",
    "reference": "ORDER-1001",
    "expiresAt": "2026-12-07T04:45:00.000Z"
  }
}
```

---

## 4. Step 3 — Redirect or Embed Checkout

- **Hosted Redirect**: Send the browser to `data.checkoutUrl`.
- **Embedded Modal**: Load `https://checkout.xpay.expert/xpay.js` and call:

```html
<script src="https://checkout.xpay.expert/xpay.js"></script>
<script>
  window.XPay.open({
    sessionId: "8f14e45f-ea9a-4c32-8c9d-0e4d6c4b3a11",
    onSuccess: function () { console.log("Payment completed in UI"); },
    onClose: function (reason) { console.log("Closed:", reason); }
  });
</script>
```

---

## 5. Step 4 — Receive & Verify Webhooks

Register an HTTPS webhook endpoint in the dashboard or via `POST /api/v1/webhooks`. When Stripe confirms the payment, XPay sends an HMAC-SHA256-signed `POST` to your URL:

```js
import crypto from "node:crypto";

export function verifyXPaySignature(rawBody, signatureHeader, webhookSecret) {
  const expected = crypto
    .createHmac("sha256", webhookSecret)
    .update(rawBody, "utf8")
    .digest("hex");

  const a = Buffer.from(expected, "utf8");
  const b = Buffer.from(String(signatureHeader || ""), "utf8");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

---

## 6. Step 5 — Reconcile Server-Side (Optional)

Query any transaction belonging to your Store using your Store API key:

```bash
curl -sS https://api.xpay.expert/api/v1/payments/transactions/<transactionId> \
  -H "x-api-key: xp_test_YOUR_STORE_KEY"
```

---

## 7. Next Steps

- [API Overview](API-OVERVIEW.md) — Full endpoint map and response conventions
- [Authentication](AUTHENTICATION.md) — JWT vs. Store API keys
- [Payment Flow](PAYMENT-FLOW.md) — Checkout vs. S2S Direct Charge lifecycles
- [Code Examples](CODE-EXAMPLES.md) — Node.js, TypeScript, Python, and cURL examples
