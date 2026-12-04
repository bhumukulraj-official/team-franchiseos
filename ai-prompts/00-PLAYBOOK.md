# FranchiseOS Build Playbook

**Product:** FranchiseOS (`team-franchiseos`) — a ₹35,000 bounded pilot MVP for a Food/Beverage franchise brand owner (1 brand, max 3 active branches). Replaces spreadsheet sales tracking, chat-based stock transfers, scattered SOPs, and ad-hoc lead routing with branch-scoped operations and an auditable manual-sales royalty trail. Excludes ERP, automated bank settlement, tax consolidation, and unlimited branches (`docs/product/SCOPE.md`).
**Stack:** TypeScript / Next.js full-stack modular monolith, PostgreSQL (ORM/auth/SOP storage pinned in `10`/`12`), single host deployment (`docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`).
**Milestones:** **M1** (scope feasibility: F1 inputs, sample data, permissions, owner approves scope & fixtures) · **M2** (reviewable pilot: F1–F4 + failure handling on staging) · **M3** (handover: acceptance tests, repo/export, deployment & restore evidence, named signatory sign-off).

---

## 1. Ordered Run List

**Rule:** Run strictly in numeric order. Note explicitly that **`16-cross-cutting-foundations.md` must run before `20-feature-F1.md` and every `20+` feature prompt** so shared error handling, logger redaction, request IDs, idempotency, and optimistic locking exist before F1 sets the codebase pattern.

| Order | Prompt | Mode | Fresh chat | Attach (`+ @`) | Expected artifact | Human checkpoint |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Plan only | yes | `docs/**`, `02-STANDARDS.md` | `ai-prompts/_state/SPEC-LOCK.md` | Answer `FO-01`–`FO-08` or approve labelled assumptions |
| 2 | `11-plan.md` | Plan then wait | no | `SPEC-LOCK.md`, `ARCHITECTURE.md`, `adr/*` | `ai-prompts/_state/PLAN.md` | Approve vertical slices & dependency list before `12` |
| 3 | `12-scaffold.md` | Agent | no | `PLAN.md`, `01-AGENT-RULES.md`, `DEPLOYMENT.md` | Next.js TS repo, tooling, `.env.example`, `.cursorignore`, README | Verify pinned stable/LTS versions & run commands |
| 4 | `13-ci-guardrails.md` | Agent | no | `01-AGENT-RULES.md`, `02-STANDARDS.md §S2,§S8` | CI workflow (SHA-pinned), CODEOWNERS, PR template, hook/scans | Configure GitHub/host branch protection & required reviewers |
| 5 | `14-data-model.md` | Agent | no | `SPEC-LOCK.md`, `ADR-002`, `ARCHITECTURE.md` | Schema, reversible migrations, constraints, indexes, synthetic seed | Review DB unique/FK/check constraints & `FO-05` stock table |
| 6 | `15-auth-permissions.md` | Agent | no | `SPEC-LOCK.md`, `ADR-003`, `PILOT_SPEC.md`, `02 §S1` | Auth, secure sessions, CSRF, rate limits, brand/branch guards + tests | Review denial tests for every role & cross-tenant/branch check |
| 7 | `16-cross-cutting-foundations.md` | Agent | no | `PLAN.md`, `02-STANDARDS.md §S1,§S5,§S6` | Env schema, redacted logger, request ID, error envelope, health, idempotency & version helpers | Confirm `/api/health` readiness & zero-PII log format before `20` |
| 8 | `20-feature-F1.md` | Agent | no | `PILOT_SPEC.md §F1`, `TESTING_STRATEGY.md`, `02 §S1,§S6` | **Golden example:** Brand (max 1) & Branches (max 3) + tests | Review F1 code carefully; later features imitate this pattern |
| 9 | `21-feature-F2.md` | Agent | yes | `PILOT_SPEC.md §F2`, `20` anchor, `SPEC-LOCK.md` | Branch `Membership` UI/API/domain, no self-elevation + tests | Verify `FO-F2-P` / `FO-F2-F` pass & no privilege escalation |
| 10 | `22-feature-F3.md` | Agent | yes | `PILOT_SPEC.md §F3`, `ADR-004`, `20` anchor, `SPEC-LOCK.md` | Sales periods/lines, approvals, versioned royalty calc, manual settlement | Hand-check royalty maths (`TS-WF-3`); verify worker cannot settle |
| 11 | `23-feature-F4.md` | Agent | yes | `PILOT_SPEC.md §F4`, `ADR-004`, `20` anchor, `SPEC-LOCK.md` | Stock transfers (sub-step 1), SOP metadata/access (2), Leads (3) | Verify each sub-step green; check `FO-05`/`FO-06` invariants |
| 12 | `33-files-and-storage.md` | Agent | no | `DEPLOYMENT.md`, `PILOT_SPEC.md §F4`, `02 §S1,§S3` | Private SOP storage, magic-byte/size validation, signed/auth downloads, sanitized exports | Confirm SOP files unreachable anonymously & traversal blocked |
| 13 | `35-background-work.md` | Agent | no | `PILOT_SPEC.md §2`, `ARCHITECTURE.md`, `02 §S5` | Scoped worker/job for royalty projections, reminders & retention | Confirm worker cannot approve sales/rates or mark `settled` |
| 14 | `38-ui-states-and-a11y.md` | Agent | no | `PRD.md`, `02-STANDARDS.md §S4` | Empty/loading/error/denied states, keyboard nav, mobile branch UI | Spot-check branch screens at 320 px & keyboard-only flow |
| 15 | `39-privacy-consent-retention.md` | Agent | no | `HANDOVER.md`, `DEPLOYMENT.md`, `02 §S3` | Lead/user notice, consent record, withdrawal, erasure/correction, retention job | Approve retention schedule (`FO-07`); send notice text to counsel |
| 16 | `50-unit-test-gap-pass.md` | Agent | no | `TESTING_STRATEGY.md`, `02 §S7` | Pure unit & state-machine transition/royalty branch tests | Review coverage gaps; verify no mocked domain logic |
| 17 | `51-integration-tests.md` | Agent | no | `TESTING_STRATEGY.md`, `02 §S7` | Real PostgreSQL route/service integration tests | Verify real DB constraints & transaction rollback on errors |
| 18 | `52-e2e-acceptance.md` | Agent | no | `TESTING_STRATEGY.md`, `SPEC-LOCK.md` | Critical-journey E2E suite mapped to `FO-F1-P`..`FO-F4-P` | Confirm E2E tests use synthetic data & real browser flows |
| 19 | `53-negative-security-privacy-tests.md` | Agent | **yes** | `PILOT_SPEC.md`, `TESTING_STRATEGY.md`, `02 §S1,§S3` | Adversarial role, cross-tenant/branch, log redaction & SOP access tests | **Human security review** of test matrix written from docs alone |
| 20 | `54-concurrency-idempotency-resilience.md` | Agent | no | `ADR-004`, `TESTING_STRATEGY.md`, `02 §S6` | Stale-version 409, double-submit idempotency & deterministic clock tests | Confirm `TS-WF-4` races leave prior balances/leads intact |
| 21 | `55-test-evidence-register.md` | Agent | no | `TESTING_STRATEGY.md`, `02 §S7` | Executed suite + `docs/engineering/TEST_EVIDENCE.md` (with hand-checks) | Inspect real command outputs; confirm no `NOT RUN` marked pass |
| 22 | `56-accessibility-and-responsive-checks.md` | Agent | no | `PRD.md`, `02-STANDARDS.md §S4` | axe-core audit on all screens + manual keyboard & 320 px/200% zoom log | Verify recorded a11y evidence & zero critical violations |
| 23 | `57-performance-smoke.md` | Agent | no | `PRD.md`, `02-STANDARDS.md §S12` | `EXPLAIN` plans, N+1 check, 3-branch load smoke & mobile Web Vitals | Confirm queries use brand/branch indexes & pilot targets met |
| 24 | `60-self-review-and-human-pass.md` | Plan then Agent | no | `01-AGENT-RULES.md`, `02-STANDARDS.md §S2,§S9` | Cleaned diff, dead-code/comment trim, invisible-char & protected-file check | Human diff review across every modified file |
| 25 | `61-security-review.md` | Read-only review | no | `ARCHITECTURE.md`, `02-STANDARDS.md §S1` | Threat & ASVS 5.0 L1/L2 findings report with file:line citations | Triage findings; fix any critical/high before M2/M3 |
| 26 | `62-independent-review.md` | Read-only review | **yes** | `docs/**`, `01-AGENT-RULES.md`, `02-STANDARDS.md` | Independent severity-ranked findings report (no edits) | Decide which findings require `90-bugfix.md` before Ship |
| 27 | `63-supply-chain-and-license-audit.md` | Plan then Agent | no | `02-STANDARDS.md §S2`, `HANDOVER.md` | Package age/audit/license inventory & lockfile/CI-SHA verification | Reject any license incompatible with client IP transfer (`FO-08`) |
| 28 | `70-deployment-staging.md` | Agent | no | `DEPLOYMENT.md`, `02-STANDARDS.md §S5` | Staging deploy run, migrations, F1–F4 smoke & rollback verification | Supply staging credentials manually; **never expose prod creds** |
| 29 | `71-backup-restore-runbook.md` | Agent | no | `DEPLOYMENT.md`, `02-STANDARDS.md §S3,§S5` | Isolated backup/restore drill evidence & DPDP Rule 7 incident runbook | Verify restore evidence & confirm backup owner (`FO-07`) |
| 30 | `72-handover-docs.md` | Agent | no | `HANDOVER.md`, `02-STANDARDS.md §S3,§S13` | `CHANGELOG.md` + as-built handover pack (architecture, data inventory, secrets rotation) | Review known limitations & verify zero fabricated claims |
| 31 | `73-release-gate-audit.md` | Read-only review | **yes** | `SCOPE.md`, `TESTING_STRATEGY.md`, `HANDOVER.md`, `internal-files/delivery.md` | Pass/fail M1–M3 gate audit + proposed updates (not applied) to handover/delivery | Signatory approves M3; human applies `delivery.md` / seed updates |
| Util | `90-bugfix.md` / `91-change-request.md` / `92-resume-context.md` / `93-dependency-update.md` | As labelled | yes/no | `_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md` | Minimal bugfix / scope ruling / context resume / single-pkg update | Approve any change request before widening scope |

---

## 2. Acceptance Case Traceability Table

`FO-F1-P`..`FO-F4-F` are the exact case IDs from `docs/engineering/TESTING_STRATEGY.md`. `TS-WF-*`, `TS-SEC-*`, and `TS-OPS-1` track the mandatory bulleted verification checks in `docs/engineering/TESTING_STRATEGY.md` so none are omitted.

| Case ID | Source (`TESTING_STRATEGY.md`) | Owning prompt(s) | Test level(s) |
|---|---|---|---|
| `FO-F1-P` | Feature table: Brand + up to 3 branches pass | `20-feature-F1.md`, `51`, `52` | Unit, Integration, E2E |
| `FO-F1-F` | Feature table: 4th branch / dup code / unauthorized / cross-tenant fail | `20-feature-F1.md`, `51`, `53` | Unit, Integration, Security |
| `FO-F2-P` | Feature table: Assign manager/staff to branch pass | `21-feature-F2.md`, `51`, `52` | Unit, Integration, E2E |
| `FO-F2-F` | Feature table: Invalid role/dup membership / self-elevation / cross-branch fail | `21-feature-F2.md`, `51`, `53` | Unit, Integration, Security |
| `FO-F3-P` | Feature table: Approved sales -> royalty matches rate/formula/rounding/version | `22-feature-F3.md`, `51`, `52`, `55` | Unit, Integration, E2E, Hand-check |
| `FO-F3-F` | Feature table: Invalid/stale approval, self-approve, worker settle, edit re-approval | `22-feature-F3.md`, `51`, `53`, `54` | Unit, Integration, Security, Concurrency |
| `FO-F4-P` | Feature table: Transfer lifecycle, authorized SOP publish/read, in-scope lead assign | `23-feature-F4.md`, `33`, `51`, `52` | Unit, Integration, E2E |
| `FO-F4-F` | Feature table: Invalid qty/transition/file/assignee, unauthorized SOP/lead/transfer, no silent stock adj | `23-feature-F4.md`, `33`, `51`, `53`, `54` | Unit, Integration, Security, Concurrency |
| `TS-WF-1` | Workflow checks: all `PILOT_SPEC.md` transitions, returns/re-approval, manual settlement, transfer discrepancy/cancel, lead reassign | `22`, `23`, `50`, `51` | Unit (state machine), Integration |
| `TS-WF-2` | Workflow checks: brand admin vs manager/staff on every entity & direct ID across branches/tenants | `15`, `20`–`23`, `51`, `53` | Integration, Security |
| `TS-WF-3` | Workflow checks: royalty hand-calculation with returns/rounding, approved-only inclusion, versioned edits | `22`, `50`, `51`, `55` | Unit, Integration, Evidence register |
| `TS-WF-4` | Workflow checks: concurrent transfer dispatch/receipt & lead assignment; stale versions fail safely | `23`, `54` | Integration, Concurrency |
| `TS-SEC-1` | Security checks: branch scope, no self-approval/user-mgmt, worker cannot approve/settle, anon denied | `15`, `21`, `22`, `53` | Integration, Security (fresh chat) |
| `TS-SEC-2` | Security checks: private authorized SOPs, no excess PII/sales data in logs/exports, retention verified | `23`, `33`, `39`, `53` | Integration, Security (fresh chat) |
| `TS-OPS-1` | Ops checks: staging smoke, backup restore drill & 1 representative brand/3-branch flow before M3 | `52`, `55`, `70`, `71`, `73` | E2E, Staging smoke, Restore drill |

---

## 3. Open-Decision Register

Run `10-discovery-spec-lock.md` **first**. The client owner / studio lead must confirm each gate (or explicitly approve the conservative assumption recorded in `_state/SPEC-LOCK.md`) before any gated prompt starts implementation.

| ID | Undecided topic | Owner | Gate / Prompt(s) blocked |
|---|---|---|---|
| `FO-01` | Tenant-isolation model (`TENANT_ISOLATION_MODE`) & brand/branch/user provisioning | Client brand owner + Studio lead | M1; `14`, `15`, `20-feature-F1.md`, `21-feature-F2.md` |
| `FO-02` | Role matrix (`brand_admin`, `branch_manager`, `branch_staff`) exact per-action rights | Client brand owner | M1; `15`, `20`–`23` |
| `FO-03` | Royalty formula, rates, period cadence, returns/adjustments, rounding & approval rules | Client brand owner + accountant | M1; `14`, `22-feature-F3.md`, `35` |
| `FO-04` | Manual settlement reference/status format & authorized recorder | Client brand owner | M2; `22-feature-F3.md` |
| `FO-05` | Stock source of truth, reservation vs deduction timing, receipt discrepancy & cancellation | Client brand owner | M2; `14`, `23-feature-F4.md` |
| `FO-06` | SOP allowed types/size/storage/versioning/access & lead assignment/status rules | Client brand owner | M2; `14`, `23-feature-F4.md`, `33` |
| `FO-07` | Representative fixtures, named acceptance signatory & retention/deletion schedule | Client owner | M2/M3; `14`/`39` retention, `52`, `55`, `71`, `73` |
| `FO-08` | Tax treatment, revisions, warranty/support/cancellation & IP transfer terms | Studio lead + Client owner | Quote/contract; `10`, `63`, `72`, `73` (human gate) |

---

## 4. Human-Only Tasks

- Supply hosting (Next.js + HTTPS), PostgreSQL database, private SOP storage (`SOP_BUCKET` or server volume), and direct billing accounts.
- Close `FO-01`–`FO-08`, provide synthetic/representative pilot fixtures (`FO-07`), and name the acceptance signatory.
- Supply staging credentials manually outside agent chats; **generate and rotate production secrets independently** (never paste production secrets or live customer/sales/lead data into any agent session).
- Enable repository branch protection, required status checks, and CODEOWNERS human reviewers after `13-ci-guardrails.md`.
- Review every diff (especially `14`, `15`, `22`, `23`, `33`, `39`, `53`, `61`, `63`) and record human approvals at M1, M2, and M3.
- Engage legal/tax counsel for DPDP Act/Rules applicability, retention/breach obligations, GST treatment, and franchise commercial terms.

---

## 5. Operating the Agent Safely & Working Rules

- **Sandbox & boundaries:** Run coding agents inside a sandbox or dev container. Never allow auto-accept on destructive shell commands (`rm -rf`, DB drops, force-push, `curl | sh`). Keep `.env*` and private keys excluded via `.cursorignore` (`.gitignore` alone is insufficient).
- **Zero live data:** Use strictly synthetic brand, branch, sales, stock, SOP, and lead fixtures until M3 client approval.
- **Review discipline:** Read every changed file in each stage's diff before committing. Record AI tool and model in the PR description (`02-STANDARDS.md §S2`). Never permit AI mentions in source code or code comments.
- **Chat cadence:** Use **Plan Mode** for `10`, `11`, `60`, `61`, `62`, `73`, and `91`. Use a **fresh chat** for `21`, `22`, `23`, `53` (independent security tests from docs), `62` (independent read-only review), and `73`. Commit after every green stage. If an agent drifts or cheats on tests, revert the working tree and refine the prompt rather than patching in follow-up turns.

---

## 6. Skipped Prompts

| Prompt | Reason skipped |
|---|---|
| `30-integration-<provider>.md` | `docs/operations/DEPLOYMENT.md` §"Provider-specific readiness" states there is no live outside provider; zero `INTEGRATION_CONTRACT*.md` files exist. |
| `32-payments.md` | Automated bank settlement and payment gateways are excluded (`SCOPE.md`, `PILOT_SPEC.md`). Royalty settlement is a manual reference record (`FO-04`). |
| `34-llm-features.md` | No LLM or AI feature exists in `PILOT_SPEC.md`, `PRD.md`, or `SCOPE.md`. |
| `36-realtime-or-live-updates.md` | `ADR-004-workflows.md` specifies synchronous transactional workflows; no live boards, WebSockets, or SSE are required. |

---

## 7. Known Doc Gaps & Standards Conflicts

1. **Auth library & credentials unspecified (`ADR-003` vs `02-STANDARDS.md §S1`):** `ADR-003` mandates "one maintained authentication mechanism" without naming library or credential strategy; resolved by locking choices in `10`/`11` and applying `§S1` (Argon2id/bcrypt, `HttpOnly`/`Secure`/`SameSite` cookies, session rotation, CSRF, login rate limits).
2. **ORM & SOP storage left "proposed" (`DEPLOYMENT.md`):** Proposes Prisma and `SOP_STORAGE_DIR` vs `SOP_BUCKET`; locked in `10` (`FO-06`) and `12`.
3. **`Branch.address` inconsistency:** Included in `PILOT_SPEC.md` §F1 input, omitted from `ARCHITECTURE.md` field list; confirmed in `10` (`FO-01`) and `14`.
4. **Single-brand pilot vs cross-tenant denial tests:** `SCOPE.md` limits pilot to 1 brand (`BRAND_LIMIT=1`), while `TESTING_STRATEGY.md` requires cross-tenant denial tests; resolved by enforcing `brandId` scoping everywhere and testing cross-tenant denial with a second synthetic brand fixture without adding multi-brand SaaS UI.
5. **Stock balance source missing from `ARCHITECTURE.md`:** `PILOT_SPEC.md` §F4 requires stock availability checks (`FO-05`), yet `ARCHITECTURE.md` only lists `StockTransfer` and `TransferItem`; `FO-05` in `10` must confirm the branch stock ledger entity before `14` & `23`.
6. **SalesPeriod uniqueness vs post-approval re-versioning (`ADR-002` vs `PILOT_SPEC.md`):** `ADR-002` says one sales period per branch/period while `PILOT_SPEC.md` says post-approval edits create a new version; resolved in `10` (`FO-03`) & `14`.
7. **`Worker/service` vs modular monolith (`PILOT_SPEC.md` vs `ADR-001`):** `Worker/service` computes projections/reminders while `ADR-001` specifies one Next.js deployment; resolved via `§S12` (in-repo scheduled job/script using the same DB, strictly blocked from approving/settling).
8. **DPDP Rule 3/Rule 7 technical hooks missing from docs (`02-STANDARDS.md §S3`):** Docs cover retention and private SOPs but omit user/lead notice, consent records, erasure workflows, and 72-hour Data Protection Board reporting steps; `§S3` takes precedence for technical hooks in `39` & `71` without claiming legal compliance.
9. **Performance/a11y/API conventions (`§S4, §S6, §S12` vs `PRD.md`):** `PRD.md` sells no SLA; `§S4`/`§S6`/`§S12` add engineering targets (WCAG 2.2 AA, unified error envelope, idempotency keys, LCP/INP/CLS/p95 smoke baselines) without creating contractual SLA warranties.
10. **F1/F2 input overlap (`PILOT_SPEC.md` §F1):** F1 mentions branch-user assignment alongside F2; prompts scope `20-feature-F1.md` to Brand/Branches and `21-feature-F2.md` to Memberships.

---

## 8. Items for Client Legal / Compliance Review

- Applicability and commencement timeline of the **India DPDP Act 2023 & DPDP Rules 2025** (stated in standards sources as 13 May 2027) for brand staff identities and `Lead.contact` records.
- Plain-language privacy notice wording, consent-withdrawal mechanics, retention/deletion periods (`FO-07`), and processor terms with the client's hosting/storage provider.
- Operational readiness and legal obligation for DPDP Rule 7 **72-hour breach reporting** to affected individuals and the Data Protection Board.
- Commercial terms (`FO-08`): GST/tax-inclusive vs exclusive pricing on ₹35,000, revision limits, warranty/support boundaries, IP/license assignment, and franchise-royalty accounting accuracy disclaimers.
