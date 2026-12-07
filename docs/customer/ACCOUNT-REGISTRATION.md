# Account Registration

This guide explains how accounts are created on XPay (`https://app.xpay.expert`), both via self-service registration and via administrator-assisted onboarding.

---

## 1. Self-Service Registration

You can create a new merchant account directly from the XPay web application (`https://app.xpay.expert`).

### Required Information

The registration endpoint (`POST /api/v1/auth/register`) requires:

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Full name of the account holder or primary contact |
| `email` | Yes | Unique email address used for sign-in and password recovery |
| `password` | Yes | Account password (minimum 8 characters recommended; hashed with bcrypt before storage) |
| `companyName` | Optional | Business or organization name |

### What Happens Upon Registration

When your registration succeeds (`HTTP 201 Created`), XPay automatically performs the following inside a single database transaction:

1. **Creates your Merchant record** with a bcrypt-hashed password (plaintext passwords are never stored).
2. **Assigns standard merchant permissions** (`role: "MERCHANT"`, `tier: "TIER_C_STANDARD"`).
3. **Creates a default EUR fiat wallet** (`Conta Principal (EUR)`) with an initial balance of `0.00`.
4. **Issues a signed 24-hour JWT session token** so you can enter the dashboard immediately.

> **Important**: Creating an account does **not** automatically enable live payment processing. You must create and configure a store, connect valid provider credentials (or complete platform onboarding), and satisfy KYC/compliance review before accepting live payments. See [Merchant Onboarding](../merchant/MERCHANT-ONBOARDING.md) and [Live Activation](../merchant/LIVE-ACTIVATION.md).

---

## 2. Administrator-Provisioned Accounts

For managed or pilot merchants (for example, organizational onboarding), an XPay platform administrator may provision your account directly:

1. Your account is created with a cryptographically generated **temporary password** delivered securely outside public channels.
2. Your account is flagged with `mustChangePassword: true`.
3. On your first sign-in at `https://app.xpay.expert`, you are prompted to replace the temporary password immediately using the password change flow (`POST /api/v1/auth/change-password`).
4. Once changed, `mustChangePassword` is cleared and normal dashboard access proceeds.

---

## 3. Common Registration Errors

| HTTP Status | Error Code | Cause & Resolution |
|---|---|---|
| `400` | `BAD_REQUEST` | Missing `email`, `password`, or `name`. Complete all required fields. |
| `400` | `CONFLICT` | An account with this email address already exists. Sign in or use [Password Recovery](ACCOUNT-ACCESS.md#3-password-recovery). |
| `429` | `RATE_LIMIT_EXCEEDED` | Too many registration attempts from your IP address. Wait for the rate-limit window to reset and try again. |

---

## 4. Related Guides

- [Account Access](ACCOUNT-ACCESS.md)
- [Account Security](ACCOUNT-SECURITY.md)
- [Merchant Onboarding](../merchant/MERCHANT-ONBOARDING.md)
