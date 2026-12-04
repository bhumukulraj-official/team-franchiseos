# 23 — Feature F4: Stock Transfers, SOP Documents & Lead Assignments · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S4`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2 F4`, `§State and action rules`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-004-workflows.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** `src/modules/branches/` (golden example from `20-feature-F1.md`)
**Gate:** `FO-02` (branch manager/staff rights), `FO-05` (stock source of truth, reservation/deduction, receipt discrepancy, cancellation), `FO-06` (SOP types/size/version/access, lead assignment/status rules)
**Human inputs needed:** Closed/approved `FO-05` & `FO-06` in `SPEC-LOCK.md`.
**Produces:** Stock transfer module/UI, SOP metadata/version/access module/UI (via storage interface finalized in `33`), Lead + `LeadEvent` module/UI, F4 unit & integration tests (`FO-F4-P`, `FO-F4-F`, `TS-WF-1`, `TS-WF-2`, `TS-WF-4`, `TS-SEC-2`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing `F4` across three ordered, independently verified sub-steps matching `F1`'s golden architecture.

## Context
- `F4` (`PILOT_SPEC.md` §2) spans three workflows governed by `FO-05` & `FO-06`:
  1. **Stock transfers:** `transfer_requested → dispatched → received` (plus discrepancy/cancellation per `FO-05`). Distinct active source/destination branches, positive quantities, available stock validation under `FO-05`, transactional reservation/deduction with zero silent stock adjustment, optimistic `version` lock (`409` on concurrent dispatch/receipt), audited discrepancies.
  2. **SOP documents:** `brand_admin` publishes versioned `SOPDocument` entries (`title`, `version`, `fileKey`, `accessRule`, `status`); superseded versions stay auditable; branch users read only authorized SOPs; file bytes are handled via a `SopStoragePort` interface (`33-files-and-storage.md` hardens magic-byte checks, private bucket/dir, and signed/streamed downloads).
  3. **Lead assignments:** `brand_admin` or `branch_manager` (within own branch per `FO-02`/`FO-06`) assigns `Lead` (`contact` E.164/validated, `branchId`, `assigneeId`, `status`, `version`); reassignment preserves `LeadEvent` history without duplicating the lead; `branch_staff` updates assigned leads only.
- Empty/Error/Permission rules (`FO-F4-F`, `TS-SEC-2`): invalid qty/transition/file/assignee leaves prior state intact; unauthorized branch/SOP/lead/transfer actions fail closed and emit `AuditEntry`; never log `Lead.contact` or SOP file contents.

## Task
Execute in **3 ordered sub-steps**, getting tests and checks green after each before starting the next:
- **Sub-step 1 — Stock transfers (`src/modules/transfers/`, `/transfers` UI):** pure transition & stock-math validators (`FO-05`), transactional request/dispatch/receive/discrepancy/cancel services with `Idempotency-Key`, `version` `409` lock, `AuditEntry`, UI, and `FO-F4-P`/`FO-F4-F`/`TS-WF-4` tests.
- **Sub-step 2 — SOP documents (`src/modules/sops/`, `/sops` UI):** `SOPDocument` versioning, branch/role `accessRule` checks, `SopStoragePort` local private stub (completed/hardened in `33`), publish/version/authorized-download routes & UI, `AuditEntry`, and access-denial tests (`TS-SEC-2`).
- **Sub-step 3 — Leads (`src/modules/leads/`, `/leads` UI):** Lead creation/assignment/reassignment/status updates appending `LeadEvent` atomically with `version` lock (`409`), E.164 phone validation, in-scope assignee checks, UI, and tests proving no lead duplication and strict branch/assignee scoping.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`FO-05`, `FO-06`), `20` golden files, and `14` `StockTransfer`/`SOPDocument`/`Lead` tables.
2. **Plan:** reply in ≤6 bullets outlining the 3 sub-steps, stock ledger updates, `SopStoragePort` contract, and `LeadEvent` design.
3. **Tests first (per sub-step):** write failing `FO-F4-P` / `FO-F4-F` / `TS-WF-1` / `TS-WF-4` / `TS-SEC-2` tests before implementing each sub-step.
4. **Implement (per sub-step):** keep domain rules pure and DB writes transactional; ensure each sub-step passes completely before the next.
5. **Verify:** run format, lint, strict typecheck, full test suite, and `npm audit`.
6. **Self-review the diff:** check no silent stock edits, no `Lead.contact` in logs, and clean parity with `F1`.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep each sub-step focused; do not mix unrelated refactors.
- Standards for this stage: `02-STANDARDS.md §S1` (branch scope on transfers/SOPs/leads, private file boundaries), `§S3` (no `Lead.contact` in logs), `§S4` (accessible forms/tables), `§S6` (TXs, `version` 409, idempotency, E.164, positive `CHECK`s).
- Do not build: external POS/inventory/ERP sync (`SCOPE.md`), automated CRM/WhatsApp/email outreach, or unrequested public lead intake portals (`39` adds DPDP consent/erasure hooks).
- Protected files: do not edit `F1`–`F3` tests or `docs/**`.

## Acceptance (done means)
- [ ] `FO-F4-P`: valid transfer request→dispatch→receive updates stock per `FO-05`; `brand_admin` publishes versioned SOP read by authorized branches; in-scope lead assigned & reassigned preserving `LeadEvent` history
- [ ] `FO-F4-F`: self-transfer, insufficient stock, illegal transition/discrepancy, unauthorized SOP read, out-of-scope lead assign, and stale `version` (`409`) fail leaving DB/stock unchanged
- [ ] All 3 sub-steps show true empty/error/permission states in UI and write `AuditEntry` records without logging `Lead.contact`
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`23-feature-F4.md`, `FO-F4-P`, `FO-F4-F`)

## Failure budget
If `FO-05` discrepancy/cancellation rules, `SopStoragePort` boundary, or concurrent transfer locking stall after 3 attempts, stop and report exact trace and open question.

## Output contract
Finish with a verification report: (1) files changed across sub-steps 1–3, (2) exact commands & outputs, (3) case IDs covered (`FO-F4-P`, `FO-F4-F`, `TS-WF-1`, `TS-WF-2`, `TS-WF-4`, `TS-SEC-2`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (`FO-05` stock balance atomicity, SOP `accessRule` checks, `Lead.contact` log redaction). Propose commit (`feat(f4): ...`) and PR description.

## Stop and ask if
`FO-05` or `FO-06` lacks owner approval in `SPEC-LOCK.md`, or stock deduction vs reservation timing conflicts with `14-data-model.md`.
