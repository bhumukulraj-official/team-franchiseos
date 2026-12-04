# 12 — Project Scaffold & Tooling · FranchiseOS

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `11-plan.md` (human-approved `ai-prompts/_state/PLAN.md`)
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S5`, `§S8`, `§S13`), `docs/operations/DEPLOYMENT.md`, `docs/architecture/adr/ADR-001-stack.md`
**Anchor:** none
**Gate:** `PLAN.md` approved; `FO-01`–`FO-03` confirmed or assumption-approved
**Human inputs needed:** Local PostgreSQL connection string for `.env.local` (never committed), confirmation of pinned Node.js LTS & package versions.
**Produces:** `package.json`, lockfile, `tsconfig.json`, lint/format config, unit/integration/E2E test runner configs, `AGENTS.md`, `.cursorignore`, `.env.example`, `README.md`, minimal Next.js app shell, updated `ai-prompts/01-AGENT-RULES.md` (real commands) & `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior TypeScript/Next.js engineer setting up the FranchiseOS repository with deterministic, machine-enforced quality gates and zero guesswork.

## Context
- `ADR-001-stack.md` requires one Next.js full-stack TypeScript application; `DEPLOYMENT.md` lists env vars (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TENANT_ISOLATION_MODE`, `BRAND_LIMIT=1`, `BRANCH_LIMIT=3`, `ROLE_MATRIX_VERSION`, `ROYALTY_*`, `SALES_PERIOD_RULE`, `STOCK_TRANSFER_RULE`, `SOP_*`, `LEAD_ASSIGNMENT_RULE`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL`) and commands (`npm ci`, `npm test`, `npm run build`, `npm run start`).
- Never hard-code package versions from memory; look up current stable/LTS releases at scaffold time, verify age (>30 days), maintainers, and client-compatible licenses (`02-STANDARDS.md §S2`), and pin versions with a committed lockfile.
- `.gitignore` exists, but `.cursorignore` is required (`§S2`) to exclude `.env*`, keys, and local SOP/backup artifacts from AI context.

## Task
1. Verify current Node.js LTS and approved dependencies from `PLAN.md` against the npm registry (age, license, downloads), install and pin them, and commit the lockfile.
2. Configure strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`), ESLint, Prettier (or project formatter), and unit/integration/E2E test harnesses (no real business code yet).
3. Create `.cursorignore` (excluding `.env*`, `*.pem`, `*.key`, local `sop-storage/`), redacted `.env.example` covering every `DEPLOYMENT.md` variable with fake placeholders, `AGENTS.md` (copied/adapted from `01-AGENT-RULES.md` with exact verified npm commands), and update `ai-prompts/01-AGENT-RULES.md` `[FILL AFTER 12-scaffold]` lines with those same exact commands.
4. Write `README.md` documenting only verified working commands (install, dev, lint, format, typecheck, test, build, migrate). Preserve existing planning doc links.
5. Add a smoke unit test confirming the test runner executes cleanly, run all checks, and create the initial scaffold commit.

## Process
1. **Explore (read-only):** inspect `.gitignore`, `README.md`, `PLAN.md`, and `DEPLOYMENT.md`.
2. **Plan:** reply in ≤6 bullets listing exact versions verified from npm, configs to generate, and commands to verify.
3. **Install & verify tooling:** initialize Next.js + TS + approved packages; inspect installed `.d.ts` types before referencing APIs.
4. **Configure files:** add `tsconfig.json`, lint/format, test configs, `.cursorignore`, `.env.example`, `AGENTS.md`, `README.md`.
5. **Verify:** run `npm ci` (or verify lockfile sync), format check, lint, strict typecheck, smoke test, `npm run build`, and `npm audit`.
6. **Self-review the diff:** confirm no secrets, no unused packages, and zero unapproved doc edits (`docs/**`, `internal-files/**` untouched).

## Constraints
- Follow `01-AGENT-RULES.md`. Keep `README.md` strictly factual.
- Standards for this stage: `02-STANDARDS.md §S1` (secret separation), `§S2` (registry/age/license check, `.cursorignore`, lockfile), `§S5` (`.env.example` completeness), `§S13` (real commands only).
- Do not build: DB migrations (`14`), auth (`15`), feature UIs (`20`–`23`), or any excluded `SCOPE.md` connectors.
- Protected files created/updated here (permitted by *Produces*): `AGENTS.md`, `ai-prompts/01-AGENT-RULES.md`, lockfile, lint/format/TS configs. Never modify `docs/**` or `internal-files/**`.

## Acceptance (done means)
- [ ] Verified stable/LTS Next.js, TypeScript, and approved tooling pinned with committed lockfile
- [ ] Strict TS (`strict`, `noUncheckedIndexedAccess`), linter, formatter, and test harness pass on clean run
- [ ] `.cursorignore` blocks `.env*` and key files; `.env.example` holds synthetic placeholders for all `DEPLOYMENT.md` variables
- [ ] `AGENTS.md`, `ai-prompts/01-AGENT-RULES.md`, and `README.md` contain exact verified commands
- [ ] `npm audit` passes with no unresolved critical/high vulnerabilities
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`12-scaffold.md` status)

## Failure budget
If package resolution, Next.js build, or audit fails after 3 attempts, stop and report exact registry/build errors and package conflicts.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and outputs, (3) case IDs covered (`none — tooling baseline`), (4) pinned dependencies with age/license/audit summary, (5) assumptions, (6) open questions, (7) human review focus (`package.json`, lockfile, `.cursorignore`, `.env.example`, `AGENTS.md`). Propose Conventional Commit (`build: ...`) and PR description.

## Stop and ask if
Any planned dependency is <30 days old, has a restrictive license incompatible with client handover (`FO-08`), has an unresolved high/critical `npm audit` advisory, or Node/Postgres prerequisites are missing.
