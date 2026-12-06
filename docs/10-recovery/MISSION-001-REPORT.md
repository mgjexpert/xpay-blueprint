# XPAY Mission 001 — M1–M4 Execution Report

| | |
|---|---|
| **Mission** | Clean rebuild → deploy → MVP (M0–M4, continuous execution) |
| **Date** | 2026-12-07 |
| **Status** | **M0–M4 COMPLETE.** Code, security remediations, tests and E2E verification green. Production cutover blocked only on the 3 manual items in §5. |
| **Authority** | Owner auto-approval (granted 2026-12-06); Mission 001 brief |
| **Predecessors** | [M0-FINAL-REPORT.md](M0-FINAL-REPORT.md) (forensics) · [M0-TECHNICAL-BASELINE.md](M0-TECHNICAL-BASELINE.md) (four-repo census) |

---

## 1. What was built (per milestone)

### M1 — Backend foundation ✅
- **Clean install**: legacy seeds/migrations/manual SQL/ops-scripts/root app.ts/*.bak removed; single fresh migration baseline `0_init` (11 models).
- **Security remediations** (all E2E-verified):
  - S1 Stripe webhook signature verification — multi-secret (platform + per-vault), `constructEvent` raw-body verification, forged/tampered/replay rejected (400).
  - S2 JWT — env-validated fail-fast secret (no fallback).
  - S3 Vault — AES-256-GCM ciphertext at rest (`credentialsCipher`), never serialized to API consumers (redaction + `hasCredentials`).
  - S4 Vault IDOR/mass-assignment — ownership enforced on every operation; field-whitelisted update.
  - S5 `passwordHash` stripped from merchant profile.
  - S7 API keys — SHA-256 hash at rest, show-once at create/rotate, reveal endpoint 409 by design.
- **Key management**: `ENCRYPTION_MASTER_KEY` (prod-required), fresh `sk_test_`-only seed gate.
- **Health checks**: `/api/health` v2 with DB latency, DEGRADED on DB down.
- **Structured logging**: JSON request logs, graceful shutdown, cron settlement (default off).
- **Docker**: multi-stage, non-root, HEALTHCHECK, port 8084; prod-only compose. Idempotent `scripts/deploy-vps.sh` + `docs/DEPLOY-VPS.md` runbook.
- **Tests**: 13-test smoke suite (crypto roundtrip, leak checks, key hashing, webhook signature negative/positive tests) wired into CI.

### M2 — Frontend & checkout ✅
- Both apps: env-driven API config (`NEXT_PUBLIC_API_URL`), local default `http://localhost:8084`, zero references to the legacy domain remain in endpoint code.
- RSC-safe `src/config/api.ts` (`API_BASE_URL`/`API_DOMAIN`) shared by client + server; docs/snippets render the deployment's real URL.
- N1 fixed: committed `.env` removed; unused SQLite Prisma layer + scaffold dirs stripped from both apps; packages renamed `xpay-dashboard` / `xpay-checkout`.
- **Vercel**: both projects auto-deploy from `main` (verified READY on latest commits); SSO team protection on.

### M3 — Payments (sandbox) ✅
- Payment Intent lifecycle (create/retrieve) adapted to the modern Stripe API: `payment_method_types` removed from PI create (removed in current API versions — verified against official **stripe-mock 0.206** strict schema); method recorded in PI metadata + transaction.
- `STRIPE_API_BASE` test hook points the engine at stripe-mock without touching integration code.
- Idempotency: atomic claim (`updateMany WHERE status != succeeded`) + checkout-session alignment in the same DB transaction.
- **E2E (real app + real PostgreSQL + stripe-mock)**: login → API key → session → PI → signed webhook → wallet credited exactly once (100.00 − 2% = 98.00) → duplicate webhook inert (1 movement) → forged signature 400.

### M4 — End-to-end verification ✅
- **Registration + login**: API and real-browser (dashboard shell renders, session hydration).
- **Dashboard real data**: wallets €98.00 with the E2E movement; Payments list shows `E2E-M3-001 · Succeeded`; finance overview correct units (gross 100 / fees 2 / net 98); treasury graceful on clean schema.
- **Checkout UI**: session load (€49.99), customer validation gating, method activation via store `routingRules` (new `PUT /merchant/stores/:id`), initiate → **200** (browser → checkout app → backend → stripe-mock → PI).
- **Failure path**: `payment_intent.payment_failed` → transaction `failed`, `failureCode: card_declined` recorded, wallet untouched.
- **Outbound merchant webhooks**: signed (`x-xpay-signature`), retried with backoff, delivery audited in `webhook_sent_log` (verified: 200, 1 attempt, delivered).
- **Logs**: structured JSON request logs throughout.

## 2. Verified build/test matrix

| Repo | Build | Tests | Deploy |
|---|---|---|---|
| xpay-backend | tsc clean | 13/13 smoke + full E2E (M3 + M4 scenarios) | CI green path; Docker image build in CI; VPS runbook ready |
| xpay-frontend | next build clean (13 routes) | — | Vercel auto-deploy READY (latest commit) |
| xpay-checkout | next build clean (6 routes) | — | Vercel auto-deploy READY (latest commit) |
| xpay-blueprint | docs updated | — | — |

## 3. Security gate status (go-live)

| Control | Status |
|---|---|
| S1 webhook verification | ✅ fixed + negative tests |
| S2 JWT fallback | ✅ fixed (env-validated) |
| S3 vault plaintext | ✅ fixed (AES-256-GCM at rest, redacted API) |
| S4 vault IDOR/mass-assignment | ✅ fixed (ownership + whitelist) |
| S5 passwordHash leak | ✅ fixed (verified live) |
| S7 API keys plaintext | ✅ fixed (hashed, show-once) |
| N1 committed .env | ✅ removed |
| Credential rotation | ✅ by construction — clean install, zero legacy credentials in the new stack |
| Remaining (post-cutover hardening) | rate limiting, CSP, RLS design (documented in Security Baseline) |

## 4. Local verification stack (reproducible)

`scripts/` (sandbox): embedded PostgreSQL 17 (no root), stripe-mock 0.206, `bootstrap-local-e2e.sh` (migrate+seed+boot+health+login), `e2e-m3.sh` (full payment lifecycle), `m4-webhook-delivery.sh` + receiver. All green as of this report.

## 5. Manual items register (production cutover — the ONLY blockers)

| # | Item | Unblocks | Exact action |
|---|---|---|---|
| 1 | New Supabase project | DB | Create project → paste `DATABASE_URL` (6543 pooled) + `DIRECT_URL` (5432) into VPS `.env` |
| 2 | Fresh Stripe TEST keys | real-card sandbox E2E | Clean Stripe account → `sk_test_`/`pk_test_` into `.env`; create webhook endpoint `…/api/v1/payments/webhooks/stripe` → `whsec_` into `.env` |
| 3 | VPS + DNS | hosting | Ubuntu 22.04+, run `scripts/deploy-vps.sh` (docs/DEPLOY-VPS.md §2 env table) |
| 4 | Vercel env vars | dashboard/checkout → real API | Set `NEXT_PUBLIC_API_URL` in both Vercel projects once the API domain exists |

Everything else is in-repo, CI-verified, and pushed.

## 6. Commits (this mission, latest state)

| Repo | Range | Highlights |
|---|---|---|
| backend | `2d0813b..ae0e341` | clean baseline, vault crypto, hashed keys, store config API, modern PI lifecycle, safe read-models, deploy bundle |
| frontend | `9710280..39ec306` | env-driven API config, N1 fix, scaffold removal |
| checkout | `caac5cd..45d6803` | env rename + defaults, brand cleanup, scaffold removal |
| blueprint | `b4b275d..4c01be6+` | M0 baseline report + this report |
