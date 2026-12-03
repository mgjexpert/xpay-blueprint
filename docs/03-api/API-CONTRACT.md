# XPAY Public API Contract — Initial Proposal

**Document:** DOC-02  
**Status:** Draft for validation; not an OpenAPI contract yet

## 1. API principles

- HTTPS only.
- Versioned base path: `/v1`.
- JSON request and response bodies.
- Resource-oriented REST semantics.
- Authentication with merchant-scoped XPAY secret API keys; never expose secret keys in browser code.
- Idempotency for payment creation and other financially consequential POST operations.
- Stable normalized XPAY objects; provider-specific payloads remain internal unless explicitly exposed through a safe extension.
- Consistent errors, pagination, request IDs and timestamps.
- No endpoint may imply a capability the connected provider/account does not support.

The production hostname remains undecided. Any example domain in the Master Blueprint is illustrative only.

## 2. Initial resources

| Resource | Purpose | Initial endpoints |
|---|---|---|
| Payment Intents | Canonical payment lifecycle | POST/GET /v1/payment_intents; GET /v1/payment_intents/{id}; POST confirm/cancel |
| Payment Attempts | Individual provider execution attempts | GET /v1/payment_intents/{id}/attempts (read-only initially) |
| Refunds | Refund lifecycle | POST /v1/refunds; GET /v1/refunds/{id}; GET /v1/refunds |
| Customers | Merchant-scoped customer references | POST/GET /v1/customers; GET/PATCH /v1/customers/{id} |
| Events | XPAY event history | GET /v1/events; GET /v1/events/{id} |
| Webhook Endpoints | Merchant event destinations | POST/GET /v1/webhook_endpoints; GET/DELETE /v1/webhook_endpoints/{id} |
| Provider Connections | Authorized provider accounts | GET/POST /v1/provider_connections; GET/DELETE /v1/provider_connections/{id} |
| Account | Current merchant integration context | GET /v1/account |

The endpoint list is a proposal; each operation requires a precise authorization matrix and request/response schema before implementation.

## 3. Payment Intent request (illustrative)

```json
{
  "amount": 2500,
  "currency": "brl",
  "capture_method": "automatic",
  "confirm": false,
  "customer": "cus_example",
  "description": "Order 1234",
  "metadata": { "order_id": "1234" }
}
```

Amount is an integer in the currency's smallest supported unit. Currency support and exponent rules must be explicit. Do not use floating-point values for money.

## 4. Normalized Payment Intent (illustrative)

```json
{
  "id": "pi_example",
  "object": "payment_intent",
  "amount": 2500,
  "amount_received": 0,
  "currency": "brl",
  "status": "requires_payment_method",
  "capture_method": "automatic",
  "customer": "cus_example",
  "description": "Order 1234",
  "metadata": { "order_id": "1234" },
  "operating_mode": "orchestrated",
  "livemode": false,
  "created": 1796300000,
  "last_payment_error": null
}
```

Provider IDs, credentials and raw provider payloads are not public fields by default. A provider reference may be exposed only if the product/security review approves it.

## 5. Idempotency

Requests use `Idempotency-Key` for operations that can create or mutate a financial outcome.

Required behavior:
- Scope keys by merchant, environment and operation.
- Persist a canonical request fingerprint.
- Concurrent duplicate requests resolve to one operation.
- Same key + same request returns the original result or current processing state.
- Same key + materially different request returns a deterministic conflict.
- Retain keys long enough to cover provider retries and merchant retry windows; define retention explicitly.
- Never treat a provider timeout as proof that no operation occurred.

## 6. Errors

Proposed envelope:

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "parameter_invalid",
    "message": "The amount must be a positive integer.",
    "param": "amount",
    "request_id": "req_example"
  }
}
```

Use appropriate HTTP status codes. Do not expose stack traces, secrets, raw provider credentials or sensitive provider responses.

## 7. Pagination

List endpoints use cursor pagination with bounded `limit`, `starting_after` and/or `ending_before`. Cursors must be opaque and tenant-scoped. Define stable ordering and behavior for deleted or inaccessible resources.

## 8. Authentication and authorization

- Secret API keys are merchant- and environment-scoped.
- Store only a verifier/hash for API keys where feasible; show the full key once at creation.
- Support key rotation and revocation.
- Enforce permissions server-side for every resource and operation.
- Separate test and live credentials.
- Dashboard/browser sessions must not use secret server API keys.

## 9. Webhook contract

XPAY webhook payloads include a stable event ID, event type, creation timestamp, API version and resource reference. Sign the exact transmitted payload with a per-endpoint secret and timestamp. Consumers must be able to verify signatures and deduplicate by event ID.

## 10. Required next artifact

Before implementation, publish an OpenAPI 3.1 document covering schemas, status codes, authentication, idempotency, pagination, webhook signatures and examples. Generate SDKs only from the approved contract.
