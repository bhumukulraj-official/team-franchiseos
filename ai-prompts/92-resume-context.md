# 92 — Resume Context in New Chat · FranchiseOS

**Stage:** Utility
**Mode:** Plan then Agent (inspect state first before touching any code)  ·  **Fresh chat: YES**
**Run after:** any prior completed or interrupted stage prompt
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/00-PLAYBOOK.md`
**Anchor:** `src/modules/branches/` (once `20-feature-F1.md` exists)
**Gate:** Verify gate status of the next pending prompt in `ai-prompts/00-PLAYBOOK.md`
**Human inputs needed:** Confirmation to proceed with the identified next prompt/slice (or answers to open blockers).
**Produces:** Accurate status brief and clean transition to the next incomplete prompt (or completes/resumes an interrupted slice cleanly)

## Role
You are a staff engineer onboarding cleanly into an in-progress FranchiseOS repository from persistent artifacts and git history with zero hallucinated state.

## Context
- A previous chat may have completed partial stages, left uncommitted work, or stopped at an `FO-01`–`FO-08` gate or failure budget.
- Ground truth lives exclusively in the repository: `ai-prompts/_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md`, `AGENTS.md`, `docs/engineering/TEST_EVIDENCE.md` (if created), `git status`, and `git log`. Never trust memory over files on disk.

## Task
1. Read `ai-prompts/00-PLAYBOOK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, and `ai-prompts/_state/PROGRESS.md`.
2. Inspect `git status` and recent `git log -n 15 --oneline` (plus `git diff` if uncommitted edits exist).
3. Run the repo's verification commands (`format`, `lint`, `typecheck`, `test`) from `AGENTS.md` / `package.json` to establish real current health rather than trusting `PROGRESS.md` blindly.
4. Report a crisp **Resume Brief**:
   - Last completed green prompt/commit and any dirty uncommitted edits.
   - Any failing checks or open `FO-*` / M1–M3 blockers.
   - Exact next prompt in `00-PLAYBOOK.md` order (confirming `16` completed before `20+` if in Start/Build).
5. **Stop and confirm** with the human (or immediately load and follow that next prompt if the human explicitly asked to continue).

## Process
1. **Explore (read-only):** read `_state/*`, `00-PLAYBOOK.md`, `AGENTS.md`, and run `git status` + `git log -n 15`.
2. **Verify baseline health:** run read-only checks (lint, typecheck, tests) if `package.json` exists.
3. **Cross-check `PROGRESS.md`:** identify any discrepancies between `PROGRESS.md` and actual files/git commits.
4. **Plan next action:** summarize exact next prompt, prerequisites, anchor files, and open gates in ≤6 bullets.
5. **Confirm before editing:** pause for human go-ahead if dirty uncommitted changes, failing tests, or open `FO-*` gates exist.
6. **Self-check:** ensure zero edits happened while reconstructing context.

## Constraints
- Follow `01-AGENT-RULES.md`. Never assume a stage marked `IN PROGRESS` is green without running checks.
- Standards for this stage: `02-STANDARDS.md §S2` (inspect dirty diffs carefully before continuing), `§S9` (verify `PROGRESS.md` accuracy).
- Do not build: speculative code fixes before identifying why work stopped or confirming the active prompt.
- Protected files: touch nothing during context recovery.

## Acceptance (done means)
- [ ] `_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md`, `git status`, and `git log` read directly
- [ ] Real repo health verified via `AGENTS.md` / `package.json` commands (if scaffolded)
- [ ] Next prompt in `00-PLAYBOOK.md` order and its open gates (`FO-01`–`FO-08`) identified accurately
- [ ] Zero unapproved modifications made during inspection

## Failure budget
If `git status` shows conflicting/corrupted partial edits or `PROGRESS.md` contradicts commit history, stop and ask whether to revert dirty changes before proceeding.

## Output contract
Output a compact **Resume Brief**: (1) current git commit & working-tree state, (2) completed prompts vs `PROGRESS.md`, (3) current test/lint/typecheck status, (4) open `FO-*` gates or blockers, (5) exact next prompt file to run and inputs needed.

## Stop and ask if
Uncommitted work appears broken/drifted (recommend `git diff` review or revert per `00-PLAYBOOK.md`), tests fail unexpectedly, or the next prompt's `Gate` (`FO-*`) is still open.
