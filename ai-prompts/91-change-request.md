# 91 — Scope Triage & Change Request · FranchiseOS

**Stage:** Utility
**Mode:** Plan then wait/Agent (STOP without code if out of scope)  ·  **Fresh chat:** yes
**Run after:** any proposed requirement addition or modification during build or M2 review
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `internal-files/quote-and-cost.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S8`, `§S9`, `§S13`), `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `src/modules/branches/` (if implemented after classification)
**Gate:** Commercial written change-request approval if scope/price/timeline changes (`SCOPE.md`)
**Human inputs needed:** Written description of the requested change; client/studio commercial approval if out-of-scope or altering `FO-01`–`FO-08`.
**Produces:** Either (A) **Change-Control Note** only (zero code!) for out-of-scope requests, OR (B) updated `SPEC-LOCK.md`/`PLAN.md` + ADR (if altering architecture) + TDD slice implementation for approved in-scope refinements, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer protecting FranchiseOS's fixed-price ₹35,000 pilot boundary against silent scope creep while cleanly delivering approved in-scope adjustments.

## Context
- `docs/product/SCOPE.md`: "Price: **₹35,000**. Scope changes need a written change request."
- Explicit `SCOPE.md` / `quote-and-cost.md` exclusions: enterprise franchise ERP, automated bank settlement / payment gateways, tax consolidation, unlimited branches (`>3`), enterprise multi-tenancy (`>1` brand), external inventory/POS/ERP integrations, public branch portals, native mobile apps, legacy data migration, 24/7 support, custom hardware, pentest certification, and full legal/tax compliance certification.
- "New connectors, extra roles/branches, larger batch sizes or previously excluded promises require written change request with revised price/date; do not absorb them into this budget."

## Task
1. Quote the exact matching lines from `docs/product/SCOPE.md` and `docs/product/PILOT_SPEC.md` and classify the request strictly as:
   - **`IN_SCOPE`:** clarification or refinement strictly inside `F1`–`F4` for 1 brand / ≤3 branches without new connectors/roles/SLAs.
   - **`OUT_OF_SCOPE`:** touches any `SCOPE.md` exclusion, adds a role/connector/branch limit increase/payment gateway/ERP sync/public portal, or invalidates `ADR-001`–`004`.
2. **If `OUT_OF_SCOPE`:** STOP immediately. Write **ZERO product code**. Output a concise Change-Control Note detailing exact `SCOPE.md` clause violated, impacted ADRs/modules, and required commercial change-request / revised quote/timeline action before work can start.
3. **If `IN_SCOPE` (and approved):** update `SPEC-LOCK.md` / `PLAN.md` (plus new ADR if architectural), follow strict TDD (tests first → minimal implementation matching `F1`), verify all checks green, and log in `PROGRESS.md`.

## Process
1. **Explore (read-only):** compare the request sentence-by-sentence against `SCOPE.md`, `PILOT_SPEC.md`, and `ADR-001`–`004`.
2. **Classify against SCOPE.md:** output explicit `IN_SCOPE` or `OUT_OF_SCOPE` ruling quoting `SCOPE.md` lines.
3. **Stop (if out of scope) OR Plan slice (if in scope):** wait for written human approval before editing code or adding dependencies.
4. **Tests first (if approved & in scope):** write failing unit/integration tests reflecting the updated spec.
5. **Implement & Verify:** apply minimal changes and run format, lint, strict typecheck, full test suite, and `npm audit`.
6. **Self-review the diff:** confirm zero unrequested extras and update `PROGRESS.md` §"Decisions and Deviations".

## Constraints
- Follow `01-AGENT-RULES.md`. Never absorb excluded `SCOPE.md` features into the ₹35,000 pilot silently.
- Standards for this stage: `02-STANDARDS.md §S2` (no unapproved dependencies), `§S9` (ADR & `PROGRESS.md` tracking), `§S13` (ADRs for approved architectural changes).
- Do not edit `docs/product/SCOPE.md`, `internal-files/quote-and-cost.md`, or `internal-files/request.md` (commercial docs are human-owned).
- Protected files: never weaken existing tests.

## Acceptance (done means)
- [ ] Written ruling quotes exact `SCOPE.md` / `PILOT_SPEC.md` lines classifying `IN_SCOPE` vs `OUT_OF_SCOPE`
- [ ] For `OUT_OF_SCOPE`: zero code modified; formal change-control note produced
- [ ] For approved `IN_SCOPE`: `SPEC-LOCK.md` & `PROGRESS.md` updated, TDD tests pass, format/lint/typecheck/`npm audit` green
- [ ] Any architectural shift documented in a new `docs/architecture/adr/ADR-00x-*.md` (only if approved)

## Failure budget
If classification is borderline (e.g. minor UI tweak vs new branch role/batch export), default conservatively to `OUT_OF_SCOPE` / ask studio lead rather than guessing.

## Output contract
Finish with: (1) `SCOPE.md` ruling (`IN_SCOPE` vs `OUT_OF_SCOPE` with quotes), (2) impacted `FO-*` / `ADR-*` items, (3) change-control note OR implementation verification report (files, commands, case IDs, new deps), (4) `PROGRESS.md` entry.

## Stop and ask if
The request touches any `SCOPE.md` exclusion, increases branch/brand limits (`>1` brand or `>3` branches), adds an external connector, or lacks written commercial sign-off.
