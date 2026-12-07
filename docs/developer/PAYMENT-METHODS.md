# Developer Payment Methods Reference

Technical reference for payment method codes, request normalization, validation rules, and provider action payloads across `xpay-backend` and `xpay-checkout`.

---

## 1. Recognized Payment Method Codes

Defined in `checkout.controller.ts` and `merchant.controller.ts`:

| Code | Label | Active on Verified Live Stripe Account? | Currency Constraints |
|---|---|---|---|
| `card` | Cartão / Card | **Yes** (`active`) | Multi-currency |
| `multibanco` | Multibanco | **Yes** (`active`) | `EUR` only |
| `mb_way` | MB WAY | **Yes** (`active`) | `EUR` only |
| `bizum` | Bizum | **Yes** (`active`) | `EUR` only (`50`–`500000` minor units) |
| `apple_pay` | Apple Pay | **Available** via Stripe Elements | Multi-currency |
| `google_pay` | Google Pay | **Available** via Stripe Elements | Multi-currency |
| `klarna` | Klarna | **Active** on PMC | Region-dependent |
| `pix` | PIX | **Active** on PMC | Regional |
| `bancontact`, `blik`, `ideal`, `eps`, `amazon_pay` | Recognized labels | Depends on Stripe PMC & Store `routingRules` | Region-dependent |

> **Gating Rule**: A method is exposed to Checkout **only** if mapped in `store.routingRules` to an active merchant `GatewayVault`. In `direct.controller.ts`, method strings are normalized to lowercase with underscores (e.g., `mbway` and `mb-way` normalize to `mb_way`).

---

## 2. Method-Specific Request & Action Contracts

### Card (`card`)
- **Checkout**: `POST /api/v1/checkout/initiate` with `{ "sessionId": "...", "paymentMethod": "card" }` returns `checkoutData: { clientSecret, providerTxId, publicKey }`. `xpay-checkout` mounts Stripe Elements using `publicKey` + `clientSecret` and confirms directly with Stripe.
- **S2S**: Creates a Stripe `PaymentIntent` with `metadata.xpay_transaction_id`, `metadata.merchant_reference`, and `metadata.xpay_method = "card"`.

### Multibanco (`multibanco`)
- **Stripe Payload**: `payment_method_data: { type: "multibanco", billing_details }`, `confirm: true`.
- **Expected `next_action`**: `next_action.multibanco_display_details` containing `entity`, `reference`, `expires_at`, and `hosted_voucher_url`.
- **S2S `action` Object**:
  ```json
  {
    "type": "multibanco_reference",
    "entidade": "12345",
    "referencia": "123456789",
    "montante": "25.00 EUR"
  }
  ```

### MB WAY (`mb_way`)
- **Phone Normalization**: Accepts `911111111`, `351911111111`, `00351911111111`, or `+351911111111`. Normalized to E.164 `+351\d{9}`.
- **Invalid Phone Error**: `400 INVALID_MBWAY_PHONE`.
- **Stripe Payload**: `payment_method_data: { type: "mb_way", billing_details: { phone, email, name } }`, `confirm: true`.
- **S2S `action` Object**: `{ "type": "bank_app", "message": "Pedido MB WAY enviado. Confirme na aplicação." }`.

### Bizum (`bizum`)
- **Currency Validation**: Must be `EUR` (`400 BIZUM_EUR_REQUIRED`).
- **Amount Validation**: Integer cents between `50` (€0.50) and `500000` (€5,000.00) (`400 BIZUM_AMOUNT_OUT_OF_RANGE`).
- **Phone Normalization**: Accepts `600000001`, `34600000001`, `0034600000001`, or `+34600000001`. Normalized to E.164 `+34\d{9}`. Invalid numbers return `400 INVALID_BIZUM_PHONE`.
- **Return URL**: Uses `metadata.return_url` or defaults to `${CHECKOUT_BASE_URL}/callback`.
- **S2S `action` Object**: `{ "type": "bank_app", "message": "...", "url": "<redirect_url_if_present>" }`.

---

## 3. Stripe API Version Note

`xpay-backend` instantiates the Stripe SDK (`stripe@^22.3.1`) with API version `2026-06-24.dahlia`. Because modern Stripe API versions manage available payment methods via dashboard-configured automatic Payment Method Configurations (PMC), generic PaymentIntent creation omits the deprecated `payment_method_types` array and uses `payment_method_data` when explicitly confirming method-specific flows (`multibanco`, `mb_way`, `bizum`).
