# XPAY-M0 Final Report — Legacy Recovery & Evidence Reconciliation

| | |
|---|---|
| **Mission** | XPAY-M0 — Legacy Recovery & Evidence Reconciliation (P0 gate before M1) |
| **Date** | 2026-12-04 |
| **Status** | Investigation complete. Awaiting human review and approval of the decisions in §6. |
| **Authority** | `docs/README.md` document map + `docs/10-recovery/LEGACY-RECOVERY-PLAN.md` (DOC-05) + ADR-0001 (Proposed) |
| **Detailed reports** | [LEGACY-INVENTORY.md](LEGACY-INVENTORY.md) · [DATABASE-RECOVERY-REPORT.md](DATABASE-RECOVERY-REPORT.md) · [BRANCH-RECONCILIATION.md](BRANCH-RECONCILIATION.md) · [RECOVERY-DECISIONS.md](RECOVERY-DECISIONS.md) |

---

## 1. Executive summary

M0 set out to answer one question: **what of the XPAYMENTS legacy is real, recoverable, and safe to build on?** The answer, backed by restorable data and branch-level forensics:

1. **The historical database is fully recoverable.** The Supabase cluster backup (`pg_dumpall`, PostgreSQL 17.6) restored **100/100 tables** in an isolated PostgreSQL 17.12 environment, including every table the prior audit (XPAY-001) flagged as "hidden production-only structures" — all populated with production data.
2. **Storage was empty by design, not by loss.** `storage.objects = 0`; the 22-byte storage ZIP is a faithful export of an empty bucket. Nothing to recover, nothing lost.
3. **Production ≠ git main.** The live system ran a **branch lineage + hotpatch** stack (26 backend branches forked at `462a693`, 2026-07-28) that was never merged: transactions in the database continue until **2026-11-08**, six weeks past main's last commit (2026-09-27). This is the decisive evidence behind ADR-0001 (partial rebuild): the production state is not reproducible from any single branch.
4. **The two product modes of the XPAY blueprint are not theory.** Production data contains 21 ORCHESTRATED and 15 DIRECT_OBSERVER provider connections, and the newest branches anywhere (backend `feat/vivachurch-stripe-observer-v1` + frontend `feat/stripe-observer-merchant-dashboard`, both 2026-11-10) implement Stripe Observer mode — the exact direction the blueprint defines.
5. **Every security finding from the prior audit is re-confirmed**, three of them now quantified directly from restored data: 28 plaintext `sk_live` Stripe keys, 50 plaintext API keys, 54 plaintext `whsec_` webhook secrets. Five new findings (N1–N5) were added, including a committed `.env` on frontend main and Supabase Vault secret material inside the dump.

**Recommendation: PROCEED to M1, gated on human decisions A, B and F (§6).** The evidence base is validated; the recovery set is precisely identified; the security blockers are precisely scoped.

## 2. What was done (method, briefly)

| Step | Method | Result |
|---|---|---|
| Backups identified & validated | SHA-256 of originals (untouched) vs working copies; format/file forensics | 1 valid DB dump + 1 empty-by-design storage ZIP |
| Isolated DB restore | Embedded PostgreSQL 17.12, `127.0.0.1:55432`, non-root, no external connectivity, no integrations, no jobs | 100/100 tables; 31 non-fatal errors, all Supabase-platform-specific (`supabase_vault` extension, 2 role GRANTs) |
| Schema & data inventory | Static dump parsing + live catalog queries | 10 schemas, 100 tables, 112 functions, 166 indexes, 21 triggers; row counts for all tables; full DDL export to evidence files |
| Prisma divergence | Prisma schema (11 models) vs restored DB (59 public tables) | 48 production-only tables; column-level extras on 4 mapped tables — column-level confirmation of the audit's §4.3 prediction |
| Branch forensics | Read-only analysis of all 68 non-main branches across 3 repos (no merges, no rebases) | Full lineage map; 5-way classification (REUSE/RECOVER/REBUILD/REJECT/UNKNOWN) at branch and feature level |
| Hotpatch correspondence | 11 deploy scripts on main vs branch tips and DB evidence | Production truth table: production image = main lineage + control-plane-v2 + payout v42 + misticpay, via docker-commit hotpatching |
| Security re-evaluation | Static re-check of all S1–S14 findings + data-level quantification | All confirmed; 5 new findings (N1–N5); credential rotation register produced |
| Referential integrity | Orphan/duplicate/drift queries on restored data | 0 orphans, 0 duplicates; 6 wallet-balance drifts (finance-v4 hold semantics — M1 reconciliation, not corruption) |

## 3. Key numbers

| Dimension | Value |
|---|---|
| Repositories censused | 3 core (backend 68 commits/43 branches · frontend 122/21 · checkout 60/4) + ecosystem context |
| Non-main branches classified | 68 total → ~42 carrying exclusive unmerged work |
| Tables restored | 100/100 (59 application tables in `public`) |
| Transactions | 7,882 (2026-07-17 → 2026-11-08); 3,551 succeeded ≈ €1.18M gross; 32 gateway aliases |
| Plaintext secrets at rest | 28 `sk_live` + 23 `sk_test` Stripe keys · 54 `whsec_` · 50 API keys — **all presumed compromised, all queued for rotation** |
| Wallet balance drifts | 6 (quarantined for M1 line-level reconciliation) |
| Feature verdicts | REUSE ×4 · RECOVER ×9 · REBUILD ×5 · REJECT ×4 · UNKNOWN ×2 (module level, RECOVERY-DECISIONS §3) |

## 4. Limitations of this investigation

1. **`vault.secrets` contents were not examined.** The Supabase Vault COPY data exists in the dump but cannot load without the `supabase_vault` extension. It is treated as live secret material; rotation is mandatory regardless of contents.
2. **The exact production binary is unrecoverable.** Production ran docker-commit images with in-place regex patches of compiled JS. The hotpatch scripts pin SHA-256 baselines of `dist/` artifacts, proving which lineage ran, but the final image itself no longer exists (VPS decommissioned).
3. **The failed-transaction monetary aggregate includes outliers** (≈ €10B sum across 2,083 failed tx — test/fraud amounts). Per-transaction cleansing is an M1 reconciliation task, not an M0 blocker.
4. **Row counts reflect the backup instant** (2026-11-11 ~09:35 UTC). Any post-backup activity is not captured.
5. **Two GRANT statements failed on restore** (Supabase role semantics) — no data impact, but the restored cluster is not a byte-perfect Supabase replica.
6. **Static security re-check only** for S4–S6, S8–S13: code was re-verified unchanged on main, but no dynamic exploitation testing was performed (M1 remediation will require negative tests per the Security Baseline §3).
7. **Ecosystem repositories** (admin.xpayments.digital, xpay.expert, atlaspay.world generations, NeXFlowX-Financial era) were inventoried at census level only — out of M0 core scope per DOC-05.

## 5. Red-line compliance (all held)

| Red line | Status |
|---|---|
| Original backups untouched | ✅ SHA-256 re-verified against ledger post-investigation |
| Working copies hashed | ✅ `evidence/BACKUP-HASHES.txt` |
| No restore into Supabase/production targets | ✅ Isolated PostgreSQL 17.12, localhost only |
| No migrations executed against historical DB | ✅ Read-only catalog queries |
| No secrets exposed in reports | ✅ Counts and patterns only; no values reproduced |
| No branch merged/rebased | ✅ Read-only forensics on `origin/*` refs |
| No deployment, no payment activation | ✅ Nothing deployed, nothing activated |

## 6. Decisions pending human approval (M1 gate)

| ID | Decision | M0 recommendation |
|---|---|---|
| **A** | Ratify ADR-0001 (Partial Rebuild) | **Accept.** M0 evidence strengthens the case: production lineage is unreproducible, but data + branches are recoverable. |
| **B** | M1 strategic merge order | **Security-first:** S1 webhook verification fix → payout v42 → control-plane-v2 → Observer. Nothing ships before S1/S2/S3 remediations. |
| **C** | New Supabase schema source | **Blueprint logical model as source, restored DDL as reference.** Legacy DDL is input, not template. |
| **D** | XPAY Expert (service orders) in MVP scope | **Out of scope** (near-zero usage: 1 order, 14 steps). Keep branches + tables as evidence. |
| **E** | PIX strategy: MisticPay adapter vs PagarPIX v3 | **Decide by provider contract status.** MisticPay has the production runtime (102 tx, live account); PagarPIX v3 is a newer independent fork with its own migrations. |
| **F** | Data migration scope for pilot | **Migrate merchants/stores/customers/transactions/payout statements; do NOT migrate balances** until the 6 wallet drifts are reconciled; re-enter all credentials fresh. |
| **G** | `admin.xpayments.digital` repo disposition | Needs product input; not blocking M1 backend work. |
| **H** | Branch archival timing | **After M1 strategic merges** (preserve re-verification anchors). |

Plus the standing security gate: **no live payments** until S1–S3, S7 remediations land with tests and the N1–N3 rotations complete (Security Baseline §4; RECOVERY-DECISIONS §4–5).

## 7. What M1 inherits

- **Backup archive + restore procedure (the durable evidence):** the M0 analysis sandbox (isolated cluster, decompressed dump, derived inventories, repo clones) was destroyed in a sandbox reset after these reports were published — it was always disposable. What persists: the original backup archive (SHA-256 re-verified post-reset), the complete findings in these published reports, and the repeatable isolated-restore procedure (Database Recovery Report §2). For M1 dry-run ETL (Legacy Recovery Plan R5), re-execute the isolated restore from the archive; do not treat the M0 cluster as a living artifact.
- **Recovery set** (RECOVERY-DECISIONS §3): the strategic-merge base is identified — main + control-plane-v2 + payout v42 + misticpay + observer, verified against the DB schema.
- **Credential rotation register** (RECOVERY-DECISIONS §5): mandatory before any environment opens to traffic.
- **Open questions** (LEGACY-INVENTORY §8): production branch identification, key liveness, ecosystem scoping, orphan-branch disposition.

M0 is complete. M1 (Supabase foundation + security-first strategic merges) may begin once decisions A, B and F are approved.
