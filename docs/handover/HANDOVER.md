# Handover — FranchiseOS

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹35,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for brand/branches, royalty, stock transfers, SOP and leads |
| Live/staging application | Not deployed | HTTPS URL, brand/branch access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private SOP storage | Not configured | Access policy, versioning and branch/role-scoped download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no bank/ERP provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named brand owner/accountant signatory and approval date |

## Product-specific artifacts to verify

- One brand/three branches with the approved tenant-isolation model and brand admin/branch manager/staff role matrix.
- Manual-sales royalty calculation with formula/rates/periods/returns/rounding, hand-checks and approval; manual settlement reference/status is labelled manual.
- Stock transfer request/dispatch/receipt, reservation/deduction, discrepancy and cancellation evidence.
- SOP document type/size/version/access and lead assignment/status evidence.
- Cross-brand and cross-branch denial evidence for every entity and export; no bank/ERP sync claim.

## Open integration/compliance gates

- FO-01: tenant-isolation model and brand/branch/user provisioning — Client brand owner + Studio lead — **Open — blocker**.
- FO-02: brand admin, branch manager and branch staff role matrix — Client brand owner — **Open — blocker**.
- FO-03: royalty formula, rates, sales periods, returns/adjustments, rounding and approval — Client brand owner + accountant — **Open — blocker**.
- FO-04: manual settlement reference/status and recorder — Client brand owner — **Open — blocker**.
- FO-05: stock source, transfer reservation/deduction, receipt discrepancy and cancellation — Client brand owner — **Open — blocker**.
- FO-06: SOP file types/size/version/access and lead assignment/status — Client brand owner — **Open — blocker**.
- FO-07: representative branches/sales/transfers/leads, acceptance signatory and retention — Client owner — **Open — blocker**.
- FO-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, role/royalty/transfer/lead rule versions, synthetic fixtures, SOP/royalty samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies isolation, royalty, transfers, SOP/leads and restore. Confirm branch/sales/royalty/transfer/SOP/lead export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, role/royalty/rule versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed FranchiseOS pilot for one brand and three branches**. Do not call it built, bank-integrated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed branch/sales/staff data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm isolation/roles, royalty/settlement, stock transfers, SOP/lead rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
