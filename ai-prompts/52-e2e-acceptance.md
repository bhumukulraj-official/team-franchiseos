# 52 — E2E Critical Acceptance Journeys · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S7`), `docs/product/PRD.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** E2E test setup from `12-scaffold.md`
**Gate:** `FO-07` (representative synthetic 1-brand/3-branch scenario fixtures)
**Human inputs needed:** Approved synthetic representative scenario (`FO-07`) in `SPEC-LOCK.md`; local test DB/app environment.
**Produces:** Lean Playwright/browser E2E suite covering critical `FO-F1-P`..`FO-F4-P` journeys (`TS-OPS-1`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior QA/full-stack engineer writing FranchiseOS's minimal, deterministic browser E2E suite for critical multi-role pilot journeys.

## Context
- `02-STANDARDS.md §S7` enforces a strict test pyramid: **a small set of E2E tests for critical journeys only**; edge cases, permutations, and negative matrices belong in `50`, `51`, `53`, and `54` — do not bloat E2E with lower-level cases.
- `PRD.md` §"Main user journey" & `TESTING_STRATEGY.md` (`FO-F1-P`..`FO-F4-P`, `TS-OPS-1`):
  1. `brand_admin` logs in, creates up to 3 branches (`FO-F1-P`), assigns `branch_manager` and `branch_staff` (`FO-F2-P`).
  2. `branch_manager`/`branch_staff` submits manual sales, `brand_admin` approves, royalty statement computes (`FO-F3-P`), `brand_admin` records manual settlement reference.
  3. Source branch creates stock transfer, dispatches, destination branch receives (`FO-F4-P`); `brand_admin` publishes SOP & authorized branch downloads (`FO-F4-P`); lead is assigned & reassigned cleanly (`FO-F4-P`).

## Task
1. Build 3–4 focused, deterministic E2E specs in Playwright (using `FO-07` synthetic 1-brand / 3-branch fixtures against real Next.js + real test PostgreSQL + private test `SOP_STORAGE_DIR`).
2. Embed exact case IDs (`FO-F1-P`, `FO-F2-P`, `FO-F3-P`, `FO-F4-P`) in test titles and verify key UI states (`INR ₹` values, `Asia/Kolkata` dates, "Manual settlement" label, real SOP download response, non-empty `LeadEvent` timeline).
3. Use explicit DOM/network assertions (`expect(locator).toBeVisible()`) — zero `page.waitForTimeout` / `sleep` waits.
4. Keep E2E independent of test execution order (reset/seed synthetic DB before suite).

## Process
1. **Explore (read-only):** inspect `12` Playwright config, `SPEC-LOCK.md` (`FO-07`), and `38` UI pages/locators.
2. **Plan:** reply in ≤6 bullets listing the 3–4 critical E2E specs and how each avoids duplicating `50`/`51`.
3. **Tests first:** scaffold E2E specs mapped to `FO-F1-P`..`FO-F4-P` using accessible roles/labels (`getByRole`, `getByLabel`).
4. **Implement:** refine reliable test hooks/seed script (no production code shortcuts or auth bypasses!).
5. **Verify:** run full E2E suite twice consecutively to prove zero flakiness, plus lint and strict typecheck.
6. **Self-review the diff:** confirm zero `sleep`/`waitForTimeout`, zero `.skip`/`.only`, and zero auth bypass flags in app code.

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): zero `sleep`-based waits, zero test-only auth backdoors in app routes, zero skipped tests, and never assert against mocked API responses.
- Standards for this stage: `02-STANDARDS.md §S4` (query controls by accessible role/label to reinforce WCAG compliance), `§S7` (critical journeys only, deterministic, no network outside localhost).
- Do not build: exhaustive negative/security E2E tests (`53`), load tests (`57`), or `axe` scans (`56`).
- Protected files: do not weaken existing unit/integration tests or touch `docs/**`.

## Acceptance (done means)
- [ ] Critical journeys `FO-F1-P`, `FO-F2-P`, `FO-F3-P`, `FO-F4-P` pass end-to-end in a real browser against Next.js + PostgreSQL
- [ ] Two consecutive E2E runs pass with zero flakiness and zero `waitForTimeout` calls
- [ ] Tests locate controls via semantic roles/labels (`getByRole`/`getByLabel`) using synthetic fixtures only
- [ ] Format, lint, strict typecheck, E2E suite, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`52-e2e-acceptance.md`)

## Failure budget
If Next.js build/server boot in E2E, Playwright selectors, or test-DB reset flakes after 3 attempts, stop and report exact logs and trace.

## Output contract
Finish with a verification report: (1) E2E files created, (2) exact Playwright run commands & 2 consecutive run outputs, (3) case IDs covered (`FO-F1-P`..`FO-F4-P`, `TS-OPS-1` prep), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (E2E scope restraint, real auth usage, selector accessibility). Propose commit (`test(e2e): ...`) and PR description.

## Stop and ask if
`FO-07` representative scenario fixtures are unavailable in `SPEC-LOCK.md`, Playwright browsers cannot run in the environment, or an acceptance journey exposes an unfixed product bug.
