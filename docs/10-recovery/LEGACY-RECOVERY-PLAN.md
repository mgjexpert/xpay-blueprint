# XPAY Legacy Recovery Plan

**Document:** DOC-05  
**Status:** Draft execution plan

## 1. Objective

Recover useful functionality and evidence from the historical XPAYMENTS repositories, branches, database backups and infrastructure records without importing unsafe assumptions or recreating undocumented production behavior.

The chosen strategy is **partial rebuild / selective recovery**. Legacy code and data are evidence and candidate assets, not automatic architecture requirements.

## 2. Known source assets

Historical repositories identified:
- `nexflowx-hub/xpayments.digital` — website/dashboard.
- `nexflowx-hub/backend.xpayments.digital` — backend/API.
- `nexflowx-hub/checkout.xpayments.digital` — hosted checkout.

Historical audit reported a backend with a functional Stripe-centric core, additional functionality distributed across unmerged branches and VPS hotpatches, hidden production-only database structures, frontend/backend contract mismatches and material security weaknesses. The VPS was unavailable during that audit; production lineage is therefore not fully verifiable.

Database backup files mentioned for investigation:
- `vqdcvanwthumgvjqqexg.storage.zip`
- `db_cluster-11-11-2026@09-35-25.backup.gz`

The backups have not been validated by this plan. Do not assume they are complete, restorable or safe.

## 3. Evidence preservation

1. Preserve original archives and repository references unchanged.
2. Record SHA-256 checksums, file sizes, timestamps and provenance.
3. Create immutable working copies.
4. Never restore historical backups over the new Supabase project.
5. Restore only into an isolated, access-restricted PostgreSQL environment with no production network connectivity.
6. Disable outbound integrations and scheduled jobs during inspection.
7. Treat all historical secrets as compromised until rotated.

## 4. Recovery sequence

### R0 — Inventory
- Record repository default branches, tags, branch list, PRs and commit history.
- Inventory environment templates, CI workflows, Docker files, Prisma schema and migrations.
- Identify committed secret files and rotate exposed credentials.
- Inventory frontend API calls and compare with backend routes.

### R1 — Database examination
- Identify archive formats and PostgreSQL version.
- Verify checksums and archive integrity.
- Restore to isolated Postgres.
- Export schema-only representation and table/column/index/constraint inventory.
- Compare with Prisma schema, migration history and application queries.
- Identify SQL-only tables, columns and indexes.
- Validate row counts and referential integrity without copying sensitive records into documentation.

### R2 — Branch and hotpatch reconciliation
- Classify each branch/patch by feature and dependency.
- Recover relevant code into reviewable commits.
- Do not merge a branch solely because it existed in production.
- Identify schema dependencies and migrations for each recovered feature.
- Re-run tests and security review on each candidate.

### R3 — Contract reconciliation
- Extract every frontend API call.
- Compare routes, request schemas, response schemas and auth expectations.
- Label each integration as implemented, partial, mock, missing or incompatible.
- Remove or replace mock/fake-success behavior before pilot.

### R4 — Selective adoption
Each component receives one decision:
- **KEEP:** validated and compatible.
- **ADAPT:** useful after bounded changes.
- **REBUILD:** required but unsafe or structurally inadequate.
- **ARCHIVE:** retained as historical evidence only.
- **DROP:** unnecessary or unsafe.

### R5 — Migration design
- Map source entities to the approved canonical model.
- Define transformations, deduplication and reconciliation rules.
- Identify financial records requiring manual validation.
- Produce dry-run reports and exception lists.
- Require owner approval before any production data migration.

## 5. Financial data safeguards

Wallets, balances, transactions, payouts and settlements require special treatment. Do not infer balances from incomplete records. Reconcile source transactions, movements, provider references and timestamps. Preserve original identifiers and provenance. Any discrepancy must be quarantined for review rather than silently corrected.

## 6. Deliverables

- Legacy repository and branch inventory.
- Backup integrity and restore report.
- Schema comparison and hidden-structure register.
- Frontend/backend API parity matrix.
- Security remediation matrix.
- KEEP/ADAPT/REBUILD/ARCHIVE/DROP register.
- Canonical data mapping and migration plan.
- Evidence-backed go/no-go recommendation.

## 7. Stop conditions

Stop and escalate if:
- Backup integrity cannot be established.
- PostgreSQL version/format prevents safe restoration.
- Financial records lack traceable source references.
- Historical secrets or personal data are exposed.
- Schema drift cannot be reconciled.
- A migration would overwrite or mutate the new Supabase environment.
- A proposed recovery path bypasses required security controls.
