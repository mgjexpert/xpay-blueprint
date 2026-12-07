# Support

If you need assistance with an XPay account, checkout payment, merchant onboarding, or technical integration, use the official channels below.

---

## 1. Official Support Channels

| Channel | Contact | Best For |
|---|---|---|
| **Support Portal** | `https://app.xpay.expert/support` | Overview of support options and direct links |
| **Email** | `contact@xpay.expert` | Account issues, onboarding, KYC follow-up, security reports, technical tickets |
| **Telegram (Manager)** | `@XPay_Manager` (`https://t.me/XPay_Manager`) | Direct merchant and onboarding coordination |
| **Telegram (Channel)** | `@XPay_Expert` (`https://t.me/XPay_Expert`) | Platform announcements and updates |
| **WhatsApp** | `+55 62 99288-7416` (`https://wa.me/5562992887416`) | Direct messaging |
| **Discord** | `https://discord.gg/UCf6zscQSw` | Developer and community support |
| **XpIA Assistant** | In-app widget at `https://app.xpay.expert` | Automated guidance (available when `XPIA_ENABLED=true` and configured on the deployment) |

---

## 2. What to Include in a Support Request

To help our team resolve your issue quickly, include:

- **Account email** (for merchant/account inquiries)
- **Store code** (e.g., `main` or your store identifier)
- **Transaction ID or Merchant Reference** (e.g., `ORD-12345` or Checkout `sessionId`)
- **Timestamp (UTC)** when the issue occurred
- **Environment**: Sandbox (`xp_test_`) or Live (`xp_live_`)
- **HTTP status code and error code** (if reporting an API error)

### What NEVER to Include

- Account passwords or temporary onboarding passwords
- Full API keys (`xp_test_...` / `xp_live_...`) — share only the non-sensitive `keyPrefix` if needed
- Stripe secret keys (`sk_test_...` / `sk_live_...`) or webhook signing secrets (`whsec_...`)
- Full credit/debit card numbers or CVV codes

---

## 3. Payer Disputes & Order Questions

If you are an end customer asking about a specific product, donation, delivery, or refund for a purchase made through XPay Checkout, contact the **merchant or organization** listed on the checkout page first with your payment reference. XPay operates the payment infrastructure on behalf of merchants.

---

## 4. Platform Status Check

Developers and merchants can verify live API availability at any time via the public health endpoint:

```bash
curl -sS https://api.xpay.expert/api/health
```

A healthy response returns HTTP `200` with `"status": "ONLINE"` and `"checks": { "database": { "status": "up" } }`.
