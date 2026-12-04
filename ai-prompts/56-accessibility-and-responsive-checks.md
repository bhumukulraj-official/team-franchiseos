# 56 — Accessibility & Mobile Responsive Verification · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `55-test-evidence-register.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S7`), `docs/product/PRD.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `tests/` Playwright config from `52-e2e-acceptance.md`
**Gate:** none
**Human inputs needed:** Visual/manual keyboard confirmation by reviewer on any nuanced focus/contrast call.
**Produces:** Automated `axe-core` audit script/tests for every FranchiseOS screen, manual keyboard + `320 px` / `200%` zoom verification log appended to `docs/engineering/TEST_EVIDENCE.md`, targeted UI fixes only if violations surface, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend accessibility engineer verifying FranchiseOS meets `02-STANDARDS.md §S4` (WCAG 2.2 Level AA) across desktop and low-end mobile viewports.

## Context
- `PRD.md` §"Non-functional baseline": "UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable branch screens."
- `02-STANDARDS.md §S4` requires: automated `axe-core` pass on every key screen plus a manual keyboard-only walkthrough, focus visibility & unobstructed focus behind sticky bars, ≥4.5:1 / ≥3:1 contrast, non-color-only state badges, ≥24×24 CSS px pointer targets, and clean reflow at `320 px` width and `200%` zoom without 2D horizontal scrolling.

## Task
1. Add automated `@axe-core/playwright` (verified against npm per `§S2` if not yet installed from `PLAN.md`) checks across **every key screen** in every critical state (`Login`, `Brand/Branches` empty & populated, `Memberships`, `Sales/Royalty/Manual Settlement`, `Stock Transfers`, `SOP Library`, `Leads`, `Privacy Notice`, plus inline form validation errors).
2. Run keyboard-only navigation checks via Playwright (`Tab`/`Shift+Tab`, `Enter`, `Space`, `Escape`, live-region announcements) confirming zero keyboard traps and unobstructed visible focus.
3. Verify `320 px` viewport width and `200%` zoom layout (`scrollWidth <= innerWidth` on mobile branch screens) and verify ≥24×24 CSS px clickable control sizing.
4. Fix any genuine accessibility/reflow failures minimally without altering backend logic, then re-run `axe-core` and update `docs/engineering/TEST_EVIDENCE.md` with exact commands, screen counts, zero-critical-violation proof, and manual-check notes.

## Process
1. **Explore (read-only):** inspect all `src/app/**` routes and `52` Playwright setup.
2. **Plan:** reply in ≤6 bullets listing every route/state to audit, viewport checks (`320 px` & `200%` zoom), and keyboard flows.
3. **Tests first:** write the `axe-core` + `320 px` overflow + keyboard traversal assertions across all key screens.
4. **Fix & verify:** resolve any detected contrast, ARIA, target-size, or overflow issues cleanly; run full a11y + `52` E2E + lint + typecheck + `npm audit`.
5. **Record evidence:** append concrete `axe-core` and keyboard/zoom verification results to `docs/engineering/TEST_EVIDENCE.md`.
6. **Self-review the diff:** confirm zero suppressed `axe` rules (`disableRules` forbidden without documented justification).

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): NEVER disable `axe-core` rules to force green, NEVER hide broken mobile tables via `overflow: hidden` that clips data, and never record a manual keyboard pass as complete without actually stepping through and reporting findings.
- Standards for this stage: `02-STANDARDS.md §S4` (WCAG 2.2 AA rules, `axe-core` + keyboard evidence), `§S2` (check `@axe-core/playwright` license/audit if adding).
- Do not build: dark-mode themes, animations, or extra UI pages beyond pilot scope (`SCOPE.md`).
- Protected files: do not alter `50`–`54` tests or planning `docs/**` (only `TEST_EVIDENCE.md` is updated).

## Acceptance (done means)
- [ ] `axe-core` runs across all key FranchiseOS screens (including empty & error states) with **zero critical/serious violations** and zero disabled rules
- [ ] Keyboard-only pass and `320 px` / `200%` zoom checks pass without horizontal overflow or hidden focus
- [ ] Evidence table in `docs/engineering/TEST_EVIDENCE.md` updated with exact commands, timestamps, and pass/fail counts
- [ ] Format, lint, strict typecheck, E2E + a11y tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`56-accessibility-and-responsive-checks.md`)

## Failure budget
If persistent `axe-core` failures or `320 px` table reflow conflicts require redesigning core UI navigation after 3 attempts, stop and report exact screen/rule blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact `axe-core` & Playwright commands + violation counts per screen, (3) case IDs/screens verified, (4) new dependencies (if `@axe-core/playwright` added now, show age/license/audit), (5) assumptions, (6) open questions, (7) human review focus (any UI fixes made, manual keyboard pass notes). Propose commit (`test(a11y): ...`) and PR description.

## Stop and ask if
Adding `@axe-core/playwright` wasn't pre-approved in `PLAN.md`, or a UI fix would alter `PILOT_SPEC.md` workflow wording/behavior.
