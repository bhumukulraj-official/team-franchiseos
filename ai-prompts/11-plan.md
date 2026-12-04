# 11 — Architecture & Vertical Slice Plan · FranchiseOS

**Stage:** Start
**Mode:** Plan then wait for human approval  ·  **Fresh chat:** no
**Run after:** `10-discovery-spec-lock.md` (`ai-prompts/_state/SPEC-LOCK.md` written and M1 questions answered or assumptions approved)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1–§S9`, `§S12`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** none
**Gate:** `FO-01`, `FO-02`, `FO-03` (must be closed or have owner-approved assumptions in `SPEC-LOCK.md` before finalizing slices)
**Human inputs needed:** Written owner approval of `ai-prompts/_state/PLAN.md` before executing `12-scaffold.md`.
**Produces:** `ai-prompts/_state/PLAN.md`, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer breaking FranchiseOS into minimal, independently shippable vertical slices aligned with `ADR-001`–`ADR-004` and the ₹35,000 pilot budget.

## Context
- Runtime shape is one Next.js full-stack TypeScript modular monolith backed by PostgreSQL (`ADR-001`, `ADR-002`).
- Required modules (`ARCHITECTURE.md`): brand/branch/membership (`F1`, `F2`) → manual sales/approval/royalty/manual settlement (`F3`) → stock transfer/SOP documents/lead assignment (`F4`) → private SOP storage (`33`) → worker projections/reminders (`35`) → UI a11y (`38`) → DPDP privacy/retention (`39`).
- `16-cross-cutting-foundations.md` must precede `20-feature-F1.md` so error envelopes, redacted logging, request IDs, idempotency, and optimistic locking are shared from slice 1.
- Every dependency introduced in `PLAN.md` must pass `02-STANDARDS.md §S2` checks (registry verification, >30 days age, maintained, compatible license).

## Task
Produce `ai-prompts/_state/PLAN.md` detailing:
1. **Approved dependency register:** exact proposed packages (framework, PostgreSQL ORM, auth library, schema validator, logger, test runners, `axe-core`) with rationale and license check reminder for `12-scaffold.md`.
2. **Module layout:** folder layout under `src/` (domain modules, DB/repositories, API/actions, UI routes, worker script) keeping domain logic framework-agnostic and unit-testable.
3. **Ordered vertical slices (`12` through `39`):** for each slice, list exact files to create/touch, DB tables/migrations, unit/integration tests mapped to `FO-F1-P`..`FO-F4-F` and `TS-*`, and explicit "done" checks.
4. **Open-gate mapping:** note which slices wait on `FO-04`–`FO-07` if still unclosed.

## Process
1. **Explore (read-only):** read `SPEC-LOCK.md`, `ARCHITECTURE.md`, `ADR-001`–`004`, and `TESTING_STRATEGY.md`.
2. **Plan:** outline slice ordering and dependency choices in ≤6 bullets.
3. **Define vertical slices & done checks:** draft `ai-prompts/_state/PLAN.md` covering data → domain logic → API → UI → tests per stage.
4. **Verify coverage:** confirm all 4 features (`F1`–`F4`), private SOP storage, worker projections, UI a11y, DPDP hooks, and every case ID appear in the slice map.
5. **Wait for approval:** present `PLAN.md` clearly for human review; do not proceed to `12-scaffold.md` until approved.
6. **Self-review the diff:** ensure only `ai-prompts/_state/PLAN.md` and `ai-prompts/_state/PROGRESS.md` changed.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Keep architecture minimal (`§S12`: one Next.js process before queues).
- Standards for this stage: `02-STANDARDS.md §S2` (dependency pre-approval), `§S6` (API/DB patterns), `§S7` (test pyramid placement), `§S9` (DoD per slice).
- Do not build: microservices, message brokers, multi-brand SaaS portals, payment gateways, LLM pipelines, or external ERP adapters (`SCOPE.md`).
- Never edit `docs/**`, `internal-files/**`, or write product code in this stage.

## Acceptance (done means)
- [ ] `ai-prompts/_state/PLAN.md` maps `12`–`39` into thin vertical slices with exact files, tests, and done criteria
- [ ] Proposed dependencies avoid unverified/redundant libraries and note client-handover license checks
- [ ] Slice order puts `16` before `20-feature-F1.md` and respects `FO-01`–`FO-07` gates
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`11-plan.md` status)

## Failure budget
If `FO-01`–`FO-03` gaps leave core module boundaries ambiguous after 2 iterations, stop and ask the owner to clarify the blocking `SPEC-LOCK.md` assumption.

## Output contract
Finish with a verification report listing: (1) files changed, (2) traceability check results, (3) case IDs mapped, (4) proposed dependency list for human approval, (5) assumptions made, (6) open questions, (7) human review focus (slice dependencies, `FO-05` stock table plan, auth/ORM choice). Propose commit message and PR summary.

## Stop and ask if
`SPEC-LOCK.md` lacks owner confirmation on `FO-01`–`FO-03`, a proposed feature would cross `SCOPE.md`, or a new library seems needed beyond the minimal Next.js + PostgreSQL stack.
