# Payment Methods

This guide documents every payment method supported by XPay's orchestration architecture, its exact technical requirements, and its verified live availability on the configured Stripe provider account.

---

## 1. Verified Live Provider Capability Matrix (Stripe)

A read-only capability query against the live Stripe account connected to XPay (`GB` account, default currency `GBP`, `charges_enabled: true`, `payouts_enabled: true`, `details_submitted: true`) verified the following status on the active default Payment Method Configuration (PMC):

| Method Code | Display Name | Stripe Live PMC Status | Currency | Notes & Technical Requirements |
|---|---|---|---|---|
| `card` | Card (Visa, Mastercard, Amex) | **Active** (`available: true`) | Multi-currency (EUR, GBP, USD, etc.) | Collected via Stripe Elements in XPay Checkout; supports 3D Secure (SCA) where required by issuer |
| `multibanco` | Multibanco | **Active** (`available: true`) | `EUR` only | Generates Entity (`Entidade`), Reference (`Referência`), amount, and voucher expiry via Stripe `next_action.multibanco_display_details`; asynchronous settlement via Stripe webhook |
| `mb_way` | MB WAY | **Active** (`available: true`) | `EUR` only | Portuguese mobile payment; requires a valid Portuguese phone number (`+351` + 9 digits) and confirmation in the MB WAY app within the provider timeout window |
| `bizum` | Bizum | **Active** (`available: true`) | `EUR` only | Spanish instant mobile payment; requires a valid Spanish phone number (`+34` + 9 digits), amount between `EUR 0.50` (`50` cents) and `EUR 5,000.00` (`500000` cents), and `return_url` |
| `apple_pay` / `google_pay` | Apple Pay / Google Pay | **Available** (`display_preference: on`) | Multi-currency | Surfaced through Stripe Payment Element / Express Checkout when device, browser, and domain verification requirements are met |
| `klarna` | Klarna | **Active** (`available: true`) | Region-dependent | Available on Stripe PMC; requires explicit store enablement and checkout verification before activation |
| `pix` | PIX | **Active** on PMC | `BRL` / Stripe regional eligibility | Available only where enabled for the store's currency and provider rules |
| `sepa_debit` | SEPA Direct Debit | **Inactive** (`available: false`) | `EUR` | Not active on the current Stripe account configuration |

---

## 2. How Store-Level Method Gating Works

A payment method appears on a store's XPay Checkout **only** when **both** conditions are satisfied:

1. The method is **active and operational** on the connected Stripe account / provider vault.
2. The method code is explicitly mapped in the store's `routingRules` JSON (e.g., `{ "card": "stripe_platform", "multibanco": "stripe_platform" }`).

If a method is not present in `routingRules`, `GET /api/v1/checkout/session/:sessionId` omits it and the checkout UI will **not** render that tab. This guarantees customers are never shown an unavailable or misconfigured payment option.

---

## 3. Method-Specific Behavior

### Card (`card`)
- **Flow**: Customer selects Card -> XPay creates a Stripe `PaymentIntent` -> XPay Checkout renders Stripe Elements -> customer confirms payment (including 3DS challenge if triggered) -> Stripe sends `payment_intent.succeeded` or `payment_intent.payment_failed` webhook -> XPay updates transaction, checkout session, wallet, and merchant webhook.

### Multibanco (`multibanco`)
- **Currency**: `EUR` only.
- **Flow**: Asynchronous voucher flow. Upon confirmation, Stripe returns `status: "requires_action"` with `multibanco_display_details` (`entity`, `reference`, `expires_at`, `hosted_voucher_url`). XPay Checkout displays the Entity, Reference, Amount, copy buttons, and voucher link. The transaction remains `pending` until the customer completes the payment at an ATM or online bank and Stripe emits `payment_intent.succeeded`.

### MB WAY (`mb_way`)
- **Currency**: `EUR` only.
- **Phone Validation**: Accepts `911111111`, `351911111111`, `00351911111111`, or `+351911111111` (normalized to `+351XXXXXXXXX`). Invalid numbers return `400 INVALID_MBWAY_PHONE`.
- **Flow**: Sends a push notification to the customer's MB WAY app (`status: "requires_action"`). Customer approves inside the app; final settlement arrives asynchronously via Stripe webhook.

### Bizum (`bizum`)
- **Currency**: `EUR` only (`400 BIZUM_EUR_REQUIRED` otherwise).
- **Amount Limits**: Enforced between `50` cents (€0.50) and `500000` cents (€5,000.00) (`400 BIZUM_AMOUNT_OUT_OF_RANGE` outside bounds).
- **Phone Validation**: Accepts `600000001`, `34600000001`, `0034600000001`, or `+34600000001` (normalized to `+34XXXXXXXXX`). Invalid numbers return `400 INVALID_BIZUM_PHONE`.
- **Flow**: Requires `return_url` and customer confirmation via banking app / redirect URL.

---

## 4. Sandbox vs. Live Method Verification

Always verify each newly enabled method in **Sandbox** first before enabling it on a live store. Remember that live webhook confirmation (`STRIPE_WEBHOOK_SECRET` configured on the backend) is required before asynchronous methods (`multibanco`, `mb_way`, `bizum`) can automatically transition transactions to `succeeded`.

---

## 5. Related Guides

- [Store Management](STORE-MANAGEMENT.md)
- [Checkout Integration](CHECKOUT-INTEGRATION.md)
- [Developer Payment Methods Reference](../developer/PAYMENT-METHODS.md)
