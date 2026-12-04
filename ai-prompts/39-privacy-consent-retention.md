# 39 — Privacy, Consent, Erasure & Retention Hooks · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`, `§S7`), `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`
**Anchor:** `src/modules/leads/`, `src/worker/`, and `src/modules/exports/`
**Gate:** `FO-06` (lead rules), `FO-07` (retention & deletion periods approved by client owner)
**Human inputs needed:** Approved retention schedule (`FO-07`) and legal/privacy notice wording reviewed by client counsel (never self-approved as legally compliant).
**Produces:** Standalone privacy notice UI, `ConsentRecord` creation & withdrawal flows, data subject access/correction/erasure-anonymization service, scheduled retention job wired into `35` worker, privacy/retention tests (`TS-SEC-2`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior engineer implementing FranchiseOS's technical privacy, consent, erasure, and retention safeguards aligned with `02-STANDARDS.md §S3` (DPDP Act 2023 / Rules 2025 readiness hooks).

## Context
- Personal data in FranchiseOS (`SPEC-LOCK.md`): `User` staff identities (`Membership`/auth) and `Lead.contact` (prospective franchisee / customer lead contact details). Sensitive financial/operational records: `SalesPeriod`, `RoyaltyStatement`, `SOPDocument`, `AuditEntry`. Minors: N/A.
- `TESTING_STRATEGY.md` (`TS-SEC-2`), `DEPLOYMENT.md`, and `HANDOVER.md` require verified retention, deletion/export obligations, and exclusion of unnecessary PII from logs/exports.
- `02-STANDARDS.md §S3`: plain-language standalone notice, affirmative consent record (who, purpose, notice version, timestamp, channel; **zero pre-ticked checkboxes**), withdrawal as easy as giving consent (halting processing), access/correction/erasure workflows, grievance contact display, retention execution (`FO-07`), and `AuditEntry` 1-year retention without excess PII.
- **No legal advice:** implement technical mechanisms only and flag notice text / commencement dates (sources note **13 May 2027**) for client legal counsel. Never claim FranchiseOS "is legally compliant".

## Task
1. **Notice & Consent (`src/modules/privacy/`):** standalone notice page/route displaying data items collected, purposes, grievance contact placeholder (`FO-07`), and withdrawal instructions; capture `ConsentRecord` on `User` onboarding and `Lead` creation with explicit unchecked opt-in where consent applies (`FO-06`/`FO-07`).
2. **Consent withdrawal & rights:** implement authorized endpoints + UI actions for consent withdrawal (marking `Lead` / identity as withdrawn and blocking further lead outreach/assignment updates), personal data export (`33` sanitized JSON/CSV), correction, and erasure/anonymization (scrubbing `Lead.contact` or departed `User` PII while retaining anonymized financial/audit integrity where approved under `FO-07`).
3. **Retention job (`src/worker/retention.ts`):** wire scheduled deletion/anonymization of expired leads/inactive sessions/temporary exports per `FO-07` retention days into `35`'s worker, while preserving ≥1-year anonymized `AuditEntry` logs (`§S3` Rule 6).
4. **Tests:** unit + real-DB integration tests proving un-ticked consent validation, withdrawal stops lead processing, erasure removes `Lead.contact` everywhere outside immutable backups (documented separately), retention job respects cutoff dates using injected `Clock`, and zero PII leaks into logs or `AuditEntry` payloads (`TS-SEC-2`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`FO-07`), `14` schema, `23` `Lead`/`LeadEvent`, `33` exports, and `35` worker.
2. **Plan:** reply in ≤6 bullets listing consent schema/records, anonymization fields, withdrawal effects, and retention tests.
3. **Tests first:** write failing tests for consent capture, withdrawal blocking, erasure anonymization, and retention cutoff determinism (`Clock`).
4. **Implement:** build privacy module, notice/rights UI, and worker retention task.
5. **Verify:** run format, lint, strict typecheck, privacy/retention tests, and `npm audit`.
6. **Self-review the diff:** confirm zero pre-ticked checkboxes, zero PII written to `AuditEntry` during erasure, and clear legal-review flags in output.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep erasure irreversible-by-default for scrubbed PII fields while preserving FK integrity for `RoyaltyStatement` / `AuditEntry` per `FO-07`.
- Standards for this stage: `02-STANDARDS.md §S1` (auth/scope on rights & erasure endpoints), `§S3` (Rule 3 notice/consent/withdrawal, rights, retention, Rule 6 audit retention, zero legal-compliance claims), `§S4` (accessible notice & forms), `§S7` (injected `Clock`).
- Do not build: legal document generators, cookie-ad banners (no tracking/ads exist), or minor-age-gating workflows (`MINORS=NO`).
- Protected files: do not edit `20`–`38` tests or `docs/**`.

## Acceptance (done means)
- [ ] Standalone notice lists exact PII collected, purpose, rights/withdrawal steps, and grievance contact (`FO-07`)
- [ ] `ConsentRecord` requires explicit unchecked affirmative action and stores who, purpose, notice version, timestamp, and channel; withdrawal stops covered processing
- [ ] Access/export, correction, and erasure/anonymization workflows work and pass real-DB tests (`TS-SEC-2`)
- [ ] Retention worker job runs deterministically with injected `Clock` respecting `FO-07` cutoffs and 1-year security audit retention (`§S3`)
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`39-privacy-consent-retention.md`, `TS-SEC-2`)

## Failure budget
If `FO-07` retention vs financial-record preservation rules conflict or anonymization breaks FKs after 3 attempts, stop and ask the owner/counsel gate.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`TS-SEC-2`), (4) new dependencies (`none`), (5) assumptions, (6) open questions for client legal counsel (notice wording, retention periods, DPDP applicability), (7) **human review focus** (erasure completeness, withdrawal enforcement, zero-PII audit entries). Propose commit (`feat(privacy): ...`) and PR description.

## Stop and ask if
`FO-07` retention periods are missing from `SPEC-LOCK.md`, erasing a `User` or `Lead` would violate `RoyaltyStatement`/`StockTransfer` accounting integrity, or legal notice wording needs owner approval.
