# Pilot specification — FranchiseOS

Status: **Proposed for client confirmation**. Price: **₹35,000**. Buyer: franchise brand owner. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Small franchise brands coordinate branch sales, royalties, stock and SOPs through spreadsheets and chat. The buyer is the owner/operations lead of one brand with up to three branches; the buyer pays the studio **₹35,000** and pays hosting/storage directly. Today branch managers send sales sheets, the brand calculates royalty manually, stock transfers are confirmed in chat and SOPs/leads are scattered. The job is to manage one brand/three branches, scope users to branches, calculate royalty from manually entered approved sales, track stock transfers and SOP documents and assign leads. The buyer can show branch-scoped operations and an auditable royalty/transfer trail without an ERP. Success means F1–F4 pass, cross-branch access is denied, royalty matches approved sales/rates and transfer/lead/SOP permissions hold.

Current cost baseline to confirm before M1: branch reporting/reconciliation hours, sales entries per period, current spreadsheet/ERP spend and royalty correction frequency. No numeric labour saving or royalty accuracy guarantee is claimed.

### Constraints and assumptions

One brand tenant, up to three branches, brand admin and branch users, manual sales entry, one royalty rule set and one production environment. No enterprise ERP, automated bank settlement, tax consolidation or unlimited branches. The client supplies tenant-isolation model, role matrix, royalty formula/rates/approval, sales periods/returns, transfer guards, SOP access and lead-assignment rules.

## 2. FRD-level behavior

### Roles and permissions

- **Brand admin:** manages brand/branches/users, approves sales periods/royalty rates, views all branch data, publishes SOPs and assigns/reassigns leads.
- **Branch manager:** manages own-branch sales drafts/submissions, stock transfers and assigned leads; can view own-branch royalty/SOPs; cannot approve own royalty or access other branches unless granted.
- **Branch staff:** enters own-branch sales drafts and updates assigned leads/transfer tasks; cannot approve sales/royalty, manage users or view other branches.
- **Worker/service:** computes royalty projections and reminders; cannot approve sales/rates, settle funds or override transfer/lead permissions.
- **Anonymous/public:** no access to brand, branch, sales, royalty, stock, SOP or lead data.

### F1 — Manage one brand and up to three branches

- **Actor:** Brand admin.
- **Input:** brand profile, branch name/code/address/status and branch-user assignment.
- **Output:** one `Brand` tenant and up to three `Branch` records with scoped memberships.
- **Validation:** required fields, unique branch code, maximum three active branches and valid role/membership.
- **Empty state:** no branches shows a create-branch action and no branch operations.
- **Error state:** fourth active branch, duplicate code or invalid assignment is rejected and leaves the prior structure unchanged.
- **Permission failure:** branch users cannot create branches/users or read other branches; cross-tenant access is denied.

### F2 — Assign branch users with tenant-scoped access

- **Actor:** Brand admin.
- **Input:** user identity, branch membership and role `branch_manager` or `branch_staff`.
- **Output:** `Membership` granting only the approved branch/role permissions.
- **Validation:** user belongs to the brand, branch is active, role is allowed and no duplicate active membership exists.
- **Empty state:** no branch users shows an empty membership list and an invite/assign action.
- **Error state:** invalid role/branch or duplicate membership leaves access unchanged and shows a retryable error.
- **Permission failure:** branch manager/staff cannot assign roles or elevate themselves; anonymous/cross-tenant access is denied.

### F3 — Calculate royalty from manually entered approved sales

- **Actor:** Branch user enters/submits; brand admin approves; worker calculates.
- **Input:** branch, sales period, gross/manual sales lines, returns/adjustments, approved royalty rate/formula and approval.
- **Output:** `RoyaltyStatement` in `sales_draft → submitted → approved → royalty_due → settled` with source sales and calculation version.
- **Validation:** period/branch uniqueness, non-negative amounts, approved rate/formula, returns treatment and rounding; only approved sales are included.
- **Empty state:** no sales shows no royalty due and a true empty statement state.
- **Error state:** invalid sales/rate or stale approval leaves the statement unapproved and shows a retryable calculation error.
- **Permission failure:** branch users cannot approve own sales/rates or view other branches; worker cannot mark settled; cross-tenant access is denied.

### F4 — Track stock transfers, SOP documents and lead assignments

- **Actor:** Branch users/brand admin for transfers; brand admin publishes SOPs; brand admin/manager assigns leads.
- **Input:** transfer source/destination/items/quantities/dispatch/receipt; SOP file/title/version/access; lead contact/branch/assignee/status.
- **Output:** `StockTransfer` in `transfer_requested → dispatched → received`; versioned `SOPDocument`; `Lead` with assignment/status history.
- **Validation:** distinct branches, positive quantities, sufficient available stock under FO-05, allowed transfer transitions, SOP type/size/access and valid assignee/lead fields.
- **Empty state:** no transfers/SOPs/leads shows the corresponding true empty list and permitted action.
- **Error state:** invalid quantity/transition/file/assignee leaves the prior state unchanged and shows a retryable error; no stock is silently adjusted.
- **Permission failure:** branch users cannot transfer from another branch, access unauthorized SOPs or assign outside scope; anonymous/cross-tenant access is denied.

### State and action rules

Sales/royalty: `sales_draft → submitted → approved → royalty_due → settled`; transfer: `transfer_requested → dispatched → received`

- Branch user saves/submits sales: creates `sales_draft`, then `submitted`; brand admin approval moves to `approved`; calculation creates `royalty_due`; brand admin records manual settlement as `settled` with reference/reason. No bank transfer occurs.
- Rejected/returned sales go back to `sales_draft` with reason and preserve prior submissions; edits after approval create a new version and require re-approval.
- Transfer request: source branch creates `transfer_requested`; authorized dispatch moves to `dispatched` and reserves/deducts under FO-05; destination receipt moves to `received` with actual quantities. Discrepancy/cancellation follows FO-05 and is audited.
- SOP publish/version: brand admin creates a version and grants access under FO-06; superseded versions remain auditable and unauthorized branches cannot read.
- Lead assignment: brand admin/manager assigns to an in-scope branch/user; status changes are audited; reassignment preserves history and does not duplicate the lead.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| FO-01 | Tenant-isolation model and brand/branch/user provisioning | Client brand owner + Studio lead | **Open — blocker** | M1; blocks F1/F2 |
| FO-02 | Role matrix for brand admin, branch manager and branch staff | Client brand owner | **Open — blocker** | M1; blocks F1/F2/F4 |
| FO-03 | Royalty formula, rates, sales periods, returns/adjustments, rounding and approval | Client brand owner + accountant | **Open — blocker** | M1; blocks F3 |
| FO-04 | Manual settlement reference/status and who may record it | Client brand owner | **Open — blocker** | M2; blocks F3 |
| FO-05 | Stock source of truth, transfer reservation/deduction, receipt discrepancy and cancellation | Client brand owner | **Open — blocker** | M2; blocks F4 |
| FO-06 | SOP file types/size/version/access and lead assignment/status rules | Client brand owner | **Open — blocker** | M2; blocks F4 |
| FO-07 | Representative branches/sales/transfers/leads, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| FO-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved tenant, roles, royalty, settlement, transfer, SOP/lead and acceptance-owner items must be closed before a development prompt is treated as build-ready.
