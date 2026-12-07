# Payment Flow

XPay supports two end-to-end payment flows: **Hosted / Embedded Checkout** and **Server-to-Server (S2S) Direct Charge**. In both flows, final financial settlement and wallet crediting are driven exclusively by cryptographically verified provider webhooks.

---

## 1. Hosted & Embedded Checkout Flow

```mermaid
sequenceDiagram
    participant M as Merchant Server
    participant API as XPay API (api.xpay.expert)
    participant CHK as XPay Checkout (checkout.xpay.expert)
    participant C as Customer Browser
    participant S as Stripe API

    M->>API: POST /api/v1/checkout/session (x-api-key, amount in cents, reference)
    API-->>M: 201 { sessionId, checkoutUrl, expiresAt }
    M->>C: Redirect to checkoutUrl (or XPay.open({ sessionId }))
    C->>CHK: GET /pay/{sessionId} (or /embed/{sessionId})
    CHK->>API: GET /api/v1/checkout/session/{sessionId}
    API-->>CHK: Session amount, branding, enabled routingRules paymentMethods
    C->>CHK: Select payment method & submit
    CHK->>API: POST /api/v1/checkout/initiate { sessionId, paymentMethod, customer }
    API->>S: paymentIntents.create(amount, currency, metadata.xpay_transaction_id)
    S-->>API: PaymentIntent (client_secret / next_action)
    API-->>CHK: { transactionId, gateway: "STRIPE", checkoutData }
    C->>S: Confirm via Stripe Elements (Card/3DS) or complete MB WAY/Multibanco/Bizum
    S->>API: POST /api/v1/payments/webhooks/stripe (signed payment_intent.succeeded)
    API->>API: Atomic DB tx: transaction=succeeded, session=succeeded, credit Wallet + WalletMovement
    API->>M: POST merchant webhook (x-xpay-signature HMAC-SHA256)
    CHK->>API: Poll GET /api/v1/checkout/session/{sessionId} -> status: succeeded
    CHK-->>C: Show payment receipt / return to successUrl
```

### Key Characteristics
- Checkout sessions expire after **30 minutes** (`expiresAt`). Calling `/checkout/initiate` on an expired session marks it `expired` and returns `HTTP 410`.
- Re-initiating a session that already has `status === 'succeeded'` returns `HTTP 409`.
- Card numbers never pass through `api.xpay.expert` — Stripe Elements collects and confirms the card directly with Stripe using `checkoutData.clientSecret` and `checkoutData.publicKey`.

---

## 2. Server-to-Server (S2S) Direct Charge Flow

For programmatic local-method initiation (`multibanco`, `mb_way`, `bizum`, or `card` intent creation), call `POST /api/v1/payments/charge`:

```json
{
  "amount": 2500,
  "currency": "EUR",
  "payment_method_types": ["multibanco"],
  "customer": {
    "name": "João Ferreira",
    "email": "joao@example.com"
  },
  "metadata": {
    "order_id": "ORD-2026-042"
  }
}
```

### Synchronous Response Shapes
- **Multibanco (`requires_action`)**: Returns `action: { type: "multibanco_reference", entidade, referencia, montante }`.
- **MB WAY (`requires_action`)**: Returns `action: { type: "bank_app", message }`.
- **Bizum (`requires_action`)**: Returns `action: { type: "bank_app", message, url? }`.
- **Immediate Decline (`402 Payment Required`)**: Persists `status: "failed"` and returns normalized `error.code` and `error.declineCode`.

---

## 3. Financial State Convergence (Webhook Authority)

1. `stripe.webhook.ts` verifies `stripe-signature` against configured secrets using raw bytes.
2. Reads `paymentIntent.metadata.xpay_transaction_id` to locate the XPay `Transaction`.
3. Executes an atomic Prisma transaction (`prisma.$transaction`):
   - Claims the transaction via `updateMany({ where: { id, status: { not: 'succeeded' } }, data: { status: 'succeeded', ... } })`.
   - Updates matching `checkout_sessions` to `succeeded`.
   - Only if `claim.count === 1`: upserts the merchant's currency `Wallet` and creates one `WalletMovement` (`type: "payment"`, `direction: "in"`, `status: "pendente"`).
4. Dispatches the signed outbound merchant webhook (`dispatchMerchantWebhook`) and logs the delivery attempt in `transaction.webhookSentLog`.

---

## 4. Related References

- [Payment Methods](PAYMENT-METHODS.md)
- [Webhooks](WEBHOOKS.md)
- [Idempotency](IDEMPOTENCY.md)
