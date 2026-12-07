# Idempotency

Financial operations must remain safe under network timeouts, double-clicks, client retries, and duplicate provider webhooks. This document explains every idempotency layer currently implemented in XPay and how integrators should build against it.

---

## 1. HTTP `Idempotency-Key` Header & Reference Uniqueness

- **Checkout Session Creation (`POST /api/v1/checkout/session`)**: Accepts an optional `Idempotency-Key` header. If a pending/processing unexpired session already exists for `(storeId, resolvedReference)`, XPay returns `200 OK` with `"idempotent": true` and the existing session details instead of creating a duplicate session.
- **Checkout Initiation (`POST /api/v1/checkout/initiate`)**: Accepts `Idempotency-Key` and forwards it to the payment engine (`executePayment`).
- **Transaction Reference Uniqueness (`transactions.reference`)**: Carries a PostgreSQL `@unique` constraint. Always pass a deterministic, order-scoped `reference` (or `metadata.order_id`).
- **Already-Paid Guard**:
  - In `POST /api/v1/payments/charge`: if a transaction with the same `(merchantId, reference)` already has `status === 'succeeded'`, the API returns `HTTP 409 TRANSACTION_ALREADY_PAID`.
  - In `POST /api/v1/checkout/initiate`: if `checkoutSession.status === 'succeeded'`, the API returns `HTTP 409 ALREADY_PAID`.
  - In `payment.service.ts`: if an existing transaction for `(merchantId, merchantReference)` already has a `providerId`, XPay retrieves the existing Stripe `PaymentIntent` rather than creating a second one.

---

## 2. Provider-Side Stripe Idempotency Keys

Both payment paths pass deterministic Stripe `idempotencyKey` options to `stripe.paymentIntents.create(...)`:

- **Checkout flow (`payment.service.ts`)**: Uses the caller's `Idempotency-Key` header when provided, or defaults to `xpay_pi_${transaction.id}_${normalizedMethod}`.
- **S2S direct charge (`direct.controller.ts`)**: Computes `['xpay', store.id, merchantReference, rawMethod].join(':').slice(0, 255)`.

This guarantees that concurrent or retried calls to Stripe for the same payment return the exact same `PaymentIntent` without creating duplicate charges at Stripe.

---

## 3. Atomic Webhook Financial Claim

Stripe may deliver the same `payment_intent.succeeded` event multiple times. In `stripe.webhook.ts`, XPay protects financial state with an atomic conditional update inside `prisma.$transaction`:

```ts
const claim = await tx.transaction.updateMany({
  where: {
    id: transactionId,
    status: { not: 'succeeded' }
  },
  data: {
    status: 'succeeded',
    providerId: paymentIntent.id,
    fee: totalFee,
    rawResponse: safeResponse
  }
});
```

- Only the first execution achieves `claim.count === 1` and proceeds to increment `wallets.balance` and insert a single `wallet_movements` row.
- Any subsequent duplicate `payment_intent.succeeded` event observes `claim.count === 0`, sets `financialProcessingDone: false`, and leaves the wallet and ledger completely untouched.
- Similarly, late `payment_intent.payment_failed` or `payment_intent.canceled` events also filter `status: { not: 'succeeded' }`, preventing out-of-order events from downgrading a paid transaction.

---

## 4. Checkout UI Double-Submit Protection

In `xpay-checkout`, `/pay/[sessionId]`, `/embed/[sessionId]`, `CardPayment.tsx`, and `PhonePayment.tsx` enforce synchronous `inFlightRef` submission locks so rapid double-clicks cannot trigger concurrent payment calls, and attach deterministic `Idempotency-Key` headers (`xpay_chk_<sessionId>_<method>_a<attempt>`) forwarded through `api-client.ts` and `/api/checkout/initiate`.

---

## 5. Integrator Responsibilities

1. **Generate stable order references** (e.g., `ORD-<orderId>`) before calling XPay, rather than generating a new timestamp on every retry.
2. **Deduplicate outbound XPay webhooks** by `(transaction_id, event)` in your own database using a unique constraint or idempotency table.
3. **Never retry on `HTTP 409` or `HTTP 400`** — treat `409 TRANSACTION_ALREADY_PAID` as a signal to reconcile the existing transaction via `GET /api/v1/payments/transactions/:id`.
