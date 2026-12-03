# Deployment, integrations and operations — FranchiseOS

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, SOP storage or production URL exists yet. Runtime: one Next.js modular monolith with server-side brand/branch modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database with the approved tenant-isolation model and private SOP document storage.
- Client brand owner supplies brand/branch/user provisioning and isolation (FO-01), brand admin/branch manager/staff role matrix (FO-02), royalty formula/rates/periods/returns/rounding/approval (FO-03), manual settlement reference/status (FO-04), stock source/transfer reservation/receipt discrepancy/cancellation (FO-05), SOP types/size/version/access and lead assignment/status (FO-06), representative fixtures and acceptance signatory.
- No bank settlement, tax consolidation, external inventory or ERP account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify tenant isolation with cross-brand/cross-branch denial tests, royalty hand-checks, stock-transfer guards, SOP private access and lead assignment. Confirm manual settlement is labelled manual and no bank/ERP sync is claimed. Any future bank, inventory or ERP integration needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production brands, branches, databases and SOP prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TENANT_ISOLATION_MODE` — application origin, PostgreSQL, sessions and approved isolation model.
- `BRAND_LIMIT=1`, `BRANCH_LIMIT=3`, `ROLE_MATRIX_VERSION` — approved topology and permissions.
- `ROYALTY_FORMULA_VERSION`, `ROYALTY_RATE_CONFIG`, `SALES_PERIOD_RULE`, `ROYALTY_ROUNDING_MODE` — approved royalty calculation.
- `STOCK_TRANSFER_RULE`, `SOP_STORAGE_DIR` or `SOP_BUCKET`, `SOP_MAX_BYTES`, `SOP_ALLOWED_TYPES` — transfer guards and private SOP storage.
- `LEAD_ASSIGNMENT_RULE`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — lead behavior, recovery baseline and sanitized logging.

Never commit real branch sales/royalty data, SOP contents, staff credentials or session secrets. Use synthetic brands/branches until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private SOP storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: cross-brand/branch access, unauthorized role, royalty mismatch, transfer discrepancy/cancellation and SOP/lead permission failure.
4. Verify one brand/three branches, manual-sales royalty hand-checks and approval, stock transfer request/dispatch/receipt with discrepancy handling, SOP versioning/access and lead assignment/status. Confirm no bank/ERP call occurs.
5. Deploy production only after client approval. Record version, migration, role/royalty/rule versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client brand owner/technical contact owns database/SOP backups and tenant-data retention. Proposed baseline until FO-07 closes: daily encrypted PostgreSQL and private-SOP backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Sales/royalty/transfer/SOP/lead retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe authorization failures, royalty calculation/approval errors, transfer discrepancies, SOP access/storage growth, lead assignment failures, database health and backup age. Alert through one client-approved channel without branch sales/staff/lead payloads or secrets. No external per-transaction provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect royalty/settlement:** stop approval/settlement, preserve formula/version/source sales evidence, obtain accountant correction and identify affected branches; never silently alter approved periods.
- **Cross-tenant/data exposure:** revoke affected sessions/SOP access, stop public sharing, preserve sanitized evidence and notify the brand owner under the approved response process.
- **Stock transfer discrepancy:** pause affected transfer mutations, preserve dispatch/receipt evidence and reconcile physical/stock records with both branches.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
