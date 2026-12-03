# Testing and acceptance — FranchiseOS

Status: **cases defined; execution not yet recorded**. Use synthetic brand, three branches, users, sales, stock and leads. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| FO-F1-P / FO-F1-F | Brand/branches | **Pass:** brand admin creates one brand and up to three valid branches with unique codes. | **Fail:** a fourth active branch, duplicate code or invalid data leaves the structure unchanged; branch users cannot create branches; cross-tenant access is denied. |
| FO-F2-P / FO-F2-F | Branch-scoped users | **Pass:** brand admin assigns a manager/staff member to a branch and that user receives only the approved permissions. | **Fail:** invalid role/branch/duplicate membership leaves access unchanged; branch users cannot self-elevate or manage users; cross-branch/tenant access is denied. |
| FO-F3-P / FO-F3-F | Manual-sales royalty | **Pass:** submitted sales are approved and the statement matches approved sales/returns/rate/formula/rounding/version. | **Fail:** invalid sales/rate or stale approval leaves the statement unapproved; branch users cannot approve own sales/rates or view other branches; worker cannot settle; edits require re-approval. |
| FO-F4-P / FO-F4-F | Transfers/SOPs/leads | **Pass:** authorized users request/dispatch/receive a valid transfer, brand admin publishes an authorized SOP and an in-scope lead is assigned with history. | **Fail:** invalid quantity/transition/file/assignee leaves prior state unchanged; source/destination scope and stock guards hold; unauthorized SOP/lead/transfer access is denied; no silent stock adjustment occurs. |

## Tenant, royalty and workflow checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including sales return/re-approval, manual settlement, transfer discrepancy/cancellation and lead reassignment.
- Test brand admin versus manager/staff permissions on every entity and direct ID access across branches/tenants.
- Hand-calculate royalty with returns/adjustments and rounding; verify only approved sales/rates are included and edits create a new version.
- Test concurrent transfer dispatch/receipt and lead assignment; stale versions cannot overwrite silently.

## Security and operational checks

- Branch manager/staff cannot access other branches, approve own royalty or manage users; worker cannot approve/settle; anonymous is denied.
- SOP files are private and authorized; logs/exports exclude unnecessary branch/lead/sales data; retention is verified.
- Staging smoke, backup restore and one representative branch/sales/royalty/transfer/SOP/lead verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, tenant-isolation, royalty-integrity, stock-integrity or data-loss defect is accepted. The brand owner/accountant approves F1–F4, roles/formula/transfer/SOP/lead rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Royalty evidence | Sales/returns/rate/formula/rounding/version and expected vs actual |
| Transfer/SOP/lead evidence | Branch scope, transition/assignment, file access and audit |
| Handover | Accepted limitations, retention owner and client signatory |
