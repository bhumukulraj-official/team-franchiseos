# ADR-002 — PostgreSQL with tenant/branch-scoped records

- **Status:** Accepted
- **Context:** Brand and branch data must be isolated, royalty must be reproducible from approved sales, and transfers/leads need auditable history.
- **Decision:** Use PostgreSQL for `Brand`, `Branch`, `Membership`, `SalesPeriod`, `SalesLine`, `RoyaltyStatement`, `StockTransfer`, `TransferItem`, `SOPDocument`, `Lead`, `LeadEvent` and `AuditEntry`. Every branch-owned row carries brand and branch scope. Enforce unique brand branch codes, one sales period per branch/period and versioned royalty calculations. Use transactions for transfer state and append-only events for approvals/assignments.
- **Consequences:** Tenant isolation and audit are testable and royalty can be recomputed. The client must approve retention and source-of-truth rules. Exact constraints/indexes are set after FO-01 to FO-06 close.
