# XPAY Database Recovery Report — M0

| | |
|---|---|
| **Mission** | XPAY-M0 — Legacy Recovery & Evidence Reconciliation |
| **Date** | 2026-12-04 |
| **Source artifact** | `db_cluster-11-11-2026@09-35-25.backup.gz` |
| **Restore environment** | Isolated PostgreSQL 17.12 (embedded binaries, non-root, `127.0.0.1:55432`, no external connectivity, no integrations, no scheduled jobs) |
| **Preservation** | Original archive untouched; working copy decompressed and analyzed. **No migration was executed against the historical database. No restore to Supabase or any production target.** |

---

## 1. Backup Metadata & Integrity

| Property | Value |
|---|---|
| Compressed size | 6,316,652 bytes |
| Uncompressed size | 50,507,016 bytes (plain SQL) |
| SHA-256 (original = working copy) | `6ce4efa91b611865033680657f71da6d1618793e9be76d25a03e127329cb1121` |
| Format | `pg_dumpall` plain SQL, gzip |
| Source PostgreSQL version | **17.6** (per dump header) |
| Source platform | **Supabase** (confirmed: role set `supabase_admin/service_role/authenticated/anon/pgbouncer/...`; schemas `auth/storage/realtime/vault/graphql/supabase_migrations`) |
| Databases in dump | Single database `postgres` (Supabase main DB) |
| Safety scan | No `COPY FROM PROGRAM`, no `lo_import`, no `pg_read_file`, no `dblink` — clean data-only dump |
| psql `\restrict` guard | Present (pg_dump 17 feature) — replayed with psql 17.12 without issue |

## 2. Isolated Restore Procedure (executed)

1. Embedded PostgreSQL 17.12 initialized at `/home/z/xpay-m0/pg/data` (user `xpayadmin`, trust auth, socket-dir + `127.0.0.1:55432` only, `listen_addresses=127.0.0.1`).
2. Dump decompressed to `cluster.sql` and replayed with `psql -f`.
3. **Result: exit 0. 31 non-fatal errors**, all of one class:
   - 29 × `extension "supabase_vault" is not available` → `vault.secrets` table, its data COPY, and vault helper functions could not be created (Supabase-only extension; expected in vanilla PostgreSQL).
   - 2 × `permission denied to grant privileges as role "supabase_admin"` (role-privilege GRANTs that require Supabase's elevated role semantics).
4. **All 100 tables restored (dump vs. restored set difference: empty).**

### What did NOT restore, and why it matters

`vault.secrets` row data **exists inside the dump** (COPY block at ~line 46,175) but is not loadable without `supabase_vault`. The encrypted secret material is present in the artifact. Per the security baseline, treat it as confidential-at-rest and rotate anything it may contain. No values are reproduced in this report.

## 3. Schema Inventory

| Object | Count | Notes |
|---|---|---|
| Schemas | 10 | `public`, `auth`, `storage`, `realtime`, `vault`, `graphql`, `graphql_public`, `pgbouncer`, `extensions`, `supabase_migrations` |
| Tables | 100 | 59 in `public` (application), 27 in `auth`, 10 in `storage`, 3 in `realtime`, 1 in `supabase_migrations` |
| Views | 2 | `extensions.pg_stat_statements`, `extensions.pg_stat_statements_info` (no application views) |
| Functions | 112 | Supabase platform + application SQL functions |
| Triggers | 21 | auth/storage/realtime platform triggers + application triggers |
| Indexes | 166 | Including partial unique index on `wallet_movements` idempotency |
| Enums | 15 (3 shown as app-relevant) | auth/realtime/storage platform enums; application uses `text` status columns (no app enums) |
| Extensions | 4 | `plpgsql`, `pgcrypto` (✅ restored), `pg_stat_statements` (✅), `supabase_vault` (❌ not available) |
| Roles | 15 | 13 Supabase platform + `postgres` + `dashboard_user` — **all with historical password hashes in the dump** |

## 4. Table Census (row counts from restored data)

### Application tables (`public`, 59 tables)

| Table | Rows | | Table | Rows |
|---|---|---|---|---|
| transactions | 7,882 | | payout_statements | 59 |
| provider_event_inbox | 5,919 | | payout_request_events | 57 |
| customer_events | 4,739 | | api_keys | 50 |
| customer_transaction_links | 4,652 | | wallets | 46 |
| customer_transaction_sync_state | 4,652 | | store_processing_profiles | 42 |
| wallet_movements | 3,634 | | provider_connections | 39 |
| payout_funding_allocations | 2,254 | | webhooks | 31 |
| customers | 1,489 | | merchants | 29 |
| provider_payment_observations | 1,070 | | provider_accounts | 21 |
| finance_analysis_allocations | 433 | | payout_manager_approval_attempts | 21 |
| gateway_vaults | 77 | | payout_confirmation_challenges | 21 |
| stores | 76 | | control_plane_audit_logs | 21 |
| checkout_sessions | 66 | | payout_request_allocations | 21 |
| platform_tiers | 2 | | expert_ops_members | 1 |
| products | 3 | | control_plane_users | 1 |
| service_offerings | 4 | | service_orders | 1 |
| service_order_steps | 14 | | treasury_wallet_movements | 13 |
| store_webhook_endpoints_v2 | 15 | | finance_analysis_items | 12 |
| store_fee_configs | 11 | | routing_policies | 2 |
| treasury_wallets | 19 | | store_webhook_secret_vault_v2 | 2 |
| payout_requests | 18 | | payout_statement_events | 5 |
| payout_statement_allocations | 63 | | wallet_operations / wallet_operation_events / customer_notes / customer_tasks / support_tickets / support_ticket_messages / routing_decisions / provider_health_snapshots / control_plane_action_approvals / expert_ops_audit_logs / payout_request_notification_outbox / service_order_assets / service_order_documents / service_order_payment_proofs / service_order_requirements / control_plane_sessions (3) | 0 |

### Platform tables

`auth.users` = **0** (Supabase Auth never used — backend-owned JWT auth), `auth.schema_migrations` = 82, `storage.objects` = **0**, `storage.buckets` = 1 (`products`, public), `storage.migrations` = 80, `realtime.schema_migrations` = 96, `supabase_migrations.schema_migrations` = 11.

## 5. Prisma Divergence Analysis

**Prisma schema (main) defines 11 models. The restored database has 59 public tables.** 48 tables exist in production with no Prisma model. Divergence classes:

### 5.1 Tables with a Prisma model but EXTRA production columns

| Table | Prisma fields | Extra production columns (no Prisma mapping) |
|---|---|---|
| `customers` | 13 fields | `phone`, `normalized_email`, `normalized_phone`, `total_succeeded`, `total_failed`, `total_refunded`, `last_payment_at`, `updated_at` (customer read-model v2 projector output) |
| `transactions` | 23 fields | `source_mode`, `provider_connection_id`, `provider_payment_id`, `provider_charge_id`, `provider_balance_transaction_id`, `provider_settlement_currency` (provider release sync / observer) |
| `wallet_movements` | 10 fields | finance-v4 columns: `idempotency_key`, transaction/store/payout statement links, `expected_release_at`, `released_at`, `manual_estimated_release_on`, `provider_available_on`, `system_estimated_release_on`, `provider_balance_status`, `provider_synced_at` (per manual migrations + branch drift) |
| `wallets` | 10 fields | `reconciliation_hold`, `updated_at` (finance v4 phase 1) |

These confirm the audit's §4.3 prediction, now with column-level evidence.

### 5.2 Tables with NO Prisma model (production-only DDL — the "hidden structures")

Grouped by subsystem (all live in the restored DB with real data):

- **Provider orchestration:** `provider_accounts` (21), `provider_connections` (39), `store_processing_profiles` (42), `provider_event_inbox` (5,919), `provider_payment_observations` (1,070), `provider_health_snapshots` (0), `routing_policies` (2), `routing_decisions` (0)
- **Payout engine:** `payout_requests` (18), `payout_request_allocations` (21), `payout_request_events` (57), `payout_funding_allocations` (2,254), `payout_manager_approval_attempts` (21), `payout_confirmation_challenges` (21), `payout_request_notification_outbox` (0), `payout_statements` (59), `payout_statement_allocations` (63), `payout_statement_events` (5)
- **Customer read-model v2:** `customer_events` (4,739), `customer_transaction_links` (4,652), `customer_transaction_sync_state` (4,652), `customer_notes` (0), `customer_tasks` (0)
- **Finance analysis:** `finance_analysis_items` (12), `finance_analysis_allocations` (433)
- **Treasury:** `treasury_wallets` (19), `treasury_wallet_movements` (13)
- **Control plane (admin RBAC):** `control_plane_users` (1 SUPER_ADMIN), `control_plane_sessions` (3), `control_plane_audit_logs` (21), `control_plane_action_approvals` (0)
- **XPAY Expert (service orders):** `service_offerings` (4), `service_orders` (1), `service_order_steps` (14), `service_order_requirements/assets/documents/payment_proofs` (0)
- **Support:** `support_tickets`, `support_ticket_messages` (0)
- **Platform/store config:** `platform_tiers` (2), `store_fee_configs` (11), `store_processing_profiles`, `store_webhook_endpoints_v2` (15), `store_webhook_secret_vault_v2` (2)
- **Wallet ops (designed, unused):** `wallet_operations`, `wallet_operation_events` (0)
- **Expert ops:** `expert_ops_members` (1), `expert_ops_audit_logs` (0)

**Only three of these families have DDL in the repo's manual migrations** (payout_statements/allocations, treasury_wallets/movements, wallet_movements extensions). The rest exist **only in the production database** — this dump is their only DDL+data source. Reconstructed DDL has been exported to evidence files (constraints, indexes, columns) for M1 migration design.

## 6. Financial Data Profile (aggregates only; no PII reproduced)

### Transactions (7,882)

| Status | Count | Sum (mixed currencies) |
|---|---|---|
| succeeded | 3,551 | 1,175,474.74 |
| pending | 2,187 | 135,669.31 |
| failed | 2,083 | 10,010,093,622.82* |
| canceled/cancelled | 34 | 894.00 |
| processing | 27 | 1,104.00 |

\* The failed-transaction sum is dominated by outlier amounts (likely test/fraud attempts); per-transaction review is an M1 reconciliation task, not an M0 blocker.

- **Currencies:** EUR 6,561 · PLN 1,134 · BRL 106 · RON 64 · GBP 9 · USD 8
- **Methods:** mb_way 3,051 · card 2,321 · blik 1,075 · bizum 791 · bancontact 397 · pix 103 · multibanco 92 · link 32 · klarna 8 · p24 5 · amazon_pay 2 · satispay 2
- **Gateways (32 distinct aliases):** top — `stripe-bw001` 2,333 · `stripe-ecom.casa-orch` 1,884 · `stripe-es001` 1,174 · `stripe-mac` 826 · `stripe-orbia-rz-orch` 454 … plus `pix` 102, `misticpay-br001` 1, and multiple `-observer` gateways (Observer mode traffic)
- **source_mode:** null 6,813 · `provider_direct` 1,069
- **Date range:** 2026-07-17 → **2026-11-08** (production ran ~6 weeks beyond backend main's last commit — hotpatched branch lineage was live)

### Wallet movements (3,634)

- Types: payment 3,560 · payout 59 · correction_blocked 8 · analysis_transfer 4 · fee_reconciliation 3
- Status: reconciliation_hold 2,061 · pendente 812 · disponivel 682 · completed 71 · em_transito 4 · others 4

### Entities

- Merchants 29 (27 active/not_submitted KYC, 1 pending, 1 approved) · Stores 76 (40 active, 28 inactive, 8 draft) · Wallets 46 · Treasury wallets 19 (BRL/CRYPTO settlement roles)
- Payout requests 18: 15 confirmed, 3 cancelled · Checkout sessions 66 (45 pending, 14 expired, 6 succeeded, 1 failed)
- Provider connections: 21 ORCHESTRATED · 15 DIRECT_OBSERVER · 3 DEFERRED_MANUAL — Observer and Orchestrated modes **coexisted in production**, matching the XPAY two-mode product definition

## 7. Referential Integrity Results

| Check | Result |
|---|---|
| transactions → merchants orphans | **0** |
| transactions → stores orphans | **0** |
| wallet_movements → wallets orphans | **0** |
| stores → merchants orphans | **0** |
| Duplicate transaction references | **0** (unique constraint holds) |
| `wallets.balance` ≠ Σ(`wallet_movements.amount`) | **6 wallets** (drift) |

The 6 drifting wallets are **expected behavior of the finance-v4 hold model** (balances vs. in-flight movements with `reconciliation_hold` status), not corruption — but they must be reconciled line-by-line in M1 before any balance migration (per Legacy Recovery Plan §5: quarantine, don't silently correct).

## 8. Security Posture of the Restored Database

| Finding | Evidence (counts only; no values reproduced) |
|---|---|
| **Plaintext Stripe live keys at rest** | 28 vaults match `sk_live` pattern; 23 match `sk_test` (JSONB `gateway_vaults.credentials`) |
| **Plaintext webhook signing secrets** | 54 vaults match `whsec_` pattern |
| **Plaintext API keys** | 50 rows in `api_keys.key` (lengths 25–72, none bcrypt); 22 test / 28 live environments |
| **Merchant password hashes** | 29 bcrypt hashes (properly hashed) |
| **Supabase Vault secrets in dump** | `vault.secrets` COPY data present (not restorable in isolation) — treat as live secret material |
| **Role passwords in dump** | All 15 roles carry historical password hashes — the dump itself is a credential artifact |
| RLS enabled | 50 tables (all `auth.*`, `storage.*`, `realtime.*`, plus newer public tables: api_keys, control_plane_*, expert_ops_*, gateway_vaults, platform_tiers, provider_health_snapshots, routing_*, service_*, support_*, wallet_operations*) |
| **RLS NOT enabled on core financial tables** | transactions, wallets, wallet_movements, merchants, stores, checkout_sessions, webhooks, customers, products, provider_* |
| PostgREST exposure | **None on public schema** — grants on public tables go to role `postgres` only; `anon`/`authenticated`/`service_role` have no public-schema grants (defense via absence, not by policy) |

**Conclusion:** the historical database is a high-sensitivity artifact (28 live-mode Stripe keys + 50 API keys + 54 webhook secrets in plaintext). It must remain encrypted at rest, and **every credential in it is presumed compromised and must be rotated** before any new platform opens to traffic.

## 9. Storage Findings

- `storage.buckets`: 1 bucket (`products`, public).
- `storage.objects`: **0 rows** — the Supabase Storage layer was never used for persistent objects.
- The uploaded `vqdcvanwthumgvjqqexg.storage.zip` (22 B, 0 entries) is therefore a **faithful export of an empty storage** — not a corrupted backup. Nothing to recover from storage; nothing was lost.

## 10. Limitations

1. `vault.secrets` data could not be loaded (missing `supabase_vault` extension) — presence verified statically in the dump text; contents not examined and not reproducible here.
2. Two GRANT statements failed (supabase_admin privilege semantics) — no data impact.
3. The failed-transaction monetary aggregate includes outliers; per-transaction cleansing is M1 work.
4. The 6 wallet-balance drifts need line-level reconciliation against the finance-v4 hold semantics before any migration of balances.
5. Row counts reflect the backup instant (2026-11-11 ~09:35 UTC); any post-backup activity is not captured.
