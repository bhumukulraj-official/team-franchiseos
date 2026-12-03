# ADR-004 — Versioned royalty and transactional transfer/lead workflows

- **Status:** Accepted
- **Context:** Sales can be edited or returned after submission, royalty rates need approval, and stock transfers/leads can be acted on concurrently.
- **Decision:** Treat sales approval and royalty calculation as versioned synchronous workflows: only approved sales/rates feed a statement, edits after approval require re-approval, and manual settlement is a separate recorded action. Use PostgreSQL transactions and version guards for transfer request/dispatch/receipt and lead assignment/status. Store append-only events and sanitized reasons. No bank settlement or external stock system is called.
- **Consequences:** Royalty and operational history are reproducible and concurrent actions cannot silently overwrite. The client must close formula/stock/lead rules. Automated settlement or external inventory needs new scope and an integration ADR.
