# XPAY System Architecture

**Document:** DOC-01  
**Status:** Draft for validation

## 1. Architecture overview

XPAY is initially a modular backend, not a microservices fleet. Keep payment execution, persistence and provider integration in a clearly layered application until measured scale or isolation requirements justify service extraction.

```mermaid
flowchart TB
  M[Merchant applications] --> API[XPAY API edge]
  D[Merchant dashboard] --> API
  A[Authorized agents] --> AG[Agent Gateway]
  AG --> API
  API --> AUTH[Identity, tenancy and policy]
  AUTH --> CORE[Payment Core]
  CORE --> IDEM[Idempotency and operation registry]
  CORE --> ROUTE[Provider eligibility and routing]
  ROUTE --> ADAPTER[Provider adapter contract]
  ADAPTER --> STRIPE[Stripe]
  STRIPE --> IN[Provider webhook ingress]
  IN --> VERIFY[Signature verification and event inbox]
  VERIFY --> CORE
  CORE --> DB[(PostgreSQL)]
  CORE --> OUT[Transactional outbox]
  OUT --> DELIVER[Webhook delivery workers]
  DELIVER --> M
  DB --> AUDIT[Audit and reconciliation]
```

## 2. Trust boundaries

1. **Public edge:** untrusted merchant and browser traffic; authentication, schema validation, rate limits and request correlation are mandatory.
2. **Application core:** authorized business operations; tenant and mode policy enforced on every request.
3. **Credential boundary:** provider secrets encrypted at rest and decrypted only inside narrowly scoped server-side execution.
4. **Provider boundary:** external APIs and webhooks are untrusted; verify signatures, validate event shape and deduplicate.
5. **Persistence boundary:** database access through backend services; no browser exposure of service-role credentials.
6. **Agent boundary:** agents use scoped tools/API operations, with approval for sensitive actions.
7. **Operations boundary:** production secrets, deployment and database administration restricted to authorized operators.

## 3. Logical modules

- **API Edge:** versioning, authentication, validation, rate limits, request IDs and response serialization.
- **Identity & Tenancy:** organizations, merchants, memberships, roles, API keys and environment scopes.
- **Payment Core:** Payment Intent, payment attempts, transactions, refunds and lifecycle transitions.
- **Provider Registry:** provider catalog, connection records, account identity, capabilities and environment.
- **Provider Adapters:** provider-specific request/response mapping, errors, signatures and capability declarations.
- **Orchestration:** eligibility, routing profiles, deterministic selection and persisted decisions. Keep simple for Stripe-only MVP.
- **Event Ingestion:** authenticated provider webhook ingress, raw event envelope, deduplication and normalized events.
- **Event Delivery:** transactional outbox, signed merchant webhooks, retries, replay and delivery history.
- **Financial Records:** immutable financial events and, before balances/payouts, a properly designed double-entry ledger.
- **Operations:** health, audit, reconciliation, incident and backup tooling.
- **Agent Gateway:** identity, scopes, approvals, execution limits and audit.

## 4. Persistence and Supabase

Supabase may provide managed PostgreSQL, Auth and Storage where validated. It is infrastructure, not the payment domain model or an alternative business-logic API.

The backend remains authoritative for payment state transitions, provider calls, idempotency, webhook processing and financial records. Service-role credentials stay server-side. Enable and test RLS for any data exposed through Supabase client APIs.

Do not create the full conceptual table list at once. Derive the physical schema from approved flows and recovered evidence. Use migrations as the reproducible schema source.

## 5. Runtime topology — initial target

- One stateless XPAY API application.
- One PostgreSQL database (managed Supabase or dedicated managed Postgres).
- One worker process or worker role for outbox/webhook/reconciliation jobs.
- Reverse proxy/TLS and controlled ingress.
- Centralized structured logs, metrics, error reporting and health checks.
- Separate development, staging and production environments.
- Automated encrypted backups and tested restoration.

Avoid adding Redis, Kafka or microservices before a concrete need is demonstrated. A database-backed queue/outbox is adequate for the initial controlled pilot if throughput and operational requirements permit.

## 6. Reliability rules

- Persist intent and idempotency record before provider execution.
- Persist provider attempt identifiers and execution state.
- Treat network timeout as **unknown**, not automatically failed.
- Reconcile unknown outcomes with provider retrieval/webhooks before retrying.
- Use transactional outbox for events that must be delivered after commit.
- Webhook consumers must be idempotent.
- Use bounded retries with backoff and dead-letter/manual review.
- Never let a background retry create a second charge without proving the prior attempt did not execute.

## 7. Agent integration

Agents must never connect directly to the production database. The Agent Gateway exposes explicit OBSERVE, ASSIST and EXECUTE capabilities, scoped by tenant, resource and environment. Financial movements, refunds above policy thresholds, payouts, credential changes and production routing changes require human approval.

## 8. Architecture decisions still open

- Final backend framework and whether the recovered Express application remains the base.
- Supabase Auth versus backend-managed authentication.
- Managed Supabase versus self-hosted Postgres for each environment.
- Queue/worker implementation.
- Key management and encryption-key rotation mechanism.
- First production topology and recovery objectives.
