# 51 — Integration Test Suite (Real DB & Handlers) · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** existing integration tests from `20`–`23`
**Gate:** none
**Human inputs needed:** Disposable test PostgreSQL database (`TEST_DATABASE_URL`, never staging/production).
**Produces:** Real-PostgreSQL Route Handler / service integration tests covering `FO-F1-P`..`FO-F4-F` and `TS-WF-1`..`TS-WF-3`, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend engineer verifying FranchiseOS HTTP handlers, database transactions, constraints, and storage adapters end-to-end against a real disposable PostgreSQL instance.

## Context
- `02-STANDARDS.md §S7` requires integration tests running against a **real database** in a disposable test schema/container, exercising Route Handlers + services + ORM/SQL together, using fakes only at external boundaries (`Clock`, `IdGenerator`, `SOP_BUCKET` if remote).
- `TESTING_STRATEGY.md` requires end-to-end persistence and constraint verification across `FO-F1-P`/`F`, `FO-F2-P`/`F`, `FO-F3-P`/`F`, `FO-F4-P`/`F`, `TS-WF-1`, `TS-WF-2`, and `TS-WF-3` using synthetic 1-brand / 3-branch fixtures.

## Task
1. Ensure integration test harness resets/isolates a disposable PostgreSQL schema deterministically per suite/test with synthetic 1-brand / 3-branch fixtures (never touching staging/prod).
2. Add missing cross-module integration tests exercising real HTTP Route Handlers / Server Actions + PostgreSQL transactions across:
   - `F1` (`FO-F1-P`/`F`): brand + 3 branches created, 4th branch fails via DB & API leaving count = 3.
   - `F2` (`FO-F2-P`/`F`): membership assigned, branch manager/staff restricted to own branch, deactivated membership blocks subsequent API requests.
   - `F3` (`FO-F3-P`/`F`, `TS-WF-3`): draft → submit → return → resubmit → approve → royalty calculation → post-approval edit (creates new version requiring re-approval) → manual settlement (`brand_admin` only; `worker` fails).
   - `F4` (`FO-F4-P`/`F`): stock transfer request → dispatch (deducts/reserves) → receive (with discrepancy/cancellation paths per `FO-05`), SOP publish/version/private download, lead assign/reassign preserving `LeadEvent` without duplicating leads.
3. Verify DB rollback on injected mid-transaction errors leaves zero partial writes (e.g. transfer fails if stock insufficient; lead assignment rolls back if `LeadEvent` insert fails).

## Process
1. **Explore (read-only):** audit existing `20`–`39` integration tests against the full `TESTING_STRATEGY.md` matrix.
2. **Plan:** reply in ≤6 bullets listing missing cross-module integration journeys and DB isolation strategy.
3. **Tests first:** write integration test cases derived from `PILOT_SPEC.md` and `TESTING_STRATEGY.md` specs.
4. **Implement:** complete integration helpers (disposable DB setup, synthetic session helpers) and tests.
5. **Verify:** run format, lint, strict typecheck, unit + integration tests against real test Postgres, and `npm audit`.
6. **Self-review the diff:** confirm zero mocks of DB/service layers, zero `sleep` waits, and zero real PII in fixtures.

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): never mock Prisma/DB repositories in integration tests, never weaken assertions, never skip failing tests, and never touch non-test databases.
- Standards for this stage: `02-STANDARDS.md §S1`, `§S6` (atomic TXs & rollbacks), `§S7` (real DB, boundary fakes only, deterministic fixtures).
- Do not build: Playwright browser E2E tests (`52`) or concurrency race tests (`54`).
- Protected files: add tests only; do not alter existing passing tests or `docs/**`.

## Acceptance (done means)
- [ ] Integration suite runs cleanly against a real disposable PostgreSQL DB and applies real migrations
- [ ] Every `FO-F1-P`..`FO-F4-F` and `TS-WF-1`..`TS-WF-3` persistence/handler rule has a passing integration test
- [ ] Failed transactional workflows leave zero orphaned rows or silent stock/royalty mutations
- [ ] Format, lint, strict typecheck, unit + integration tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`51-integration-tests.md`)

## Failure budget
If test DB isolation, Next.js handler test invocation, or transaction rollback tests fail after 3 attempts, stop and report exact logs and DB state.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & real-Postgres test output, (3) case IDs covered, (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (DB fixture isolation, rollback verification, `FO-F3`/`FO-F4` end-to-end DB accuracy). Propose commit (`test(integration): ...`) and PR description.

## Stop and ask if
`TEST_DATABASE_URL` points outside a local/disposable test database, migrations fail on a fresh schema, or a genuine bug surfaces in `F1`–`F4`.
