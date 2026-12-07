# Code Examples

Production-grounded integration snippets matching the exact `xpay-backend` (`/api/v1`) and `xpay-checkout` contracts.

> Replace `xp_test_YOUR_KEY` and `whsec_YOUR_SECRET` with values from your secret manager. Never hardcode real credentials in source code.

---

## 1. Node.js / TypeScript — Create Checkout Session

```ts
const XPAY_API_BASE = process.env.XPAY_API_BASE ?? 'https://api.xpay.expert/api/v1';
const XPAY_API_KEY = process.env.XPAY_API_KEY!;

interface CreateCheckoutResponse {
  success: boolean;
  data: {
    sessionId: string;
    checkoutUrl: string;
    storeCode: string;
    reference: string;
    expiresAt: string;
  };
}

export async function createXPayCheckout(orderId: string, amountCents: number, customerEmail: string) {
  const res = await fetch(`${XPAY_API_BASE}/checkout/session`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': XPAY_API_KEY
    },
    body: JSON.stringify({
      amount: amountCents,
      currency: 'EUR',
      reference: orderId,
      customerEmail,
      metadata: { orderId }
    })
  });

  if (!res.ok) {
    const err = await res.json().catch(() => ({}));
    throw new Error(err?.error?.message || err?.message || `XPay error ${res.status}`);
  }

  return (await res.json()) as CreateCheckoutResponse;
}
```

---

## 2. Node.js / Express — Verify Outbound XPay Webhook

```ts
import crypto from 'node:crypto';
import express from 'express';

const app = express();

app.post(
  '/api/webhooks/xpay',
  express.raw({ type: 'application/json', limit: '256kb' }),
  async (req, res) => {
    const signature = String(req.headers['x-xpay-signature'] ?? '');
    const rawBody = (req.body as Buffer).toString('utf8');

    const expected = crypto
      .createHmac('sha256', process.env.XPAY_WEBHOOK_SECRET!)
      .update(rawBody, 'utf8')
      .digest('hex');

    const a = Buffer.from(expected, 'utf8');
    const b = Buffer.from(signature, 'utf8');

    if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
      return res.status(401).json({ received: false, error: 'invalid_signature' });
    }

    const payload = JSON.parse(rawBody) as {
      event: string;
      transaction_id: string;
      reference: string;
      amount: number;
      currency: string;
      status: string;
      method: string;
      timestamp: string;
    };

    if (payload.event === 'payment_intent.succeeded' && payload.status === 'succeeded') {
      // Idempotently mark order payload.reference as paid in your database
    }

    return res.status(200).json({ received: true });
  }
);
```

---

## 3. Browser — Embedded Checkout Modal (`xpay.js`)

```html
<button id="pay-btn" type="button">Pay EUR 25.00</button>
<script src="https://checkout.xpay.expert/xpay.js"></script>
<script>
  document.getElementById("pay-btn").addEventListener("click", async () => {
    // 1. Call YOUR backend to create the session (never expose x-api-key in browser!)
    const resp = await fetch("/api/orders/checkout", { method: "POST" });
    const { sessionId } = await resp.json();

    // 2. Open the XPay modal
    window.XPay.open({
      sessionId,
      theme: "light",
      onSuccess: () => {
        window.location.href = "/thank-you";
      },
      onClose: (reason) => {
        console.log("Modal closed:", reason);
      }
    });
  });
</script>
```

---

## 4. Python — S2S Direct Charge (Multibanco) & Status Reconciliation

```python
import os
import requests

API_BASE = os.environ.get("XPAY_API_BASE", "https://api.xpay.expert/api/v1")
API_KEY = os.environ["XPAY_API_KEY"]

headers = {
    "Content-Type": "application/json",
    "x-api-key": API_KEY,
}

# 1. Initiate Multibanco payment (EUR 25.00 = 2500 cents)
charge_resp = requests.post(
    f"{API_BASE}/payments/charge",
    headers=headers,
    json={
        "amount": 2500,
        "currency": "EUR",
        "payment_method_types": ["multibanco"],
        "customer": {
            "name": "Maria Santos",
            "email": "maria@example.com",
        },
        "metadata": {
            "order_id": "ORD-2026-0099",
        },
    },
    timeout=15,
)
charge_resp.raise_for_status()
charge_data = charge_resp.json()
print("Transaction ID:", charge_data["transactionId"])
print("Action:", charge_data.get("action"))

# 2. Reconcile status later
tx_id = charge_data["transactionId"]
status_resp = requests.get(
    f"{API_BASE}/payments/transactions/{tx_id}",
    headers={"x-api-key": API_KEY},
    timeout=10,
)
status_resp.raise_for_status()
print("Current status:", status_resp.json()["data"]["status"])
```

---

## 5. cURL — Merchant Auth & Store Configuration

```bash
# 1. Sign in as merchant
TOKEN=$(curl -sS -X POST https://api.xpay.expert/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"merchant@example.com","password":"YOUR_PASSWORD"}' \
  | jq -r '.data.token')

# 2. List stores
curl -sS https://api.xpay.expert/api/v1/merchant/stores \
  -H "Authorization: Bearer $TOKEN" | jq

# 3. Create a Sandbox API Key for a store
curl -sS -X POST https://api.xpay.expert/api/v1/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"storeId":"<STORE_UUID>","name":"Staging Key","environment":"test"}' | jq
```
