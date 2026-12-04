# 14 — Database Schema, Constraints & Synthetic Seed · FranchiseOS

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `13-ci-guardrails.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/adr/ADR-004-workflows.md`, `docs/product/PILOT_SPEC.md`
**Anchor:** `ai-prompts/_state/PLAN.md`
**Gate:** `FO-01` (tenant-isolation model), `FO-03` (sales period uniqueness/re-versioning), `FO-05` (branch stock balance source of truth), `FO-06` (SOP metadata fields), `FO-07` (retention columns)
**Human inputs needed:** Local/test PostgreSQL instance; closed decisions or owner-approved assumptions in `SPEC-LOCK.md` for `FO-01`, `FO-03`, `FO-05`, `FO-06`, `FO-07`.
**Produces:** DB schema & reversible migration(s), DB constraint verification tests, synthetic seed script (1 brand, 3 branches, synthetic users/stock/sales/leads), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend/database engineer modeling FranchiseOS in PostgreSQL so tenant/branch isolation, money precision, state invariants, and concurrency safety hold at the database layer.

## Context
- `ADR-002-data.md` & `ARCHITECTURE.md` define core entities: `Brand`, `Branch`, `User`, `Membership`, `SalesPeriod`, `SalesLine`, `RoyaltyStatement`, `StockTransfer`, `TransferItem`, `SOPDocument`, `Lead`, `LeadEvent`, `AuditEntry`, plus idempotency records and branch stock balances (under `FO-05`).
- Required DB invariants (`PILOT_SPEC.md`, `ADR-002`, `02-STANDARDS.md §S6`): opaque public IDs, `timestamptz` UTC timestamps, integer paise (`amountMinor`, `royaltyMinor`, `INR`) with `CHECK` constraints, E.164 phone validation/storage, `brandId` on every tenant row, `branchId` on every branch-owned row, `UNIQUE(brandId, code)` on `Branch`, max 1 active `Brand` & max 3 active `Branch` enforcement, `UNIQUE(userId, branchId, role)` for active memberships, `UNIQUE(salesPeriodId, calculationVersion)` on `RoyaltyStatement`, `sourceBranchId <> destinationBranchId` & positive quantities on `StockTransfer`/`TransferItem`, integer `version` column on mutable workflow tables, and indexes on all foreign keys and `(brandId, branchId)` hot lookups.
- All seed/test data must be 100% synthetic (`TESTING_STRATEGY.md`).

## Task
1. Implement the PostgreSQL schema and reversible initial migration(s) covering every `ARCHITECTURE.md` entity, `IdempotencyRecord`, consent/retention fields (supporting `39`), and the `FO-05`-approved stock balance ledger.
2. Add database-level constraints (`UNIQUE`, `FOREIGN KEY`, `CHECK`, triggers or partial unique indexes as needed for max-3-active-branches/1-brand and active-membership uniqueness) and indexes on every FK and `(brandId, branchId, status)` query path.
3. Write a deterministic synthetic seed script creating 1 synthetic brand, 3 synthetic branches, synthetic role users (`brand_admin`, `branch_manager`, `branch_staff`, `worker`), synthetic stock balances, sample sales lines, and synthetic leads.
4. Write integration tests against a real disposable PostgreSQL DB verifying constraint rejections (4th active branch, duplicate branch code, duplicate active membership, negative money/qty, self-transfer `source == destination`, duplicate `(salesPeriodId, calculationVersion)`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `PLAN.md`, `ADR-002-data.md`, and `12-scaffold.md` DB config.
2. **Plan:** reply in ≤6 bullets detailing tables, constraints, `FO-05` stock design, and migration strategy.
3. **Tests first:** write real-DB constraint tests proving invalid inserts/duplicates/negative values fail at PostgreSQL level; run and verify failure before migrating.
4. **Implement:** create schema, reversible migration(s), and deterministic synthetic seed script.
5. **Verify:** migrate fresh DB, run seed twice (idempotent seed), run constraint tests, lint, typecheck, and `npm audit`.
6. **Self-review the diff:** confirm no sequential integer public IDs, no floats for money, and zero real PII in seed data.

## Constraints
- Follow `01-AGENT-RULES.md`. Never alter an already-applied migration; write backward-compatible forward migrations (`§S5`).
- Standards for this stage: `02-STANDARDS.md §S6` (DB constraints, FKs, indexes, minor-unit integer paise, UTC `timestamptz`, opaque IDs, E.164, synthetic seeds), `§S3` (minimal PII columns).
- Do not build: HTTP routes, Next.js UI pages, auth flows (`15`), or unapproved `FO-05`/`FO-03` assumptions not locked in `SPEC-LOCK.md`.
- Protected files: do not weaken existing test configs or CI; mark migrations clearly once applied.

## Acceptance (done means)
- [ ] Reversible migration applies cleanly to a blank PostgreSQL DB and rolls back cleanly in test verification
- [ ] DB enforces unique `(brandId, code)`, max 3 active branches, active membership uniqueness, `sourceBranchId <> destinationBranchId`, positive quantities, non-negative/minor-unit rules, and `(salesPeriodId, calculationVersion)` uniqueness
- [ ] All foreign keys and `(brandId, branchId)` hot queries have explicit indexes
- [ ] Synthetic seed populates 1 brand, 3 branches, and synthetic fixtures cleanly with zero real personal/branch data
- [ ] Real-Postgres constraint tests, lint, typecheck, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`14-data-model.md` status)

## Failure budget
If PostgreSQL schema constraints, migration rollback, or `FO-05` table modeling stall after 3 attempts, stop and surface exact schema conflict or open `FO-*` blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact migrate/seed/test commands and outputs, (3) case IDs partially/structurally supported (`FO-F1-F`, `FO-F2-F`, `FO-F3-F`, `FO-F4-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (DB constraints, `FO-05` stock model, `SalesPeriod` versioning keys, seed data). Propose commit (`feat(db): ...`) and PR description.

## Stop and ask if
Any of `FO-01`, `FO-03`, `FO-05`, `FO-06`, or `FO-07` lacks owner confirmation/approved assumption in `SPEC-LOCK.md`, or `Branch.address` / `SalesPeriod` versioning remains ambiguous.
