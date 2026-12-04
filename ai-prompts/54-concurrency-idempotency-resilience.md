# 54 — Concurrency, Idempotency & Resilience Tests · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `53-negative-security-privacy-tests.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S5`, `§S6`, `§S7`), `docs/architecture/adr/ADR-004-workflows.md`, `docs/product/PILOT_SPEC.md` (`§State and action rules`), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** `src/lib/workflows/` and integration harness from `51`
**Gate:** `FO-03`, `FO-05`
**Human inputs needed:** Disposable test PostgreSQL DB.
**Produces:** Concurrency race, idempotency replay, and error-resilience integration tests (`FO-F3-F`, `FO-F4-F`, `TS-WF-4`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior distributed-systems/database engineer proving FranchiseOS never double-deducts stock, silently overwrites workflows, or shows false success under concurrent load or transient failure.

## Context
- `ADR-004-workflows.md` requires PostgreSQL transactions and `version` guards on transfer request/dispatch/receipt, sales approval/re-approval, and lead assignment/status.
- `TESTING_STRATEGY.md` (`TS-WF-4`, `FO-F3-F`, `FO-F4-F`): "Test concurrent transfer dispatch/receipt and lead assignment; stale versions cannot overwrite silently." Also `SCOPE.md`: "Stock transfers must not double-count balances."
- `02-STANDARDS.md §S6` & `§S7`: deterministic injected `Clock` & `IdGenerator`, `Idempotency-Key` replay safety on create/submit/approve/settle/dispatch/receive/assign mutations, `409 Conflict` on stale `version`, and zero `sleep` waits.

## Task
1. **Concurrent race tests (real PostgreSQL `Promise.all` against distinct connections):**
   - Two simultaneous `dispatchStockTransfer` calls with the same `version` (or competing stock reservations draining available branch balance): exactly **one** succeeds, the other gets `409 Conflict` / insufficient stock, and stock balance equals exact net deduction (never negative/double-deducted).
   - Two simultaneous `receiveStockTransfer` calls and simultaneous `assignLead` / `updateLeadStatus` calls with same `version`: one succeeds, one receives `409`, `LeadEvent` has one transition without duplicating the lead (`TS-WF-4`).
   - Concurrent `editSalesLine` vs `approveSalesPeriod` (stale `version` returns `409`; post-approval edit creates new version requiring re-approval, `FO-F3-F`).
2. **Idempotency replay tests:** double-submitted requests with identical `Idempotency-Key` (create branch, submit sales, record manual settlement, dispatch transfer, assign lead) return consistent replay result without duplicating rows or double-deducting stock; reusing same key with mismatched payload fails cleanly (`409`/`422`).
3. **Failure resilience & determinism tests:** inject storage/DB failure mid-operation and confirm prior DB state remains unchanged and visible error returned (never false success, `§S5`); run time-sensitive projection/retention tests under injected frozen/advancing `Clock`.

## Process
1. **Explore (read-only):** inspect `16` idempotency/version helpers, `22` royalty transactions, and `23` transfer/lead transactions.
2. **Plan:** reply in ≤6 bullets specifying race conditions, idempotency replay matrix, failure injection points, and DB assertion checks.
3. **Tests first:** write concurrent `Promise.all` and replay specs directly from `ADR-004` and `TS-WF-4`.
4. **Implement:** add deterministic race/idempotency/resilience tests (fixing real race bugs only if discovered, or logging via `90-bugfix.md`).
5. **Verify:** run concurrency suite repeatedly (e.g. 5× loop) plus unit/integration suites, lint, typecheck, and `npm audit`.
6. **Self-review the diff:** confirm zero `sleep`/timers, zero weakened `409` assertions, and clean DB pool cleanup.

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): never serialize concurrent test promises artificially to mask races, never use `sleep`, and never accept `500` where `409` is required.
- Standards for this stage: `02-STANDARDS.md §S5` (fail closed, no false success), `§S6` (idempotency keys, `version` 409, TXs), `§S7` (injected `Clock` & `IdGenerator`, zero `sleep`).
- Do not build: distributed locks/Redis (`SCOPE.md` single PostgreSQL DB), chaos-monkey infra, or enterprise throughput benchmarks (`57`).
- Protected files: do not weaken existing tests or edit `docs/**`.

## Acceptance (done means)
- [ ] Concurrent transfer dispatch/receipt, lead assignment, and sales edit/approve races produce exactly 1 winner and 1 `409` loser with intact stock/royalty/lead balances (`TS-WF-4`)
- [ ] `Idempotency-Key` prevents duplicate creation, double stock deduction, and duplicate settlements on double-submit
- [ ] Injected storage/DB error mid-workflow rolls back cleanly and never returns 2xx false success
- [ ] 5 consecutive suite runs pass deterministically with zero `sleep` waits
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`54-concurrency-idempotency-resilience.md`, `TS-WF-4`)

## Failure budget
If PostgreSQL row-level locking (`SELECT ... FOR UPDATE` / conditional `UPDATE ... WHERE version = $1`) exposes an unresolvable deadlock or race after 3 attempts, stop and report exact SQL trace.

## Output contract
Finish with a verification report: (1) concurrency/idempotency test files added, (2) exact commands & multi-run output, (3) case IDs covered (`FO-F3-F`, `FO-F4-F`, `TS-WF-4`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (stock double-deduction prevention, `409` semantics, idempotency mismatch handling). Propose commit (`test(concurrency): ...`) and PR description.

## Stop and ask if
Real race conditions surface in `22` or `23` requiring domain changes beyond test additions, or test DB pool limits block concurrent connections.
