# XPAY Legacy Inventory — M0 Evidence Reconciliation

| | |
|---|---|
| **Mission** | XPAY-M0 — Legacy Recovery & Evidence Reconciliation |
| **Date** | 2026-12-04 |
| **Status** | Evidence collected and reconciled; pending human review |
| **Inputs** | 2 backup artifacts, 3 legacy repositories (all branches), previous audit report (XPAY-001), blueprint documentation |
| **Companion reports** | [DATABASE-RECOVERY-REPORT.md](DATABASE-RECOVERY-REPORT.md) · [BRANCH-RECONCILIATION.md](BRANCH-RECONCILIATION.md) · [RECOVERY-DECISIONS.md](RECOVERY-DECISIONS.md) |

---

## 1. Backup Artifacts

| Artifact | Size | SHA-256 | Format | Validation |
|---|---|---|---|---|
| `db_cluster-11-11-2026@09-35-25.backup.gz` | 6,316,652 B (gzip) → 50,507,016 B | `6ce4efa91b611865033680657f71da6d1618793e9be76d25a03e127329cb1121` | Plain SQL `pg_dumpall`, source PostgreSQL **17.6 (Supabase)** | ✅ **Restorable — restored 100/100 tables in isolation** (see Database Recovery Report) |
| `vqdcvanwthumgvjqqexg.storage.zip` | 22 B | `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85` | ZIP archive — **EMPTY (0 entries)** | ✅ Valid ZIP structure, but contains no files |

**Key reconciliation finding on storage:** the empty storage ZIP is **consistent with the database** — `storage.objects` has **0 rows** and `storage.buckets` contains a single empty public bucket `products`. The production storage layer held no recoverable objects at backup time. No KYC documents, logos, or file assets are recoverable from storage; none existed.

**Originals preservation:** both originals remain untouched in the upload directory. Working copies with matching SHA-256 were created for all analysis. No migration, no restore to any production or Supabase target was performed.

---

## 2. Repository Census

| Repository | Role | Main commits | First → Last commit | Non-main branches |
|---|---|---|---|---|
| `nexflowx-hub/backend.xpayments.digital` | Backend API V3.1 | 68 | 2026-07-13 → 2026-09-27 | 43 |
| `nexflowx-hub/xpayments.digital` | Merchant frontend + dashboard | 122 | 2026-07-16 → 2026-09-16 | 21 |
| `nexflowx-hub/checkout.xpayments.digital` | Hosted checkout (pure client) | 60 | 2026-06-15 → 2026-09-09 | 4 |

**Total non-main branches across the three core repositories: 68** (the mission's "44 non-integrated branches" figure from earlier planning is reconciled as: 43 backend + frontend/checkout branches containing exclusive unmerged work ≈ 42–44 depending on counting squash-merged duplicates — see Branch Reconciliation §9).

### Backend at a glance (main)

- **Stack:** Express 5 + TypeScript + Prisma 5 (PostgreSQL), Stripe SDK 22, node:20-slim Docker (2-stage), port 3001.
- **Modules (17):** admin, ai, analytics, auth, checkout, commerce, customer read-model, developer, finance, gateway, merchant, payments, payout-statements, risk, routing, transactions, treasury, wallet.
- **Prisma models (11):** Merchant, Wallet, WalletMovement, Transaction, Customer, Product, Store, ApiKey, Webhook, CheckoutSession, GatewayVault.
- **Migrations on main:** 1 Prisma migration + 5 manual SQL (finance v4 phase 1/2, fee reconciliation hold, phase4 merchant contract, treasury physical wallets v1) + 1 ops DML script (pix-br-rollout).
- **Contract:** `APIContract.md` v3.1 — the documented interface both frontends consume (~55 endpoints).
- **No secrets tracked in git** across all branches (verified: no `.env`, keys, or PEM files committed on the backend).

### Frontend at a glance (main)

- **Stack:** Next.js 16 + React 19 + Tailwind 4 + shadcn/ui; Prisma/next-auth present but unused at runtime (pure API consumer).
- **Base URL:** `https://api.xpayments.digital/api/v1` (config default).
- **i18n:** en, pt-BR, fr, es.
- **Dashboard surfaces:** 54 merchant components + 15 admin components covering payments, finance v4, wallets, treasury, stores (Legacy + VNext), webhooks (3 generations), API keys, CRM, products, risk/KYC, FX, checkout branding, developer portal.
- **Mock status:** `src/lib/api/mock.ts` exists but has **zero imports on main** — the dashboard runs 100% against the real API. (Mock data remains dead code and a hygiene item.)
- ⚠️ **`.env` file committed to main** containing a `DATABASE_URL` key (value present in repo; must be treated as exposed and rotated).

### Checkout at a glance (main)

- **Architecture verified sound:** pure frontend client ("Smart Drop-in Checkout V3.1"), no database, no provider logic. All payment execution delegated to the master backend via `GET /checkout/session/{id}`, `POST /checkout/initiate`, polling every 3 s.
- **Methods rendered:** card (Stripe Elements), stripe_all (Apple Pay/Google Pay/Link), mb_way, bizum, multibanco, pix (QR + copy-paste).
- **Demo internal proxies** (`/api/checkout/initiate`, `/api/payment-links/*`) fall back to mock responses when no backend URL is set — demo-only, not used by hosted/embedded pages.

---

## 3. The Production Lineage Problem (decisive finding)

**GitHub `main` of the backend is not the system that ran in production.** Three independent evidence lines converge:

1. **The 40-day gap.** Backend main forked at commit `462a693` on 2026-07-28 and did not resume until 2026-09-06. **26 of the 43 non-main branches bifurcate exactly at `462a693`** and contain all August production work: payout funding v42 engine, finance dashboard v2, MisticPay PIX BR001, S2S methods (tag `prod-s2s-methods-20260803T141817Z` → commit `832929a`, **not in main**).
2. **Hotpatch scripts patch files that do not exist in main.** The 11 deploy scripts on main baseline SHA-256 of compiled `dist/` artifacts (`misticpay.service.js`, `pix.controller.js`, `misticpay.webhook.js`) whose sources are absent from main's `src/` — they live only in unmerged branches.
3. **The database confirms continued operation beyond main.** Restored transaction data runs **2026-07-17 → 2026-11-08** — six weeks *after* main's last commit (2026-09-27). Production ran the branch lineage + hotpatches, not main.

**Delivery practice evidence:** production updates were applied via `docker commit` image mutation + in-place regex patches of compiled JS (11 hotpatch scripts, 2026-09-12 → 2026-09-21), with rollback traps and health gates — non-reproducible from git alone. Incident forensics artifacts committed to the repo: settlement disabled in production 2026-07-25 (`app.ts.bak-disable-settlement`), Bizum rollback 2026-07-17 (`backups/bizum-*`), and a manual out-of-pipeline payout operation on 2026-07-27 executed in three iterations 07:04→07:15 (`scripts/ops/confirm-bw-payout-96102-operational-advance.*.bak.js`).

---

## 4. Historical Database At-a-Glance

Full detail in the [Database Recovery Report](DATABASE-RECOVERY-REPORT.md).

| Dimension | Value |
|---|---|
| Origin | **Supabase** (PostgreSQL 17.6) — confirmed by role set and schemas |
| Schemas | 10 (`public`, `auth`, `storage`, `realtime`, `vault`, `graphql`, `graphql_public`, `pgbouncer`, `extensions`, `supabase_migrations`) |
| Tables restored | **100/100** (59 in `public`) |
| Functions / triggers / indexes / types | 112 / 21 / 166 / 15 |
| `auth.users` (Supabase Auth) | **0** — authentication was backend-owned JWT, not Supabase Auth |
| Transactions | **7,882** (2026-07-17 → 2026-11-08); 3,551 succeeded ≈ €1.18M gross; 32+ gateway aliases |
| Providers in production data | Stripe (14 accounts), MisticPay (1), pix_d1 (3), manual_sepa, pix_static, crypto_static |
| Provider connections | 21 ORCHESTRATED · 15 DIRECT_OBSERVER · 3 DEFERRED_MANUAL |
| Merchants / stores / wallets | 29 / 76 / 46 (+19 treasury physical wallets) |
| Payout requests | 18 (15 confirmed, 3 cancelled) |
| Plaintext secrets at rest | **28 live Stripe keys (`sk_live`)**, 23 test keys, 54 webhook signing secrets (`whsec_`), 50 plaintext API keys |

---

## 5. Feature Presence Matrix

Where each major capability actually lives (M = main, B = unmerged branch, DB = production database only, F = frontend):

| Feature | Code on main | In branches | In DB | Frontend | Notes |
|---|---|---|---|---|---|
| Stripe card/redirect payments | ✅ | — | ✅ | ✅ | Only complete provider on main |
| Stripe webhook ingestion | ⚠️ **no signature verification** | fix in `feat/finance-v4-provider-release-sync` | ✅ inbox (5,919 events) | — | S1 security blocker |
| Checkout sessions + hosted checkout | ✅ | — | ✅ 66 sessions | ✅ | End-to-end contract works |
| Payout engine (requests/funding/statements) | partial (statements only) | `feat/payout-funding-v42`, `fix/payout-confirm-timeout`, `feat/finance-dashboard-v2-canonical` | ✅ full family (8 tables) | ✅ full UI | Engine is branch-only |
| MisticPay PIX runtime | ❌ | `feat/pix-misticpay-br001`, `feat/pix-d1-mypets`, `fix/pix-transparent-*` | ✅ 1 account, 102 PIX tx | ✅ render path | Production-only via hotpatch |
| Provider Routing V2 | dead code (resolver only) | `feat/routing-v2-crm-foundation` (merged) | ✅ `routing_policies` (2, v1) | — | Resolver never wired into payment core |
| Customer CRM read-model v2 | merged (projector dead code) | shadow worker branches (merged) | ✅ 4 tables, 14,043 rows | ✅ | Depends on hidden tables — restored |
| Treasury physical wallets | ✅ (manual SQL migration) | `feat/treasury-physical-wallets-api` (squash-merged) | ✅ 19 wallets, 13 movements | ✅ | |
| Control plane (admin RBAC) | ❌ | `feat/control-plane-v1/v2`, `fix/...-hardening` | ✅ 4 tables, 1 SUPER_ADMIN | partial | Branch-only |
| Stripe Observer mode | ❌ | `feat/vivachurch-stripe-observer-v1` (2026-11-10, post-main) | ✅ 15 DIRECT_OBSERVER connections, 1,070 observations | `feat/stripe-observer-merchant-dashboard` (post-main) | **Newest live work** |
| XPAY Expert service orders | ❌ | 3 sibling snapshot branches | ✅ 8 tables | — | |
| Support tickets | ❌ | — | ✅ 2 tables (0 rows) | ✅ | Schema shipped ahead of usage |
| Webhooks v2 (per-store) | partial | `feat/store-control-vnext` | ✅ `store_webhook_endpoints_v2` | ✅ | |
| FX quotes (BRL/USDT) | — | — | — | ✅ (main, via `/finance/fx-quotes`) | Frontend shipped; backend endpoint status: check |
| Password recovery | ✅ | `feat/password-recovery-20260912` (squash) | — | ✅ | Good design, needs rate limiting |
| Developer secrets reveal/rotation | ✅ (squash) | `feat/developer-secrets-hardening` | — | ✅ | Still plaintext at rest (S7) |
| Admin platform (real data) | ❌ mock | — | partial (control_plane) | mock views | Must be rebuilt (audit §14) |
| Risk engine | ❌ mock | — | `merchants.risk_score` only | mock | Must be rebuilt |

---

## 6. Related Ecosystem Repositories (context, not core scope)

The `nexflowx-hub` organization holds 67 public repositories. Beyond the three core repos, the XPAY lineage includes:

- **`admin.xpayments.digital`** — separate admin panel (TypeScript, 2026-09) — overlaps control-plane branches; needs scoping decision.
- **`app.xpayments.digital`** — archived earlier app generation.
- **`xpayments-docs`** — documentation repo.
- **Earlier/parallel generations:** `backend.xpay.expert` + `xpay.expert` + `checkout.xpay.expert` (2026-07); `atlaspay.world-*` (backend/frontend/checkout, 2026-07); `NeXFlowX-Financial/Fintech/Core`, `pay-nexflowx`, `checkout-nexflowx`, `Gates-NeXflowX` (2026-03→04 era); `Maestro` (private).
- These are **out of M0 core scope** but constitute the organizational history; none is required for recovery per the blueprint's scope (3 core repos + DB + storage).

## 7. Historical Change Documentation

`docs/ALTERACOES-TECNICAS-COMMITS-69d79b8-d91b17f.docx` (frontend, 2026-08-04) documents the FX Integration + Payout Requests v1 delivery directly on main (+3,586/−239, 24 files) — including the note that the payout-requests module was implemented directly on main instead of a dedicated branch. Extracted text preserved in M0 evidence (`/home/z/xpay-m0/evidence/alteracoes-tecnicas-docx.txt`).

## 8. Open Questions for Human Review

1. Which exact branch/image was running in production at shutdown (hashes in hotpatch scripts suggest the `462a693` lineage + control-plane-v2; the DB extends to 2026-11-08, past even vivachurch branch dates)?
2. Are the 28 `sk_live` Stripe keys still active? (Rotation is mandatory regardless; see Recovery Decisions §5.)
3. Should `admin.xpayments.digital` and `xpay.expert`/`atlaspay.world` generations be inventoried in M1, or scoped out permanently?
4. Disposition of the 3 orphan frontend branches (finance v4 alternative tree) — historical value only?
