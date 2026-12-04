# 60 — Self-Review & Code Quality Pass · FranchiseOS

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `57-performance-smoke.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `docs/product/SCOPE.md`, `src/modules/branches/` (golden anchor), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/modules/branches/` (golden example from `20-feature-F1.md`)
**Gate:** none
**Human inputs needed:** Final human line-by-line diff review after cleanup completes (`02-STANDARDS.md §S2`).
**Produces:** Cleaned, idiomatic codebase diff, invisible-character & protected-file check pass, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a tough staff engineer reviewing FranchiseOS's complete implementation diff to strip AI boilerplate, restore local idiomatic style, and enforce strict scope hygiene.

## Context
- `01-AGENT-RULES.md` defines FranchiseOS code voice: mirror `20` golden example, use exact domain terms (`brand`, `branch`, `membership`, `salesPeriod`, `salesLine`, `royaltyStatement`, `stockTransfer`, `transferItem`, `sopDocument`, `lead`, `leadEvent`, `auditEntry`), small plain functions, no premature single-use abstractions/interfaces, comments only for non-obvious *why*, zero AI mentions in code/comments.
- `02-STANDARDS.md §S2` & `§S9`: zero unauthorized edits to protected files, zero deleted/weakened tests, zero invisible/bidi characters (`U+202A–U+202E`, `U+2066–U+2069`, `U+200B–U+200D`, `U+FEFF`), zero unapproved dependencies, and zero features violating `SCOPE.md`.

## Task
1. Inspect the full repository diff / file tree against `01-AGENT-RULES.md` and `SCOPE.md`:
   - Remove unnecessary single-use abstractions, unused exports/dead code, duplicated non-trivial helpers (≥3 uses), generic names (`data`, `item`, `helper`, `utils`), leftover `TODO`s without owners, verbose narration comments, emojis, and any AI-tool references in code/comments.
   - Align `21`–`39` module structure, error handling, and test style with `20-feature-F1.md` (`src/modules/branches/`).
   - Verify zero scope-creep features (`SCOPE.md` exclusions: bank settlement, >3 branches, tax consolidation, external ERP, public portals).
2. Run the CI guardrail scripts (`13-ci-guardrails.md`) for invisible characters, test-deletion/assertion-count drops, secret patterns, and protected-file diffs.
3. Re-run formatter, linter, strict typecheck, full test suite, production build, and `npm audit` after any cleanup edits.

## Process
1. **Explore (read-only):** list all source/test files, inspect `git status`/`git diff`, and run automated guardrail scans.
2. **Plan:** reply in ≤6 bullets listing concrete cleanup items (specific files/lines to simplify) without touching functional behavior.
3. **Audit & collect findings:** confirm whether any test was deleted/loosened or any protected file was touched unexpectedly.
4. **Implement cleanup:** apply minimal, behavior-preserving style/clarity cleanups only.
5. **Verify:** run format, lint, strict typecheck, full unit/integration/E2E/security/concurrency suites, guardrail scans, build, and `npm audit`.
6. **Self-review the diff:** verify every changed line was strictly warranted cleanup and zero tests weakened.

## Constraints
- Follow `01-AGENT-RULES.md`. Behavior must remain identical; if cleanup reveals a bug, stop and handle via `90-bugfix.md`.
- Standards for this stage: `02-STANDARDS.md §S2` (invisible chars, protected files, test integrity), `§S8` (clean diff), `§S9` (DoD checklist).
- Do not build: new features, performance rewrites, or edits to `docs/**` / `internal-files/**`.
- Protected files: do not touch `AGENTS.md`, CI workflows, `.env*`, applied migrations, or loosen any existing tests.

## Acceptance (done means)
- [ ] Zero dead code, single-use wrappers, generic `helper`/`utils` bloat, narration comments, or AI mentions in code/comments
- [ ] Invisible-character scan, secret scan, test-integrity check, and protected-file check pass
- [ ] All modules follow `20-feature-F1.md`'s golden conventions and `SCOPE.md` bounds
- [ ] Format, lint, strict typecheck, full test pyramid, build, and `npm audit` pass green
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`60-self-review-and-human-pass.md`)

## Failure budget
If refactoring breaks tests or exposes hidden coupling after 2 attempts, revert the failed cleanup hunk and leave working code intact with a clear review note.

## Output contract
Finish with a verification report: (1) files cleaned up, (2) exact guardrail & full test commands + results, (3) case IDs re-verified green, (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (diff checklist for final human pass). Propose commit (`refactor: ...`) and PR description.

## Stop and ask if
Cleanup reveals an unexpected protected-file change, reduced test assertions, hidden scope-creep feature, or failing security/acceptance test.
