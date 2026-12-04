# 35 — Background Worker & Scheduled Jobs · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `33-files-and-storage.md` (and `22-feature-F3.md`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`, `§S7`, `§S12`), `docs/product/PILOT_SPEC.md` (`§2`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001-stack.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** `src/modules/royalty/` and `src/lib/workflows/`
**Gate:** `FO-03` (projection/reminder cadence), `FO-07` (retention schedule input for `39`)
**Human inputs needed:** Confirmation of host cron / CLI trigger mechanism locked in `SPEC-LOCK.md`.
**Produces:** Scoped `worker` job runner (royalty projections, operational reminders, retention job hook), worker privilege-ceiling guard & tests (`FO-F3-F`, `TS-SEC-1`), CLI/npm script entry, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend TypeScript engineer implementing FranchiseOS's least-privileged background worker inside the existing modular monolith (`ADR-001`, `§S12`).

## Context
- `PILOT_SPEC.md` §2 & `PRD.md` define the `Worker/service` actor: "computes royalty projections and reminders; cannot approve sales/rates, settle funds or override transfer/lead permissions."
- `ARCHITECTURE.md` & `ADR-001` specify one Next.js full-stack modular monolith without separate microservices or external message queues (`§S12`: one process/scheduled script before queues).
- `02-STANDARDS.md §S5` requires bounded retries/backoff where transient DB errors happen, graceful shutdown, idempotent job runs, zero-PII structured logs, and CLI/one-off scripts rather than unauthenticated admin HTTP endpoints.

## Task
1. **Worker execution context (`src/worker/`):** define an explicit `WorkerActorContext` (`role: 'worker'`, `brandId`) that passes `requireRole('worker')` for projection/reminder/retention reads & writes while being **structurally rejected (`403` / `ForbiddenError`)** by `approveSalesPeriod`, `updateRoyaltyRate`, `recordManualSettlement`, `dispatchStockTransfer`, `receiveStockTransfer`, `assignLead`, and `publishSop`.
2. **Royalty projection & reminder jobs:**
   - Compute idempotent draft royalty projections for `approved` (or configured preview) periods using `22`'s pure royalty calculator without changing approval state or settling funds.
   - Generate internal operational reminder records/events (e.g. overdue `submitted` approvals or stale `dispatched` transfers) scoped strictly per `(brandId, branchId)` without calling external email/WhatsApp/SMS providers (`SCOPE.md`).
3. **Retention job hook:** provide a clean job registry slot so `39-privacy-consent-retention.md` plugs in scheduled erasure/anonymization safely.
4. **Runner & graceful shutdown:** implement an idempotent CLI entrypoint (`npm run worker:run` or internal cron-authenticated route per `SPEC-LOCK.md`) with bounded batch sizes, injected `Clock`/`IdGenerator`, graceful `SIGTERM` handling, and structured `AuditEntry`/logs free of PII/sales numbers.
5. **Tests:** unit & real-DB integration tests proving projection calculation accuracy, idempotent re-runs (no duplicate projections/reminders), graceful handling on injected DB error, and hard denial when worker context attempts approve/settle/transfer/lead overrides (`FO-F3-F`, `TS-SEC-1`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `15` role guards, `22` royalty calculator, and `23` transfer/lead services.
2. **Plan:** reply in ≤6 bullets describing invocation model, worker actor boundaries, idempotent keys, and test cases.
3. **Tests first:** write failing tests proving worker can compute projections/reminders idempotently and is denied on approve, settle, transfer, and lead actions.
4. **Implement:** build worker context, projection/reminder jobs, retention slot, and entrypoint.
5. **Verify:** run format, lint, strict typecheck, worker tests, and `npm audit`.
6. **Self-review the diff:** verify zero external messaging calls, zero unauthenticated HTTP trigger endpoints, and zero sales/PII in logs.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep worker logic in-repo (`ADR-001`, `§S12`); add no queue/Redis broker unless approved in `PLAN.md`.
- Standards for this stage: `02-STANDARDS.md §S1` (least-privilege worker actor), `§S5` (graceful shutdown, CLI/secured trigger, zero false success), `§S7` (deterministic `Clock` & `IdGenerator`), `§S12` (simplest mechanism).
- Do not build: WhatsApp/SMS/email dispatchers (`SCOPE.md` excludes unpaid messaging fees), automated bank payout jobs, or multi-brand worker sweeps (`BRAND_LIMIT=1`).
- Protected files: do not edit `20`–`33` tests or `docs/**`.

## Acceptance (done means)
- [ ] Worker computes projections and reminders deterministically & idempotently across repeated runs
- [ ] Worker actor is explicitly blocked (`403`/domain denial + `AuditEntry`) from approving sales/rates, marking `settled`, or overriding transfer/lead permissions (`FO-F3-F`, `TS-SEC-1`)
- [ ] Job entrypoint handles `SIGTERM` cleanly, logs structured status with `requestId`, and excludes sales figures/`Lead.contact`
- [ ] Format, lint, strict typecheck, tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`35-background-work.md`)

## Failure budget
If worker invocation security (CLI vs secured internal route) or projection idempotency fails after 3 attempts, stop and report exact blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`FO-F3-F`, `TS-SEC-1`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (worker privilege ceiling tests, idempotent keys, cron/CLI invocation guard). Propose commit (`feat(worker): ...`) and PR description.

## Stop and ask if
Host cron/CLI execution model differs from `SPEC-LOCK.md`, `FO-03` projection rules are missing, or a separate worker process/queue dependency seems needed.
