# 10 — Discovery & Spec Lock · FranchiseOS

**Stage:** Start
**Mode:** Plan only (read-only on product files)  ·  **Fresh chat:** yes
**Run after:** none (run this first before any plan or code)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `ai-prompts/02-STANDARDS.md`
**Anchor:** none
**Gate:** `FO-01`, `FO-02`, `FO-03`, `FO-04`, `FO-05`, `FO-06`, `FO-07`, `FO-08`
**Human inputs needed:** Brand owner, accountant, and studio lead answers on `FO-01`–`FO-08`, or written approval of conservative assumptions.
**Produces:** `ai-prompts/_state/SPEC-LOCK.md`, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer auditing the FranchiseOS planning pack to lock open business, data, and security decisions before implementation planning begins.

## Context
- FranchiseOS is a ₹35,000 bounded pilot MVP for 1 brand and up to 3 active branches (`BRAND_LIMIT=1`, `BRANCH_LIMIT=3`) covering `F1`–`F4` (`docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`).
- Stack is one Next.js full-stack modular monolith with PostgreSQL (`ADR-001-stack.md`, `ADR-002-data.md`). ORM (`npx prisma` proposed in `DEPLOYMENT.md`), auth library (`ADR-003`), `SOP_STORAGE_DIR` vs `SOP_BUCKET`, and `Worker/service` invocation are not yet locked.
- Docs contain open gaps: `Branch.address` appears in `PILOT_SPEC.md` §F1 but not `ARCHITECTURE.md`; `ARCHITECTURE.md` lacks a branch stock ledger table needed for `FO-05`; `ADR-002` specifies one `SalesPeriod` per branch/period while `PILOT_SPEC.md` requires post-approval edits to create a new version.
- Confirmed scope excludes bank settlement, payment gateways, LLMs, external ERP/inventory APIs, tax consolidation, unlimited branches, and public branch portals.

## Task
Produce `ai-prompts/_state/SPEC-LOCK.md` (without creating or editing any product source files) containing:
1. **Open-decision ledger (`FO-01`–`FO-08`):** owner, impacted prompts/milestones, and one conservative default marked `ASSUMPTION — needs owner approval`.
2. **Stack & schema clarifications:** proposed defaults (tagged `ASSUMPTION`) for ORM choice, auth library, private SOP storage (`SOP_STORAGE_DIR` vs `SOP_BUCKET`), `Branch.address`, `Worker/service` execution mode (in-repo scheduled job/CLI), and `SalesPeriod` re-versioning key.
3. **Confirmed risk flags & data classification:** confirm `FILE_UPLOAD=YES`, `PERSONAL_DATA=YES`, `SENSITIVE_DATA=YES`, `MULTI_TENANT=YES`, `SCHEDULER=YES/OPEN`, `UI=YES`, `PDF_OR_DOCX_EXPORT=OPEN`, and `PAYMENTS/LLM/MINORS/REALTIME/EXTERNAL_FETCH/INBOUND_WEBHOOK=NO`; list PII (`User`, `Lead.contact`) and sensitive business records (`SalesPeriod`, `RoyaltyStatement`, `SOPDocument`, `AuditEntry`).
4. **Owner questionnaire:** up to **7 sharp, answerable questions** blocking M1/M2.

## Process
1. **Explore (read-only):** read every attached doc and confirm zero product source code exists yet.
2. **Plan:** summarize the decision clusters (`FO-01`–`FO-08`, stack gaps, data classification) in ≤6 bullets.
3. **Inventory decisions & risks:** write `ai-prompts/_state/SPEC-LOCK.md` with explicit `ASSUMPTION — needs owner approval` markers and the 7 owner questions.
4. **Cross-check scope & standards:** verify exclusions (`SCOPE.md`) and `02-STANDARDS.md §S1–§S3` hooks are explicitly mapped.
5. **Verify:** re-read `SPEC-LOCK.md` against `PILOT_SPEC.md` §3 and `DEPLOYMENT.md` for completeness; update `PROGRESS.md`.
6. **Self-review the diff:** confirm only `ai-prompts/_state/SPEC-LOCK.md` and `ai-prompts/_state/PROGRESS.md` changed.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Never invent product behavior, royalty formulas, or legal compliance claims.
- Standards for this stage: `02-STANDARDS.md §S1` (confirm tenant/branch isolation & auth assumptions), `§S2` (no edits to docs/protected files), `§S3` (confirm PII/retention/consent scope).
- Do not build: application code, migrations, package installs, bank settlement, LLM, ERP sync, or multi-brand SaaS features.
- Never edit `docs/**`, `internal-files/**`, or `README.md`.

## Acceptance (done means)
- [ ] `ai-prompts/_state/SPEC-LOCK.md` covers `FO-01`–`FO-08`, stack clarifications, risk flags, data classification, and ≤7 owner questions
- [ ] Every undecided item has an explicit `ASSUMPTION — needs owner approval` tag (never silently treated as settled)
- [ ] Diff touches only `ai-prompts/_state/SPEC-LOCK.md` and `ai-prompts/_state/PROGRESS.md`
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`10-discovery-spec-lock.md` status)

## Failure budget
If doc contradictions prevent formulating a clear assumption after reading all attached docs, stop after 2 passes and list the conflicting clauses for human resolution.

## Output contract
Finish with a verification report listing: (1) files changed, (2) checks run, (3) case IDs impacted (`FO-F1`–`FO-F4`), (4) new dependencies (`none`), (5) recorded assumptions, (6) the ≤7 owner questions, (7) human review focus (`SPEC-LOCK.md` gates before `11-plan.md`). Propose a Conventional Commit message (`docs: ...` / `chore: ...`) and PR description.

## Stop and ask if
Any doc appears corrupted, missing, or contradicts `SCOPE.md`'s ₹35,000 bounded pilot boundary, or before assuming any M1/M2 decision is approved without owner confirmation.
