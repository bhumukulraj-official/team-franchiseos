# 21 — Feature F2: Branch-Scoped User Memberships · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S4`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2 F2`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** `src/modules/branches/` and `src/app/(app)/branches/` (golden example from `20-feature-F1.md`)
**Gate:** `FO-01` (user provisioning model), `FO-02` (approved role matrix)
**Human inputs needed:** Closed/approved `FO-01` & `FO-02` in `SPEC-LOCK.md`.
**Produces:** `Membership` domain module, API handlers, branch-user assignment UI, F2 unit & integration tests (`FO-F2-P`, `FO-F2-F`, `TS-WF-2`, `TS-SEC-1`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing `F2` (tenant- and branch-scoped user memberships) mirroring `F1`'s golden pattern.

## Context
- `F2` (`PILOT_SPEC.md` §2): `brand_admin` assigns a user within the brand to an active `Branch` with role `branch_manager` or `branch_staff`, creating `Membership(id, brandId, branchId, userId, role, status)`.
- Validation: user belongs to the same `brandId`, branch is active in that brand, role is in the `FO-02` allowed set, and no duplicate active `(userId, branchId, role)` exists (`ARCHITECTURE.md`).
- Empty state: no branch users shows an empty membership list and an assign/invite action (`FO-01`).
- Error state: invalid role/branch/user or duplicate active membership leaves permissions unchanged and returns a retryable error (`400`/`422`/`409`).
- Permission failure (`FO-F2-F`, `TS-SEC-1`): `branch_manager`, `branch_staff`, `worker`, and `anonymous` cannot assign users, remove admins, or self-elevate roles; cross-brand/cross-branch assignments are denied and audited.

## Task
1. **Domain & schemas (`src/modules/memberships/`):** Zod validation for user provisioning/assignment and membership deactivation/role change; pure guard checking brand membership, active branch, allowed roles, and anti-self-elevation.
2. **Service & DB transactions:** `assignBranchUser`, `revokeMembership`, `listBranchMemberships` wrapped in transactions with `Idempotency-Key`, `version` guards (`409`), and `AuditEntry` logs (including denied elevation attempts).
3. **API / Route Handlers:** endpoints under `16`'s wrapper + CSRF + `brand_admin` guard (with branch users allowed only to read their own active memberships).
4. **UI (`src/app/(app)/users/` or branch detail):** accessible membership list + assignment form matching `F1`'s layout, empty state, and error banners; hide admin controls for non-admins (server still enforces).
5. **Tests:** unit + real-DB integration tests proving `FO-F2-P`, `FO-F2-F`, `TS-WF-2`, and `TS-SEC-1` (verified active permissions after assignment, duplicate membership rejection, self-elevation rejection, cross-brand/branch denial, revoked session/access check).

## Process
1. **Explore (read-only):** inspect `20-feature-F1.md`'s golden files, `15-auth-permissions.md` guards, `SPEC-LOCK.md` (`FO-01`, `FO-02`), and `PILOT_SPEC.md` §F2.
2. **Plan:** reply in ≤6 bullets mirroring F1's module/route/test layout.
3. **Tests first:** write failing `FO-F2-P` / `FO-F2-F` / `TS-SEC-1` tests covering role assignment, duplicates, self-elevation, and cross-tenant isolation.
4. **Implement:** build domain → service/DB → API → UI using `16` shared wrappers.
5. **Verify:** run format, lint, strict typecheck, unit/integration tests, and `npm audit`.
6. **Self-review the diff:** verify structural parity with `F1`, zero user emails/credentials in logs, and zero unapproved dependencies.

## Constraints
- Follow `01-AGENT-RULES.md`. Mirror `F1`'s exact folder and error-handling conventions.
- Standards for this stage: `02-STANDARDS.md §S1` (deny self-elevation, server-side scope, CSRF), `§S3` (minimal user PII, no credentials/emails in logs), `§S4` (accessible assignment form), `§S6` (TXs, idempotency, unique membership check).
- Do not build: public user self-registration (`SCOPE.md`), external SSO/OIDC connectors not in `SPEC-LOCK.md`, or multi-brand user directories.
- Protected files: do not alter `F1` tests or `docs/**`.

## Acceptance (done means)
- [ ] `FO-F2-P`: `brand_admin` assigns `branch_manager`/`branch_staff` to an active branch and the user gains only that branch/role's permissions
- [ ] `FO-F2-F`: duplicate active membership, invalid role/inactive branch, self-elevation, branch-user assignment attempt, and cross-brand access fail with prior access intact
- [ ] Revoking/deactivating a membership immediately restricts subsequent requests (`TS-SEC-1`)
- [ ] `AuditEntry` logs assignments, revocations, and denied attempts; zero user PII in stdout logs
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`21-feature-F2.md`, `FO-F2-P`, `FO-F2-F`)

## Failure budget
If user provisioning flow (`FO-01`), session permission refresh after role revocation, or uniqueness error mapping stalls after 3 attempts, stop and report exact blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`FO-F2-P`, `FO-F2-F`, `TS-WF-2`, `TS-SEC-1`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (anti-self-elevation checks, cross-brand user check, permission enforcement). Propose commit (`feat(f2): ...`) and PR description.

## Stop and ask if
`FO-01` user provisioning/invite rules or `FO-02` role permissions remain unclear in `SPEC-LOCK.md`, or assigning one user to multiple branches is ambiguous.
