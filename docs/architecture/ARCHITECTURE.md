# Architecture — FranchiseOS

Status: proposed minimal design for the ₹35,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack modular monolith.** Modules: brand/branch/membership → manual sales/approval/royalty → stock transfer request/dispatch/receipt → SOP document/version/access → lead assignment/status → audit. Every mutation passes server-side validation and brand + branch scope authorization. No bank settlement, tax consolidation, external inventory or ERP module exists.

Data flow: branch sales draft/submission → brand approval → versioned royalty statement → manual settlement record. Transfer and lead workflows use synchronous transactions/version guards. SOP files are private and access-checked. Worker only computes projections and cannot approve/settle.

## Conceptual data model and access

- `Brand(id,name,status)` and `Branch(id,brandId,code,name,status)` — Brand admin read/write; Branch users read own branch; unique brand + branch code, maximum three active branches.
- `Membership(id,brandId,branchId,userId,role,status)` — Brand admin read/write; Branch user read own. Unique active user/branch/role.
- `SalesPeriod(id,brandId,branchId,period,status,submittedBy,approvedBy,version)` — Brand admin read/approve; Branch manager read/submit own; Branch staff read/create draft own; Worker read.
- `SalesLine(id,salesPeriodId,kind,amountMinor,currency,description)` — Brand admin read; Branch users read/create/edit own draft under role rules.
- `RoyaltyStatement(id,salesPeriodId,rateVersion,formulaVersion,calculationVersion,royaltyMinor,status,settlementRef)` — Brand admin read/approve/settle; Branch users read own; Worker calculate. Unique sales period + calculation version.
- `StockTransfer(id,brandId,sourceBranchId,destinationBranchId,status,requestedBy,dispatchedBy,receivedBy,version)` and `TransferItem(id,transferId,sku,quantity,receivedQuantity)` — Brand admin read/manage; source/destination branch users act within scope.
- `SOPDocument(id,brandId,title,version,fileKey,accessRule,status,publishedBy)` — Brand admin read/write/publish; Branch users read authorized.
- `Lead(id,brandId,branchId,assigneeId,contact,status,version)` and `LeadEvent(...)` — Brand admin read/write/assign; Branch manager read/assign own; Branch staff read/update assigned.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Brand admin read; service append.

All entities carry stable IDs, brand scope and created/updated timestamps; branch-owned rows carry branch scope. Money is integer minor units with currency. Exact constraints/retention are implemented after FO-01 to FO-07 close.

## State flow and invariants

Sales/royalty: `sales_draft → submitted → approved → royalty_due → settled`; transfer: `transfer_requested → dispatched → received`

- Branch user saves/submits sales: `sales_draft → submitted`; brand admin approval: `submitted → approved`; calculation creates `royalty_due`; brand admin records manual settlement as `settled`. No bank transfer occurs.
- Rejected/returned sales go back to `sales_draft` with reason and preserve prior submissions; edits after approval create a new version and require re-approval.
- Transfer request: source branch creates `transfer_requested`; authorized dispatch moves to `dispatched` and reserves/deducts under FO-05; destination receipt moves to `received` with actual quantities. Discrepancy/cancellation follows FO-05 and is audited.
- SOP publish/version grants access under FO-06; superseded versions remain auditable and unauthorized branches cannot read.
- Lead assignment stays in scope; status/reassignment is audited and cannot duplicate the lead.

Reject invalid transitions, stale versions and cross-branch actions. A failed save leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Every query checks brand tenant and branch membership; role alone is insufficient. Anonymous access is denied.
- Use one maintained auth mechanism with secure sessions. Brand admin approves/settles; branch manager/staff are limited to own-branch/assigned actions; worker cannot approve/settle.
- Validate sales/rates/periods, transfer quantities/transitions, SOP type/size/access and lead fields; parameterize database access.
- Store SOP files privately and serve authorized downloads. Record audit for membership, sales approval, royalty, settlement, transfer, SOP, lead and denied attempts.
- Use synthetic branch data until production approval. Agree retention/backup and offboarding before live sales/leads.

## Product-specific safety / design decisions

- One brand and at most three active branches; no unlimited-branch or multi-brand SaaS claim.
- Royalty uses only approved manual sales/rates and is versioned; no automated bank settlement or tax consolidation.
- Transfer state changes are transactional and auditable; stock is never silently adjusted.
- SOP and lead access is branch/role scoped; cross-branch access is denied.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
