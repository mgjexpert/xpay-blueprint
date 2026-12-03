# XPAY Security Baseline

**Document:** DOC-04  
**Status:** Mandatory baseline; implementation evidence pending  
**Scope:** API, dashboard, workers, database, provider integrations and agents

## 1. Release-blocking controls

### Identity and access
- Strong authentication for users and service clients.
- Server-side RBAC/permission checks on every administrative and merchant operation.
- Tenant and environment scoping on every data access.
- Protection against IDOR, mass assignment and insecure direct object references.
- Separate test/live credentials and explicit environment selection.
- Rate limits and abuse controls on authentication, payment creation and webhook endpoints.

### Secrets and credentials
- No hardcoded fallback JWT secrets or default production credentials.
- Encrypt provider credentials at rest with a managed key-management approach.
- Never return provider secrets, API key verifiers, password hashes or encryption metadata in API responses.
- Hash merchant API keys where feasible; reveal full secret only at creation.
- Rotation and revocation procedures for all secrets.
- No secrets in Git, logs, analytics, client bundles or error traces.
- Rotate any legacy credentials that may have been exposed.

### Webhooks
- Verify provider signatures using the exact raw request body and correct secret.
- Reject invalid signatures and stale timestamps according to provider guidance.
- Deduplicate provider event IDs.
- Sign outbound XPAY webhooks, include timestamps and support key rotation.
- Persist before acknowledging; retry with bounded backoff.
- Protect replay and delivery-log endpoints with tenant authorization.

### Application and infrastructure
- Strict CORS allowlist; do not reflect arbitrary origins.
- Validate all inputs and constrain payload sizes.
- Use parameterized queries and least-privilege database roles.
- Keep Supabase service-role credentials server-side.
- TLS for all external connections.
- Secure headers, dependency scanning and patched runtime/container images.
- Separate staging and production, with restricted production access.
- Encrypted backups and tested restore procedures.

### Financial integrity
- Idempotency on all financially consequential operations.
- Transactional persistence of operation state and outbox events.
- No blind retry after unknown provider outcome.
- Immutable audit records for sensitive actions.
- Reconciliation and exception handling before settlement/payout automation.
- Human approval for payouts, financial movements and high-impact configuration.

### Agent controls
- No direct production database access.
- Explicit OBSERVE / ASSIST / EXECUTE scopes.
- Least privilege by merchant, resource and environment.
- Human approval for sensitive execution.
- Every tool call attributable and logged.
- Limits, expiry, revocation and emergency disable for agent credentials.

## 2. Known legacy findings to treat as untrusted until re-audited

The prior recovery audit reported possible legacy issues including missing Stripe webhook signature verification in the main path, fallback JWT secret, plaintext provider credentials, sensitive fields returned by API, weak admin authorization, mass-assignment/IDOR risks, unrestricted CORS, plaintext API/webhook secrets and possible non-idempotent settlement behavior.

These are historical audit findings, not confirmation of the current state of any deployed system. Re-test the current code and branches before making a remediation claim.

## 3. Verification evidence required

For every control, record:
- Control ID and risk.
- Affected components.
- Code/configuration reference.
- Automated test or reproducible verification.
- Result and timestamp.
- Reviewer.
- Residual risk and remediation owner.

## 4. Go-live security gate

No live transaction processing until:
1. Authentication, authorization and tenant isolation tests pass.
2. Provider webhook signature tests pass.
3. Secrets are encrypted, rotated and absent from logs/responses.
4. Rate limits and CORS are verified.
5. Idempotency and unknown-outcome recovery tests pass.
6. Audit trail and incident procedures exist.
7. Backup restoration is demonstrated.
8. External security review and legal/compliance gates are complete.

This document is a baseline, not a certification or legal compliance statement.
