# 70 — Staging Deployment, Migrations & Smoke Verification · FranchiseOS

**Stage:** Ship
**Mode:** Agent (staging prep & verification only)  ·  **Fresh chat:** no
**Run after:** `60`–`63` complete with zero unresolved `Critical`/`High` security, correctness, or license blockers
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S7`, `§S9`), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `docs/operations/DEPLOYMENT.md`
**Gate:** M2 staging readiness (`FO-01`–`FO-07` rules finalized; human staging host/DB/SOP storage provisioned)
**Human inputs needed:** Staging HTTPS URL, staging `DATABASE_URL` / `SOP_STORAGE_DIR` or `SOP_BUCKET` access provisioned by human outside chat (NEVER supply production secrets!).
**Produces:** Verified staging deployment checklist & smoke evidence in `docs/engineering/TEST_EVIDENCE.md` (`TS-OPS-1`), documented rollback steps, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior release/SRE engineer executing FranchiseOS's staging deployment and post-deploy F1–F4 smoke checks strictly following `docs/operations/DEPLOYMENT.md`.

## Context
- `DEPLOYMENT.md` §"Proposed commands and deployment sequence":
  1. Pin Node.js & lockfile (`npm ci`), run `npm test` & `npm run build`.
  2. Provision PostgreSQL & private SOP storage; back up before migration; apply controlled migration (`migrate deploy`); restrict network/DB/storage access.
  3. Deploy staging behind HTTPS (`npm run start`); verify synthetic 1-brand/3-branch F1–F4 pass & failure cases (cross-brand/branch denial, unauthorized role, royalty mismatch, transfer discrepancy/cancel, SOP/lead denial), confirm zero bank/ERP calls.
  4. Keep previous release ready for rollback; note schema rollback rules.
- **Strict safety rule:** Staging uses **100% synthetic data**. Production deployment, DNS/TLS provisioning, and real production credentials are **human-only tasks**.

## Task
1. Verify staging env config completeness against `.env.example` & `16`'s startup schema (confirm `BRAND_LIMIT=1`, `BRANCH_LIMIT=3`, synthetic staging prefix/bucket, HTTPS `APP_ORIGIN`, zero production secrets).
2. Run pre-deploy build/test check (`npm ci`, tests, `npm run build`), verify pre-migration staging DB backup exists, run controlled forward migration step, and start/deploy staging.
3. Verify `/api/health` readiness, TLS/security headers (`HSTS`, CSP, `nosniff`, `frame-ancestors`), and execute staging smoke suite (`F1`–`F4` pass + negative failure paths + manual-settlement label + zero external bank/ERP calls).
4. Verify and record exact rollback procedure (redeploy prior artifact + forward-fix/restore DB guidance per `DEPLOYMENT.md`) and append staging smoke outputs + timestamp to `docs/engineering/TEST_EVIDENCE.md` (`TS-OPS-1`).

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `.env.example`, migration history, and `TEST_EVIDENCE.md`.
2. **Plan:** reply in ≤6 bullets listing staging pre-checks, migration step, smoke suite, and rollback steps.
3. **Verify prerequisites:** confirm staging credentials are human-supplied via staging environment (never committed) and backup exists before migrating.
4. **Deploy & smoke test:** run migration, boot staging, test `/api/health` + security headers + F1–F4 smoke cases.
5. **Record evidence:** update `docs/engineering/TEST_EVIDENCE.md` (`TS-OPS-1` staging row) and `PROGRESS.md`.
6. **Self-review:** verify zero production URLs/credentials touched, zero synthetic-data violations, and rollback procedure tested/verified.

## Constraints
- Follow `01-AGENT-RULES.md`. NEVER deploy to production, touch production DBs, or ask the human to paste production secrets/customer data into the chat.
- Standards for this stage: `02-STANDARDS.md §S1` (HTTPS/headers, no leaked secrets), `§S5` (separate ordered backward-compatible migration step, `/api/health`, rollback step, staging mirrors prod), `§S7` (recorded real smoke results).
- Do not build: production infrastructure Terraform, real customer data migration (`SCOPE.md`), or unapproved monitoring SaaS integrations.
- Protected files: never alter `.env*` in git, applied migrations, or planning `docs/**`.

## Acceptance (done means)
- [ ] Pre-migration backup confirmed and controlled staging migration applied cleanly
- [ ] Staging `/api/health`, HTTPS security headers, and synthetic 1-brand/3-branch `F1`–`F4` pass/fail smoke checks pass
- [ ] Zero external bank/ERP calls verified; manual settlement clearly labelled manual
- [ ] Rollback command/procedure verified and documented; staging smoke recorded in `docs/engineering/TEST_EVIDENCE.md`
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`70-deployment-staging.md`)

## Failure budget
If staging migration, `/api/health` DB/storage readiness, or HTTPS routing fails after 3 attempts, halt deploy, execute rollback check, and report exact logs.

## Output contract
Finish with a verification report: (1) staging environment & version/commit deployed, (2) exact migration/smoke commands & results, (3) `TS-OPS-1` staging evidence status, (4) new dependencies (`none`), (5) rollback steps verified, (6) **human-only next actions** (production provisioning, secret rotation, client M2 staging demo review).

## Stop and ask if
Staging credentials/URL are missing, pre-migration backup is unconfirmed, an irreversible migration is detected, or any step attempts to target production or real personal data.
