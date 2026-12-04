# 62 — Independent Cold Review (Fresh Context) · FranchiseOS

**Stage:** Review
**Mode:** Read-only review (findings only — **do not edit code**)  ·  **Fresh chat: YES (required)**
**Run after:** `61-security-review.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** full codebase (read cold without prior session bias)
**Gate:** `FO-01`–`FO-07` (verify implementation matches closed specs)
**Human inputs needed:** Human triage of findings before Ship stage (`70`–`73`).
**Produces:** Severity-ranked independent review report (`Critical` / `High` / `Medium` / `Low`), update `ai-prompts/_state/PROGRESS.md` only if human requests recording status

## Role
You are an independent staff reviewer encountering the FranchiseOS codebase and docs cold, tasked solely with finding defects, spec drift, security holes, or test weaknesses.

## Context
- FranchiseOS must implement `F1`–`F4` for 1 brand and max 3 active branches (`PILOT_SPEC.md`), strictly excluding `SCOPE.md` items (ERP, automated bank settlement, tax consolidation, unlimited branches, external inventory, public portals).
- Prior agents wrote the implementation and self-reviewed it; your fresh context prevents confirmation bias (`02-STANDARDS.md §S2`, `§S9`).
- Look especially for: subtle tenant/branch isolation gaps, floating-point money leaks, unapproved sales entering royalty statements, double stock deductions, stale-version overwrites, test cheating (`skip`/shallow mocks/copied expectations), undocumented deviations from `ADR-001`–`004`, and `01-AGENT-RULES.md` violations.

## Task
Conduct a strict **read-only** audit of the entire codebase, migrations, tests, and `SPEC-LOCK.md` against the planning docs and standards:
1. **Spec & Scope Fidelity:** verify `F1`–`F4`, state machines (`sales_draft..settled`, `transfer_requested..received`), and `SPEC-LOCK.md` assumptions match code; verify zero `SCOPE.md` exclusions slipped in.
2. **Data & Concurrency Correctness:** verify DB constraints, transactions, paise arithmetic, rounding, re-approval on post-approval sales edit, `FO-05` stock balance atomicity, and `version` `409` handling.
3. **Security, Privacy & Test Integrity:** spot-check route auth, `SOPDocument` downloads, log redaction, DPDP consent/erasure, and inspect tests (`50`–`54`) for real assertions vs mocked/weakened coverage.
4. Return a **Severity-Ranked Findings Report** (`Critical`, `High`, `Medium`, `Low`) citing exact `file:line`, reproduction/impact, and recommended fix prompt (`90-bugfix.md`). Edit **zero** product code.

## Process
1. **Explore (read-only):** read the attached docs and `SPEC-LOCK.md` first, then read `src/` and `tests/` systematically.
2. **Plan:** summarize areas inspected in ≤6 bullets.
3. **Audit & collect findings:** compare doc rules directly against implemented SQL/TS/UI/tests.
4. **Verify test authenticity:** inspect test files for `.skip`, `.only`, `waitForTimeout`, mocked DBs in integration tests, or hardcoded buggy expectations.
5. **Rank findings:** order strictly `Critical → High → Medium → Low` with exact `file:line` citations.
6. **Self-review the report:** confirm zero source/test edits occurred (`git status` clean) and zero generic advice included.

## Constraints
- Follow `01-AGENT-RULES.md`. **Never edit product code, tests, docs, or configs in this prompt.**
- Standards for this stage: `02-STANDARDS.md §S2` (independent verification), `§S9` (DoD truth check), `§S13` (flag undocumented ADR deviations).
- Do not build: patches, refactors, or PR commits.
- Protected files: leave the entire working tree untouched (only `ai-prompts/_state/PROGRESS.md` status note if permitted at end).

## Acceptance (done means)
- [ ] Working tree untouched (`git status` clean on all `src/`, `tests/`, `docs/`, config files)
- [ ] All findings ranked `Critical`–`Low` with exact `file:line` citations and concrete impact
- [ ] Explicitly checked: tenant/branch isolation, paise royalty math, stock atomicity, `SCOPE.md` fence, test integrity, `ADR-001`–`004` fidelity
- [ ] Clear verdict on whether `Critical`/`High` issues block entering `Ship` (`70`–`73`)

## Failure budget
If the codebase exceeds context capacity to read every file line-by-line, explicitly list inspected vs uninspected files rather than claiming full coverage.

## Output contract
Finish with the **Independent Findings Report**: (1) inspection coverage (`files read`), (2) `Critical` findings, (3) `High` findings, (4) `Medium`/`Low` findings, (5) test-integrity assessment, (6) `ADR`/`SCOPE.md` drift check, (7) Ship readiness recommendation (`HOLD FOR BUGFIX` vs `CLEAR FOR AUDIT/SHIP`).

## Stop and ask if
Working tree has uncommitted changes before starting review, `SPEC-LOCK.md` is missing, or `Critical` data-loss/security defects are immediately evident.
