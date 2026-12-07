# API Keys

XPay uses Store-scoped **API Keys** to authenticate server-to-server requests (creating checkout sessions, initiating direct charges, and querying transaction statuses).

---

## 1. Key Format & Environments

Every API key consists of an environment prefix followed by 48 random hexadecimal characters (24 cryptographically random bytes):

| Environment | Prefix | Intended Use | Vault Matching Rule |
|---|---|---|---|
| **Sandbox (Test)** | `xp_test_` | Integration testing against Stripe Test mode (`sk_test_`) | Rejected (`409 TEST_KEY_LIVE_GATEWAY_MISMATCH`) if routed to a Live Stripe vault |
| **Live (Production)** | `xp_live_` | Real payment processing against Stripe Live mode (`sk_live_`) | Rejected (`409 LIVE_KEY_TEST_GATEWAY_MISMATCH`) if routed to a Test Stripe vault |

---

## 2. How Keys Are Stored (Show-Once Security)

XPay applies strict hash-only storage for API keys:

1. When you create or rotate a key, the backend generates the raw `fullKey`, computes its **SHA-256 hex digest** (`keyHash`), and saves only `keyHash` and the first 12 characters (`keyPrefix`, e.g., `xp_test_a1b2`) in PostgreSQL (`api_keys` table).
2. The `fullKey` is returned **exactly once** in the creation/rotation response with `Cache-Control: no-store`.
3. Calling `POST /api/v1/api-keys/:id/reveal` is intentionally blocked by design and returns `HTTP 409 KEY_NOT_REVEALABLE`.
4. Subsequent API list responses return only `keyPreview` (e.g., `xp_test_a1b2••••`).

---

## 3. Managing API Keys

All key management endpoints require Merchant JWT authentication (`Authorization: Bearer <jwt>`).

### List API Keys
`GET /api/v1/api-keys` — Lists all keys across your owned stores with `keyPreview`, `scopes`, `environment`, `lastUsedAt`, and `createdAt`.

### Create an API Key
`POST /api/v1/api-keys`

```json
{
  "storeId": "<your-store-uuid>",
  "name": "Production Backend Key",
  "environment": "test",
  "scopes": ["payments_write"]
}
```

Copy and store `data.fullKey` immediately in your secret manager (e.g., Vault, AWS Secrets Manager, or server `.env`).

### Rotate an API Key
`POST /api/v1/api-keys/:id/rotate`

Requires explicit confirmation in the request body:

```json
{
  "confirm": true
}
```

Rotation immediately generates a new key in the same environment (`test` or `live`), replaces the stored `keyHash`, resets `lastUsedAt`, and **immediately invalidates the previous key**.

### Revoke (Delete) an API Key
`DELETE /api/v1/api-keys/:id`

Permanently deletes the key. Any server still using the revoked key will receive `HTTP 401`.

---

## 4. Using API Keys in Requests

Pass your Store API key from your backend server (never from browser JavaScript!) using either supported header:

- `x-api-key: xp_test_...`
- `Authorization: Bearer xp_test_...`

The key must belong to a Store whose `status` is `active`; keys belonging to `draft` or `paused` stores are rejected with `401`.

---

## 5. Security Checklist for API Keys

- Never embed `xp_test_` or `xp_live_` keys in frontend HTML, mobile apps, or client-side bundles.
- Never commit API keys to Git repositories or paste them in support chats.
- Issue separate keys per integration/service (e.g., `E-commerce Backend`, `Donation Portal`) so you can revoke one without affecting others.
- Rotate keys immediately if a server, log file, or team member credential is compromised.

---

## 6. Related Guides

- [Authentication (Developer Reference)](../developer/AUTHENTICATION.md)
- [Security Best Practices](SECURITY-BEST-PRACTICES.md)
