# Product requirements — FranchiseOS

Status: proposed for client confirmation. Budget envelope: ₹35,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Small franchise brands coordinate branch sales, royalties, stock and SOPs through spreadsheets and chat. The buyer is the owner/operations lead of one brand with up to three branches; the buyer pays the studio **₹35,000** and pays hosting/storage directly. Today branch managers send sales sheets, the brand calculates royalty manually, stock transfers are confirmed in chat and SOPs/leads are scattered. The job is to manage one brand/three branches, scope users to branches, calculate royalty from manually entered approved sales, track stock transfers and SOP documents and assign leads. The buyer can show branch-scoped operations and an auditable royalty/transfer trail without an ERP.

## Users and intended result

- **Brand admin:** manages brand/branches/users, approves sales/royalty, views all branches, publishes SOPs and assigns leads.
- **Branch manager:** manages own-branch sales, transfers and assigned leads; cannot approve own royalty or access other branches.
- **Branch staff:** enters own-branch sales drafts and updates assigned leads/transfer tasks; cannot approve sales/royalty or manage users.
- **Worker/service:** computes royalty projections; cannot approve sales/rates, settle funds or override permissions.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage one brand with up to three branches and unique branch codes.
2. **F2:** Assign branch users with tenant/branch-scoped roles and no self-elevation.
3. **F3:** Calculate versioned royalty from manually entered, approved sales/returns/rates; record manual settlement separately.
4. **F4:** Track stock-transfer request/dispatch/receipt, private SOP documents and in-scope lead assignments.

## Main user journey

The brand admin creates branches and assigns users. Branch users submit manual sales, the brand admin approves and the system calculates royalty. Stock transfers move through authorized source/destination actions. SOPs are published to authorized branches and leads are assigned with history. No bank settlement or external inventory call occurs.

Domain lifecycle proposal: `sales_draft → submitted → approved → royalty_due → settled;transfer_requested → dispatched → received`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove tenant/branch isolation, role permissions, royalty hand calculations, re-approval after edits, transfer guards and SOP/lead access before go-live.
- Prove a fourth active branch is rejected, branch users cannot self-approve/self-elevate and worker cannot settle.
- No enterprise ERP, automated bank settlement, tax consolidation or unlimited-branch claim. Agree numeric targets using representative branches/sales before acceptance.

## Dependencies and launch constraints

- The client supplies tenant-isolation model, role matrix, royalty formula/rates/approval, sales periods/returns, transfer guards, SOP access and lead-assignment rules (`PILOT_SPEC.md` §3).
- One brand tenant, up to three branches, brand admin and branch users, manual sales entry, one royalty rule set and one production environment.
- No enterprise franchise ERP, automated bank settlement, tax consolidation or unlimited branches.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged brand/branch access, tenant/branch-scoped queries, transactional workflow guards, integer minor-unit money, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable branch screens. Baseline workload is one brand/three branches, not an enterprise ERP. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. FO-01 through FO-07 are unresolved build/acceptance blockers; FO-08 is a commercial gate.
