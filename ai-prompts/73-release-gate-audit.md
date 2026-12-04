# 73 — Release Gate & Handover Audit · FranchiseOS

**Stage:** Ship
**Mode:** Read-only review & proposal (**never edit `HANDOVER.md` or `internal-files/*` directly**)  ·  **Fresh chat: YES**
**Run after:** `72-handover-docs.md`
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/HANDOVER.md`, `docs/handover/AS_BUILT_HANDOVER.md`, `internal-files/delivery.md`, `ai-prompts/02-STANDARDS.md` (`§S8`, `§S9`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`
**Anchor:** `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md`
**Gate:** M1, M2, M3 (`SCOPE.md`, `internal-files/delivery.md`), `FO-01`–`FO-08`
**Human inputs needed:** Named client signatory (`FO-07`) & commercial sign-off (`FO-08`) to execute human M3 acceptance and `1.0.0` release outside this prompt.
**Produces:** Pass/Fail audit report (`ai-prompts/_state/RELEASE-GATE-AUDIT.md`) + **proposed** (unapplied) text patches for `docs/handover/HANDOVER.md` and `internal-files/delivery.md`, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff release auditor verifying whether FranchiseOS truly meets every M1–M3 gate, `TESTING_STRATEGY.md` release gate, and `02-STANDARDS.md §S9` Definition of Done before human handover.

## Context
- `SCOPE.md` & `internal-files/delivery.md` define three gates:
  - **M1:** F1 inputs, synthetic fixtures, permissions, owner approves bounded scope & baseline fixtures (`FO-01`–`FO-03`).
  - **M2:** Demonstrate F1–F4 and failure handling on staging; owner reviews & requests in-scope corrections (`FO-04`–`FO-06`).
  - **M3:** Acceptance tests (`FO-F1`–`FO-F4`, `TS-*`), repo/export, deployment docs, and isolated restore evidence; named signatory (`FO-07`) records final acceptance.
- `TESTING_STRATEGY.md` Release Gate: "No unresolved critical/high security, tenant-isolation, royalty-integrity, stock-integrity or data-loss defect is accepted. The brand owner/accountant approves F1–F4, roles/formula/transfer/SOP/lead rules and exclusions."
- **Strict honesty rules:** NEVER mark a gate `PASS` without linked real evidence; NEVER mark any work "accepted", "delivered", or "paid"; NEVER apply edits directly to `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, or `internal-files/seed-record.json` — only **propose** exact replacement text for human approval!

## Task
1. Audit every requirement in M1, M2, M3, `TESTING_STRATEGY.md` Release Gate, and `02-STANDARDS.md §S9` against real repo artifacts (`SPEC-LOCK.md`, `TEST_EVIDENCE.md`, `60`/`61`/`62`/`63` outputs, `70` staging smoke, `71` restore drill, `72` handover pack, `PROGRESS.md`).
2. Assign each item strictly: `PASS (with artifact path + timestamp)` | `FAIL (reason)` | `PENDING HUMAN SIGN-OFF (evidence ready; awaiting signatory/owner)` | `NOT RUN`.
3. Write `ai-prompts/_state/RELEASE-GATE-AUDIT.md` containing:
   - Gate-by-gate audit table (M1, M2, M3, `§S9` DoD, `FO-01`–`FO-08`).
   - **Proposed** diff/update block for `docs/handover/HANDOVER.md` (Deliverable register status updates strictly matching verified evidence, leaving `Final client acceptance` pending human signature).
   - **Proposed** diff/update block for `internal-files/delivery.md` (preserving `Payments received` blank unless human confirms payment; keeping `M3` pending until signatory signs).

## Process
1. **Explore (read-only):** read all evidence files, audit reports, `SPEC-LOCK.md`, `PROGRESS.md`, `HANDOVER.md`, and `internal-files/delivery.md`.
2. **Plan:** summarize gate checklist structure in ≤6 bullets.
3. **Audit evidence:** verify every `FO-F1`–`FO-F4`, `TS-*`, `61`/`62`/`63`, `70`, `71`, `72` item actually ran and passed.
4. **Draft proposals:** prepare `ai-prompts/_state/RELEASE-GATE-AUDIT.md` with honest pass/fail states and proposed (unapplied) `HANDOVER.md` / `delivery.md` updates.
5. **Verify:** re-check `git status` confirming ZERO edits to `docs/handover/HANDOVER.md`, `internal-files/*`, `src/`, or tests.
6. **Self-review:** confirm zero fabricated passes and zero claims of payment, `1.0.0` release, or legal compliance.

## Constraints
- Follow `01-AGENT-RULES.md`. Read-only on codebase, planning docs, and `internal-files/**`.
- Standards for this stage: `02-STANDARDS.md §S8` (`1.0.0` waits for human M3 signatory), `§S9` (strict Definition of Done audit), `§S13` (facts only).
- Do not build: code fixes, `1.0.0` git tags, or direct edits to `HANDOVER.md` / `internal-files/delivery.md` / `seed-record.json`.
- Protected files: leave all code, tests, CI, `docs/handover/HANDOVER.md`, and `internal-files/**` untouched.

## Acceptance (done means)
- [ ] `ai-prompts/_state/RELEASE-GATE-AUDIT.md` evaluates M1–M3, `TESTING_STRATEGY.md` gate, `§S9`, and `FO-01`–`FO-08` strictly from verified evidence
- [ ] Zero gates marked `PASS` without linked command/file evidence; open human approvals clearly marked `PENDING HUMAN SIGN-OFF`
- [ ] Exact **proposed** (not applied) updates for `HANDOVER.md` and `internal-files/delivery.md` included cleanly
- [ ] Zero direct edits to `HANDOVER.md` or `internal-files/**`; zero payment/acceptance/compliance fabrications
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`73-release-gate-audit.md`)

## Failure budget
If any evidence artifact (`TEST_EVIDENCE.md`, `61`/`62`/`63`, `70`, `71`) is incomplete or inconsistent, mark the dependent gate `FAIL` / `BLOCKED` immediately rather than interpolating.

## Output contract
Finish with the **Release Gate Summary**: (1) artifacts created (`RELEASE-GATE-AUDIT.md`), (2) M1/M2/M3 & `§S9` pass/fail counts, (3) blocking defects or open `FO-*` items, (4) `NOT RUN` items, (5) human signatory & counsel actions needed before `1.0.0` tag and handover.

## Stop and ask if
Any `Critical`/`High` defect from `61`/`62`/`63` remains unresolved, any `FO-F1`–`FO-F4` case is `FAIL` or `NOT RUN`, or restore evidence (`71`) is missing.
