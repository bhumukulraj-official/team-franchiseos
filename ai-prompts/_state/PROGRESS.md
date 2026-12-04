# FranchiseOS — Build Progress Ledger

Update this file at the end of every stage. Never mark an acceptance case `PASS` without recorded evidence in `docs/engineering/TEST_EVIDENCE.md`.

## 1. Stage Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | NOT STARTED | | Gate: `FO-01`–`FO-08` |
| `11-plan.md` | Start | NOT STARTED | | |
| `12-scaffold.md` | Start | NOT STARTED | | |
| `13-ci-guardrails.md` | Start | NOT STARTED | | |
| `14-data-model.md` | Start | NOT STARTED | | |
| `15-auth-permissions.md` | Start | NOT STARTED | | |
| `16-cross-cutting-foundations.md` | Start | NOT STARTED | | Must finish before `20+` |
| `20-feature-F1.md` | Build | NOT STARTED | | Golden example |
| `21-feature-F2.md` | Build | NOT STARTED | | |
| `22-feature-F3.md` | Build | NOT STARTED | | |
| `23-feature-F4.md` | Build | NOT STARTED | | |
| `33-files-and-storage.md` | Build | NOT STARTED | | |
| `35-background-work.md` | Build | NOT STARTED | | |
| `38-ui-states-and-a11y.md` | Build | NOT STARTED | | |
| `39-privacy-consent-retention.md` | Build | NOT STARTED | | |
| `50-unit-test-gap-pass.md` | Test | NOT STARTED | | |
| `51-integration-tests.md` | Test | NOT STARTED | | |
| `52-e2e-acceptance.md` | Test | NOT STARTED | | |
| `53-negative-security-privacy-tests.md` | Test | NOT STARTED | | Fresh chat required |
| `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED | | |
| `55-test-evidence-register.md` | Test | NOT STARTED | | |
| `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED | | |
| `57-performance-smoke.md` | Test | NOT STARTED | | |
| `60-self-review-and-human-pass.md` | Review | NOT STARTED | | |
| `61-security-review.md` | Review | NOT STARTED | | |
| `62-independent-review.md` | Review | NOT STARTED | | Fresh chat required |
| `63-supply-chain-and-license-audit.md` | Review | NOT STARTED | | |
| `70-deployment-staging.md` | Ship | NOT STARTED | | |
| `71-backup-restore-runbook.md` | Ship | NOT STARTED | | |
| `72-handover-docs.md` | Ship | NOT STARTED | | |
| `73-release-gate-audit.md` | Ship | NOT STARTED | | Fresh chat recommended |

## 2. Acceptance Cases & Mandatory Checks (`docs/engineering/TESTING_STRATEGY.md`)

| Case ID | Owning prompt(s) | Required level(s) | Status | Evidence link / Test name |
|---|---|---|---|---|
| `FO-F1-P` | `20-feature-F1.md`, `51`, `52` | Unit, Integration, E2E | NOT RUN | |
| `FO-F1-F` | `20-feature-F1.md`, `51`, `53` | Unit, Integration, Security | NOT RUN | |
| `FO-F2-P` | `21-feature-F2.md`, `51`, `52` | Unit, Integration, E2E | NOT RUN | |
| `FO-F2-F` | `21-feature-F2.md`, `51`, `53` | Unit, Integration, Security | NOT RUN | |
| `FO-F3-P` | `22-feature-F3.md`, `51`, `52`, `55` | Unit, Integration, E2E, Hand-check | NOT RUN | |
| `FO-F3-F` | `22-feature-F3.md`, `51`, `53`, `54` | Unit, Integration, Security, Concurrency | NOT RUN | |
| `FO-F4-P` | `23-feature-F4.md`, `33`, `51`, `52` | Unit, Integration, E2E | NOT RUN | |
| `FO-F4-F` | `23-feature-F4.md`, `33`, `51`, `53`, `54` | Unit, Integration, Security, Concurrency | NOT RUN | |
| `TS-WF-1` | `22`, `23`, `50`, `51` | Unit, Integration | NOT RUN | |
| `TS-WF-2` | `15`, `20`–`23`, `51`, `53` | Integration, Security | NOT RUN | |
| `TS-WF-3` | `22`, `50`, `51`, `55` | Unit, Integration, Hand-check | NOT RUN | |
| `TS-WF-4` | `23`, `54` | Integration, Concurrency | NOT RUN | |
| `TS-SEC-1` | `15`, `21`, `22`, `53` | Integration, Security | NOT RUN | |
| `TS-SEC-2` | `23`, `33`, `39`, `53` | Integration, Security | NOT RUN | |
| `TS-OPS-1` | `52`, `55`, `70`, `71`, `73` | E2E, Staging smoke, Restore drill | NOT RUN | |

## 3. Decisions and Deviations
*(Record approved assumptions from `SPEC-LOCK.md`, approved scope changes from `91`, and ADR references for architectural deviations here.)*
