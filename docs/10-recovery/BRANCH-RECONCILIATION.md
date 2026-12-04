# XPAY Branch Reconciliation — M0

| | |
|---|---|
| **Mission** | XPAY-M0 — Legacy Recovery & Evidence Reconciliation |
| **Date** | 2026-12-04 |
| **Scope** | All non-main branches across the 3 core repositories, classified per the M0 taxonomy: **REUSE / RECOVER / REBUILD / REJECT / UNKNOWN** |
| **Rule applied** | No branch was merged, rebased, or modified. Read-only forensics against `origin/*` refs. |

---

## 1. Census Summary

| Repository | Non-main branches | Merged into main (ref) | Squash/content already in main | Exclusive unmerged work |
|---|---|---|---|---|
| backend.xpayments.digital | 43 | 9 | ~8 | **~26** |
| xpayments.digital (frontend) | 21 | 7 | (included above) | **14** (incl. 3 orphans) |
| checkout.xpayments.digital | 4 | 2 | — | **2** |
| **Total** | **68** | **18** | **~8** | **~42** |

The mission brief's "44 non-integrated branches" is best explained as the backend's 43 non-main branches plus the checkout `feat/checkout-v2-performance` (or the 42–44 branches carrying exclusive work depending on counting squash duplicates). The exact, evidence-backed figure is above; nothing was auto-merged.

## 2. The Lineage Map (backend)

```
main: 528c8c9 (13/jul) ── ... ── 462a693 (28/jul) ──[40-DAY GAP]── ... ── 329c2f1 (27/set)
                                        │
                                        └──▶ 26 branches fork HERE (the "production lineage"):
                                             feat/finance-v4-provider-release-sync
                                             feat/payout-funding-v42-20260729T194929Z
                                             fix/payout-confirm-timeout-20260805
                                             feat/finance-dashboard-v2-canonical-20260805
                                             feat/pix-misticpay-br001-20260821
                                             feat/pix-d1-mypets-20260915
                                             feat/pagarpix-functional-v3-pix-runtime
                                             fix/finance-releases-provider-status-20260914 (content→main)
                                             feat/treasury-physical-wallets-api (content→main)
                                             + control-plane stack + checkout-vnext + expert trio
                                             + sandbox/onboarding + ops/preprod branches
tag: prod-s2s-methods-20260803T141817Z → 832929a (IN THIS LINEAGE, NOT IN MAIN)
post-main: feat/vivachurch-stripe-observer-v1 (10/nov — newest backend work anywhere)
independent fork: feat/pagarpix-functional-v3-core (from main@6b14ba1, 16/set)
```

**Production reality:** hotpatch scripts baseline SHA-256 hashes of `dist/modules/payments/.../misticpay.service.js`, `pix.controller.js`, `misticpay.webhook.js` — files that only exist compiled in this lineage. The DB (transactions to 2026-11-08) proves this lineage, plus hotpatches, ran in production the entire time.

## 3. Backend Branch Classification (43 branches)

### 3.1 REUSE — content already integrated into main (9 merged refs + ~8 squash duplicates; archival candidates)

`stable-v1-s2s` · `feat/s2s-transaction-status` (PR #33) · `feat/customer-readmodel-v2-20260912` · `feat/customer-sync-v2-shadow-20260912` (PR #21) · `feat/customer-sync-v2-shadow-timer-20260913` · `fix/customer-sync-v2-canonical-status-20260913` (PR #22) · `feat/routing-v2-crm-foundation-20260912` · `fix/pix-transparent-hotpatch-webhook-path-20260913` (PR #25) · `chore/customer-readmodel-hotpatch-20260912` — plus squash-duplicates whose diff vs main is empty/residual: `feat/password-recovery-20260912`, `feat/developer-secrets-hardening-20260912`, `feat/treasury-physical-wallets-api-20260914` (PR #26), `fix/finance-releases-provider-status-20260914` (PR #27), `fix/main-store-json-ci-20260907`, `fix/customer-readmodel-hotpatch-prisma-stub-20260912`, `fix/developer-secrets-hotpatch-module-resolution-20260912`, `fix/developer-secrets-hotpatch-pin-main-20260912`, `fix/merchant-webhook-retry` (byte-identical to main `329c2f1`).

→ **Action: archive after verification; do not merge again.**

### 3.2 RECOVER — exclusive unmerged work, validated by production data, needed for XPAY (core recovery set)

| Branch | Feature | Why recover | Risk notes |
|---|---|---|---|
| `feat/payout-funding-v42-20260729T194929Z` | Payout engine core (atomic funding ledger, approvals, outbox) | DB shows full payout family in production (18 requests, 2,254 funding allocations); frontend UI shipped | 807-line engine; needs security review + idempotency tests |
| `feat/finance-dashboard-v2-canonical-20260805` | Canonical finance metrics + payout UI API | Canonical dashboard data exists (finance_analysis_* tables populated) | Stacks on payout v42 |
| `feat/pix-misticpay-br001-20260821` | MisticPay PIX runtime (controller, service, webhook) | 102 PIX transactions + 1 misticpay provider account in DB | Must land as first-class adapter, never as hotpatch |
| `feat/pix-d1-mypets-20260915` | PIX D1 + sanitized merchant metadata for fulfillment | Stacks on misticpay; production PIX D1 accounts exist (3) | Includes client-specific behavior to generalize |
| `feat/finance-v4-provider-release-sync` | **Stripe webhook signature verification** (S1 fix) + release sync | The critical security fix for S1; provider release columns confirmed in DB | Must be adapted to merged code (audit M2) |
| `feat/checkout-vnext-20260905` | Checkout VNext bridge, S2S branding, Stripe Elements config, go-live rollback | checkout_sessions in production; checkout repo depends on these endpoints | Superseded partially by frontend main? verify overlap |
| `feat/control-plane-v1-20260908` / `feat/control-plane-v2-live-ops-20260909` / `feat/control-plane-treasury-settlements-20260914` / `fix/control-plane-treasury-settlement-hardening-20260914` | Admin control plane: identity, RBAC, audit, treasury settlements | control_plane_* tables populated (1 SUPER_ADMIN, 21 audit logs, 3 sessions) in production | v2 is the tip (PR #29 merged hardening INTO the branch, not main); choose v2 as base |
| `feat/treasury-physical-wallets-api` (content in main) | Treasury API | already squash-merged; verify completeness | — |
| `feat/vivachurch-stripe-observer-v1` | **Stripe Observer mode** (read-only, signed ingestion, idempotent bootstrap) + Prisma migration `20261110230000` | 15 DIRECT_OBSERVER connections + 1,070 observations in DB; matches XPAY Observer product mode; newest work (2026-11-10) | **Highest-value post-main branch**; pairs with frontend stripe-observer branch |
| `feat/pagarpix-functional-v3-core` + `feat/pagarpix-functional-v3-pix-runtime` | PagarPIX BRL onboarding + runtime | Independent lineage (from main@6b14ba1); DB has pix_d1/manual_sepa accounts | Dual implementation of PIX product — pick ONE (see UNKNOWN) |

### 3.3 REBUILD — branches whose concern must be rebuilt regardless (design value only)

`agent/financial-operations-v1` (superseded pilot schema — 29/jul; the payout family in production outgrew it) · `feat/merchant-onboarding-sandbox-20260908` + `feat/expert-intake-buildcheck-20260908` (onboarding harnesses — onboarding will be rebuilt per blueprint P0) · `feat/expert-ops-v1-20260908` (expert ops identity — overlaps control-plane; consolidate).

### 3.4 REJECT — historical reference only, do not carry forward

`ops/preprod-consolidation-20260907` (RDEuro S2S certification harness — preprod ops artifact) · `fix/checkout-reconcile-social-sandbox-20260907` (HumanImpact sandbox reproducibility — one-off client op) · `feat/observer-stripe-events-whsec-20260902`-equivalent backend remnants if any (superseded by vivachurch observer) · hotpatch-validation branches (`feat/pix-provider-transparent-hotpatch-20260913` — the "transparent provider" regex hack is exactly the practice being eliminated).

### 3.5 UNKNOWN — needs human/product decision

| Branch | Open question |
|---|---|
| `feat/pagarpix-functional-v3-core` vs `feat/pagarpix-functional-v3-pix-runtime` vs `feat/pix-misticpay-*` | **Three parallel PIX implementations.** Which one is the strategic PIX path for XPAY (MisticPay adapter vs PagarPIX v3 core)? DB shows both misticpay and pix_d1 accounts. |
| `feat/xpay-expert-catalog-api` / `feat/xpay-expert-payment-instructions` / `feat/xpay-expert-service-orders` (3 sibling snapshots) | XPAY Expert (service orders/catalog) — product decision: is this in the XPAY MVP scope? DB has 8 service tables with near-zero usage (1 order, 14 steps). |
| `feat/fix-checkout-signed-reconcile-20260907` (largest: 80 ahead) | Stripe-compatible correlation + Elements config deploy harness — how much is already covered by checkout-vnext? |

## 4. Frontend Branch Classification (21 branches)

### REUSE (merged/archival)
`feat/customer-crm-v2-20260912` (squash) · `feat/finance-v4-provider-release-ui` · `fix/finance-v4-ui-coherence-20260727` · `fix/payout-requests-real-api-contract` · `fix/restore-finance-v4-production` · `feat/merchant-physical-wallet-mirror-20260914` (PR #14) · `feat/treasury-wallet-block-ui-20260914` (PR #15)

### RECOVER (unmerged, valuable)
| Branch | Feature | Notes |
|---|---|---|
| `feat/stripe-observer-merchant-dashboard` | Observer dashboard per store/currency | **4↑/0↓ vs main — the only branch ahead of main; newest frontend work (2026-11-10); pairs with backend vivachurch branch** |
| `feat/developer-secrets-ui-20260912` | Secrets reveal/rotation UI | Pairs with backend squash; verify parity |
| `feat/password-recovery-ui-20260912` | Dedicated reset page | Pairs with backend |
| `docs/merchant-api-certified-20260908` | Certified S2S/checkout dev docs | Documentation of the certified contract |
| `feat/store-control-vnext-20260902` + `feat/store-credentials-vnext-20260902` | Store Manager VNext + provider credentials UI | Depends on backend store_webhook_*_v2 (in DB) |
| `feat/onboarding-xpay-sandbox-services-20260908` | Post-registration onboarding + services page | Onboarding will be rebuilt — design reference |
| `feat/finance-multicurrency-20260914` | Multi-currency releases/payouts | Small (2 files); check overlap with main |
| `feat/observer-stripe-events-whsec-20260902` | Observer events + whsec access | Superseded by stripe-observer dashboard? verify |
| `fix/webhook-secret-reveal-20260916` | Secure reveal for Legacy stores | Competes with main tip `9710280` — reconcile the two |
| `agent/remove-stale-next-release-card` | UI cleanup (1 file) | Trivial; fold into next sprint |

### REJECT (historical)
The **3 orphan branches** — `feat/financial-evolution`, `feat/finance-flow-v4-phase1`, `fix/finance-v4-api-contract` — are a **separate history (~27–28 commits, ~173 files, an alternative dashboard tree)** that was later re-delivered on main. Evidence value only.

## 5. Checkout Branch Classification (4 branches)

- **REUSE:** `fix/checkout-v3-money-prefill-stripe-methods` (PR #1, merged) · `fix/embed-payment-only-20260909` (merged, tip of main).
- **RECOVER:** `feat/checkout-v2-performance-personalization-20260907` (14↑ — SSR session, instant loading shell, fast PIX flow, provider-neutral payment wall) · `fix/checkout-white-label-20260907` (3↑ — provider-neutral UI, strict TS build).
- Both recover-branches align with the V3.1 provider-neutral direction and should be reviewed for merge before checkout evolves further.

## 6. Hotpatch ↔ Branch Correspondence (deploy truth table)

| Hotpatch script (main) | Patches (dist) | Source branch/commit referenced |
|---|---|---|
| deploy-pix-provider-transparent-hotpatch{,-v2,-v3}.sh | misticpay.service.js (+webhook path, container lifecycle) | lineage of `feat/pix-misticpay-*` (no ref pinned) |
| deploy-developer-secrets-hotpatch.sh | developer-secrets.controller.js + routes | **main @ `5f01b72`** (squash-merged) |
| deploy-customer-readmodel-v2-hotpatch.sh | customer-readmodel.controller.js + commerce.routes | **main @ `da06bba`** |
| deploy-control-plane-treasury-v1.sh | control-plane routes/middleware/controllers + app.js | **feat/control-plane-v2-live-ops @ `84c8334`** |
| deploy-treasury-finance-readmodel-v1.sh | treasury/finance-releases-v2 controllers | **main @ `ad67116`** (PR #27) |
| deploy-s2s-transaction-status-hotpatch-v1.sh | direct.controller.js + payments.routes | lineage of `feat/s2s-transaction-status` (PR #33) |
| run-customer-sync-v2-shadow.sh + install-*-timer.sh | systemd `/root/xpayments-customer-sync-v2-shadow.*` | feat/customer-sync-v2-shadow-timer (merged) |

**Implication for M1:** the production image ≠ any single branch. The control-plane stack and PIX runtime ran from branch code hotpatched onto the main-lineage image. Any recovery must be a **strategic merge** (base: main + control-plane-v2 + payout-v42 + misticpay + observer), verified against the DB schema — not a branch pick.

## 7. Post-Main Live Work (preserve with priority)

| Repo | Branch | Last activity | Content |
|---|---|---|---|
| backend | `feat/vivachurch-stripe-observer-v1` | 2026-11-10 | Observer mode runtime + migration `20261110230000` |
| frontend | `feat/stripe-observer-merchant-dashboard` | 2026-11-10 | Observer dashboard (ahead of main) |

These two branches represent the **most recent product direction** (Observer mode for an external merchant) and map directly onto the XPAY blueprint's Observer operating mode. They should be the first strategic merges of M1.

## 8. Redundancy & Hygiene Register

- 18 merged/squash-duplicate branches across repos → archive after verification.
- Tag `prod-s2s-methods-20260803T141817Z` points to a commit **not in main** — keep tag, document its lineage.
- `fix/merchant-webhook-retry` is byte-identical to main tip — delete.
- Frontend `.env` committed on main → remove + rotate (see Recovery Decisions §5).
- `.bak` files and ops backup directories in backend main → move to an `attic/` or remove in M1 stabilization.

## 9. Feature-Level Classification Summary (mission taxonomy)

| Feature area | Verdict | Primary source |
|---|---|---|
| V3.1 API contract + module skeleton | **REUSE** | backend main |
| Checkout sessions + hosted/embedded checkout | **REUSE** | backend main + checkout main (+2 recover branches) |
| Transactions/merchant/stores/finance read-model | **REUSE** | backend main |
| Treasury physical wallets | **REUSE** | main (manual migration) + squash |
| Customer CRM read-model v2 + projector | **RECOVER** | main (merged) + DB hidden tables |
| Payout engine (requests/funding/confirm) | **RECOVER** | `feat/payout-funding-v42` lineage |
| MisticPay PIX adapter | **RECOVER** | `feat/pix-misticpay-br001` / `feat/pix-d1-mypets` |
| Stripe webhook verification (S1) | **RECOVER** | `feat/finance-v4-provider-release-sync` |
| Control plane (admin RBAC/audit) | **RECOVER** | `feat/control-plane-v2-live-ops` (+hardening PR #29) |
| Stripe Observer mode | **RECOVER** | `feat/vivachurch-stripe-observer-v1` + frontend observer branch |
| Checkout VNext bridge / branding / Elements config | **RECOVER** | `feat/checkout-vnext-20260905` |
| Checkout performance/white-label UX | **RECOVER** | checkout repo 2 branches |
| Provider Routing V2 | **RECOVER + EXTEND** | main (resolver, dead code) + DB tables |
| Password recovery | **REUSE + IMPROVE** | main (squash) |
| Developer secrets (reveal/rotate) | **REUSE UI + REBUILD crypto core** | main + branches (plaintext at rest remains) |
| Secrets/vault architecture (encryption) | **REBUILD** | none (AES util is dead code) |
| Auth middleware RBAC / admin guard | **REBUILD** | none (S2/S6) |
| Admin platform (real data) | **REBUILD** | control-plane branches as design reference |
| Risk engine | **REBUILD** | none (mock) |
| Settlement job | **REBUILD** (refactor) | main (race conditions) |
| Legacy per-method routing | **REJECT** (after V2 ships) | main |
| XPAY Expert service orders | **UNKNOWN** (product decision) | 3 sibling branches + 8 DB tables |
| PagarPIX v3 dual implementation | **UNKNOWN** (pick one) | 2 branches |
| Frontend finance-v4 orphan tree | **REJECT** (historical) | 3 orphan branches |
| Hotpatch deployment practice | **REJECT** (eliminate) | 11 scripts (evidence) |
