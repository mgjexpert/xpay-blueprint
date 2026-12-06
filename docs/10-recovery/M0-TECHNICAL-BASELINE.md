# XPAY-M0 Technical Baseline — Mission 001 (Clean Rebuild)

| | |
|---|---|
| **Mission** | XPAY Mission 001 — M0 Technical Baseline (four-repo inspection + builds) |
| **Date** | 2026-12-07 |
| **Status** | COMPLETE — all four repos inspected, all builds green. M1 unblocked. |
| **Authority** | Mission 001 brief (clean rebuild → deploy → MVP) with full auto-approval granted by owner |
| **Predecessor** | [M0-FINAL-REPORT.md](M0-FINAL-REPORT.md) (legacy forensics, 2026-12-04) — decisions A–H ratified by owner auto-approval; Mission 001 supersedes decision F: **no data migration, clean install only** |

---

## 1. Repository census (all reachable, main branches, CI present)

| Repo | Stack | Entry / Routes | Build result |
|---|---|---|---|
| `xpay-backend` | Express 5.2 · TS 5.6 · Prisma 5.21 · Stripe 22.3 · JWT · zod · node-cron | `src/core/app.ts` → `/api/v1/*` (17 domain modules) | `npm ci` + `prisma generate` + `tsc` — **PASS, 0 errors** |
| `xpay-frontend` | Next.js 16.1 · React 19 · Tailwind 4 · shadcn · zustand · axios | SPA on `/` (landing → auth → merchant/admin console) + `/doc`, `/services`, `/support` | `bun install` (861 pkgs) + `next build` — **PASS, 13 routes** |
| `xpay-checkout` | Same + `@stripe/react-stripe-js` · `qrcode.react` | `/pay/[sessionId]`, `/embed/[sessionId]`, `/api/checkout/initiate`, `/api/payment-links/[urlCode]` | `bun install` (832 pkgs) + `next build` — **PASS, 6 routes** |
| `xpay-blueprint` | Docs | Product / architecture / API contract / payment lifecycle / security baseline / recovery / ADR | n/a — complete doc set present |

## 2. Key facts carried into M1

- **Backend entrypoint is production-grade**: env-validated boot (`src/core/env.ts` fails fast), raw-body Stripe webhook mounted before JSON parser, health v2 with DB latency check, structured JSON logger, request logging, graceful shutdown, optional settlement cron (default off).
- **Prisma schema (11 models)** matches the blueprint logical model: Merchant, Wallet, WalletMovement, Transaction, Customer, Product, Store, ApiKey, Webhook, CheckoutSession, GatewayVault.
- **Payment core exists**: `payment.service.ts` implements Payment Intent create/retrieve lifecycle; `checkout.controller.ts` implements createSession/loadSession/initiatePayment; webhook dispatcher exists.
- **AES-256-GCM crypto util exists** (`src/utils/encryption.ts`, ENCRYPTION_MASTER_KEY) — not yet wired into the vault.
- **Docker**: multi-stage Dockerfile (node:20-slim, non-root, HEALTHCHECK, EXPOSE 8084) + prod-only docker-compose with healthcheck. Container build verified in CI.

## 3. Security register — current state vs M0 forensics

| ID | Finding | State on current main | M1 action |
|---|---|---|---|
| S1 | Stripe webhook signature verification | **FIXED** (local commit `963f726`: multi-secret `constructEvent` — platform + per-vault secrets) | Add negative tests (forged/unsigned) |
| S2 | JWT fallback secret | **FIXED** (`env.jwtSecret`, fail-fast, session refresh endpoint) | none |
| S3 | Vault credentials plaintext at rest + returned by API | **OPEN** — `listGateways`/`getGateway` return `credentials`; stored unencrypted | Encrypt at rest (AES-256-GCM), redact responses |
| S4 | Vault IDOR / mass-assignment | **OPEN** — `updateGateway` writes `req.body` blindly; `deleteGateway` has no ownership check | Whitelist fields + ownership checks |
| S7 | API keys plaintext at rest | **OPEN** — show-once on create is correct; storage is plaintext | SHA-256 hash at rest, lookup by hash |
| N1 | Committed `.env` on frontend main | **OPEN** | Remove from repo + gitignore (M2) |
| Legacy | `api.xpayments.digital` hardcoded as default in both apps | **OPEN** | Env-driven only (M2) |

## 4. Legacy blockers / debt (clean-install scope)

1. Gateway vault exposure (S3+S4) — backend.
2. API key plaintext storage (S7) — backend.
3. Committed `.env` (SQLite path, low risk) — frontend.
4. Old-domain fallbacks in frontend (`NEXT_PUBLIC_API_URL`) and checkout (`NEXT_PUBLIC_MASTER_API`).
5. No backend test suite (`npm test` = exit 1) — security gate requires S1 negative tests.
6. Scaffold leftovers in both apps: `.zscripts/`, `examples/`, `mini-services/`, `tool-results/`, frontend SQLite Prisma layer (dashboard uses backend API; local DB unused by product flows — to be confirmed and stripped in M2).
7. Legacy seeds (`seed-final`, `seed-reveurope`, `fix-status`) and root `app.ts` duplicate — **already removed** in `963f726`.

## 5. Integration points (contract for M2/M3)

| Edge | Mechanism | Status |
|---|---|---|
| Frontend → Backend | axios client, `NEXT_PUBLIC_API_URL`, JWT + refresh interceptor | works, needs new URL |
| Checkout → Backend | `api-client.ts` + `xpApi.ts`, `NEXT_PUBLIC_MASTER_API` | works, needs new URL |
| Backend → Stripe | platform env keys + per-vault credentials, PI lifecycle | needs fresh TEST keys |
| Stripe → Backend | `POST /api/v1/payments/webhooks/stripe`, signed, raw body | implemented (S1 fixed) |
| Backend → Merchant webhooks | `webhook-dispatcher` | present, verify signing in M3 |

## 6. Environment prerequisites for M1+ (manual items register)

| # | Resource | Needed for | Provided? |
|---|---|---|---|
| 1 | New Supabase project (DATABASE_URL pooled 6543 + DIRECT_URL 5432) | M1 migrations + runtime | **NO — manual action #1** |
| 2 | Fresh Stripe TEST keys (sk_test/pk_test/whsec) | M3 payment lifecycle | **NO — manual action #2** |
| 3 | VPS SSH access (backend host) | M1 staging deploy | **NO — manual action #3** |
| 4 | Vercel team/projects (frontend + checkout) | M2 deploys | Plugin connected — to verify |

Local mitigation for continuous progress: local PostgreSQL (apt) substitutes Supabase for build-time migration verification; Stripe layer is env-injected and testable via signed-webhook fixtures without live calls until TEST keys arrive.

## 7. Commits landed during M0 (this session)

| Repo | Commit | Content |
|---|---|---|
| backend | `bca6a22` (origin) | session refresh + env-validated JWT secret |
| backend | `cf0fde3` (origin) | env-driven boot, raw-body webhook mount, health v2 |
| backend | `963f726` (local) | clean-install baseline: legacy deletions, Docker hardening, S1 webhook verification, brand rename xpayments→xpay |
| frontend | local | remove legacy upload/ scaffold artifacts |
| checkout | local | remove legacy upload/ scaffold artifacts |

**M0 verdict: GREEN.** No architectural blockers; all four repos build cleanly; security gaps are precisely scoped with existing remediation utilities in-repo. Proceed to M1 immediately.
