# 71 — Backup, Restore Drill & Incident/Breach Runbook · FranchiseOS

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `70-deployment-staging.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S3`, `§S5`, `§S7`), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `docs/operations/DEPLOYMENT.md` (§Backups, §Minimal incident runbook)
**Gate:** `FO-07` (backup/retention owner confirmation)
**Human inputs needed:** Staging backup target / isolated restore PostgreSQL DB & SOP storage path; named client technical backup owner (`FO-07`).
**Produces:** Isolated backup + restore drill script/procedure, recorded restore drill evidence (`TS-OPS-1`), finalized incident & DPDP Rule 7 breach-intimation runbook (`docs/operations/INCIDENT_RUNBOOK.md`), update `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior SRE/security engineer drilling FranchiseOS backup recovery and documenting operational & DPDP breach-response procedures before M3 handover.

## Context
- `DEPLOYMENT.md` requires: daily encrypted PostgreSQL + private-SOP backups (7 daily copies baseline until `FO-07` closes), stored separately from production credentials, and **restoring at least one isolated sample before M3** (`TESTING_STRATEGY.md` `TS-OPS-1`, `02-STANDARDS.md §S5`).
- `DEPLOYMENT.md` defines 4 product-specific incidents: (1) incorrect royalty/settlement, (2) cross-tenant/data exposure, (3) stock transfer discrepancy, (4) bad deploy/migration.
- `02-STANDARDS.md §S3` (DPDP Rules 2025 Rule 7) requires incident steps enabling the brand owner to inform affected persons and the Data Protection Board **without delay** (detailed report within **72 hours**), using `AuditEntry` logs to answer *what, when, how many, which data types*. Do not claim legal compliance; flag timelines/templates for client legal counsel.

## Task
1. **Backup & isolated restore drill:** execute a backup of staging PostgreSQL + private SOP storage (synthetic data only) and restore it into a **separate isolated disposable DB + restore SOP directory** (`never` overwriting staging or production!). Verify row counts (`Brand`, `Branch`, `Membership`, `SalesPeriod`, `RoyaltyStatement`, `StockTransfer`, `SOPDocument`, `Lead`, `AuditEntry`), SOP file checksums/readability, and `/api/health` against the restored target.
2. **Record restore evidence (`TS-OPS-1`):** append restore command, backup/restore timestamps, checksum/row-count parity proof, and elapsed duration to `docs/engineering/TEST_EVIDENCE.md` (explicitly noting no recovery SLA is sold per `PRD.md`).
3. **Incident & breach runbook (`docs/operations/INCIDENT_RUNBOOK.md`):** expand `DEPLOYMENT.md`'s 4 incident playbooks with concrete commands/queries (`AuditEntry` breach-scoping query for what/when/how many/which data types, session revocation, SOP access disable, pause approval/transfer mutations) plus DPDP Rule 7 client-owner breach-intimation checklist (without delay / 72-hour Board report).

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `SPEC-LOCK.md` (`FO-07`), DB backup tooling (`pg_dump`/`pg_restore`), and SOP storage paths.
2. **Plan:** reply in ≤6 bullets detailing isolated restore target, checksum/row verification queries, and runbook sections.
3. **Verify prerequisites:** double-check restore target is strictly an isolated disposable DB/dir (`NEVER` live staging/prod).
4. **Execute drill:** run encrypted/test backup -> restore to isolated target -> verify parity -> clean up temporary artifact cleanly.
5. **Write runbook & evidence:** create `docs/operations/INCIDENT_RUNBOOK.md`, update `docs/engineering/TEST_EVIDENCE.md`, and update `PROGRESS.md`.
6. **Self-review:** confirm zero secrets/prod DB strings in runbook or scripts, and verify DPDP legal-counsel review note is explicit.

## Constraints
- Follow `01-AGENT-RULES.md`. NEVER drop or overwrite a staging or production database during a restore drill.
- Standards for this stage: `02-STANDARDS.md §S3` (DPDP Rule 7 breach readiness, `AuditEntry` forensic answers, legal-counsel disclaimer), `§S5` (drilled and recorded restore, one-off admin scripts), `§S7` (truthful evidence recording).
- Do not build: automated backup SaaS services or edit `docs/operations/DEPLOYMENT.md` directly (add the concrete runbook as `docs/operations/INCIDENT_RUNBOOK.md`).
- Protected files: do not edit existing tests or original planning files (`DEPLOYMENT.md`, `HANDOVER.md`).

## Acceptance (done means)
- [ ] Isolated PostgreSQL + private SOP storage backup and restore drill executed end-to-end with verified row & file parity (`TS-OPS-1`)
- [ ] Restore drill commands, timestamps, parity counts, and owner (`FO-07`) recorded in `docs/engineering/TEST_EVIDENCE.md`
- [ ] `docs/operations/INCIDENT_RUNBOOK.md` covers all 4 `DEPLOYMENT.md` incidents plus DPDP Rule 7 intimation steps and `AuditEntry` forensic queries
- [ ] Zero secrets or live personal data in runbook/evidence
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`71-backup-restore-runbook.md`, `TS-OPS-1`)

## Failure budget
If backup/restore fails parity checks or permissions on the isolated target after 3 attempts, stop, leave staging untouched, and report exact dump/restore errors.

## Output contract
Finish with a verification report: (1) files changed, (2) exact backup/restore & parity check outputs, (3) `TS-OPS-1` restore evidence, (4) new dependencies (`none`), (5) assumptions, (6) open questions (`FO-07` backup owner, counsel review of Rule 7 reporting), (7) **human review focus** (isolated target safety, incident containment steps, DPDP 72-hour checklist). Propose commit (`docs(ops): ...`) and PR description.

## Stop and ask if
Isolated test restore DB/storage space is unavailable, `FO-07` retention owner is undefined, or restore verification shows row/file mismatch.
