# ADR-0001: Partial Rebuild with Selective Legacy Recovery

- **Status:** Proposed — owner ratification required
- **Date:** 2026-12-03
- **Decision owners:** XPAY project owner / technical lead

## Context

The historical XPAYMENTS implementation contains useful product flows and a Stripe-centric payment core, but important behavior was reportedly spread across unmerged branches, VPS hotpatches and production-only database structures. The prior static audit also identified security weaknesses, API contract mismatches, incomplete tests and uncertainty about the exact production state.

A complete blind port risks carrying forward hidden dependencies and vulnerabilities. A total rewrite risks discarding useful, previously validated behavior and contracts.

## Decision

Adopt a **partial rebuild / selective recovery** strategy.

- Preserve useful domain concepts and validated API behavior.
- Recover features from branches only after dependency and security review.
- Rebuild security-critical boundaries and provider orchestration where necessary.
- Treat the historical database as evidence; restore only in an isolated environment.
- Derive the new canonical schema from approved product flows and reconciled evidence.
- Use Stripe as the first provider adapter and prove a test-mode vertical slice before expanding.

## Consequences

### Positive
- Retains useful validated work.
- Avoids inheriting production drift as architecture.
- Makes security and data integrity explicit gates.
- Enables staged delivery with measurable acceptance criteria.

### Costs and risks
- Requires evidence inventory and schema reconciliation.
- Some features may need reimplementation.
- Exact production behavior may remain unknown if hotpatches or backups are incomplete.

## Rejected alternatives

- **Blind migration:** rejected because production drift and security issues are not fully understood.
- **Full rewrite without recovery:** rejected because useful behavior and historical data may be lost.
- **Immediate multi-provider orchestration:** deferred until the single-provider contract and lifecycle are reliable.

## Validation required

This ADR becomes **Accepted** only after explicit owner approval. Revisit if evidence shows that the legacy core cannot be safely isolated or that a clean implementation is materially lower risk.
