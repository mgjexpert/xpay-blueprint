# Account Security

XPay is engineered with defense-in-depth controls to protect user accounts, merchant configurations, and payment flows. This document describes both the protections built into XPay and the security practices every account holder must follow.

---

## 1. Platform Security Protections

| Area | Implemented Control |
|---|---|
| **Transport Encryption** | All public traffic to `app.xpay.expert`, `checkout.xpay.expert`, and `api.xpay.expert` is served over HTTPS/TLS. |
| **Password Storage** | Passwords are salted and hashed with **bcrypt** (never stored or logged in plaintext). Password hashes are stripped from all API responses. |
| **First-Login Rotation** | Administrator-provisioned accounts carry `mustChangePassword: true` to enforce immediate replacement of temporary passwords. |
| **Single-Use Reset Tokens** | Password recovery links expire after **30 minutes** and bind cryptographically to the current password hash fingerprint, preventing replay after a password change. |
| **Brute-Force & Abuse Protection** | Authentication and public API routes enforce rate limiting, returning `HTTP 429 Too Many Requests` when thresholds are exceeded. |
| **Tenant Isolation** | Every private API endpoint scopes queries strictly to the authenticated merchant ID. Merchants cannot read or modify another merchant's stores, wallets, API keys, webhooks, gateways, or transactions. |
| **Encrypted Provider Vault** | External gateway credentials stored in `gateway_vaults` are encrypted at rest with **AES-256-GCM** using a unique random IV per write and are never returned in API responses. |
| **Hashed API Keys** | Merchant API keys (`xp_test_` / `xp_live_`) are displayed only once on creation or rotation and stored solely as **SHA-256 hashes**. Re-revealing a key returns `HTTP 409`. |
| **Card Data Isolation** | Checkout card inputs are rendered via **Stripe Elements** (`@stripe/react-stripe-js`); raw PAN and CVV never touch XPay backend servers. |

---

## 2. Recommended User Security Practices

1. **Use a strong, unique password**: Choose at least 12–16 random characters managed in a reputable password manager. Never reuse passwords across services.
2. **Change temporary passwords immediately**: If your account was provisioned by XPay support, replace your initial password on first login.
3. **Never share credentials**: Do not send account passwords, API keys, or webhook secrets over email, chat, or issue trackers.
4. **Verify URLs before signing in**: Always confirm you are on `https://app.xpay.expert` (dashboard) or `https://checkout.xpay.expert` (checkout) before entering credentials or payment details.
5. **Sign out on shared devices**: Use the logout action whenever accessing XPay from a non-personal workstation.
6. **Rotate keys on suspected compromise**: If an API key or webhook signing secret may have been exposed, rotate it immediately in the Developer section of the dashboard — the previous secret is invalidated instantly.

---

## 3. Reporting a Security Concern

If you suspect unauthorized account access, a leaked API key, or a platform vulnerability:

1. Immediately rotate affected passwords, API keys, and webhook secrets.
2. Contact the XPay team through official channels listed in [Support](SUPPORT.md) (email `contact@xpay.expert`) with timestamps and affected resource IDs — **never include raw passwords or full API keys** in your support message.

---

## 4. Related Guides

- [Account Access](ACCOUNT-ACCESS.md)
- [Merchant Security Best Practices](../merchant/SECURITY-BEST-PRACTICES.md)
- [Support](SUPPORT.md)
