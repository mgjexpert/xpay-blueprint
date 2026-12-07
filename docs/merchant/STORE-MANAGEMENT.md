# Store Management

In XPay, a **Store** represents an individual brand, website, church/organization portal, or sales channel belonging to a Merchant account. Each Store has its own unique `storeCode`, currency, checkout branding, payment-method `routingRules`, API keys, and webhooks.

---

## 1. Store Data Model

Each Store record (`stores` table) contains:

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Unique store identifier |
| `merchantId` | UUID | Owning merchant (enforced on all queries) |
| `storeCode` | String (unique) | Human-readable unique code (auto-generated on creation, e.g., `VIVACHURCH-...` or `main`) |
| `name` | String | Display name shown to customers on XPay Checkout (2–120 characters) |
| `domain` | String (optional) | Store website domain |
| `status` | String | Lifecycle state: `draft`, `active`, or `paused` (admin may also set `suspended` / `disabled`) |
| `currency` | String | 3-letter ISO 4217 currency code (default `EUR`) |
| `logoUrl` | String (optional) | Valid `http://` or `https://` URL for the checkout header logo |
| `theme` | String | Checkout theme preference: `light` (default) or `dark` |
| `routingRules` | JSON | Maps enabled payment method codes to active gateway vault providers, plus optional `_config` (`primaryColor`, `successUrl`) |

---

## 2. Creating a Store

**Endpoint**: `POST /api/v1/merchant/stores` (Bearer JWT required)

```json
{
  "name": "VivaChurch",
  "currency": "EUR",
  "domain": "https://example.org",
  "theme": "light",
  "primaryColor": "#10B981",
  "logoUrl": "https://example.org/logo.png",
  "successUrl": "https://example.org/thank-you",
  "webhookUrl": "https://example.org/webhooks/xpay"
}
```

### Creation Behavior
- New stores are always created with `status: "draft"`.
- A unique `storeCode` is automatically generated from the store name plus a random hex suffix.
- If `webhookUrl` is provided, XPay creates an active webhook subscription for the four core `payment_intent.*` events and returns the generated `webhookSecret` (`whsec_...`) in the `201 Created` response.
- **Draft stores cannot accept payments** until their gateway vault and `routingRules` are configured and their status is updated to `active`.

---

## 3. Configuring Routing Rules & Branding

**Endpoint**: `PUT /api/v1/merchant/stores/:id` (Bearer JWT required; ownership enforced)

```json
{
  "status": "active",
  "theme": "light",
  "routingRules": {
    "card": "stripe_platform",
    "multibanco": "stripe_platform",
    "mb_way": "stripe_platform",
    "_config": {
      "primaryColor": "#10B981",
      "successUrl": "https://example.org/thank-you"
    }
  }
}
```

### Validation Rules Enforced by the Backend
1. **Strict Ownership**: Only the merchant owning `:id` can update the store (cross-merchant requests return `404`).
2. **Whitelisted Fields**: Only `name`, `status`, `domain`, `theme`, `logoUrl`, and `routingRules` are writable.
3. **Known Method Codes**: Every non-`_config` key in `routingRules` must be a recognized method code (`card`, `multibanco`, `mb_way`, `bizum`, etc.). Unknown keys return `400 UNKNOWN_METHOD`.
4. **Active Vault Verification**: Every provider string mapped in `routingRules` MUST match an active `GatewayVault` (`isActive = true`) owned by the merchant. Mapping an unconfigured or inactive provider returns `400 PROVIDER_NOT_ACTIVE`.
5. **Checkout Gating**: When `GET /api/v1/checkout/session/:sessionId` loads a session, XPay exposes **only** the payment method keys configured in `routingRules`. Never add a method to `routingRules` unless it is also active and verified on the underlying provider account.

---

## 4. Listing & Inspecting Stores

- `GET /api/v1/merchant/stores` — Lists all stores owned by the authenticated merchant, including configured `paymentMethods`, `routingConfigured`, `webhookUrl`, `primaryColor`, and `successUrl`.
- `GET /api/v1/merchant/stores/:id` — Returns full store detail including associated `apiKeys` (metadata only, never full keys), `webhooks` (without secrets), and `gatewayVaults` (redacted, never credentials).

---

## 5. Pausing or Deactivating a Store

To temporarily stop accepting new payments on a store without deleting its history:

1. Update the store via `PUT /api/v1/merchant/stores/:id` with `{ "status": "paused" }`.
2. Both `POST /api/v1/checkout/session`, `POST /api/v1/payments/charge`, and `executePayment` reject requests for stores whose status is not `active`.

---

## 6. Related Guides

- [Payment Methods](PAYMENT-METHODS.md)
- [API Keys](API-KEYS.md)
- [Checkout Integration](CHECKOUT-INTEGRATION.md)
