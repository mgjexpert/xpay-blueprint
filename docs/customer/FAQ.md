# Frequently Asked Questions (FAQ)

Answers to common questions from payers and XPay account holders. All answers reflect the verified current implementation of XPay.

---

## General

### What is XPay?
XPay (`xpay.expert`) is a payment orchestration platform that provides a unified API, merchant dashboard (`app.xpay.expert`), and hosted/embedded checkout (`checkout.xpay.expert`) connected to payment providers (starting with Stripe).

### Does XPay store my credit or debit card number?
No. On XPay Checkout, card details are entered directly into Stripe Elements in your browser and transmitted directly to Stripe. Raw card numbers and CVV codes are never sent to or stored on XPay servers.

---

## Payments & Checkout

### Which payment methods are available at checkout?
Checkout only displays payment methods that are **both** active on the underlying provider account **and** explicitly enabled in the merchant store's `routingRules`. Depending on the store's configuration and currency (EUR), this can include **Card** (Visa/Mastercard/Amex, plus Apple Pay / Google Pay where supported by the browser/device), **Multibanco**, **MB WAY**, and **Bizum**.

### How do I pay with a Multibanco reference?
When a store has Multibanco enabled and you select it at checkout, XPay requests a Multibanco voucher from Stripe and displays:
- **Entity (Entidade)**
- **Reference (Referência)**
- **Amount (Montante)**
- **Expiration / Voucher details**

You can complete the payment via any Portuguese Multibanco ATM or online banking app. Once confirmed by the banking network and Stripe webhook, the payment status updates automatically.

### Why did my checkout link say "Session expired"?
Checkout sessions expire **30 minutes** after creation (`expiresAt`). Request a fresh payment link or restart checkout on the merchant's website.

### My payment failed — was I charged?
If a payment shows `failed` or `canceled`, the provider declined or did not complete the charge. You can retry with another payment method or contact the merchant with the order reference shown on the checkout screen.

---

## Accounts & Access

### I forgot my password. How do I reset it?
Select **Forgot password** on `https://app.xpay.expert` and enter your registered email. If an active account matches, you will receive a password reset link valid for **30 minutes**. See [Account Access](ACCOUNT-ACCESS.md).

### Why am I asked to change my password on first login?
Accounts provisioned by an XPay administrator are issued with a random temporary password and flagged with `mustChangePassword: true`. You must set a private password of your own before accessing the dashboard.

### Can I view an API key again after creating it?
No. For security, XPay stores only a **SHA-256 hash** of your API key. The full key is shown once at creation or rotation. If you lose a key, rotate it or generate a new one in the dashboard. See [API Keys](../merchant/API-KEYS.md).

---

## Commercial Terms & Settlement

### Where can I find pricing, transaction fees, or settlement schedules?
Commercial pricing, contractual fee schedules, and payout/settlement timelines are governed by your merchant agreement and provider onboarding terms — they are not fixed in public technical documentation. Contact [Support](SUPPORT.md) for commercial inquiries.

---

## Still Need Help?

Visit [Support](SUPPORT.md) for official contact channels.
