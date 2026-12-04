# 61 — Threat-Focused Security & Privacy Review · FranchiseOS

**Stage:** Review
**Mode:** Read-only review (no code edits)  ·  **Fresh chat:** no
**Run after:** `60-self-review-and-human-pass.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/product/PILOT_SPEC.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `src/` full codebase & `tests/security/`
**Gate:** none
**Human inputs needed:** Human security triage of findings (`Critical`/`High` block M2/M3).
**Produces:** Written threat-focused security review citing `file:line` and ASVS 5.0 chapter names (no product code modified), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior application security reviewer performing an evidence-based ASVS 5.0 and DPDP technical audit of FranchiseOS.

## Context
- `02-STANDARDS.md §S1` targets ASVS 5.0 **L1 across applicable chapters** and **L2 on**: `V2 Validation and Business Logic`, `V4 API and Web Service`, `V5 File Handling`, `V6 Authentication`, `V7 Session Management`, `V8 Authorization`, `V13 Configuration`, `V14 Data Protection`, and `V16 Security Logging and Error Handling` (plus `V1`, `V3`, `V11`, `V12`, `V15` where applicable). Cite chapters by name/number only — never invent ASVS requirement numbers.
- `ARCHITECTURE.md` & `PILOT_SPEC.md` security invariants: deny-by-default auth, brand + branch query scoping on every row, no branch self-approval or self-elevation, worker blocked from approval/settlement/overrides, private SOP storage & authorization, `Lead.contact`/sales log redaction, DPDP technical hooks (`§S3`), and `AuditEntry` trail.

## Task
Perform a thorough **read-only** code & config inspection (zero code edits, except updating `PROGRESS.md` if instructed or reporting status) verifying and documenting with exact `file:line` citations:
1. **Every ASVS 5.0 target chapter (`V1`–`V8`, `V11`–`V16`) & Top 10 risk:** check auth crypto/Argon2id, cookie attributes, session rotation/logout, CSRF, login rate limits, Zod boundary schemas, parameterized DB queries, `brandId`+`branchId` isolation on every endpoint/action/RSC query, SOP V5 magic-byte/traversal/private-storage checks, headers/CSP/CORS, error sanitization, and structured log redaction.
2. **Every `PILOT_SPEC.md` & `ADR-003` threat path:** cross-brand IDOR, cross-branch IDOR, self-approval (`F3`), worker settlement/override (`F3`/`35`), stock double-deduction/negative bypass (`F4`), unauthenticated/unauthorized SOP fetch (`33`), `Lead.contact` leak in responses/logs/exports (`F4`/`39`), and pre-ticked/broken DPDP withdrawal/erasure (`39`).
3. Output a ranked **Security Findings Register** (`Severity: Critical | High | Medium | Low | Pass`, `ASVS Chapter`, `File:Line`, `Evidence`, `Recommended Fix via 90-bugfix.md`).

## Process
1. **Explore (read-only):** trace every entry point (`src/app/api/**`, Server Actions, RSC loaders, `src/worker/**`, `next.config.*`, middleware) back to auth/scope guards and DB queries.
2. **Plan:** reply in ≤6 bullets outlining threat surfaces and ASVS chapters audited.
3. **Audit & collect findings:** inspect auth, authorization, validation, file storage, headers, logging, and privacy code line-by-line.
4. **Cross-check tests:** verify `15` and `53` tests actually cover every critical denial path without gaps.
5. **Compile report:** format severity-ranked findings with exact `file:line` proof (never claim "is certified secure" or "is legally compliant").
6. **Self-review the findings:** double-check every `file:line` reference exists and zero code files were modified.

## Constraints
- Follow `01-AGENT-RULES.md`. **Read-only on product code** — fix nothing directly here (route fixes through `90-bugfix.md` so review stays objective).
- Standards for this stage: `02-STANDARDS.md §S1` (ASVS 5.0 chapter names only — no invented numeric requirement IDs), `§S3` (DPDP technical safeguards only, no legal advice).
- Do not build: penetration-test certification claims (`SCOPE.md` excludes pentest certification) or code patches.
- Protected files: touch nothing except updating `ai-prompts/_state/PROGRESS.md` (status only).

## Acceptance (done means)
- [ ] Every ASVS 5.0 L1/L2 target chapter and `ARCHITECTURE.md` security invariant audited with exact `file:line` evidence
- [ ] Ranked findings register produced cleanly (`Critical` / `High` / `Medium` / `Low` / `Verified Controls`)
- [ ] Zero product source files modified during this review
- [ ] No invented ASVS requirement numbers and no legal/security certification claims
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`61-security-review.md`)

## Failure budget
If source files or routes cannot be traced cleanly after inspecting entry points, list exact uninspected modules rather than assuming safety.

## Output contract
Finish with the **Security Review Report**: (1) scope inspected (`files reviewed`), (2) ASVS 5.0 chapter coverage summary, (3) severity-ranked findings with `file:line`, (4) verified security controls with `file:line`, (5) gaps needing `90-bugfix.md` before M2/M3, (6) human review focus (`Critical`/`High` triage). No commit proposed unless updating `PROGRESS.md`.

## Stop and ask if
Any `Critical` or `High` vulnerability is found (flag immediately for `90-bugfix.md` remediation and re-run of `53`).
