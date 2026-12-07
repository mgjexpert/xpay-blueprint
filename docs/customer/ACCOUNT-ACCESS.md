# Account Access

This guide covers signing in to XPay, managing active sessions, changing passwords, and recovering access if you forget your password.

---

## 1. Signing In

1. Navigate to `https://app.xpay.expert` and select **Sign In**.
2. Enter your registered **email address** and **password**.
3. The application submits your credentials over HTTPS to `POST /api/v1/auth/login`.
4. Upon successful verification:
   - XPay issues a **JWT Bearer token** valid for **24 hours**.
   - Your profile metadata (`id`, `name`, `email`, `role`, `tier`, `status`, `kycStatus`, `mustChangePassword`) is loaded.
   - Standard merchants enter the Merchant Dashboard.
   - Platform administrators (`role: "ADMIN"`, `tier: "TIER_A_PLATFORM"`) can also access the Admin Console at `https://app.xpay.expert/admin`.

### First Login with a Provisioned Account

If your account was provisioned by an administrator with a temporary password (`mustChangePassword: true`), you will be required to set a new personal password (**10 to 128 characters**, different from the temporary password) via `POST /api/v1/auth/change-password` before continuing normal operations. Authentication endpoints are rate-limited to **25 requests per 15 minutes** per IP to protect against brute-force attempts.

---

## 2. Session Lifecycle & Renewal

| Action | Endpoint | Behavior |
|---|---|---|
| **Inspect Current Session** | `GET /api/v1/auth/me` | Validates the Bearer JWT and returns current merchant profile details |
| **Renew Session** | `POST /api/v1/auth/refresh` | Validates an active JWT and issues a fresh 24-hour token |
| **Sign Out** | `POST /api/v1/auth/logout` | Signals session termination; the client clears stored session tokens |

If your token expires after 24 hours without renewal, API requests return `HTTP 401 Unauthorized` and the dashboard prompts you to sign in again.

---

## 3. Password Recovery

If you cannot remember your password:

1. On the sign-in screen at `https://app.xpay.expert`, select **Forgot password**.
2. Enter your email address. XPay calls `POST /api/v1/auth/forgot`.
3. To prevent account enumeration, XPay always returns a generic confirmation (`HTTP 202 Accepted`) regardless of whether the email exists.
4. If an active account matches that email and transactional email (Resend) is configured, XPay sends a password-reset link pointing to `https://app.xpay.expert/reset-password?token=...`.
   - The reset token is a signed JWT valid for **30 minutes**.
   - The token includes a cryptographic fingerprint of your current password hash, so once the password is changed (or if another reset succeeds), older reset links are automatically invalidated.
5. Open the link and submit a new password (**8 to 128 characters**) via `POST /api/v1/auth/reset`.
6. Sign in with your new password.

> **Troubleshooting**: If you do not receive a reset email within a few minutes, check your spam folder, confirm you entered the exact registered email, or contact [Support](SUPPORT.md).

---

## 4. Access Restrictions & Account Statuses

| Account Status | Access Behavior |
|---|---|
| `active` | Full access permitted according to role (`MERCHANT` or `ADMIN`) |
| `pending` | Account awaiting activation or review |
| `suspended` / `blocked` | Restricted by platform administration; contact [Support](SUPPORT.md) |

Standard merchant accounts (`MERCHANT`) are strictly isolated from platform administration routes (`/api/v1/admin/*` returns `HTTP 403 Forbidden`) and from all other merchants' data.

---

## 5. Related Guides

- [Account Registration](ACCOUNT-REGISTRATION.md)
- [Account Security](ACCOUNT-SECURITY.md)
- [Support](SUPPORT.md)
