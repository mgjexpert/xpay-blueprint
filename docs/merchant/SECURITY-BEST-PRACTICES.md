# Merchant Security Best Practices

Protecting your integration, API keys, and webhook receivers is a shared responsibility between XPay and your engineering/operations team. Follow these mandatory practices in every environment.

---

## 1. Credential & Secret Management

- **Keep API keys strictly server-side**: Never place `xp_test_` or `xp_live_` keys in frontend JavaScript, HTML, mobile app binaries, or public repositories.
- **Store secrets in a secret manager**: Use environment variables injected by your hosting platform or a dedicated secret vault (never hardcode keys in source code).
- **Rotate keys proactively**: Use `POST /api/v1/api-keys/:id/rotate` and `POST /api/v1/webhooks/:id/rotate-secret` (with `{ "confirm": true }`) immediately upon personnel changes or suspected exposure.
- **Protect account credentials**: Enforce strong unique passwords for every merchant login and immediately change any temporary onboarding password (`mustChangePassword: true`).

---

## 2. Webhook Verification & Fulfillment Integrity

- **Always verify `x-xpay-signature`**: Compute `HMAC-SHA256(webhook_secret, raw_body)` on the **exact raw request bytes** before parsing JSON, and compare using a constant-time equality check (`crypto.timingSafeEqual`).
- **Never trust client redirects alone**: A customer reaching `successUrl` or receiving an embedded `onSuccess` callback does **not** replace server-side confirmation. Always fulfill orders only after receiving a verified `payment_intent.succeeded` webhook or confirming `status === "succeeded"` via `GET /api/v1/payments/transactions/:id`.
- **Use HTTPS exclusively**: Register only `https://` URLs with valid TLS certificates for `webhookUrl` and `successUrl`.
- **Make handlers idempotent**: Deduplicate by `(transaction_id, event)` so duplicate deliveries never ship an order twice.

---

## 3. Payment & Checkout Security

- **Use XPay Checkout (Stripe Elements)**: Avoid handling raw card numbers (PAN) or CVV on your own servers. Let XPay Hosted or Embedded Checkout collect payment details directly via Stripe Elements.
- **Server-side amount calculation**: Always compute `amount` (in integer cents) and `currency` on your backend from authoritative product/order prices — never accept a client-supplied price blindly from the browser.
- **Unique order references**: Generate a unique, deterministic `reference` per order (e.g., `ORD-2026-0001`) so XPay's idempotency protections prevent duplicate charges on retries.
- **Validate embed postMessage origins**: If building custom iframe integrations, strictly verify `event.origin === "https://checkout.xpay.expert"`.

---

## 4. Operational Hygiene

- **Separate Sandbox and Production**: Use separate stores or clearly separated `xp_test_` and `xp_live_` keys across staging and production deployments.
- **Monitor `webhookSentLog` and failed transactions**: Periodically audit failed deliveries and unusual decline spikes in the Merchant Dashboard.
- **Least privilege**: Restrict dashboard access to authorized team members and never share a single admin password across personal devices.

---

## 5. Related Guides

- [Account Security](../customer/ACCOUNT-SECURITY.md)
- [API Keys](API-KEYS.md)
- [Webhook Configuration](WEBHOOK-CONFIGURATION.md)
