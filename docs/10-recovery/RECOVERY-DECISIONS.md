# XPAY Recovery Decisions — M0

| | |
|---|---|
| **Mission** | XPAY-M0 — Legacy Recovery & Evidence Reconciliation |
| **Date** | 2026-12-04 |
| **Status** | Recommendations for human approval. Nothing in this document has been executed against production, the new Supabase project, or the historical artifacts. |
| **Depends on** | [LEGACY-INVENTORY.md](LEGACY-INVENTORY.md) · [DATABASE-RECOVERY-REPORT.md](DATABASE-RECOVERY-REPORT.md) · [BRANCH-RECONCILIATION.md](BRANCH-RECONCILIATION.md) |

---

## 1. What M0 Proved (evidence-backed)

1. **The database backup is valid and complete.** 100/100 tables restored in an isolated PostgreSQL 17.12; the audit's "recovery blocker" tables (§4.3) all exist **with production data**. The best-case branch of the audit's §12 recovery tree is confirmed.
2. **The storage backup is empty because storage was empty.** `storage.objects = 0`. Nothing to recover, nothing lost.
3. **Production ≠ main.** 26 backend branches from the `462a693` fork + control-plane-v2 + hotpatches were the live system; transactions continue in the DB until 2026-11-08, six weeks past main's last commit.
4. **Observer and Orchestrated modes are not theory.** Production data contains 15 DIRECT_OBSERVER and 21 ORCHESTRATED provider connections, and the two newest branches (2026-11-10, backend + frontend) implement Stripe Observer — the direction the XPAY blueprint defines.
5. **The audit's security findings are re-confirmed on current evidence** (see §4) — including three findings now verifiable directly in the restored data (28 `sk_live` keys, 50 plaintext API keys, 54 `whsec_` secrets).

## 2. Mapping Between Taxonomies

The M0 mission taxonomy maps onto the blueprint's ADR-0001 register as follows (both remain valid; this document uses the mission's terms):

| M0 (this mission) | Blueprint / ADR-0001 | Meaning |
|---|---|---|
| REUSE | KEEP | validated & compatible — carry forward as-is |
| RECOVER | ADAPT | valuable, exists in branches/DB — recover with bounded changes + review |
| REBUILD | REBUILD | required but unsafe/inadequate — reimplement |
| REJECT | ARCHIVE / DROP | historical evidence only / eliminate |
| UNKNOWN | — | pending product decision (must be resolved before M1 scope freeze) |

## 3. Module Decisions (consolidated from Branch Reconciliation §9)

| # | Module | Verdict | Conditions / next step | Owner gate |
|---|---|---|---|---|
| 1 | V3.1 API contract, module skeleton, envelope | REUSE | Freeze as XPAY v1 internal baseline; deviations via ADR | Product |
| 2 | Checkout sessions + hosted/embedded checkout | REUSE | Merge 2 checkout recover-branches after review | Tech lead |
| 3 | Transactions / merchant / stores / finance read-model | REUSE | Strip raw payloads (S12), validate UUIDs | Tech lead |
| 4 | Treasury physical wallets | REUSE | Verify squash parity vs branch | Tech lead |
| 5 | Customer CRM read-model v2 | RECOVER | Extract DDL from restored DB into versioned migration; wire projector or accept read-only state | Tech lead |
| 6 | Payout engine (v42 lineage) | RECOVER | Security + idempotency review; replace ops-script writes; then strategic merge | Tech lead + Security |
| 7 | MisticPay PIX adapter | RECOVER | Promote to first-class provider adapter behind the adapter interface | Tech lead |
| 8 | Stripe webhook signature verification (S1 fix) | RECOVER | Adapt `stripe-webhook-verification.service` to merged code; negative tests forged/unsigned | Security |
| 9 | Control plane (admin RBAC + audit) | RECOVER | Base = `feat/control-plane-v2-live-ops` (includes PR #29 hardening); pen-test before any admin access | Security |
| 10 | Stripe Observer mode | RECOVER | Merge vivachurch (backend) + stripe-observer (frontend) as the first XPAY Observer implementation | Product + Tech lead |
| 11 | Provider Routing V2 | RECOVER + EXTEND | Wire resolver into payment core; persist decisions (table exists, 0 rows); health/failover deferred by design | Tech lead |
| 12 | Password recovery | REUSE + IMPROVE | Add rate limiting + session invalidation | Security |
| 13 | Developer secrets UI | REUSE | Keep UI; crypto core is REBUILD (below) | — |
| 14 | Secrets architecture (vault encryption, key hashing) | REBUILD | Encrypt credentials at rest; hash API keys (show-once); no indefinite reveal | Security |
| 15 | Auth middleware + RBAC | REBUILD | Fail-fast on missing secret; iss/aud/role checks; adminGuard | Security |
| 16 | Admin platform surfaces | REBUILD | Real data via control plane; no fake 200s | Product |
| 17 | Risk engine | REBUILD | Start from `merchants.risk_score` truth; no mock | Product |
| 18 | Settlement job | REBUILD (refactor) | Status-guarded claim + locking; reconcile hold semantics | Tech lead |
| 19 | Legacy per-method routing | REJECT | After Routing V2 ships | — |
| 20 | Hotpatch/docker-commit deployment | REJECT | CI/CD images only from M1 onward | Tech lead |
| 21 | Frontend finance-v4 orphan tree (3 branches) | REJECT | Historical evidence; do not merge | — |
| 22 | XPAY Expert service orders | UNKNOWN | Product decision needed (see §6-D) | Product |
| 23 | PagarPIX v3 vs MisticPay dual PIX | UNKNOWN | Product/tech decision needed (see §6-E) | Product + Tech lead |

## 4. Security Findings — Re-validated Status (from audit S1–S14 + new M0 evidence)

| ID | Audit finding | M0 re-validation | Evidence |
|---|---|---|---|
| S1 🔴 | Stripe webhook: no signature verification | **CONFIRMED, UNCHANGED on main** | `src/modules/payments/controllers/stripe.webhook.ts:117` — `const event = req.body;`; zero `constructEvent`/signature refs in handler. Fix exists only in `feat/finance-v4-provider-release-sync`. |
| S2 🔴 | JWT fallback secret hardcoded | **CONFIRMED** | `src/middleware/auth.middleware.ts:9` — fallback string still committed. |
| S3 🔴 | Vault credentials plaintext at rest + returned by API | **CONFIRMED + QUANTIFIED** | `gateway.controller.ts:69,84` returns `credentials`; restored DB: **28 `sk_live`, 23 `sk_test`, 54 `whsec_`** across 77 vaults. |
| S4 🟠 | IDOR/mass-assignment on vaults | CONFIRMED (code unchanged on main) | audit evidence stands |
| S5 🟠 | `passwordHash` leak in profile | CONFIRMED (code unchanged) | audit evidence stands |
| S6 🟠 | No RBAC / self-activated merchants | CONFIRMED | DB: 27/29 merchants active with `kyc_status=not_submitted` |
| S7 🟠 | API keys & webhook secrets plaintext, re-revealable | **CONFIRMED + QUANTIFIED** | 50 plaintext keys (22 test/28 live); scopes unenforced |
| S8–S12 🟠/🟡 | Rate limiting, CORS, webhook HMAC, settlement race, PII in logs | CONFIRMED (unchanged; static re-check) | audit evidence stands |
| S13 🟡 | JWT in localStorage, no CSP | CONFIRMED | frontend main unchanged |
| S14 🟢 | Repo hygiene (.bak files, dup deps) | CONFIRMED + extended | incident .bak artifacts enumerated in inventory §3 |
| **N1 (new)** | **`.env` committed on frontend main** | **NEW M0 finding** | contains `DATABASE_URL` — remove + rotate |
| **N2 (new)** | **Supabase Vault secret material inside the dump** | **NEW M0 finding** | `vault.secrets` COPY data present (not restorable in isolation) — rotate anything it may hold |
| **N3 (new)** | **All 15 DB role password hashes inside the dump** | **NEW M0 finding** | dump = credential artifact; encrypted storage mandatory |
| **N4 (new)** | **No RLS on core financial tables** (defense-in-depth gap) | **NEW M0 finding** | mitigated today by zero anon/authenticated grants on public schema; must be designed properly in new Supabase schema (blueprint §8.4) |
| **N5 (new)** | **Production ran 6 weeks past last main commit on unpinned lineage** | **NEW M0 finding** | DB tx range → 2026-11-08; unreproducible state — this is why ADR-0001 partial rebuild is the right call |

**Go-live security gate remains BLOCKED** until S1–S3, S7 remediations land with tests (blueprint Security Baseline §4), plus N1–N3 rotations.

## 5. Credential Rotation Register (mandatory before any traffic)

| Credential | Exposure evidence | Rotation action |
|---|---|---|
| 28 Stripe **live** secret keys (vaults) | DB plaintext | Re-enter into encrypted vault post-M2; revoke old keys in Stripe dashboard |
| 23 Stripe test keys | DB plaintext | Rotate (low risk, still rotate) |
| 54 webhook signing secrets (`whsec_`) | DB plaintext | Rotate via endpoint/dashboard per store |
| 50 store API keys | DB plaintext | Regenerate (show-once); notify merchants |
| JWT secret (incl. committed fallback) | git + runtime | New secret, fail-fast, invalidate all sessions |
| Database role passwords (15 roles) | dump | New Supabase project = new credentials; never reuse |
| Frontend `DATABASE_URL` in committed `.env` | git (frontend main) | Remove file from repo + rotate that DB credential |
| Supabase Vault secrets | dump (encrypted blob) | Assume compromised; re-create secrets in new KMS |
| Resend / OpenRouter keys (backend env) | env-only (not in git) | Rotate anyway per baseline |
| VPS SSH host keys | n/a (VPS retired) | none — infra decommissioned |

## 6. Pending Human Decisions (M1 gate)

| ID | Decision | Options | M0 recommendation |
|---|---|---|---|
| **A** | Ratify ADR-0001 (Partial Rebuild) | accept / revisit | **Accept** — M0 evidence strengthens the case (production lineage unreproducible, but data + branches recoverable) |
| **B** | Strategic merge order for M1 | (1) security-first: S1 fix → payout v42 → control-plane-v2 → observer; (2) feature-first | **Security-first (1)** — nothing ships before S1/S2/S3 fixes |
| **C** | New Supabase schema source | (a) derive from restored DDL; (b) derive from blueprint logical model, map legacy in | **(b) with (a) as reference** — blueprint §8.2: physical schema from validated flows + recovered evidence; legacy DDL is input, not template |
| **D** | XPAY Expert (service orders) | in-scope / out-of-scope for MVP | **Out-of-scope for MVP** (near-zero usage: 1 order); keep branches + tables as evidence |
| **E** | PIX strategy | MisticPay adapter (misticpay + pix-d1 lineage) vs PagarPIX v3 core | **Decide by provider contract status**; M0 notes MisticPay has the production runtime + 102 tx; PagarPIX v3 is a newer independent fork with its own migration set |
| **F** | Data migration scope for pilot | full history vs merchants+stores+vaults(re-keyed) vs fresh-start | **Recommend: migrate merchants/stores/customers/transactions history + payout statements; do NOT migrate balances until the 6 wallet drifts are reconciled; re-enter all credentials fresh** |
| **G** | `admin.xpayments.digital` repo | fold into control plane / keep separate / archive | Needs product input (not blocking M1 backend work) |
| **H** | Branch archival | archive 18 merged/duplicate branches now or after M1 | **After M1 strategic merges** (avoid losing re-verification anchors) |

## 7. M1 Readiness Assessment

**Recommendation: PROCEED TO M1 (implementation), gated on decisions A, B, F above.**

Rationale:
- The single most valuable recovery artifact (the database) is **validated, complete, and restorable** — the best case of the audit's decision tree.
- The recovery set is clearly identified (§3 table) with production-data proof for every RECOVER item.
- Security blockers are precisely scoped (S1–S3, S7 + N1–N4) with fixes located in branches or designed in the baseline.
- The newest product direction (Observer mode) exists as coherent backend+frontend branches ready for strategic merge.

**Hard constraints carried into M1 (from the mission):**
1. No legacy branch is merged without dependency + security review (no auto-integration).
2. No restore into the new Supabase project; legacy data only migrates via designed, dry-run, owner-approved ETL (Legacy Recovery Plan R5).
3. No live payments until the security baseline go-live gate passes with evidence.
4. All §5 credentials rotated before opening any environment to traffic.

## 8. Artifact & Evidence Index (M0 working directory)

| Evidence | Path (sandbox) |
|---|---|
| Original backups (untouched) | `/home/z/my-project/upload/` |
| Working copies + SHA-256 ledger | `/home/z/xpay-m0/work/`, `/home/z/xpay-m0/evidence/BACKUP-HASHES.txt` |
| Decompressed dump | `/home/z/xpay-m0/work/cluster.sql` |
| Restore log (31 errors) | `/home/z/xpay-m0/evidence/restore.log` |
| Schema inventories (tables/columns/constraints/FKs/indexes/functions/triggers/enums/RLS/grants/sequences) | `/home/z/xpay-m0/evidence/*.txt` |
| Table row counts (dump-static + restored) | `dump_copy_rows.txt`, `table_counts.txt` |
| docx extraction (FX + Payout Requests v1) | `/home/z/xpay-m0/evidence/alteracoes-tecnicas-docx.txt` |
| Isolated PG cluster | `/home/z/xpay-m0/pg/` (port 55432, localhost only) |
| Repo clones (backend, checkout, blueprint) | `/home/z/xpay-m0/repos/` |

The isolated cluster and working copies remain available for M1 migration design (dry-run ETL source). They contain live secret material and must remain access-restricted and be destroyed after migration sign-off.

**Post-M0 status note (sandbox reset, 2026-12-04):** the analysis sandbox described above was destroyed by a platform reset after these reports were published. Nothing irreplaceable was lost: the original backups remain untouched (SHA-256 re-verified post-reset: `6ce4efa9…` DB dump, `8739c76e…` storage ZIP), all findings are preserved in these published reports, and the isolated-restore procedure (Database Recovery Report §2) is fully repeatable from the archive. For M1 dry-run ETL, re-execute the isolated restore from the original backup. The destruction of the working set also completes, ahead of schedule, the containment goal above: no copy of the live secret material remains outside the original backup archive and the reports' aggregate counts.
