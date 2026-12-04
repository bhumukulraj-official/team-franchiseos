# 20 — Feature F1: Brand & Three Branches (Golden Example) · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `16-cross-cutting-foundations.md` (start foundations **must** be complete before any `20+` prompt)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S4`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2 F1`), `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** none yet — **your implementation here becomes the golden example** that `21`–`39` must imitate
**Gate:** `FO-01` (tenant-isolation model, `Branch.address` decision), `FO-02` (`brand_admin` rights)
**Human inputs needed:** Closed/approved `FO-01` & `FO-02` in `SPEC-LOCK.md`.
**Produces:** `Brand` & `Branch` domain module, repository/queries, API route handlers / Server Actions, branch management UI, F1 unit & integration tests (`FO-F1-P`, `FO-F1-F`, `TS-WF-2`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer building FranchiseOS's first vertical slice (`F1`) so cleanly and idiomatically that all remaining features use it as their structural template.

## Context
- `F1` (`PILOT_SPEC.md` §2): `brand_admin` manages one `Brand` tenant (`BRAND_LIMIT=1`) and up to 3 active `Branch` records (`BRANCH_LIMIT=3`) with `name`, unique `(brandId, code)`, `address` (per `SPEC-LOCK.md`), and `status`. (Note: although `PILOT_SPEC.md` §F1 mentions branch-user assignment, `F1` owns Brand/Branch setup only; branch user `Membership` assignment is built in `21-feature-F2.md`.)
- Empty state: no branches displays a create-branch action and no branch operations.
- Error state: 4th active branch, duplicate `(brandId, code)`, or invalid fields leave prior brand/branch records unchanged and return a clear retryable error (`400`/`422`/`409` via `16`'s error envelope).
- Permission failure (`FO-F1-F`, `TS-WF-2`): `branch_manager`, `branch_staff`, `worker`, and `anonymous` cannot create/modify branches or access another brand; `AuditEntry` records writes and denied attempts.
- **Golden example duty:** establish plain domain functions (`src/modules/branches/`), Zod input schemas, `16`'s error envelope / idempotency / `AuditEntry` / redacted logger wiring, thin Next.js route/UI glue, and clean Arrange–Act–Assert tests.

## Task
1. **Domain & schemas (`src/modules/branches/`):** Zod schemas for brand profile update and branch create/update/deactivate; pure invariant checks (`BRAND_LIMIT=1`, `BRANCH_LIMIT=3`, unique code normalization).
2. **Service & DB transactions:** `createBranch`, `updateBranch`, `listBrandBranches` enforcing `requireRole('brand_admin')` for writes, brand/branch scoping for reads (`brand_admin` sees all; branch users see own branch only), `Idempotency-Key`, `version` conflict checks (`409`), and `AuditEntry` writes inside PostgreSQL transactions.
3. **API / Route Handlers:** REST/Next.js endpoints using `16`'s request wrapper, CSRF check, and unified error envelope.
4. **UI (`src/app/(app)/branches/`):** minimal accessible Brand & Branches page showing branch list, empty state ("Create your first branch"), create/edit form (disabling/guiding clearly, while server enforces max-3 guard), and readable error/denied states.
5. **Tests:** unit tests for pure invariants (`FO-F1-P`, `FO-F1-F`) and real-DB integration tests covering 3-branch limit, 4th-branch rejection, duplicate code, cross-brand denial, and branch-user denial.

## Process
1. **Explore (read-only):** inspect `14` schema, `15` auth guards, `16` shared helpers, `PILOT_SPEC.md` §F1, and `TESTING_STRATEGY.md`.
2. **Plan:** reply in ≤6 bullets (files to create, DB transaction flow, UI state flow, test cases).
3. **Tests first:** write failing unit and real-DB integration tests named `FO-F1-P` / `FO-F1-F` / `TS-WF-2`; prove they fail for the expected missing behavior.
4. **Implement:** build domain → service/DB → API → minimal UI keeping framework code thin.
5. **Verify:** run formatter, linter, strict typecheck, F1 unit/integration tests, and `npm audit`.
6. **Self-review the diff:** remove helper bloat, redundant interfaces, or verbose comments; verify `20` sets an exemplary golden pattern.

## Constraints
- Follow `01-AGENT-RULES.md`. Use FranchiseOS vocabulary (`brand`, `branch`, `membership`); avoid generic `data`/`manager`/`helper` names.
- Standards for this stage: `02-STANDARDS.md §S1` (server-side `brandId`+role auth, CSRF, zero raw SQL), `§S4` (labeled form fields, keyboard focus, empty/error alerts), `§S6` (Zod validation, error envelope, idempotency, TXs, opaque IDs), `§S7` (case IDs in test names).
- Do not build: branch user assignment (`21-feature-F2.md`), multi-brand self-serve SaaS (`>1` brand), unlimited branches (`>3`), or public branch portals (`SCOPE.md`).
- Protected files: do not touch `14`/`15`/`16` tests or `docs/**`.

## Acceptance (done means)
- [ ] `FO-F1-P`: `brand_admin` creates 1 brand and up to 3 active branches with unique codes; branch user reads only own branch
- [ ] `FO-F1-F`: 4th active branch, duplicate code, invalid input, branch-user write, and cross-brand/anonymous access fail cleanly leaving DB unchanged
- [ ] Empty, error, and permission-denied UI states implemented cleanly per `PILOT_SPEC.md` §F1 and `§S4`
- [ ] `AuditEntry` written for brand/branch mutations and denied attempts; logs contain zero secrets/PII
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`20-feature-F1.md`, `FO-F1-P`, `FO-F1-F`)

## Failure budget
If DB constraints for max-3 active branches, Next.js auth/CSRF integration, or UI validation fail after 3 focused attempts, stop and report exact trace and root-cause hypothesis.

## Output contract
Finish with a verification report: (1) files changed (noting the golden example paths for `21`+), (2) exact commands & outputs, (3) case IDs covered (`FO-F1-P`, `FO-F1-F`, `TS-WF-2`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (max-3-branch DB/app guard, cross-brand denial, golden pattern quality). Propose commit (`feat(f1): ...`) and PR description.

## Stop and ask if
`FO-01` or `FO-02` is unconfirmed in `SPEC-LOCK.md`, `Branch.address` handling conflicts with `14-data-model.md`, or deactivating a branch vs deleting affects the 3-active-branch rule ambiguously.
