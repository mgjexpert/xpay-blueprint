# Checkout Integration

XPay offers two low-friction checkout integration modes backed by `https://checkout.xpay.expert`: **Hosted Checkout (Redirect / Payment Link)** and **Embedded Checkout (Modal SDK)**. Both modes keep sensitive card entry inside Stripe Elements so raw card data never touches your servers or XPay servers.

---

## 1. Step 1: Create a Checkout Session (Server-Side)

From your backend server, call `POST https://api.xpay.expert/api/v1/checkout/session` authenticated with your Store API key (`x-api-key` or `Authorization: Bearer`):

```bash
curl -X POST https://api.xpay.expert/api/v1/checkout/session \
  -H "Content-Type: application/json" \
  -H "x-api-key: xp_test_YOUR_KEY" \
  -d '{
    "amount": 2500,
    "currency": "EUR",
    "reference": "ORD-2026-0001",
    "customerEmail": "customer@example.com",
    "metadata": {
      "orderId": "ORD-2026-0001",
      "customerName": "Maria Silva"
    }
  }'
```

> **Unit Contract & Validation**: `amount` is passed in **minor units (integer cents)** and must be at least `50` (`EUR 0.50`) — `2500` equals `EUR 25.00`. `currency` must be a 3-letter ISO 4217 code. Optionally pass an `Idempotency-Key` header so retries reuse the same pending unexpired session (`200 OK` with `"idempotent": true`).

### Response (`201 Created`)

```json
{
  "success": true,
  "data": {
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "checkoutUrl": "https://checkout.xpay.expert/pay/550e8400-e29b-41d4-a716-446655440000",
    "storeCode": "vivachurch",
    "reference": "ORD-2026-0001",
    "expiresAt": "2026-12-07T04:30:00.000Z",
    "paymentMethods": [
      { "code": "card", "label": "Cartão", "provider": "stripe_platform" },
      { "code": "mb_way", "label": "MB WAY", "provider": "stripe_platform" },
      { "code": "multibanco", "label": "Multibanco", "provider": "stripe_platform" },
      { "code": "bizum", "label": "Bizum", "provider": "stripe_platform" }
    ]
  }
}
```

Sessions remain valid for **30 minutes** (`expiresAt`). Multibanco vouchers (`entity`, `reference`, `expiresAt`, `hostedVoucherUrl`) also recover cleanly on page reload.

---

## 2. Option A: Hosted Checkout (Redirect or Payment Link)

Redirect your customer's browser directly to `data.checkoutUrl`:

```
https://checkout.xpay.expert/pay/{sessionId}
```

- Displays your Store name, optional `logoUrl`, theme (`light`/`dark`), accent color (`primaryColor`), amount, currency, and **only** the active payment methods configured in your store's `routingRules`.
- When payment succeeds, if your store has a `successUrl` configured in `routingRules._config.successUrl` (or `returnUrl` in session metadata), the checkout guides the customer back to your confirmation page.
- **Never rely on the browser redirect alone** to fulfill orders — always confirm final status via [Webhooks](WEBHOOK-CONFIGURATION.md) or server-side reconciliation.

---

## 3. Option B: Embedded Checkout Modal (`xpay.js`)

To open XPay Checkout in a responsive modal overlay without leaving your website:

1. Include the XPay embed script hosted on `checkout.xpay.expert`:

```html
<script src="https://checkout.xpay.expert/xpay.js"></script>
```

2. After creating the `sessionId` on your server, call `window.XPay.open(...)`:

```javascript
window.XPay.open({
  sessionId: "550e8400-e29b-41d4-a716-446655440000",
  theme: "light", // optional: "light" | "dark"
  title: "VivaChurch Checkout",
  closeOnBackdrop: true,
  onSuccess: function () {
    // Payment confirmed in checkout UI — verify via webhook/backend before fulfilling
    window.location.href = "/order/confirmed";
  },
  onClose: function (reason) {
    // reason: "CLOSED" | "CANCELLED" | "REPLACED"
    console.log("Checkout closed:", reason);
  }
});
```

### How the Embedded SDK Communicates
- Loads `https://checkout.xpay.expert/embed/{sessionId}?parent_origin=<origin>` inside a sandboxed iframe with `allow="payment *"`.
- Listens strictly for `postMessage` events originating from `https://checkout.xpay.expert` with `type: "XPAY_STATUS"` (and backward-compatible `XPAYMENTS_STATUS`) and status `SUCCESS`, `CLOSED`, or `CANCELLED`.

---

## 4. Customizing Checkout Appearance

Configure store-level branding via `PUT /api/v1/merchant/stores/:id`:
- `logoUrl` — HTTPS URL to your logo
- `theme` — `light` or `dark`
- `routingRules._config.primaryColor` — 6-digit hex color (e.g., `#10B981`)
- `routingRules._config.successUrl` — HTTPS post-payment return URL

---

## 5. Related Guides

- [Webhook Configuration](WEBHOOK-CONFIGURATION.md)
- [Payment Methods](PAYMENT-METHODS.md)
- [Developer Quickstart](../developer/QUICKSTART.md)
