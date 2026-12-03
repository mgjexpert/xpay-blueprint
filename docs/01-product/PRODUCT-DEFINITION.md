# XPAY Product Definition

**Document:** DOC-00  
**Status:** Draft for validation  
**Product:** XPAY — Payment Orchestrator  
**Initial provider:** Stripe

## 1. Product statement

XPAY is a provider-independent payment orchestration platform. It gives merchants one normalized integration surface to create and observe payment operations across connected payment providers, while maintaining traceability, security and clear ownership of funds and provider accounts.

XPAY is not simply a checkout UI, a payment gateway wrapper, a wallet or a ledger. Those may be capabilities, but the central product is the normalized orchestration and operations layer.

## 2. Users and actors

- **Merchant developer:** integrates server-to-server with the XPAY API.
- **Merchant operator:** monitors payments, connections, webhooks and reconciliation.
- **Merchant administrator:** manages users, API credentials and allowed operating modes.
- **XPAY platform operator:** manages platform health, provider adapters and support workflows.
- **Authorized agent:** observes or assists with bounded operational tasks through the Agent Gateway.
- **Payment provider:** executes payment operations and emits provider events.

## 3. Native operating modes

### Observer

The merchant owns and controls its provider account. XPAY receives explicitly authorized access to observe and synchronize provider activity.

Permitted capabilities depend on provider API scopes and account configuration. The mode can include account connection, transaction synchronization, status monitoring, event ingestion, reporting and reconciliation support.

Observer does **not** mean XPAY can initiate, capture, refund, transfer or pay out funds. Such capabilities require separately authorized provider scopes and a separately defined product/commercial model. The UI and API must show whether a record was observed externally or initiated by XPAY.

### Orchestrated

The merchant sends an operation to XPAY. XPAY authenticates the merchant, validates policy, creates a normalized payment resource, selects an eligible provider connection and executes through a provider adapter.

XPAY owns the merchant-facing API contract and normalized event delivery. The provider remains the executor of the underlying payment operation.

Before enabling live processing, validate the contractual, regulatory, acquiring, settlement, funds-flow and dispute responsibilities for the intended jurisdictions and business model. Technical connectivity alone is not authorization to process payments.

### Mode invariants

- Every payment and provider operation has an explicit mode and ownership context.
- No silent fallback from Observer to Orchestrated or vice versa.
- A provider connection is scoped to an organization/merchant and environment.
- Credentials, scopes and capabilities are mode-aware.
- Mode changes apply prospectively unless a controlled migration is explicitly designed.

## 4. Product principles

1. One stable XPAY API; provider-specific details stay behind adapters.
2. Explicit merchant, organization and environment boundaries.
3. No false success: UI and API reflect verified provider outcomes.
4. Idempotent, auditable financial operations.
5. Webhooks are durable, signed, replayable and deduplicated.
6. Security and tenant isolation are release requirements.
7. AI agents operate through scoped APIs, never unrestricted database access.
8. Features are not advertised as available until verified by tests and operational evidence.

## 5. MVP boundary

### P0 — Stripe test-mode vertical slice

- Merchant and organization identity with authorization.
- Secure Stripe test connection.
- Payment Intent create/retrieve/confirm flow.
- Payment attempt persistence and normalized status.
- Idempotency and safe handling of unknown outcomes.
- Verified Stripe webhook ingestion.
- Durable XPAY webhook delivery.
- Minimal transaction view and operational audit trail.
- Automated integration tests and repeatable local/staging deployment.

### P1 — Pilot operations

- Refund lifecycle.
- Merchant onboarding and provider connection UI.
- Observer-mode synchronization, subject to supported Stripe authorization.
- Reconciliation reports and exception queues.
- Hosted Checkout, only after API and payment lifecycle are stable.
- Merchant-facing webhook delivery logs and replay controls.

### P2 — Expansion

- Additional providers and capabilities.
- Routing profiles and persisted routing decisions.
- Provider health-based selection and carefully bounded failover.
- Advanced ledger, settlement and payout capabilities after legal and accounting design.
- Agent-assisted operations with approval workflows.

## 6. Explicit non-goals for initial MVP

- Multi-provider smart routing as a production promise.
- Automated payouts or custody of funds.
- XPAY-issued balances or stored value.
- Full risk/fraud scoring engine.
- Direct handling or storage of raw card data.
- Unrestricted autonomous agent execution.
- Claiming regional payment-method support without provider capability verification.

## 7. Success criteria

The MVP is successful when a test merchant can create a payment through XPAY, the Stripe test environment processes it, XPAY records the attempt and normalized lifecycle, verified provider events reconcile the state, and the merchant receives a signed XPAY webhook without duplicate financial execution.

## 8. Open product decisions

- First pilot jurisdiction, currency and merchant segment.
- Whether pilot begins in Observer mode, Orchestrated test mode, or both in separate controlled tracks.
- Legal/commercial model and funds-flow responsibilities for live Orchestrated mode.
- Initial merchant onboarding and provider-account ownership model.
- First supported payment methods, based on actual account/region capabilities.
- Whether Supabase Auth or backend-managed identity is authoritative.
