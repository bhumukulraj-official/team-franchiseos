# ADR-001 — Next.js full-stack modular monolith

- **Status:** Accepted
- **Context:** FranchiseOS needs brand and branch workflows for one tenant with up to three branches. External bank, tax and ERP integrations are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side modules for tenancy/membership, sales/royalty, transfers, SOPs and leads. Keep one deployment and one relational database; no microservices or external settlement service.
- **Consequences:** One deployment fits ₹35,000. The client must approve hosting and branch workflows. Unlimited branches, bank settlement or ERP integration requires a new ADR and scope/price review.
