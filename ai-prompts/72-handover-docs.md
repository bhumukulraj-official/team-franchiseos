# 72 — Handover Documentation & CHANGELOG · FranchiseOS

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S3`, `§S8`, `§S13`), `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `docs/handover/HANDOVER.md` & `README.md`
**Gate:** `FO-07`, `FO-08` (open commercial/retention items recorded accurately as open if unresolved)
**Human inputs needed:** Final check of processor accounts (hosting/DB/storage) and client-owned operational contact fields.
**Produces:** `CHANGELOG.md` (Keep a Changelog 1.1.0, `0.x` SemVer), `docs/handover/AS_BUILT_HANDOVER.md` (as-built architecture, DPDP data inventory & processors, dependency/license list, secret rotation guide, known limitations), verified `README.md` update, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer writing FranchiseOS's factual handover pack from the **actual built code and verified outputs**, never from assumptions or aspirational docs.

## Context
- `docs/handover/HANDOVER.md` & `02-STANDARDS.md §S13` require handing over: actual commands, redacted `.env.example`, migrations, role/royalty/transfer/lead rule versions, synthetic fixtures, as-built architecture (+ any ADRs for deviations), DPDP data inventory & processor list (`§S3`), dependency/license register (`63`), secret rotation instructions, restore evidence (`71`), and known limitations.
- `02-STANDARDS.md §S8`: maintain `CHANGELOG.md` in Keep a Changelog 1.1.0 format; version tags remain **`0.x` SemVer** until the named client signatory accepts M3 (`1.0.0` is strictly a human acceptance milestone).
- **Strict honesty rule:** never overwrite `docs/handover/HANDOVER.md` or `internal-files/delivery.md` (`73` audits and proposes updates); never claim FranchiseOS is legally compliant, bank-integrated, delivered, accepted, or paid.

## Task
1. **Verify `README.md`:** confirm every build, test, migrate, worker, and start command matches `package.json` and actually works.
2. **Create `CHANGELOG.md`:** Keep a Changelog 1.1.0 documenting current pilot release `0.1.0` (or `0.x` per git tags) strictly from implemented features (`F1`–`F4`, storage, worker, DPDP hooks).
3. **Create `docs/handover/AS_BUILT_HANDOVER.md`:** document exclusively from the built repo:
   - **As-built architecture & deviations:** real modules, Next.js/PostgreSQL/ORM/auth/storage choices actually implemented, rule versions (`ROLE_MATRIX_VERSION`, `ROYALTY_*`, `STOCK_TRANSFER_RULE`, `LEAD_ASSIGNMENT_RULE`), plus any new ADR records written for approved spec deviations.
   - **DPDP Data Inventory & Processors (`§S3`):** exact personal & sensitive data fields (`User`, `Lead.contact`, `SalesPeriod`, `RoyaltyStatement`, `SOPDocument`, `AuditEntry`), purpose, access scope, retention/erasure behavior, and processor list (client hosting, PostgreSQL, SOP storage) flagged for legal counsel confirmation.
   - **Dependencies & Licenses:** summarize verified register from `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`.
   - **Secret Rotation & Offboarding:** exact step-by-step commands/checklist to rotate `SESSION_SECRET`, `DATABASE_URL`, storage keys, and revoke developer access (`HANDOVER.md` §"Source and access transfer procedure").
   - **Known Limitations & Unresolved Gates:** explicit list of `SCOPE.md` exclusions, unclosed `FO-*` items (if any), and non-SLA notice (`PRD.md`).

## Process
1. **Explore (read-only):** inspect actual `src/`, `package.json`, `.env.example`, `SPEC-LOCK.md`, `SUPPLY-CHAIN-AUDIT.md`, and `TEST_EVIDENCE.md`.
2. **Plan:** reply in ≤6 bullets verifying every fact source for `AS_BUILT_HANDOVER.md` and `CHANGELOG.md`.
3. **Verify commands:** run key `README.md` commands one more time so zero stale docs ship.
4. **Write handover docs:** author `CHANGELOG.md`, `docs/handover/AS_BUILT_HANDOVER.md`, and verify `README.md`.
5. **Audit facts vs code:** cross-check every module path, env var name, and version number against actual repo files.
6. **Self-review the diff:** confirm zero invented features, zero `1.0.0` premature claims, and zero edits to `docs/handover/HANDOVER.md` or `internal-files/*`.

## Constraints
- Follow `01-AGENT-RULES.md`. Document strictly what exists in code today (`§S13`).
- Standards for this stage: `02-STANDARDS.md §S3` (data inventory & processors, no legal compliance claims), `§S8` (`0.x` SemVer, Keep a Changelog 1.1.0), `§S13` (facts-only handover pack & ADRs).
- Do not build: source code edits, `1.0.0` git tags, or edits to `docs/handover/HANDOVER.md` / `internal-files/delivery.md` / `internal-files/seed-record.json`.
- Protected files: do not touch `src/`, tests, CI, or `internal-files/**`.

## Acceptance (done means)
- [ ] `CHANGELOG.md` follows Keep a Changelog 1.1.0 using `0.x` SemVer (never `1.0.0`)
- [ ] `docs/handover/AS_BUILT_HANDOVER.md` matches the actual codebase for architecture, DPDP data inventory/processors, dependencies/licenses, secret rotation, restore/runbook links, and known limitations
- [ ] Every command in `README.md` matches `package.json` and runs cleanly
- [ ] Zero legal-compliance claims, zero bank/ERP integration claims, and zero client-acceptance/payment claims
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`72-handover-docs.md`)

## Failure budget
If the codebase contains undocumented deviations from `ADR-001`–`004` without an ADR or mismatched env names, stop and flag them before writing misleading handover docs.

## Output contract
Finish with a verification report: (1) files created/updated, (2) `README.md` command checks, (3) deviations/ADRs documented, (4) new dependencies (`none`), (5) assumptions, (6) open items for `73-release-gate-audit.md`, (7) **human review focus** (secret rotation steps, processor inventory, known limitations). Propose commit (`docs(handover): ...`) and PR description.

## Stop and ask if
Built behavior differs materially from `ADR-001`–`004` without a written ADR, `SUPPLY-CHAIN-AUDIT.md` is missing, or any `FO-01`–`FO-07` item remains undocumented.
