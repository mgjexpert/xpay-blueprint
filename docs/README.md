# XPAY Technical Documentation

This directory decomposes the Master Project Blueprint into maintainable product and engineering specifications. The root `README.md` remains the current consolidated project charter until these documents are reviewed and promoted.

## Document map

| ID | Document | Purpose | Status |
|---|---|---|---|
| DOC-00 | [Product Definition](01-product/PRODUCT-DEFINITION.md) | Product boundaries, users, modes and MVP | Draft for validation |
| DOC-01 | [System Architecture](02-architecture/SYSTEM-ARCHITECTURE.md) | Logical components, trust boundaries and runtime topology | Draft for validation |
| DOC-02 | [API Contract](03-api/API-CONTRACT.md) | Public API conventions and initial resource contract | Draft for validation |
| DOC-03 | [Payment Lifecycle](04-payment-engine/PAYMENT-LIFECYCLE.md) | Canonical state machine, idempotency and failure semantics | Draft for validation |
| DOC-04 | [Security Baseline](05-security/SECURITY-BASELINE.md) | Release-blocking security controls | Mandatory baseline; implementation evidence pending |
| DOC-05 | [Legacy Recovery Plan](10-recovery/LEGACY-RECOVERY-PLAN.md) | Evidence preservation, classification and migration gates | Draft execution plan |
| M0-R0 | [Legacy Inventory](10-recovery/LEGACY-INVENTORY.md) | M0 evidence: backup validation, repository census, production-lineage finding | Complete; awaiting human review |
| M0-R1 | [Database Recovery Report](10-recovery/DATABASE-RECOVERY-REPORT.md) | M0 evidence: isolated restore, schema/data inventory, Prisma divergence, secrets at rest | Complete; awaiting human review |
| M0-R2 | [Branch Reconciliation](10-recovery/BRANCH-RECONCILIATION.md) | M0 evidence: 68 branches classified REUSE/RECOVER/REBUILD/REJECT/UNKNOWN; hotpatch truth table | Complete; awaiting human review |
| M0-R3 | [Recovery Decisions](10-recovery/RECOVERY-DECISIONS.md) | Module verdicts, security re-validation (S1–S14 + N1–N5), rotation register, pending decisions | Complete; awaiting human approval |
| M0-R4 | [M0 Final Report](10-recovery/M0-FINAL-REPORT.md) | Consolidated M0 outcome: evidence, limitations, red-line compliance, M1 gate | Complete; awaiting human approval |
| ADR-0001 | [Architecture Decision Records](adr/ADR-0001-partial-rebuild.md) | Record of the partial-rebuild decision | Proposed; ratification pending |

## Source-of-truth rules

1. The root Master Blueprint is the consolidated strategic baseline.
2. Detailed specifications in this directory become authoritative only when their status is changed to **Approved** by the project owner.
3. Material changes require an ADR; do not silently rewrite a previously approved decision.
4. Code, migrations and runtime behavior must be tested against approved specifications. Documentation does not prove implementation.
5. Never place secrets, production credentials, payment data or raw customer information in this repository.

## Current implementation posture

- Product/architecture: defined at a foundational level; open decisions remain.
- Provider: Stripe is the first integration target, not evidence of production readiness.
- Modes: Observer and Orchestrated must remain distinct per transaction.
- Database: a new Supabase project is a candidate foundation; historical backups must first be restored in isolation.
- Live payments: blocked until security, legal/commercial, operational and end-to-end acceptance gates are met.

## M0 status (2026-12-04)

Mission XPAY-M0 (legacy recovery and evidence reconciliation) is complete. The historical database backup restored 100/100 tables in isolation; all security findings were re-confirmed and quantified; all 68 non-main branches were classified; no red line was violated. M1 remains gated on the pending decisions recorded in [M0 Final Report §6](10-recovery/M0-FINAL-REPORT.md) (A, B, F at minimum).

## Recommended next sequence

1. Validate product boundaries and the first pilot operating mode.
2. Reconcile the historical repositories, branches and database backup.
3. Approve the normalized API and payment state machine.
4. Design the physical schema from validated flows and migration evidence.
5. Implement the Stripe test-mode vertical slice.
6. Complete security and operational gates before any live-mode activation.
