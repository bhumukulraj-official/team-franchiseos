# Cost — FranchiseOS

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹35,000
- Total in paise for payment APIs: 3500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹7,000 | 700000 |
| Implement the approved pilot workflow | ₹19,250 | 1925000 |
| Acceptance tests and defect corrections | ₹5,250 | 525000 |
| Deployment instructions and handover | ₹3,500 | 350000 |
| **Total** | **₹35,000** | **3500000** |

## Payment schedule
- Advance, on accepted quote: ₹17,500 (1750000 paise)
- Final, on the agreed review gate: ₹17,500 (1750000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Enterprise franchise ERP, automated bank settlement, tax consolidation, unlimited branches. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| FO-01 tenant isolation and brand/branch/user provisioning | Client brand owner + Studio lead | Open — blocker | M1; blocks tenancy/roles |
| FO-02 brand admin/branch manager/staff role matrix | Client brand owner | Open — blocker | M1; blocks access |
| FO-03 royalty formula/rates/periods/returns/rounding/approval | Client brand owner + accountant | Open — blocker | M1; blocks royalty |
| FO-04 manual settlement reference/status/recorder | Client brand owner | Open — blocker | M2; blocks settlement |
| FO-05 stock source/transfer reservation/receipt/cancellation | Client brand owner | Open — blocker | M2; blocks transfers |
| FO-06 SOP types/size/version/access and lead rules | Client brand owner | Open — blocker | M2; blocks SOP/leads |
| FO-07 branch/sales/transfer/lead fixtures, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| FO-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
