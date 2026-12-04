# 16 — Cross-Cutting Foundations · FranchiseOS

**Stage:** Start (**MUST finish before `20-feature-F1.md` and every `20+` feature prompt**)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `15-auth-permissions.md`
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`), `docs/operations/DEPLOYMENT.md`, `docs/architecture/adr/ADR-004-workflows.md`
**Anchor:** `src/` modules from `14` & `15`
**Gate:** none beyond `SPEC-LOCK.md` M1 assumptions
**Human inputs needed:** none
**Produces:** Env validation module, redacted structured JSON logger, `requestId` helper, unified error envelope + handler wrapper, `/api/health` liveness/readiness endpoint, security headers config, Zod boundary validation wrapper, `Idempotency-Key` store helper, optimistic `version` guard helper, `AuditEntry` append helper, foundation tests, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior platform engineer building FranchiseOS's shared runtime primitives once so every feature (`F1`–`F4`) inherits consistent validation, error handling, auditing, concurrency protection, and log redaction.

## Context
- `02-STANDARDS.md §S5` and `DEPLOYMENT.md` require fail-fast startup env validation for all FranchiseOS variables (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `BRAND_LIMIT=1`, `BRANCH_LIMIT=3`, royalty/stock/SOP/lead rule configs, `LOG_LEVEL`) and stdout JSON logs with `requestId` and zero personal/sales/SOP data.
- `§S6` & `ADR-004` require one error envelope (`{ code, message, details?, requestId }`), `Idempotency-Key` protection on create/submit/approve/settle/dispatch/receive/assign mutations, and `version`-based optimistic concurrency returning `409 Conflict`.
- `§S1` requires HTTPS-ready security headers (`HSTS`, CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `frame-ancestors 'none'`) and CORS locked to `APP_ORIGIN`.
- `16` runs **before `20-feature-F1.md`** so F1 uses these real helpers and sets the golden example cleanly.

## Task
1. **Env schema (`src/lib/env.ts`):** validate all `DEPLOYMENT.md` environment variables at startup with clear error messages; enforce `BRAND_LIMIT=1`, `BRANCH_LIMIT=3` bounds; freeze/cache parsed config; fail fast on missing `SESSION_SECRET` or `DATABASE_URL`.
2. **Logger & redaction (`src/lib/logger.ts`):** structured JSON stdout logger attaching `requestId`, stripping secrets, cookies, `Lead.contact`, phone/email patterns, sales/royalty amounts, `settlementRef`, and SOP contents.
3. **HTTP envelope, request ID & route wrapper (`src/lib/http/`):** generate/propagate `X-Request-Id`, catch domain errors into `{ code, message, details?, requestId }` (`400`/`422`, `401`, `403`, `404`, `409`, `429`, `500` with zero stack/SQL leaks), validate request payloads with Zod, and apply Next.js security headers (`next.config.*` / middleware).
4. **Health endpoint (`GET /api/health`):** verify liveness and readiness (PostgreSQL `SELECT 1` + SOP storage path reachability check) returning safe status without leaking env/DB URLs.
5. **Idempotency, version & audit helpers (`src/lib/workflows/`):** implement transactional `withIdempotency(tx, key, scope, fn)`, `assertExpectedVersion(current, expected)` (throwing 409 conflict), `appendAuditEntry(tx, entry)`, and injected deterministic `Clock` / `IdGenerator` interfaces (`§S7`).

## Process
1. **Explore (read-only):** inspect `12`–`15` files, `DEPLOYMENT.md` env list, and `14-data-model.md` `IdempotencyRecord`/`AuditEntry` schemas.
2. **Plan:** reply in ≤6 bullets listing exact helper modules, redaction keys, health checks, and tests.
3. **Tests first:** write unit + real-DB tests for env fail-fast, log redaction of `Lead.contact`/secrets, error envelope status mapping, `/api/health`, idempotency replay, and version `409` conflict. Verify tests fail before implementation.
4. **Implement:** build the 5 shared foundation components cleanly with small plain functions.
5. **Verify:** run format, lint, typecheck, unit/integration tests, and `npm audit`.
6. **Self-review the diff:** confirm no feature business logic crept in and zero personal/sales fields appear in logger output.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep helpers small, typed, and free of over-abstracted frameworks.
- Standards for this stage: `02-STANDARDS.md §S1` (headers, generic errors, redacted logs, V16), `§S5` (fail-fast env, `/api/health`), `§S6` (error envelope, idempotency, `version` 409, TXs), `§S7` (injected clock/ID interfaces).
- Do not build: `F1`–`F4` screens/routes or payment/LLM middleware.
- Protected files: do not weaken existing tests from `14`–`15`; do not touch `docs/**`.

## Acceptance (done means)
- [ ] App fails fast on invalid/missing `DATABASE_URL`, `SESSION_SECRET`, or invalid `BRAND_LIMIT`/`BRANCH_LIMIT`
- [ ] Logger redacts secrets, tokens, `Lead.contact`, sales/royalty amounts, and SOP bodies in unit tests
- [ ] Security headers and unified error envelope (`{ code, message, requestId }`) verified; zero stack/SQL leaks in error responses
- [ ] `/api/health` checks DB/storage readiness safely; `withIdempotency`, `assertExpectedVersion` (409), and `appendAuditEntry` pass real-DB tests
- [ ] Format, lint, typecheck, tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`16-cross-cutting-foundations.md` status)

## Failure budget
If Next.js security-header middleware conflicts with auth/CSRF or DB transaction helpers fail after 3 focused attempts, stop and report exact error details.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & outputs, (3) case IDs supported (`foundation for FO-F1..F4, TS-SEC-2, TS-WF-4`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (CSP/HSTS headers, redaction keys, idempotency & version lock semantics). Propose commit (`feat(core): ...`) and PR description.

## Stop and ask if
Any `DEPLOYMENT.md` environment variable cannot be mapped to a concrete runtime rule in `SPEC-LOCK.md`, or security headers break required Next.js behavior.
