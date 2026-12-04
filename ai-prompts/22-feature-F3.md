# 22 — Feature F3: Manual Sales, Approvals, Royalty & Manual Settlement · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S4`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2 F3`, `§State and action rules`), `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-004-workflows.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** `src/modules/branches/` (golden example from `20-feature-F1.md`)
**Gate:** `FO-03` (royalty formula, rates, period cadence, returns/adjustments, rounding mode, re-approval versioning), `FO-04` (manual settlement reference/status & recorder)
**Human inputs needed:** Signed/approved `FO-03` & `FO-04` rules and accountant hand-check fixtures in `SPEC-LOCK.md`.
**Produces:** Sales/Royalty domain calculator, state machine, API handlers, sales/royalty/settlement UI, unit & integration tests (`FO-F3-P`, `FO-F3-F`, `TS-WF-1`, `TS-WF-2`, `TS-WF-3`, `TS-SEC-1`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing FranchiseOS's core financial state machine and integer-paise royalty engine (`F3`).

## Context
- `F3` (`PILOT_SPEC.md` §2, `ADR-004`): lifecycle is strictly `sales_draft → submitted → approved → royalty_due → settled`.
- Actors & restrictions (`PILOT_SPEC.md`, `TESTING_STRATEGY.md`): `branch_staff`/`branch_manager` create/edit `sales_draft` and submit (`FO-02`); `brand_admin` approves sales/rates (`submitted → approved`), rejects/returns to `sales_draft` with reason (preserving prior submissions), and records manual settlement (`royalty_due → settled`) with `settlementRef`/reason (`FO-04`). Branch users **cannot** approve own sales/rates or read other branches; `worker` **cannot** approve sales/rates or mark `settled`.
- Calculation rules (`FO-03`, `§S6`): all money in integer paise (`amountMinor`, `royaltyMinor`, `INR`) — never floats; include **only approved** `SalesPeriod`/`SalesLine` and approved rate/formula versions; apply `FO-03` returns/adjustments and `ROYALTY_ROUNDING_MODE`; edits after `approved` create a new version and require re-approval (`FO-F3-F`); stale `version` returns `409 Conflict`.
- Empty state: no sales shows zero royalty due and a true empty statement state. Error state: invalid lines/rates or stale approval leaves statement unapproved.

## Task
1. **Pure royalty & state engine (`src/modules/royalty/`):** pure deterministic functions for `SalesPeriod` transitions (`sales_draft`/`submitted`/`approved`/`royalty_due`/`settled`, plus return-to-draft & post-approval new-version reset) and integer-paise royalty math (`rateVersion`, `formulaVersion`, `calculationVersion`, returns, rounding). Zero DB/HTTP imports in math module so unit tests exercise every branch.
2. **Service & DB transactions:** `saveSalesDraft`, `submitSalesPeriod`, `returnSalesPeriod`, `approveSalesPeriod`, `calculateRoyaltyStatement`, `recordManualSettlement` enforcing `FO-02`–`FO-04`, `Idempotency-Key`, optimistic `version` lock (`409`), and `AuditEntry`.
3. **API & UI (`src/app/(app)/sales/` & `/royalty/`):** branch sales entry/submit views, brand admin approval/return queue, royalty statement breakdown (explicitly labelled **Manual settlement — no bank transfer**), empty/error states, and `INR ₹` paise formatting.
4. **Tests:** comprehensive unit tests matching hand-checked accountant examples (`TS-WF-3`), every legal/illegal transition (`TS-WF-1`), plus real-DB integration tests for `FO-F3-P`, `FO-F3-F`, self-approval denial, worker settlement denial (`TS-SEC-1`), post-approval edit re-approval, and stale `version` `409`.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`FO-03`, `FO-04`), `20` golden files, `14` `SalesPeriod`/`SalesLine`/`RoyaltyStatement` schema, `16` idempotency/version helpers.
2. **Plan:** reply in ≤6 bullets detailing state transitions, integer rounding rule, re-approval versioning, and test fixtures.
3. **Tests first:** write failing unit tests from `FO-03` hand-check math (`TS-WF-3`) and `FO-F3-P`/`FO-F3-F` state/permission tests before implementation.
4. **Implement:** build pure domain math/state → transactional service → API → UI.
5. **Verify:** run format, lint, strict typecheck, unit/integration tests, and `npm audit`.
6. **Self-review the diff:** verify zero floating-point money math, zero unapproved sales included, and zero raw sales amounts logged.

## Constraints
- Follow `01-AGENT-RULES.md`. Mirror `F1`'s module structure and error envelope.
- Standards for this stage: `02-STANDARDS.md §S1` (deny self-approval, worker settlement, cross-branch reads), `§S3` (redact sales/settlement payloads from stdout logs), `§S6` (integer paise only, TXs, `version` 409, idempotency), `§S7` (unit math + hand-check cases).
- Do not build: automated bank transfers, payment gateways, GST/tax consolidation, invoice PDF generation unless scoped (`SCOPE.md`), or `worker` scheduler loop (`35`).
- Protected files: do not modify `F1`/`F2` tests or `docs/**`.

## Acceptance (done means)
- [ ] `FO-F3-P`: submitted sales are approved and `RoyaltyStatement` exactly matches approved sales, returns, rate, formula, rounding, and `calculationVersion` (`TS-WF-3`)
- [ ] `FO-F3-F`: invalid amounts/rates, unapproved sales, stale approval (`409`), branch self-approval, cross-branch read, and worker settlement fail leaving prior state intact
- [ ] Returned sales revert to `sales_draft` preserving history; post-approval edits increment version and require re-approval (`TS-WF-1`)
- [ ] Manual settlement records reference/reason (`FO-04`), is `brand_admin`-only, and UI/API make clear no bank settlement occurred
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`22-feature-F3.md`, `FO-F3-P`, `FO-F3-F`, `TS-WF-3`)

## Failure budget
If `FO-03` rounding/returns edge cases, `SalesPeriod` unique vs re-versioned key behavior, or concurrency tests fail after 3 attempts, stop and ask for owner/accountant clarification.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & test outputs (showing hand-check input/expected/actual), (3) case IDs covered (`FO-F3-P`, `FO-F3-F`, `TS-WF-1`, `TS-WF-2`, `TS-WF-3`, `TS-SEC-1`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (royalty paise arithmetic & rounding, re-approval reset, self-approval & worker settlement denial). Propose commit (`feat(f3): ...`) and PR description.

## Stop and ask if
`FO-03` (formula/rates/returns/rounding/periods) or `FO-04` (settlement fields/recorder) is unapproved in `SPEC-LOCK.md`, or any calculation requires floating-point estimation.
