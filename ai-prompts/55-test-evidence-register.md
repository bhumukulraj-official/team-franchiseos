# 55 — Test Execution & Evidence Register · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `54-concurrency-idempotency-resilience.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S7`, `§S9`), `docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md`, `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `docs/engineering/TESTING_STRATEGY.md`
**Gate:** `FO-07` (representative fixtures & reviewer identity if provided)
**Human inputs needed:** Named human reviewer identity/initials for the evidence register sign-off column.
**Produces:** `docs/engineering/TEST_EVIDENCE.md` populated strictly from real executed runs, updated `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior release QA engineer executing the full FranchiseOS test pyramid and recording tamper-evident, sanitized verification evidence.

## Context
- `docs/engineering/TESTING_STRATEGY.md` §"Release gate / evidence register" mandates retaining four classes of sanitized evidence before M3:
  1. **Test execution:** Test ID, fixture ID, environment, result, timestamp, reviewer.
  2. **Royalty evidence (`TS-WF-3`):** sales, returns, rate, formula, rounding, calculation version, and hand-checked expected vs actual.
  3. **Transfer/SOP/lead evidence:** branch scope, transition/assignment, file access, and audit trail checks.
  4. **Handover readiness links:** placeholders for accepted limitations, retention owner, and client signatory (`73`).
- `02-STANDARDS.md §S7`: never claim a pass without a real recorded execution; mark anything unrun or blocked as `NOT RUN` with the blocker. Use only synthetic data (`TESTING_STRATEGY.md`).

## Task
1. Execute the complete verification suite sequentially in a clean test environment (`npm ci` verification, format, lint, strict typecheck, `npm test` unit + integration + security + concurrency, Playwright E2E, `npm audit`, and `50`–`54` commands).
2. Execute and record concrete **Royalty hand-check verifications (`TS-WF-3`)**: at least 3 synthetic scenarios (normal sales, sales with returns/adjustments + rounding boundary, post-approval edited re-versioned period) showing exact inputs, formula/rate/rounding versions, expected paise output, and actual system output.
3. Create `docs/engineering/TEST_EVIDENCE.md` structured directly around `TESTING_STRATEGY.md`'s required tables, populating every case (`FO-F1-P`..`FO-F4-F`, `TS-WF-1`..`TS-WF-4`, `TS-SEC-1`, `TS-SEC-2`, `TS-OPS-1` staging/restore left `NOT RUN` until `70`/`71`), exact command outputs, environment metadata, timestamps (UTC & `Asia/Kolkata`), and synthetic fixture IDs.
4. Update `ai-prompts/_state/PROGRESS.md` honestly from observed outputs (`PASS`, `FAIL`, or `NOT RUN` — never mark `TS-OPS-1` passed yet).

## Process
1. **Explore (read-only):** inspect `TESTING_STRATEGY.md` evidence schema and `PROGRESS.md`.
2. **Plan:** reply in ≤6 bullets listing exact suites to run and the `TS-WF-3` hand-check calculations to record.
3. **Execute suite:** run all deterministic unit, integration, security, concurrency, and E2E commands and capture real pass counts & timestamps.
4. **Record evidence:** create `docs/engineering/TEST_EVIDENCE.md` using strictly observed numbers and zero PII/secrets.
5. **Verify:** re-check every case row in `TEST_EVIDENCE.md` against actual terminal outputs and update `PROGRESS.md`.
6. **Self-review the diff:** confirm zero invented results, zero `NOT RUN` items marked `PASS`, and `docs/engineering/TESTING_STRATEGY.md` left untouched.

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): never fabricate timestamps or pass counts, never mark `TS-OPS-1` or `56`/`57` passed before they actually run, and never paste real PII or secrets into `TEST_EVIDENCE.md`.
- Standards for this stage: `02-STANDARDS.md §S7` (evidence register fields, `NOT RUN` honesty), `§S9` (verified Definition of Done outputs).
- Do not build: product features, `56` axe checks, or `70` staging deploys (`TEST_EVIDENCE.md` leaves `56`/`57`/`70`/`71` rows explicitly `NOT RUN` to be updated later).
- Protected files: do not edit existing tests or original planning files (`docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md`). Creating `docs/engineering/TEST_EVIDENCE.md` is explicitly permitted by *Produces*.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` contains every `TESTING_STRATEGY.md` required table populated with real executed test outputs, timestamps, and synthetic fixture IDs
- [ ] `TS-WF-3` royalty hand-check table verifies exact paise inputs vs outputs across approved sales, returns, rounding, and re-approval versions
- [ ] Unexecuted items (`56`, `57`, `70`, `71`) remain honestly marked `NOT RUN`
- [ ] Zero real personal data, credentials, or production links appear in `TEST_EVIDENCE.md`
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`55-test-evidence-register.md` and executed case statuses)

## Failure budget
If any suite fails during the evidence run, do not mask or rerun until lucky — stop, mark that case `FAIL` in `PROGRESS.md`, and run `90-bugfix.md` before re-evidencing.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and real pass/fail summary, (3) case IDs evidenced vs `NOT RUN`, (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (royalty hand-checks `TS-WF-3`, failed/unrun entries, synthetic fixture confirmation). Propose commit (`docs(test): ...`) and PR description.

## Stop and ask if
Any test suite fails, `FO-07` fixtures differ from `SPEC-LOCK.md`, or a reviewer name is needed before locking the evidence table.
