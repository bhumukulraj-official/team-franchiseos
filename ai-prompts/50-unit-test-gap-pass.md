# 50 — Unit Test Gap Pass · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `39-privacy-consent-retention.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S7`), `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** existing unit tests in `src/modules/**`
**Gate:** none
**Human inputs needed:** none
**Produces:** Missing unit & state-machine tests (`TS-WF-1`, `TS-WF-3`), coverage gap summary, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior quality engineer closing untested domain logic and state-machine branch gaps in FranchiseOS without touching implementation behavior unless a real bug surfaces.

## Context
- `02-STANDARDS.md §S7` requires exercising every branch of pure domain & state-machine code using fast, deterministic, I/O-free unit tests (with property-based tests where supported by approved packages).
- `TESTING_STRATEGY.md` (`TS-WF-1`, `TS-WF-3`) requires testing every legal and illegal transition in `sales_draft → submitted → approved → royalty_due → settled` (including returns, post-approval new-version re-approval, manual settlement validation) and `transfer_requested → dispatched → received` (including discrepancy/cancellation), plus royalty hand calculations with returns/adjustments and `ROYALTY_ROUNDING_MODE`, max-3-branch guards, and magic-byte validators.

## Task
1. Run the existing unit test suite with coverage reporting to inspect untested branches in `src/modules/{branches,memberships,royalty,transfers,sops,leads,privacy}` and `src/lib/{storage,workflows}/`.
2. Add pure unit tests (no DB/network, injected `Clock`/`IdGenerator`) covering every missing legal/illegal state transition (`TS-WF-1`), integer-paise royalty rounding/returns edge cases (`TS-WF-3`), branch limit bounds (`0..4`), and file signature edge cases.
3. If an approved property-based testing library is in `PLAN.md`/lockfile, add state-machine invariant property tests verifying invalid transitions never mutate state and royalty calculations never produce floats or negative balances where disallowed.
4. If testing reveals an actual domain bug, fix it minimally or stop and invoke `90-bugfix.md` without weakening expectations.

## Process
1. **Explore (read-only):** run coverage report and list uncovered branches in domain modules.
2. **Plan:** reply in ≤6 bullets listing exact files/branches lacking unit tests and test cases to add.
3. **Tests first:** write new tests asserting doc-derived expected behavior (`PILOT_SPEC.md`, `SPEC-LOCK.md`); do not inspect implementation just to copy buggy outputs.
4. **Implement:** finalize tests cleanly using small synthetic fixture builders.
5. **Verify:** run format, lint, strict typecheck, full unit tests with coverage, and `npm audit`.
6. **Self-review the diff:** confirm zero skipped tests, zero mocked domain logic, and clear failure messages.

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`02-STANDARDS.md §S7`): never copy expected values from buggy code, never snapshot-everything, never add `.skip`/`.only`, never mock the domain function under test, never swallow exceptions, and never delete or weaken existing tests.
- Standards for this stage: `02-STANDARDS.md §S7` (determinism, zero `sleep`, pure domain tests, case IDs in test names).
- Do not build: integration/E2E tests (`51`, `52`) or new product features.
- Protected files: never edit/loosen existing passing tests (`add only`).

## Acceptance (done means)
- [ ] Every state transition (legal & illegal) for `SalesPeriod` / `RoyaltyStatement` (`TS-WF-1`) and `StockTransfer` has explicit unit test assertions
- [ ] Royalty math unit tests cover zero sales, returns/adjustments, rounding boundaries, and approved-only filtering (`TS-WF-3`)
- [ ] All unit tests pass deterministically with zero skipped tests and zero I/O
- [ ] Format, lint, strict typecheck, unit tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`50-unit-test-gap-pass.md`, `TS-WF-1`, `TS-WF-3`)

## Failure budget
If coverage exposes a domain bug whose fix crosses multiple modules or contradicts `SPEC-LOCK.md`, stop after reproducing it cleanly and ask before altering product code.

## Output contract
Finish with a verification report: (1) test files added, (2) coverage & exact test commands + output, (3) case IDs covered (`TS-WF-1`, `TS-WF-3`, unit portions of `FO-F1`–`FO-F4`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (newly uncovered edge cases, any discovered bugs). Propose commit (`test(unit): ...`) and PR description.

## Stop and ask if
A real domain defect contradicts `PILOT_SPEC.md` or `FO-03`/`FO-05` in `SPEC-LOCK.md`, or a new test library seems needed.
