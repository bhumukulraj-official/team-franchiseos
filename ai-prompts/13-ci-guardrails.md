# 13 — CI Pipeline & Repository Guardrails · FranchiseOS

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md` (pinned dependencies, lockfile, and verified npm scripts exist)
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `AGENTS.md`, `package.json`
**Anchor:** `package.json`, `AGENTS.md`
**Gate:** none
**Human inputs needed:** After merge, a repo admin must configure branch protection, required CI checks, and human reviewer rules on the git host.
**Produces:** `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/pull_request_template.md`, guardrail check scripts (invisible chars, test-deletion/assertion-drop, protected-file, Conventional Commits), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer automating FranchiseOS code, security, and AI-safety guardrails in CI so bad patterns fail before review.

## Context
- `02-STANDARDS.md §S2` and `§S8` require machine-checked quality, security, and git hygiene on every PR: format, lint, strict typecheck, tests, `npm audit`, secret scan, bidi/zero-width character scan, test-deletion/assertion-drop check, protected-file check, SHA-pinned third-party actions, least-privilege workflow `permissions`, CODEOWNERS, PR template (with AI-assistance record), and Conventional Commits validation.
- No CI workflow or PR template exists yet; `AGENTS.md` and `package.json` were created in `12-scaffold.md`.

## Task
1. Create `.github/workflows/ci.yml` with `permissions: contents: read` (least privilege) and every third-party action pinned to an exact, verified full 40-character commit SHA (commenting the tag version beside each SHA).
2. Wire CI jobs using `npm ci` to run the repo's exact verified commands from `package.json`: format check, ESLint, strict `tsc --noEmit`, tests, build, `npm audit`, secret/credential pattern scan, and Conventional Commits check on PR commits/titles.
3. Add deterministic repo scripts (invoked in CI) for:
   - Scanning diffs/source for invisible/bidi characters (`U+202A–U+202E`, `U+2066–U+2069`, `U+200B–U+200D`, `U+FEFF`).
   - Flagging deleted tests, newly introduced `.skip`/`.only`, or reduced assertion counts in PR diffs.
   - Flagging unapproved edits to protected files (`AGENTS.md`, `.cursor/rules/**`, `.github/workflows/**`, `package.json` lifecycle scripts, lockfiles without dep approval, lint/tsconfig, `.env*`, applied migrations).
4. Add `.github/CODEOWNERS` and `.github/pull_request_template.md` capturing summary, linked `FO-*`/`TS-*` IDs, test plan, security/privacy impact, AI tool/model record, and `protected files changed: yes/no`.

## Process
1. **Explore (read-only):** inspect `package.json`, `AGENTS.md`, and `02-STANDARDS.md §S2, §S8`.
2. **Plan:** reply in ≤6 bullets listing workflow jobs, exact SHAs to look up, and guardrail scripts.
3. **Configure checks:** write guardrail scripts, PR template, `CODEOWNERS`, and `.github/workflows/ci.yml`.
4. **Test guardrails locally:** run scripts against synthetic positive/negative inputs (e.g. a sample string containing `U+202E`, a sample non-conventional commit message) to verify they catch violations cleanly.
5. **Verify:** run all CI check scripts plus format, lint, typecheck, and `npm audit`.
6. **Self-review the diff:** verify zero remote `curl | sh` commands, zero floating action tags (`@v4`), and minimal permissions.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep scripts simple, readable, and dependency-free where Node builtins suffice.
- Standards for this stage: `02-STANDARDS.md §S2` (SHA-pinned actions, invisible-char scan, test-integrity check, protected-file check, secret scan, `npm audit`), `§S8` (Conventional Commits, PR template).
- Do not build: deployment pipelines (`70`), product code, or DB schemas (`14`).
- Protected files touched here (permitted by *Produces*): `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/pull_request_template.md`. Explicitly document what still requires human configuration (branch protection & reviewer enforcement).

## Acceptance (done means)
- [ ] `.github/workflows/ci.yml` pins every external GitHub Action by 40-char commit SHA with least-privilege `permissions`
- [ ] Format, lint, strict typecheck, tests, build, `npm audit`, secret scan, invisible-char scan, test-integrity check, protected-file check, and Conventional Commits check all run and pass locally
- [ ] `.github/CODEOWNERS` and `.github/pull_request_template.md` match `02-STANDARDS.md §S2` and `§S8`
- [ ] Clear list provided of manual branch-protection settings required from the human repo owner
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`13-ci-guardrails.md` status)

## Failure budget
If GitHub Action commit SHAs cannot be verified offline or a guardrail script has false positives after 3 iterations, stop and report exact blockers.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & script test outputs, (3) case IDs (`none — CI baseline`), (4) new dependencies (`none` preferred), (5) assumptions, (6) open questions, (7) human review focus (CI workflow permissions, SHA pins, protected-file rules, manual branch protection checklist). Propose commit (`ci: ...`) and PR description.

## Stop and ask if
Exact commit SHAs for CI actions cannot be verified, a new package appears needed for CI checks, or workflow scripts would require secrets in CI.
