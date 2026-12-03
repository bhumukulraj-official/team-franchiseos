# ADR-003 — Brand-admin and branch-scoped user authorization

- **Status:** Accepted
- **Context:** Brand admins need all-branch oversight, while branch managers/staff must not read or mutate other branches or approve their own royalties.
- **Decision:** Use one maintained authentication mechanism with secure sessions and brand-tenant-scoped authorization. Memberships bind a user to a branch and role. Brand admin manages all branches and approvals; branch manager manages own-branch operations; branch staff has the narrower entry/assigned-task permissions. Every query checks brand and branch scope, not role alone. Worker may calculate projections but cannot approve/settle.
- **Consequences:** No cross-branch or self-approval access is built. The client must own provisioning/offboarding. More roles or external portals need a new ADR and price.
