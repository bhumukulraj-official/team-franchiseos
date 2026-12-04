# 15 — Authentication, Sessions & Tenant/Branch Permissions · FranchiseOS

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `14-data-model.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S4`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2`), `docs/architecture/adr/ADR-003-auth.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** `ai-prompts/_state/PLAN.md`
**Gate:** `FO-01` (tenant-isolation model & provisioning), `FO-02` (role matrix for `brand_admin`, `branch_manager`, `branch_staff`)
**Human inputs needed:** Closed/approved `FO-01` and `FO-02` decisions in `SPEC-LOCK.md`.
**Produces:** Auth module, session handling, CSRF guard, login rate limiter, role + brand/branch scope middleware/guards, auth UI/login route (paste/password-manager friendly), role denial test suite (`TS-WF-2`, `TS-SEC-1`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior security-focused full-stack engineer implementing fail-closed authentication, session management, and brand/branch authorization for FranchiseOS.

## Context
- `ADR-003-auth.md` requires one maintained auth mechanism with secure sessions and brand-tenant-scoped authorization; every query checks brand and branch scope, not role alone.
- Roles (`PILOT_SPEC.md` §2): `brand_admin` (all branches, approvals, settlements, SOP publish, lead assign), `branch_manager` (own-branch sales/transfers/leads; cannot approve own sales/royalty or access other branches), `branch_staff` (own-branch drafts, assigned leads/transfer tasks; cannot approve/manage users/view other branches), `worker` (projections/reminders only; cannot approve/settle/override permissions), `anonymous` (all access denied).
- `02-STANDARDS.md §S1` (ASVS V6, V7, V8) requires Argon2id (or bcrypt) password hashing, `HttpOnly`/`Secure`/`SameSite` cookies, session rotation on login, server-side logout invalidation, CSRF protection on cookie-authenticated mutations, and login rate limiting. `§S4` forbids auth cognitive puzzles and requires paste/password-manager support.

## Task
1. Implement credential verification (Argon2id/bcrypt) and maintained session lifecycle (opaque CSPRNG session token stored server-side/DB-backed with expiry, session rotation at login, explicit server-side logout revocation).
2. Implement login/logout endpoints and an accessible login screen (`§S4`: semantic form, paste allowed, no cognitive tests) with per-IP/account login rate limiting.
3. Implement CSRF verification for all cookie-authenticated state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`, Server Actions).
4. Implement reusable server-side authorization guards (`requireSession`, `requireBrandScope`, `requireBranchScope`, `requireRole`, `forbidSelfApproval`) enforcing `FO-01`/`FO-02` and emitting `AuditEntry` + redacted security logs on denied attempts.
5. Write tests covering every role (`brand_admin`, `branch_manager`, `branch_staff`, `worker`, `anonymous`) against allowed vs forbidden scopes, cross-brand access, cross-branch access, CSRF rejection, expired/revoked sessions, and login rate limiting (`TS-WF-2`, `TS-SEC-1`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`FO-01`, `FO-02`), `ADR-003-auth.md`, `14-data-model.md` user/membership tables.
2. **Plan:** reply in ≤6 bullets specifying auth library, session table/cookie mechanics, CSRF design, and role-guard matrix.
3. **Tests first:** write denial-first auth & RBAC tests directly from `PILOT_SPEC.md` §2 and `TESTING_STRATEGY.md` (`TS-WF-2`, `TS-SEC-1`); verify they fail before implementation.
4. **Implement:** build auth, session rotation, CSRF, rate limiter, login UI, and scope guards.
5. **Verify:** run format, lint, typecheck, unit/integration auth tests, and `npm audit`.
6. **Self-review the diff:** confirm zero hardcoded secrets, zero password/session-token logs, and deny-by-default on every guard.

## Constraints
- Follow `01-AGENT-RULES.md`. Rely solely on server-side checks; never trust client-supplied `brandId`, `branchId`, or `role`.
- Standards for this stage: `02-STANDARDS.md §S1` (ASVS V6/V7/V8: Argon2id/bcrypt, cookies, session rotation, CSRF, rate limit, deny-by-default), `§S2` (security tests reviewed by human), `§S4` (auth allows paste & password managers).
- Do not build: user-invite/assignment CRUD UI (`21-feature-F2.md`), public self-signup (`SCOPE.md` excludes public portals), or multi-brand switching UI.
- Protected files: do not touch existing tests from `14` except adding new auth tests; do not touch `docs/**`.

## Acceptance (done means)
- [ ] Passwords hashed with Argon2id (or bcrypt); session ID rotates on login; logout invalidates session server-side
- [ ] Cookies set `HttpOnly`, `Secure` (prod/staging), `SameSite`; CSRF blocks cross-origin cookie mutations; login endpoint rate-limited
- [ ] Denial tests pass for `anonymous`, cross-brand, cross-branch (`branch_manager`/`branch_staff`), self-approval attempts, and `worker` privilege boundaries (`TS-WF-2`, `TS-SEC-1`)
- [ ] Denied attempts record structured security log entries (no PII/secrets) and `AuditEntry` records
- [ ] Format, lint, typecheck, auth/RBAC tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`15-auth-permissions.md` status)

## Failure budget
If auth library session rotation, CSRF protection in Next.js, or DB scope guards fail after 3 focused attempts, stop and report exact trace and hypothesis.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands and test results, (3) case IDs covered (`TS-WF-2`, `TS-SEC-1`, foundational `FO-F1-F`..`FO-F4-F` guards), (4) new dependencies (`none` beyond `PLAN.md`), (5) assumptions, (6) open questions, (7) **human review focus** (auth crypto/cookies, CSRF, role-matrix guards, denial tests). Propose commit (`feat(auth): ...`) and PR description.

## Stop and ask if
`FO-01` or `FO-02` decisions are still unapproved in `SPEC-LOCK.md`, user provisioning mechanism (invite token vs admin-set password) is undecided, or a new auth dependency not in `PLAN.md` is needed.
