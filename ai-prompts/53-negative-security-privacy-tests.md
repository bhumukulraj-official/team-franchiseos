# 53 — Adversarial Security & Privacy Tests (Fresh Context) · FranchiseOS

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat: YES (required — write from docs, independent of implementation)**
**Run after:** `52-e2e-acceptance.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`, `§S7`), `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** API route map & DB test harness only (do **not** copy expectations from feature source files!)
**Gate:** `FO-01`, `FO-02`, `FO-06`
**Human inputs needed:** Human security review of every test case produced in this chat (`02-STANDARDS.md §S2`).
**Produces:** Standalone negative security & privacy test suite (`FO-F1-F`..`FO-F4-F`, `TS-WF-2`, `TS-SEC-1`, `TS-SEC-2`), explicit human-review list, update `ai-prompts/_state/PROGRESS.md`

## Role
You are an independent application security engineer testing FranchiseOS adversarially from the specification docs alone, assuming implementation shortcuts might exist.

## Context
- `02-STANDARDS.md §S2` mandates that security-critical tests are **written from the docs in a fresh chat independent of the implementation** and **human-reviewed**.
- `PILOT_SPEC.md`, `TESTING_STRATEGY.md`, and `02-STANDARDS.md §S1`/`§S3` require proving:
  1. **Role & scope denial (`TS-WF-2`, `TS-SEC-1`):** every role (`anonymous`, `worker`, `branch_staff`, `branch_manager`) tested against every forbidden endpoint/Server Action (`brand_admin` actions, other branch IDs via direct object ID tampering / IDOR, second-brand IDs / cross-tenant tampering, self-approval of sales/rates, worker `settled` attempt, self-elevation to `brand_admin`).
  2. **Hidden fields & log redaction (`TS-SEC-2`):** JSON/HTML payloads never leak `passwordHash`, `SESSION_SECRET`, ungranted SOP `fileKey`s, or other branches' sales/leads; stdout structured logs contain zero `Lead.contact`, passwords, cookies, sales amounts, or SOP contents.
  3. **Input, CSRF, rate limit & V5 file attacks:** malformed Zod boundaries, oversized bodies, SQL-injection strings, missing/invalid CSRF tokens, revoked session reuse, brute-force login throttling, SOP path traversal (`dot-dot` parent-directory segments), MIME-spoofed executable `.pdf` upload, and unauthenticated SOP fetch.
  4. **DPDP privacy checks (`TS-SEC-2`):** withdrawn-consent lead blocks processing; erased `Lead.contact` is absent from API responses and sanitized exports.

## Task
1. Derive a complete negative test matrix straight from `PILOT_SPEC.md` §2, `TESTING_STRATEGY.md`, and `02-STANDARDS.md §S1, §S3` before reading feature implementations (inspect only route paths/signatures as needed to invoke them).
2. Implement adversarial integration tests in `tests/security/` against real Next.js routes + real test PostgreSQL, capturing stdout logs during tests to assert redaction programmatically.
3. Run the suite. **If any test fails because the app is vulnerable or leaks data, DO NOT weaken the test** — record the security failure clearly for `90-bugfix.md` and human triage.

## Process
1. **Explore (docs first):** read `PILOT_SPEC.md`, `TESTING_STRATEGY.md`, `SPEC-LOCK.md`, and `02-STANDARDS.md §S1, §S3`; list routes/endpoints only to know URLs/inputs.
2. **Plan:** reply in ≤6 bullets detailing the adversarial matrix (roles × endpoints, IDOR, cross-brand, V5 uploads, log/field leaks).
3. **Tests first:** write the full negative test suite strictly from spec expectations.
4. **Execute:** run security tests against real test PostgreSQL and Next.js handlers.
5. **Verify:** report every pass and every exposed vulnerability honestly; run lint, typecheck, and `npm audit`.
6. **Self-review the diff:** confirm zero skipped/weakened security assertions and flag the suite for mandatory human review (`§S2`).

## Constraints
- Follow `01-AGENT-RULES.md`. Anti-cheating rule (`§S2`, `§S7`): NEVER read feature internals to "fit" the test to buggy code, NEVER loosen a failing security assertion, and NEVER add `.skip` to bypass a real vulnerability.
- Standards for this stage: `02-STANDARDS.md §S1` (ASVS V2, V4, V5, V6, V7, V8, V14, V16), `§S2` (fresh-chat independent security tests), `§S3` (PII absence in logs/exports/post-erasure).
- Do not build: product fixes inside this prompt unless explicitly authorized (log findings for `90-bugfix.md` so security tests remain independent), external pentest/DDoS tooling (`SCOPE.md`).
- Protected files: do not modify existing feature tests or `docs/**`.

## Acceptance (done means)
- [ ] Matrix tests every role (`anonymous`, `worker`, `branch_staff`, `branch_manager`) against every forbidden write/read and direct cross-branch/cross-brand ID (`FO-F1-F`..`FO-F4-F`, `TS-WF-2`, `TS-SEC-1`)
- [ ] Automated log-capture assertions prove zero secrets, cookies, `Lead.contact`, or raw sales figures appear in logs (`TS-SEC-2`)
- [ ] CSRF, rate limiting, revoked sessions, SOP traversal/MIME spoofing, hidden-field absence, and post-erasure PII absence are tested
- [ ] All tests reviewed & either green OR real security defects documented cleanly without weakening tests
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`53-negative-security-privacy-tests.md`, `TS-SEC-1`, `TS-SEC-2`)

## Failure budget
If setting up log capture or route invocation fails after 3 attempts, stop and report exact setup error. If security tests expose app vulnerabilities, stop immediately and hand off findings for remediation.

## Output contract
Finish with a verification report: (1) security test files added, (2) exact commands & pass/fail matrix results, (3) case IDs covered (`FO-F1-F`..`FO-F4-F`, `TS-WF-2`, `TS-SEC-1`, `TS-SEC-2`), (4) new dependencies (`none`), (5) assumptions, (6) vulnerabilities discovered (if any), (7) **human review focus** (completeness of role × action matrix against `PILOT_SPEC.md` §2). Propose commit (`test(security): ...`) and PR description.

## Stop and ask if
Any route signature contradicts `PILOT_SPEC.md`, or a security test fails (meaning an actual vulnerability was found and needs remediation before proceeding).
