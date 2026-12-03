![Uploading image.png…]()

# XPAY — MASTER PROJECT BLUEPRINT
## Product, Architecture, Platform Recovery & Technical Foundation

**Version:** 0.1 — Foundational Blueprint  
**Status:** Architecture Definition / Under Review  
**Project:** XPAY — Payment Orchestrator  
**Initial Provider:** Stripe  
**Architecture Principle:** Stripe-inspired Unified Payment API  
**Date:** 03 December 2026

---

# 1. VISION AND PRODUCT DEFINITION

## 1.1 Vision

XPAY is a payment orchestration platform designed to connect merchants, payment providers, financial operations and intelligent automation through one unified infrastructure and API.

XPAY aims to simplify payment integration, provider management, transaction visibility, reconciliation and payment operations.

The merchant should be able to integrate once with XPAY and access a unified payment infrastructure.

## 1.2 Product positioning

XPAY is not merely a payment gateway or a checkout interface.

It is a **Payment Orchestrator**, with two native operating modes:

- Observer Mode — connects to payment accounts owned and operated by merchants.
- Orchestrated Mode — XPAY manages payment execution through its own provider infrastructure and routing logic.

Both modes must coexist in the same platform, with clear separation of responsibilities, permissions, credentials and financial ownership.

## 1.3 Core principles

1. One unified XPAY API.
2. Provider-independent internal architecture.
3. Stripe as the first external provider.
4. Two native operating modes.
5. Merchant and organization isolation.
6. Secure-by-design infrastructure.
7. Auditable financial operations.
8. API-first development.
9. Modular provider integrations.
10. Human-supervised AI automation.

---

# 2. STRATEGIC ARCHITECTURE DECISIONS

## 2.1 XPAY API as the primary interface

XPAY will expose its own public API, inspired by the design philosophy and developer experience of Stripe.

The XPAY API must be the primary integration surface for merchants.

The merchant should not need to understand which provider is processing a payment.

XPAY will translate its normalized payment model into provider-specific requests and translate provider responses back into the XPAY model.

## 2.2 Stripe as initial provider

Stripe is the first provider to be integrated and validated.

The first implementation should cover:

- Stripe account connections.
- API credential management.
- Payment creation.
- Payment confirmation.
- Payment status retrieval.
- Payment methods supported by the configured Stripe account and region.
- Refunds.
- Provider webhooks.
- Event normalization.
- Transaction synchronization.
- Reconciliation data.
- Provider error translation.

Stripe must be implemented through an isolated adapter.

The XPAY Core must never depend directly on Stripe-specific response structures.

## 2.3 Architectural independence

The XPAY API and internal data model must not become a copy of Stripe's internal implementation.

We will adopt familiar API conventions:

- Resource-oriented REST endpoints.
- Predictable HTTP status codes.
- Idempotency keys.
- Consistent error objects.
- Expandable resource representations where useful.
- Metadata support.
- Cursor-based pagination.
- Versioned API contracts.
- Event-driven webhook delivery.
- Explicit payment lifecycle states.

The goal is a familiar, professional developer experience, not provider lock-in.

## 2.4 Recovery strategy

Decision: PARTIAL REBUILD / SELECTIVE RECOVERY.

Existing code, database structures, branches and historical features are evidence and potential assets, not automatic architectural requirements.

Every existing component must be classified:

- KEEP — validated and compatible.
- ADAPT — useful but requires changes.
- REBUILD — functionality or architecture is inadequate.
- ARCHIVE — historical reference only.
- DROP — unnecessary or unsafe.

No legacy component should be promoted to production without validation.

---

# 3. PRODUCT MODES

## 3.1 OBSERVER MODE

The merchant owns the provider account and maintains the commercial relationship with the provider.

XPAY connects to the merchant's Stripe account.

XPAY provides:

- Connection management.
- Secure credential storage.
- Provider account visibility.
- Transaction monitoring.
- Payment status synchronization.
- Webhook configuration assistance.
- Webhook verification where supported.
- Transaction history.
- Operational alerts.
- Reconciliation support.
- Unified reporting.

The merchant remains the owner of the provider account and its financial relationship.

XPAY must distinguish between information observed at the provider and transactions initiated directly through XPAY.

Observer Mode must not imply that XPAY controls funds, executes payouts or can perform every provider operation.

## 3.2 ORCHESTRATED MODE

The merchant integrates with XPAY and does not need to integrate separately with each provider.

XPAY manages the provider connection and payment execution.

The flow:

1. Merchant sends a payment request to XPAY.
2. XPAY authenticates and validates the request.
3. XPAY creates a normalized Payment Intent.
4. XPAY selects an eligible provider connection.
5. The routing engine selects the Stripe adapter.
6. Stripe processes the payment.
7. XPAY normalizes the response.
8. XPAY updates the payment lifecycle.
9. XPAY notifies the merchant through XPAY webhooks.
10. XPAY records the relevant operational and financial events.

In this mode, the merchant interacts with XPAY rather than directly with Stripe.

The legal, contractual, settlement and compliance model must be validated before enabling real-money processing. The technical ability to call Stripe does not itself establish that XPAY is authorized to operate a particular payment model.

## 3.3 Mode isolation

Every merchant must have an explicit operating mode.

A merchant may eventually use both modes, but each transaction must have a clearly identified execution context.

A transaction cannot silently switch from Observer to Orchestrated.

---

# 4. SYSTEM ARCHITECTURE

## 4.1 Logical components

### A. XPAY Public Layer

- Public REST API.
- API authentication.
- API key management.
- Merchant-facing developer documentation.
- Hosted Checkout.
- Payment Links.
- Merchant Dashboard.

### B. XPAY Core

- Merchant and organization management.
- Payment Intent service.
- Payment lifecycle engine.
- Transaction service.
- Payment attempt management.
- Refund management.
- Customer management.
- Payment method abstraction.
- Idempotency service.
- Event management.

### C. Provider Integration Layer

- Provider registry.
- Provider adapter interface.
- Stripe adapter.
- Provider credentials vault.
- Provider connection management.
- Provider account discovery.
- Provider capability registry.
- Provider webhook ingestion.
- Provider error normalization.

### D. Orchestration Engine

- Routing profiles.
- Routing rules.
- Provider eligibility.
- Provider health.
- Provider selection.
- Execution attempts.
- Retry policies.
- Failover policies.
- Routing decision records.

### E. Financial Operations

- Ledger.
- Balance representation.
- Refunds.
- Payouts, where supported and authorized.
- Reconciliation.
- Settlement tracking.
- Financial reports.
- Audit records.

### F. Operations and Administration

- Platform Admin.
- Merchant Admin.
- Transaction monitoring.
- Provider monitoring.
- Incident management.
- Risk controls.
- Audit trail.
- Operational alerts.

### G. XPAY Agent Gateway

- Agent identities.
- Permission scopes.
- Read-only access.
- Assisted operations.
- Approval workflows.
- Agent execution logs.
- Human authorization.

---

# 5. STRIPE-INSPIRED XPAY API

## 5.1 API design

Base URL:

`https://api.xpay.com/v1`

The final production domain is subject to domain availability and infrastructure decisions.

The API must use consistent resource naming and predictable behavior.

## 5.2 Initial resource model

### Payments

`POST /v1/payment_intents`

`GET /v1/payment_intents/{id}`

`GET /v1/payment_intents`

`POST /v1/payment_intents/{id}/confirm`

`POST /v1/payment_intents/{id}/cancel`

### Refunds

`POST /v1/refunds`

`GET /v1/refunds/{id}`

`GET /v1/refunds`

### Customers

`POST /v1/customers`

`GET /v1/customers/{id}`

`GET /v1/customers`

`POST /v1/customers/{id}`

### Payment Methods

`POST /v1/payment_methods`

`GET /v1/payment_methods/{id}`

### Events

`GET /v1/events`

### Webhooks

`POST /v1/webhook_endpoints`

`GET /v1/webhook_endpoints`

`DELETE /v1/webhook_endpoints/{id}`

### Accounts and Connections

`GET /v1/account`

`GET /v1/provider_connections`

`POST /v1/provider_connections`

The final endpoint set must be validated against the actual product requirements and security model before implementation.

## 5.3 Payment Intent

Payment Intent is the central resource of the XPAY API.

Proposed normalized representation:

- id
- object
- amount
- currency
- status
- customer
- payment_method
- description
- metadata
- capture_method
- confirmation_method
- operating_mode
- provider
- provider_reference
- created
- updated
- last_payment_error

Provider-specific data must not leak into the normalized public representation unless explicitly exposed through a safe, documented field.

## 5.4 Payment lifecycle

Initial proposed states:

- requires_payment_method
- requires_confirmation
- requires_action
- processing
- requires_capture
- succeeded
- canceled
- failed

The lifecycle must be implemented as an explicit state machine.

Transitions must be validated. Terminal states must not be reopened through arbitrary updates.

Provider status mapping must be explicit and tested.

## 5.5 Idempotency

Every payment creation or other financially consequential request must support idempotency.

The API should accept an `Idempotency-Key` header.

XPAY must persist:

- Merchant scope.
- Idempotency key.
- Request fingerprint.
- Result reference.
- Processing status.
- Creation and expiry timestamps.

Repeated requests with the same key and same payload must not create duplicate payments.

Reusing a key with a materially different payload must return a predictable conflict error.

## 5.6 Errors

All errors must use a consistent structure.

Proposed format:

- error
  - type
  - code
  - message
  - param
  - request_id

Provider-specific errors must be mapped to normalized XPAY error codes while preserving safe diagnostic context.

## 5.7 Pagination

List endpoints should use cursor-based pagination.

Proposed parameters:

- limit
- starting_after
- ending_before

Pagination behavior must be consistent across resources.

## 5.8 API versioning

The public API must be versioned.

Breaking changes must not silently alter existing merchant integrations.

API contract documentation and integration examples must be maintained alongside the implementation.

---

# 6. PROVIDER ADAPTER ARCHITECTURE

## 6.1 Provider abstraction

Every provider must implement a common internal interface.

Conceptual operations:

- createPayment
- retrievePayment
- confirmPayment
- cancelPayment
- capturePayment
- refundPayment
- retrieveRefund
- verifyWebhook
- parseWebhookEvent
- retrieveAccount
- retrieveCapabilities

Not all providers support every operation.

The adapter must declare capabilities explicitly.

## 6.2 Stripe adapter

Stripe is the first reference implementation.

The adapter must be responsible for:

- Stripe SDK integration.
- Provider authentication.
- API version configuration.
- Request translation.
- Response translation.
- Error translation.
- Webhook signature verification.
- Event parsing.
- Provider reference storage.
- Provider-specific capability declaration.

## 6.3 Provider registry

XPAY must maintain a registry of providers and their supported capabilities.

The registry must distinguish:

- Provider.
- Provider account.
- Provider connection.
- Merchant ownership.
- Operating mode.
- Environment (test/live).
- Supported currencies.
- Supported payment methods.
- Supported operations.
- Connection health.

## 6.4 Future providers

The architecture should allow future integration of additional providers without changing the public API or rewriting the Payment Core.

Potential future integrations are not part of the initial MVP unless explicitly approved.

---

# 7. WEBHOOK ARCHITECTURE

Two distinct webhook systems must exist.

## 7.1 Provider Webhooks

Provider → XPAY.

Responsibilities:

- Receive provider events.
- Verify provider signatures.
- Reject invalid requests.
- Persist the raw event securely.
- Deduplicate events.
- Normalize provider events.
- Update payment lifecycle.
- Trigger reconciliation where necessary.

## 7.2 XPAY Webhooks

XPAY → Merchant.

Responsibilities:

- Generate normalized XPAY events.
- Persist events before delivery.
- Sign outgoing payloads.
- Retry failed deliveries.
- Track delivery attempts.
- Support replay.
- Expose delivery status.
- Protect against duplicate processing.

Proposed events:

- payment_intent.created
- payment_intent.processing
- payment_intent.requires_action
- payment_intent.succeeded
- payment_intent.payment_failed
- payment_intent.canceled
- refund.created
- refund.updated
- refund.failed

Event delivery must be asynchronous and durable.

---

# 8. DATABASE ARCHITECTURE

## 8.1 Foundation

Supabase will initially provide managed PostgreSQL and, where appropriate, authentication and storage services.

The XPAY backend remains the authority for business logic and payment execution.

Supabase must not become an uncontrolled alternative API layer.

Sensitive operations must be performed through authenticated backend services.

## 8.2 Initial logical domains

### Identity and Tenancy

- organizations
- merchants
- users
- memberships
- roles
- permissions
- api_keys

### Provider Management

- providers
- provider_connections
- provider_accounts
- provider_capabilities
- provider_health

### Credentials

- credential_vault
- credential_versions

### Payments

- customers
- payment_intents
- payment_methods
- transactions
- payment_attempts
- refunds

### Observer

- merchant_integrations
- observed_transactions
- provider_event_sync

### Orchestration

- routing_profiles
- routing_rules
- routing_decisions

### Webhooks

- webhook_endpoints
- webhook_events
- webhook_deliveries

### Financial Operations

- wallets
- ledger_accounts
- ledger_entries
- settlements
- payouts
- reconciliation_runs

### Security and Audit

- audit_logs
- access_logs
- security_events

### Agents

- agents
- agent_permissions
- agent_runs
- agent_approvals

These are logical entities, not a mandate to create every table immediately.

The physical schema must be derived from the validated data model, existing Prisma models, recovered database structures and transaction lifecycle.

## 8.3 Financial integrity

Financial records must be auditable and traceable.

A proper ledger model must be designed before enabling balances, transfers, payouts or settlement automation.

Financial movements must not depend on simple mutable balance fields without an underlying auditable record.

Every financial operation must be idempotent and traceable to its source event or operation.

## 8.4 Multi-tenancy

All merchant-owned data must be scoped to the appropriate organization and merchant.

Cross-merchant data access must be prevented by design.

Row Level Security must be enabled and correctly configured for exposed tables.

Service-role credentials must never be exposed to browser clients.

---

# 9. SECURITY ARCHITECTURE

Security is a release requirement, not a future enhancement.

Mandatory controls:

1. No hardcoded JWT fallback secrets.
2. Strong authentication and authorization.
3. Role-based admin permissions.
4. Merchant-level isolation.
5. Encrypted provider credentials.
6. No plaintext secrets in API responses.
7. Hashed API keys where appropriate.
8. Webhook signature verification.
9. Rate limiting.
10. CORS allowlist.
11. Input validation.
12. Protection against IDOR and mass assignment.
13. Idempotent financial operations.
14. Immutable audit history for sensitive actions.
15. Secret rotation before production.
16. Environment separation.
17. Backup and recovery procedures.
18. Security tests before live transactions.

All provider credentials must be encrypted at rest using a proper key-management approach.

The application must not store sensitive card data unless a separately approved compliant architecture requires it. Prefer provider-hosted or tokenized payment collection.

---

# 10. MERCHANT DASHBOARD AND ADMINISTRATION

## 10.1 Merchant Dashboard

Initial capabilities:

- Merchant profile.
- API key management.
- Provider connection management.
- Operating mode visibility.
- Transactions.
- Payment details.
- Refund visibility.
- Webhook configuration.
- Webhook delivery logs.
- API usage.
- Basic reporting.

## 10.2 Platform Admin

Initial capabilities:

- Merchant management.
- Provider management.
- Connection health.
- Transaction monitoring.
- Payment attempts.
- Operational errors.
- Webhook monitoring.
- Audit trail.
- Risk alerts.
- User and role management.

Administrative actions must be permission-controlled and logged.

The dashboard must not present mock data or fake successful operations as real platform functionality.

---

# 11. CHECKOUT AND PAYMENT EXPERIENCE

The existing checkout project should be audited and recovered selectively.

The long-term architecture should support:

- Hosted Checkout.
- Embedded checkout.
- Payment Links.
- Server-to-server payment creation.
- Redirect and action-required flows.
- Provider-compatible payment methods.

Checkout must communicate with the XPAY API.

It must not independently implement provider execution logic.

Payment collection must use secure provider-supported mechanisms and avoid unnecessary handling of sensitive card data.

---

# 12. XPAY AGENT GATEWAY

XPAY should be designed to support intelligent agents as operational assistants.

This must be a separate control plane, not unrestricted access to the Payment Core or database.

Potential integrations:

- AtlasBot.
- OpenBot.
- Other authorized agents.

## 12.1 Permission levels

OBSERVE:
- Read authorized operational data.
- Summarize transactions.
- Monitor provider health.
- Identify anomalies.
- Generate reports.

ASSIST:
- Prepare configuration changes.
- Recommend routing adjustments.
- Draft merchant communications.
- Prepare reconciliation actions.
- Request approvals.

EXECUTE:
- Perform explicitly authorized operations through controlled APIs.
- Execute only within defined scopes.
- Require human approval for sensitive operations.

## 12.2 Mandatory human approval

Human approval is required for sensitive operations such as:

- Payouts.
- Financial movements.
- Credential changes.
- Provider connection changes.
- Production routing changes.
- High-impact merchant configuration.
- Security policy changes.

Every agent operation must be attributable, logged and auditable.

---

# 13. OBSERVER AND ORCHESTRATED FLOW DEFINITIONS

## 13.1 Observer payment observation

1. Merchant creates or connects a Stripe account.
2. XPAY validates the connection.
3. XPAY stores encrypted credentials or authorized connection references.
4. XPAY receives provider events where configured.
5. XPAY verifies signatures.
6. XPAY normalizes events.
7. XPAY synchronizes transaction records.
8. XPAY displays operational information.
9. XPAY reconciles discrepancies.

## 13.2 Orchestrated payment execution

1. Merchant authenticates with XPAY.
2. Merchant sends a payment request.
3. XPAY validates merchant permissions and request.
4. XPAY creates Payment Intent.
5. XPAY selects the appropriate routing profile.
6. XPAY checks provider eligibility.
7. XPAY executes through the Stripe adapter.
8. XPAY persists the provider reference and attempt.
9. XPAY normalizes the result.
10. XPAY updates the Payment Intent.
11. XPAY emits an XPAY event.
12. XPAY delivers a signed webhook to the merchant.

## 13.3 Failure handling

The platform must distinguish:

- Validation failures.
- Authentication failures.
- Provider declines.
- Provider timeouts.
- Network errors.
- Unknown execution outcomes.
- Duplicate requests.
- Webhook delivery failures.

A timeout must not automatically be treated as a failed payment.

XPAY must first establish whether the provider processed the operation before attempting any potentially duplicate execution.

---

# 14. EXISTING PROJECT RECOVERY

Existing repositories:

- xpayments.digital
- backend.xpayments.digital
- checkout.xpayments.digital

The recovery process must inspect:

- Main branches.
- Unmerged branches.
- Pull requests.
- Historical commits.
- Prisma schema and migrations.
- Historical database backup.
- Production-specific SQL structures.
- VPS configuration.
- Provider integrations.
- Frontend API contracts.
- CI/CD workflows.
- Security vulnerabilities.

The historical database backup must be restored only into an isolated environment for inspection.

The new Supabase project is the candidate foundation for the new canonical database.

Legacy schema elements must be mapped to the new architecture before migration.

No production credentials or historical secrets should be reused without rotation and validation.

---

# 15. MVP DEFINITION

The first MVP must prioritize a controlled, verifiable Stripe pilot.

## P0 — Essential

- Merchant onboarding.
- Authentication and authorization.
- Stripe integration.
- Provider connection management.
- Payment Intent creation and retrieval.
- Transaction history.
- Payment lifecycle.
- Provider webhook verification.
- XPAY webhook delivery.
- Idempotency.
- Merchant dashboard.
- Platform administration.
- Audit logs.
- Basic operational monitoring.
- Secure credential management.

## P1 — Next capabilities

- Refunds.
- Hosted Checkout.
- Payment Links.
- Observer synchronization improvements.
- Reconciliation.
- Enhanced reporting.
- Routing profiles.
- Agent observation and reporting.

## P2 — Advanced platform

- Additional providers.
- Weighted routing.
- Automated failover.
- Advanced risk engine.
- Payout orchestration.
- Advanced ledger and settlement automation.
- Agent-assisted operations.
- Controlled agent execution.

A feature must not be represented as available until its implementation and acceptance tests demonstrate that it works.

---

# 16. TECHNICAL IMPLEMENTATION STRATEGY

## Phase 0 — Blueprint and Evidence Recovery

- Approve product architecture.
- Inspect all repositories.
- Inspect historical database backup.
- Inspect VPS and deployment history.
- Recover branches and undocumented functionality.
- Produce legacy component inventory.
- Produce architecture gap analysis.

## Phase 1 — Canonical Foundation

- Establish repository governance.
- Define canonical API contract.
- Define payment lifecycle.
- Define data model.
- Define provider adapter interface.
- Establish migration strategy.
- Establish environment separation.
- Establish security baseline.

## Phase 2 — Stripe Core

- Implement Stripe adapter.
- Implement Payment Intent.
- Implement idempotency.
- Implement provider webhooks.
- Implement XPAY event delivery.
- Implement transaction persistence.
- Validate test-mode end-to-end flows.

## Phase 3 — Merchant Experience

- Recover dashboard.
- Implement merchant onboarding.
- Implement provider connection interface.
- Implement transaction views.
- Implement webhook configuration and delivery logs.
- Remove mock functionality.

## Phase 4 — Controlled Pilot

- Security audit.
- Integration tests.
- Provider test validation.
- Failure and retry tests.
- Backup and restore drill.
- Operational runbook.
- Explicit live-mode approval.
- Controlled merchant onboarding.

## Phase 5 — Orchestration Expansion

- Routing engine.
- Provider eligibility.
- Multiple adapters.
- Routing decision persistence.
- Provider health.
- Failover and retry policy.
- Refund and reconciliation expansion.

## Phase 6 — Agent Integration

- XPAY Agent Gateway.
- Agent identity and scopes.
- Read-only operational access.
- Approval workflows.
- Audit trail.
- Controlled execution.

---

# 17. ARCHITECTURAL ACCEPTANCE CRITERIA

The Blueprint is considered technically validated when:

1. The public API is independent of provider-specific models.
2. Stripe is implemented as an isolated adapter.
3. Observer and Orchestrated modes have separate execution rules.
4. Payment lifecycle transitions are explicit.
5. Duplicate payment creation is prevented.
6. Provider webhooks are verified.
7. XPAY webhooks are durable, signed and retryable.
8. Financial records are auditable.
9. Merchant data is isolated.
10. Secrets are encrypted and never returned through public APIs.
11. Critical administrative operations are permission-controlled.
12. Existing code and database assets have documented recovery decisions.
13. Test-mode payment flows pass end-to-end tests.
14. Production readiness is supported by evidence, not assumptions.

---

# 18. OPEN DECISIONS — MUST BE VALIDATED

The following decisions remain open and must not be silently assumed:

- Exact legal and commercial model for Orchestrated Mode.
- Whether the first pilot uses a merchant-owned Stripe account or an XPAY-managed Stripe account.
- Initial countries and currencies.
- Initial payment methods.
- Stripe account and regional capabilities.
- Whether the existing backend remains the application foundation or specific modules are replaced.
- Which historical database structures should be migrated.
- Whether Supabase Auth or the existing backend authentication remains authoritative.
- The final API domain and versioning policy.
- The initial hosting and production deployment topology.
- Financial ledger scope for the first pilot.

Each decision must be recorded with rationale, owner, status and impact.

---

# 19. GOVERNANCE

This Blueprint is the architectural source of truth.

Changes must be documented through Architecture Decision Records (ADRs).

Suggested structure:

- `docs/00-vision/`
- `docs/01-product/`
- `docs/02-architecture/`
- `docs/03-api/`
- `docs/04-data/`
- `docs/05-security/`
- `docs/06-flows/`
- `docs/07-providers/`
- `docs/08-operations/`
- `docs/09-agents/`
- `docs/10-recovery/`
- `docs/adr/`

The Blueprint must be updated whenever a material architecture decision is approved.

---

# 20. FINAL DIRECTIVE

XPAY must be developed as a unified payment orchestration platform, not as a collection of independent payment integrations.

The XPAY API is the central contract.

Stripe is the initial provider and reference adapter.

Observer and Orchestrated are native operating modes.

The existing XPAYMENTS codebase is a recovery asset, not an architectural constraint.

The new architecture must preserve useful functionality while eliminating legacy security weaknesses, undocumented dependencies and inconsistent payment behavior.

**Build the platform around the approved architecture. Do not allow the limitations of the historical implementation to define the future product.**# XPAY — MASTER PROJECT BLUEPRINT
## Product, Architecture, Platform Recovery & Technical Foundation

**Version:** 0.1 — Foundational Blueprint  
**Status:** Architecture Definition / Under Review  
**Project:** XPAY — Payment Orchestrator  
**Initial Provider:** Stripe  
**Architecture Principle:** Stripe-inspired Unified Payment API  
**Date:** 03 December 2026

---

# 1. VISION AND PRODUCT DEFINITION

## 1.1 Vision

XPAY is a payment orchestration platform designed to connect merchants, payment providers, financial operations and intelligent automation through one unified infrastructure and API.

XPAY aims to simplify payment integration, provider management, transaction visibility, reconciliation and payment operations.

The merchant should be able to integrate once with XPAY and access a unified payment infrastructure.

## 1.2 Product positioning

XPAY is not merely a payment gateway or a checkout interface.

It is a **Payment Orchestrator**, with two native operating modes:

- Observer Mode — connects to payment accounts owned and operated by merchants.
- Orchestrated Mode — XPAY manages payment execution through its own provider infrastructure and routing logic.

Both modes must coexist in the same platform, with clear separation of responsibilities, permissions, credentials and financial ownership.

## 1.3 Core principles

1. One unified XPAY API.
2. Provider-independent internal architecture.
3. Stripe as the first external provider.
4. Two native operating modes.
5. Merchant and organization isolation.
6. Secure-by-design infrastructure.
7. Auditable financial operations.
8. API-first development.
9. Modular provider integrations.
10. Human-supervised AI automation.

---

# 2. STRATEGIC ARCHITECTURE DECISIONS

## 2.1 XPAY API as the primary interface

XPAY will expose its own public API, inspired by the design philosophy and developer experience of Stripe.

The XPAY API must be the primary integration surface for merchants.

The merchant should not need to understand which provider is processing a payment.

XPAY will translate its normalized payment model into provider-specific requests and translate provider responses back into the XPAY model.

## 2.2 Stripe as initial provider

Stripe is the first provider to be integrated and validated.

The first implementation should cover:

- Stripe account connections.
- API credential management.
- Payment creation.
- Payment confirmation.
- Payment status retrieval.
- Payment methods supported by the configured Stripe account and region.
- Refunds.
- Provider webhooks.
- Event normalization.
- Transaction synchronization.
- Reconciliation data.
- Provider error translation.

Stripe must be implemented through an isolated adapter.

The XPAY Core must never depend directly on Stripe-specific response structures.

## 2.3 Architectural independence

The XPAY API and internal data model must not become a copy of Stripe's internal implementation.

We will adopt familiar API conventions:

- Resource-oriented REST endpoints.
- Predictable HTTP status codes.
- Idempotency keys.
- Consistent error objects.
- Expandable resource representations where useful.
- Metadata support.
- Cursor-based pagination.
- Versioned API contracts.
- Event-driven webhook delivery.
- Explicit payment lifecycle states.

The goal is a familiar, professional developer experience, not provider lock-in.

## 2.4 Recovery strategy

Decision: PARTIAL REBUILD / SELECTIVE RECOVERY.

Existing code, database structures, branches and historical features are evidence and potential assets, not automatic architectural requirements.

Every existing component must be classified:

- KEEP — validated and compatible.
- ADAPT — useful but requires changes.
- REBUILD — functionality or architecture is inadequate.
- ARCHIVE — historical reference only.
- DROP — unnecessary or unsafe.

No legacy component should be promoted to production without validation.

---

# 3. PRODUCT MODES

## 3.1 OBSERVER MODE

The merchant owns the provider account and maintains the commercial relationship with the provider.

XPAY connects to the merchant's Stripe account.

XPAY provides:

- Connection management.
- Secure credential storage.
- Provider account visibility.
- Transaction monitoring.
- Payment status synchronization.
- Webhook configuration assistance.
- Webhook verification where supported.
- Transaction history.
- Operational alerts.
- Reconciliation support.
- Unified reporting.

The merchant remains the owner of the provider account and its financial relationship.

XPAY must distinguish between information observed at the provider and transactions initiated directly through XPAY.

Observer Mode must not imply that XPAY controls funds, executes payouts or can perform every provider operation.

## 3.2 ORCHESTRATED MODE

The merchant integrates with XPAY and does not need to integrate separately with each provider.

XPAY manages the provider connection and payment execution.

The flow:

1. Merchant sends a payment request to XPAY.
2. XPAY authenticates and validates the request.
3. XPAY creates a normalized Payment Intent.
4. XPAY selects an eligible provider connection.
5. The routing engine selects the Stripe adapter.
6. Stripe processes the payment.
7. XPAY normalizes the response.
8. XPAY updates the payment lifecycle.
9. XPAY notifies the merchant through XPAY webhooks.
10. XPAY records the relevant operational and financial events.

In this mode, the merchant interacts with XPAY rather than directly with Stripe.

The legal, contractual, settlement and compliance model must be validated before enabling real-money processing. The technical ability to call Stripe does not itself establish that XPAY is authorized to operate a particular payment model.

## 3.3 Mode isolation

Every merchant must have an explicit operating mode.

A merchant may eventually use both modes, but each transaction must have a clearly identified execution context.

A transaction cannot silently switch from Observer to Orchestrated.

---

# 4. SYSTEM ARCHITECTURE

## 4.1 Logical components

### A. XPAY Public Layer

- Public REST API.
- API authentication.
- API key management.
- Merchant-facing developer documentation.
- Hosted Checkout.
- Payment Links.
- Merchant Dashboard.

### B. XPAY Core

- Merchant and organization management.
- Payment Intent service.
- Payment lifecycle engine.
- Transaction service.
- Payment attempt management.
- Refund management.
- Customer management.
- Payment method abstraction.
- Idempotency service.
- Event management.

### C. Provider Integration Layer

- Provider registry.
- Provider adapter interface.
- Stripe adapter.
- Provider credentials vault.
- Provider connection management.
- Provider account discovery.
- Provider capability registry.
- Provider webhook ingestion.
- Provider error normalization.

### D. Orchestration Engine

- Routing profiles.
- Routing rules.
- Provider eligibility.
- Provider health.
- Provider selection.
- Execution attempts.
- Retry policies.
- Failover policies.
- Routing decision records.

### E. Financial Operations

- Ledger.
- Balance representation.
- Refunds.
- Payouts, where supported and authorized.
- Reconciliation.
- Settlement tracking.
- Financial reports.
- Audit records.

### F. Operations and Administration

- Platform Admin.
- Merchant Admin.
- Transaction monitoring.
- Provider monitoring.
- Incident management.
- Risk controls.
- Audit trail.
- Operational alerts.

### G. XPAY Agent Gateway

- Agent identities.
- Permission scopes.
- Read-only access.
- Assisted operations.
- Approval workflows.
- Agent execution logs.
- Human authorization.

---

# 5. STRIPE-INSPIRED XPAY API

## 5.1 API design

Base URL:

`https://api.xpay.com/v1`

The final production domain is subject to domain availability and infrastructure decisions.

The API must use consistent resource naming and predictable behavior.

## 5.2 Initial resource model

### Payments

`POST /v1/payment_intents`

`GET /v1/payment_intents/{id}`

`GET /v1/payment_intents`

`POST /v1/payment_intents/{id}/confirm`

`POST /v1/payment_intents/{id}/cancel`

### Refunds

`POST /v1/refunds`

`GET /v1/refunds/{id}`

`GET /v1/refunds`

### Customers

`POST /v1/customers`

`GET /v1/customers/{id}`

`GET /v1/customers`

`POST /v1/customers/{id}`

### Payment Methods

`POST /v1/payment_methods`

`GET /v1/payment_methods/{id}`

### Events

`GET /v1/events`

### Webhooks

`POST /v1/webhook_endpoints`

`GET /v1/webhook_endpoints`

`DELETE /v1/webhook_endpoints/{id}`

### Accounts and Connections

`GET /v1/account`

`GET /v1/provider_connections`

`POST /v1/provider_connections`

The final endpoint set must be validated against the actual product requirements and security model before implementation.

## 5.3 Payment Intent

Payment Intent is the central resource of the XPAY API.

Proposed normalized representation:

- id
- object
- amount
- currency
- status
- customer
- payment_method
- description
- metadata
- capture_method
- confirmation_method
- operating_mode
- provider
- provider_reference
- created
- updated
- last_payment_error

Provider-specific data must not leak into the normalized public representation unless explicitly exposed through a safe, documented field.

## 5.4 Payment lifecycle

Initial proposed states:

- requires_payment_method
- requires_confirmation
- requires_action
- processing
- requires_capture
- succeeded
- canceled
- failed

The lifecycle must be implemented as an explicit state machine.

Transitions must be validated. Terminal states must not be reopened through arbitrary updates.

Provider status mapping must be explicit and tested.

## 5.5 Idempotency

Every payment creation or other financially consequential request must support idempotency.

The API should accept an `Idempotency-Key` header.

XPAY must persist:

- Merchant scope.
- Idempotency key.
- Request fingerprint.
- Result reference.
- Processing status.
- Creation and expiry timestamps.

Repeated requests with the same key and same payload must not create duplicate payments.

Reusing a key with a materially different payload must return a predictable conflict error.

## 5.6 Errors

All errors must use a consistent structure.

Proposed format:

- error
  - type
  - code
  - message
  - param
  - request_id

Provider-specific errors must be mapped to normalized XPAY error codes while preserving safe diagnostic context.

## 5.7 Pagination

List endpoints should use cursor-based pagination.

Proposed parameters:

- limit
- starting_after
- ending_before

Pagination behavior must be consistent across resources.

## 5.8 API versioning

The public API must be versioned.

Breaking changes must not silently alter existing merchant integrations.

API contract documentation and integration examples must be maintained alongside the implementation.

---

# 6. PROVIDER ADAPTER ARCHITECTURE

## 6.1 Provider abstraction

Every provider must implement a common internal interface.

Conceptual operations:

- createPayment
- retrievePayment
- confirmPayment
- cancelPayment
- capturePayment
- refundPayment
- retrieveRefund
- verifyWebhook
- parseWebhookEvent
- retrieveAccount
- retrieveCapabilities

Not all providers support every operation.

The adapter must declare capabilities explicitly.

## 6.2 Stripe adapter

Stripe is the first reference implementation.

The adapter must be responsible for:

- Stripe SDK integration.
- Provider authentication.
- API version configuration.
- Request translation.
- Response translation.
- Error translation.
- Webhook signature verification.
- Event parsing.
- Provider reference storage.
- Provider-specific capability declaration.

## 6.3 Provider registry

XPAY must maintain a registry of providers and their supported capabilities.

The registry must distinguish:

- Provider.
- Provider account.
- Provider connection.
- Merchant ownership.
- Operating mode.
- Environment (test/live).
- Supported currencies.
- Supported payment methods.
- Supported operations.
- Connection health.

## 6.4 Future providers

The architecture should allow future integration of additional providers without changing the public API or rewriting the Payment Core.

Potential future integrations are not part of the initial MVP unless explicitly approved.

---

# 7. WEBHOOK ARCHITECTURE

Two distinct webhook systems must exist.

## 7.1 Provider Webhooks

Provider → XPAY.

Responsibilities:

- Receive provider events.
- Verify provider signatures.
- Reject invalid requests.
- Persist the raw event securely.
- Deduplicate events.
- Normalize provider events.
- Update payment lifecycle.
- Trigger reconciliation where necessary.

## 7.2 XPAY Webhooks

XPAY → Merchant.

Responsibilities:

- Generate normalized XPAY events.
- Persist events before delivery.
- Sign outgoing payloads.
- Retry failed deliveries.
- Track delivery attempts.
- Support replay.
- Expose delivery status.
- Protect against duplicate processing.

Proposed events:

- payment_intent.created
- payment_intent.processing
- payment_intent.requires_action
- payment_intent.succeeded
- payment_intent.payment_failed
- payment_intent.canceled
- refund.created
- refund.updated
- refund.failed

Event delivery must be asynchronous and durable.

---

# 8. DATABASE ARCHITECTURE

## 8.1 Foundation

Supabase will initially provide managed PostgreSQL and, where appropriate, authentication and storage services.

The XPAY backend remains the authority for business logic and payment execution.

Supabase must not become an uncontrolled alternative API layer.

Sensitive operations must be performed through authenticated backend services.

## 8.2 Initial logical domains

### Identity and Tenancy

- organizations
- merchants
- users
- memberships
- roles
- permissions
- api_keys

### Provider Management

- providers
- provider_connections
- provider_accounts
- provider_capabilities
- provider_health

### Credentials

- credential_vault
- credential_versions

### Payments

- customers
- payment_intents
- payment_methods
- transactions
- payment_attempts
- refunds

### Observer

- merchant_integrations
- observed_transactions
- provider_event_sync

### Orchestration

- routing_profiles
- routing_rules
- routing_decisions

### Webhooks

- webhook_endpoints
- webhook_events
- webhook_deliveries

### Financial Operations

- wallets
- ledger_accounts
- ledger_entries
- settlements
- payouts
- reconciliation_runs

### Security and Audit

- audit_logs
- access_logs
- security_events

### Agents

- agents
- agent_permissions
- agent_runs
- agent_approvals

These are logical entities, not a mandate to create every table immediately.

The physical schema must be derived from the validated data model, existing Prisma models, recovered database structures and transaction lifecycle.

## 8.3 Financial integrity

Financial records must be auditable and traceable.

A proper ledger model must be designed before enabling balances, transfers, payouts or settlement automation.

Financial movements must not depend on simple mutable balance fields without an underlying auditable record.

Every financial operation must be idempotent and traceable to its source event or operation.

## 8.4 Multi-tenancy

All merchant-owned data must be scoped to the appropriate organization and merchant.

Cross-merchant data access must be prevented by design.

Row Level Security must be enabled and correctly configured for exposed tables.

Service-role credentials must never be exposed to browser clients.

---

# 9. SECURITY ARCHITECTURE

Security is a release requirement, not a future enhancement.

Mandatory controls:

1. No hardcoded JWT fallback secrets.
2. Strong authentication and authorization.
3. Role-based admin permissions.
4. Merchant-level isolation.
5. Encrypted provider credentials.
6. No plaintext secrets in API responses.
7. Hashed API keys where appropriate.
8. Webhook signature verification.
9. Rate limiting.
10. CORS allowlist.
11. Input validation.
12. Protection against IDOR and mass assignment.
13. Idempotent financial operations.
14. Immutable audit history for sensitive actions.
15. Secret rotation before production.
16. Environment separation.
17. Backup and recovery procedures.
18. Security tests before live transactions.

All provider credentials must be encrypted at rest using a proper key-management approach.

The application must not store sensitive card data unless a separately approved compliant architecture requires it. Prefer provider-hosted or tokenized payment collection.

---

# 10. MERCHANT DASHBOARD AND ADMINISTRATION

## 10.1 Merchant Dashboard

Initial capabilities:

- Merchant profile.
- API key management.
- Provider connection management.
- Operating mode visibility.
- Transactions.
- Payment details.
- Refund visibility.
- Webhook configuration.
- Webhook delivery logs.
- API usage.
- Basic reporting.

## 10.2 Platform Admin

Initial capabilities:

- Merchant management.
- Provider management.
- Connection health.
- Transaction monitoring.
- Payment attempts.
- Operational errors.
- Webhook monitoring.
- Audit trail.
- Risk alerts.
- User and role management.

Administrative actions must be permission-controlled and logged.

The dashboard must not present mock data or fake successful operations as real platform functionality.

---

# 11. CHECKOUT AND PAYMENT EXPERIENCE

The existing checkout project should be audited and recovered selectively.

The long-term architecture should support:

- Hosted Checkout.
- Embedded checkout.
- Payment Links.
- Server-to-server payment creation.
- Redirect and action-required flows.
- Provider-compatible payment methods.

Checkout must communicate with the XPAY API.

It must not independently implement provider execution logic.

Payment collection must use secure provider-supported mechanisms and avoid unnecessary handling of sensitive card data.

---

# 12. XPAY AGENT GATEWAY

XPAY should be designed to support intelligent agents as operational assistants.

This must be a separate control plane, not unrestricted access to the Payment Core or database.

Potential integrations:

- AtlasBot.
- OpenBot.
- Other authorized agents.

## 12.1 Permission levels

OBSERVE:
- Read authorized operational data.
- Summarize transactions.
- Monitor provider health.
- Identify anomalies.
- Generate reports.

ASSIST:
- Prepare configuration changes.
- Recommend routing adjustments.
- Draft merchant communications.
- Prepare reconciliation actions.
- Request approvals.

EXECUTE:
- Perform explicitly authorized operations through controlled APIs.
- Execute only within defined scopes.
- Require human approval for sensitive operations.

## 12.2 Mandatory human approval

Human approval is required for sensitive operations such as:

- Payouts.
- Financial movements.
- Credential changes.
- Provider connection changes.
- Production routing changes.
- High-impact merchant configuration.
- Security policy changes.

Every agent operation must be attributable, logged and auditable.

---

# 13. OBSERVER AND ORCHESTRATED FLOW DEFINITIONS

## 13.1 Observer payment observation

1. Merchant creates or connects a Stripe account.
2. XPAY validates the connection.
3. XPAY stores encrypted credentials or authorized connection references.
4. XPAY receives provider events where configured.
5. XPAY verifies signatures.
6. XPAY normalizes events.
7. XPAY synchronizes transaction records.
8. XPAY displays operational information.
9. XPAY reconciles discrepancies.

## 13.2 Orchestrated payment execution

1. Merchant authenticates with XPAY.
2. Merchant sends a payment request.
3. XPAY validates merchant permissions and request.
4. XPAY creates Payment Intent.
5. XPAY selects the appropriate routing profile.
6. XPAY checks provider eligibility.
7. XPAY executes through the Stripe adapter.
8. XPAY persists the provider reference and attempt.
9. XPAY normalizes the result.
10. XPAY updates the Payment Intent.
11. XPAY emits an XPAY event.
12. XPAY delivers a signed webhook to the merchant.

## 13.3 Failure handling

The platform must distinguish:

- Validation failures.
- Authentication failures.
- Provider declines.
- Provider timeouts.
- Network errors.
- Unknown execution outcomes.
- Duplicate requests.
- Webhook delivery failures.

A timeout must not automatically be treated as a failed payment.

XPAY must first establish whether the provider processed the operation before attempting any potentially duplicate execution.

---

# 14. EXISTING PROJECT RECOVERY

Existing repositories:

- xpayments.digital
- backend.xpayments.digital
- checkout.xpayments.digital

The recovery process must inspect:

- Main branches.
- Unmerged branches.
- Pull requests.
- Historical commits.
- Prisma schema and migrations.
- Historical database backup.
- Production-specific SQL structures.
- VPS configuration.
- Provider integrations.
- Frontend API contracts.
- CI/CD workflows.
- Security vulnerabilities.

The historical database backup must be restored only into an isolated environment for inspection.

The new Supabase project is the candidate foundation for the new canonical database.

Legacy schema elements must be mapped to the new architecture before migration.

No production credentials or historical secrets should be reused without rotation and validation.

---

# 15. MVP DEFINITION

The first MVP must prioritize a controlled, verifiable Stripe pilot.

## P0 — Essential

- Merchant onboarding.
- Authentication and authorization.
- Stripe integration.
- Provider connection management.
- Payment Intent creation and retrieval.
- Transaction history.
- Payment lifecycle.
- Provider webhook verification.
- XPAY webhook delivery.
- Idempotency.
- Merchant dashboard.
- Platform administration.
- Audit logs.
- Basic operational monitoring.
- Secure credential management.

## P1 — Next capabilities

- Refunds.
- Hosted Checkout.
- Payment Links.
- Observer synchronization improvements.
- Reconciliation.
- Enhanced reporting.
- Routing profiles.
- Agent observation and reporting.

## P2 — Advanced platform

- Additional providers.
- Weighted routing.
- Automated failover.
- Advanced risk engine.
- Payout orchestration.
- Advanced ledger and settlement automation.
- Agent-assisted operations.
- Controlled agent execution.

A feature must not be represented as available until its implementation and acceptance tests demonstrate that it works.

---

# 16. TECHNICAL IMPLEMENTATION STRATEGY

## Phase 0 — Blueprint and Evidence Recovery

- Approve product architecture.
- Inspect all repositories.
- Inspect historical database backup.
- Inspect VPS and deployment history.
- Recover branches and undocumented functionality.
- Produce legacy component inventory.
- Produce architecture gap analysis.

## Phase 1 — Canonical Foundation

- Establish repository governance.
- Define canonical API contract.
- Define payment lifecycle.
- Define data model.
- Define provider adapter interface.
- Establish migration strategy.
- Establish environment separation.
- Establish security baseline.

## Phase 2 — Stripe Core

- Implement Stripe adapter.
- Implement Payment Intent.
- Implement idempotency.
- Implement provider webhooks.
- Implement XPAY event delivery.
- Implement transaction persistence.
- Validate test-mode end-to-end flows.

## Phase 3 — Merchant Experience

- Recover dashboard.
- Implement merchant onboarding.
- Implement provider connection interface.
- Implement transaction views.
- Implement webhook configuration and delivery logs.
- Remove mock functionality.

## Phase 4 — Controlled Pilot

- Security audit.
- Integration tests.
- Provider test validation.
- Failure and retry tests.
- Backup and restore drill.
- Operational runbook.
- Explicit live-mode approval.
- Controlled merchant onboarding.

## Phase 5 — Orchestration Expansion

- Routing engine.
- Provider eligibility.
- Multiple adapters.
- Routing decision persistence.
- Provider health.
- Failover and retry policy.
- Refund and reconciliation expansion.

## Phase 6 — Agent Integration

- XPAY Agent Gateway.
- Agent identity and scopes.
- Read-only operational access.
- Approval workflows.
- Audit trail.
- Controlled execution.

---

# 17. ARCHITECTURAL ACCEPTANCE CRITERIA

The Blueprint is considered technically validated when:

1. The public API is independent of provider-specific models.
2. Stripe is implemented as an isolated adapter.
3. Observer and Orchestrated modes have separate execution rules.
4. Payment lifecycle transitions are explicit.
5. Duplicate payment creation is prevented.
6. Provider webhooks are verified.
7. XPAY webhooks are durable, signed and retryable.
8. Financial records are auditable.
9. Merchant data is isolated.
10. Secrets are encrypted and never returned through public APIs.
11. Critical administrative operations are permission-controlled.
12. Existing code and database assets have documented recovery decisions.
13. Test-mode payment flows pass end-to-end tests.
14. Production readiness is supported by evidence, not assumptions.

---

# 18. OPEN DECISIONS — MUST BE VALIDATED

The following decisions remain open and must not be silently assumed:

- Exact legal and commercial model for Orchestrated Mode.
- Whether the first pilot uses a merchant-owned Stripe account or an XPAY-managed Stripe account.
- Initial countries and currencies.
- Initial payment methods.
- Stripe account and regional capabilities.
- Whether the existing backend remains the application foundation or specific modules are replaced.
- Which historical database structures should be migrated.
- Whether Supabase Auth or the existing backend authentication remains authoritative.
- The final API domain and versioning policy.
- The initial hosting and production deployment topology.
- Financial ledger scope for the first pilot.

Each decision must be recorded with rationale, owner, status and impact.

---

# 19. GOVERNANCE

This Blueprint is the architectural source of truth.

Changes must be documented through Architecture Decision Records (ADRs).

Suggested structure:

- `docs/00-vision/`
- `docs/01-product/`
- `docs/02-architecture/`
- `docs/03-api/`
- `docs/04-data/`
- `docs/05-security/`
- `docs/06-flows/`
- `docs/07-providers/`
- `docs/08-operations/`
- `docs/09-agents/`
- `docs/10-recovery/`
- `docs/adr/`

The Blueprint must be updated whenever a material architecture decision is approved.

---

# 20. FINAL DIRECTIVE

XPAY must be developed as a unified payment orchestration platform, not as a collection of independent payment integrations.

The XPAY API is the central contract.

Stripe is the initial provider and reference adapter.

Observer and Orchestrated are native operating modes.

The existing XPAYMENTS codebase is a recovery asset, not an architectural constraint.

The new architecture must preserve useful functionality while eliminating legacy security weaknesses, undocumented dependencies and inconsistent payment behavior.

**Build the platform around the approved architecture. Do not allow the limitations of the historical implementation to define the future product.**


---

# Technical Documentation

The detailed, modular specifications are maintained in [docs/README.md](docs/README.md). This includes product definition, system architecture, public API proposal, payment lifecycle, security baseline, legacy recovery plan and ADR-0001.

The root Blueprint remains the consolidated strategic baseline. Detailed documents are drafts until explicitly approved; implementation and production readiness must be demonstrated through tests and operational evidence.
