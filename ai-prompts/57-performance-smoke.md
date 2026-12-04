# 57 — Performance Smoke, Query Plans & Mobile Vitals · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `56-accessibility-and-responsive-checks.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S6`, `§S7`, `§S12`), `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/modules/**` DB queries & Next.js build output
**Gate:** none
**Human inputs needed:** Staging-like test DB & production Next.js build (`npm run build && npm run start`) for smoke measurement.
**Produces:** Query-plan (`EXPLAIN`) & N+1 audit script/tests, pilot-scale API load smoke + throttled mobile Web Vitals measurements recorded in `docs/engineering/TEST_EVIDENCE.md`, index/query fixes only if regressions found, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior performance engineer verifying FranchiseOS's query plans, API latencies, and mobile Web Vitals match pilot scale (`1 brand, 3 branches`) without premature over-engineering.

## Context
- `PRD.md` states: "Baseline workload is one brand/three branches, not an enterprise ERP. Availability, response-time and recovery SLAs are not sold at this price."
- `02-STANDARDS.md §S12` & `§S6` set internal engineering smoke targets (not client SLA guarantees):
  - Main DB queries (`listBrandBranches`, `listBranchSales`, `calculateRoyalty`, `listTransfers`, `listSops`, `listLeads`, `listAuditEntries`) verified via PostgreSQL `EXPLAIN` to confirm index usage and zero N+1 query loops.
  - Pilot-sized API smoke load test (1 brand, 3 branches, realistic pilot period rows): p95 < 500 ms.
  - Production build on throttled mobile profile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.

## Task
1. **Query-plan & N+1 inspection:** run PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` against representative synthetic pilot data (seeded with e.g. 1 brand, 3 branches, 12 sales periods, 100 transfers, 50 SOPs, 200 leads, 1,000 audit entries) for every hot query; assert query-count ceilings (`<= N` queries per request in integration checks) to catch N+1 loops (`§S6`).
2. **Pilot-sized API smoke:** run a lightweight Node/HTTP smoke script against local production build (`npm run build && npm run start`) simulating concurrent requests sized to 3 active branches (`FO-F1`–`FO-F4` reads & paginated lists) and record p50/p95/p99 latencies and error rates (target p95 < 500 ms, 0 unexpected 5xx).
3. **Throttled mobile Web Vitals check:** measure LCP, INP, and CLS on the production Next.js build under throttled mobile CPU/network (Lighthouse/Playwright performance trace) across key branch screens (`Branches`, `Sales/Royalty`, `Transfers/Leads`).
4. Apply minimal index/query/bundle fixes only if an N+1 loop, missing index, or Web Vital threshold fails, then record exact observed numbers in `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `14` indexes, `20`–`23` repository queries, and `38` client bundle imports.
2. **Plan:** reply in ≤6 bullets listing the exact SQL queries to `EXPLAIN`, N+1 assertions, pilot smoke endpoints, and Lighthouse/Web Vitals routes.
3. **Tests/Probes first:** create deterministic N+1 query-count test assertions and smoke runner scripts.
4. **Optimize minimally (only if needed):** add missing DB index (via forward migration) or trim client JS imports if thresholds fail.
5. **Verify:** re-run `EXPLAIN`, smoke script, Web Vitals, unit/integration suites, lint, typecheck, and `npm audit`.
6. **Self-review the diff:** verify zero caching layers/Redis/CDN complexity added beyond `SCOPE.md` pilot simplicity (`§S12`).

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S7`): never test against empty tables to fake fast `EXPLAIN` plans, never report unthrottled localhost desktop scores as mobile vitals without stating the exact profile used, and never market internal targets as contractual SLAs (`PRD.md`).
- Standards for this stage: `02-STANDARDS.md §S6` (indexes, pagination caps, zero N+1), `§S12` (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1, p95 < 500 ms, simplest mechanism).
- Do not build: Redis caching, read replicas, microservices, or enterprise load-test rigs (`SCOPE.md`).
- Protected files: never modify applied migrations (create a new forward migration if an index is missing); do not edit `docs/product/**`.

## Acceptance (done means)
- [ ] `EXPLAIN` verifies index usage on hot `(brandId, branchId)` queries and integration tests guard against N+1 queries
- [ ] Pilot-sized API load smoke achieves p95 < 500 ms with zero 5xx errors
- [ ] Production Next.js build meets throttled mobile targets (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1) or flags exact measurements
- [ ] Real measured results, commands, and environment profile recorded in `docs/engineering/TEST_EVIDENCE.md`
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`57-performance-smoke.md`)

## Failure budget
If an index change requires a breaking schema refactor or mobile LCP fails due to an irreducible dependency after 3 attempts, stop and report exact measurements.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands + `EXPLAIN` / p95 / Web Vitals tables, (3) case IDs/checks evidenced, (4) new dependencies (`none`), (5) assumptions (clarifying no contractual SLA is implied), (6) open questions, (7) human review focus (any added migration/index, bundle trim). Propose commit (`perf(smoke): ...`) and PR description.

## Stop and ask if
A migration is needed to add a missing index, enterprise load scale beyond 1 brand / 3 branches is requested, or measurements miss targets without a simple fix.
