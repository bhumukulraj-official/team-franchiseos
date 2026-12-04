# 33 — Private File Storage, SOP Hardening & Sanitized Exports · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `23-feature-F4.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S1` V5 File Handling, `§S3`, `§S6`, `§S7`), `docs/product/PILOT_SPEC.md` (`§2 F4`), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md`
**Anchor:** `src/modules/sops/` and `src/modules/branches/` (golden example)
**Gate:** `FO-06` (`SOP_ALLOWED_TYPES`, `SOP_MAX_BYTES`, `SOP_STORAGE_DIR` vs `SOP_BUCKET`), `FO-07` (export scope if applicable)
**Human inputs needed:** Closed/approved `FO-06` storage backend & allowed MIME/size limits; sandbox bucket credentials only if using `SOP_BUCKET`.
**Produces:** Hardened `SopStorageAdapter` (`SOP_STORAGE_DIR` and/or `SOP_BUCKET` client + test fake), magic-byte content validator, safe download/signed-URL handler, sanitized operational/DPDP export helpers (`TS-SEC-2`), V5 file-security tests (`FO-F4-F`), update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior security-minded TypeScript engineer hardening FranchiseOS SOP document storage and data exports to ASVS V5 and `TESTING_STRATEGY.md` standards.

## Context
- `DEPLOYMENT.md` specifies private SOP storage (`SOP_STORAGE_DIR` or `SOP_BUCKET`), `SOP_MAX_BYTES`, and `SOP_ALLOWED_TYPES`, and `ARCHITECTURE.md` requires SOP files to be stored privately and served only via authorized downloads.
- `02-STANDARDS.md §S1` (ASVS V5 File Handling): verify real byte size and magic-byte file signature (never trust filename extension or `Content-Type` header), rename stored files to server-generated CSPRNG UUID keys outside webroot, block path traversal (`..`, slashes, null bytes), serve downloads with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`, and never execute uploaded files.
- `TESTING_STRATEGY.md` (`TS-SEC-2`) and `HANDOVER.md` require that exports exclude unnecessary branch, lead, and sales data and respect branch/role scope.

## Task
1. **Upload validation (`src/lib/storage/validate-file.ts`):** inspect magic bytes of uploaded buffers/streams against `SOP_ALLOWED_TYPES` (`FO-06`, e.g. PDF/DOCX/PNG only as approved; reject HTML/SVG/executables/renamed scripts), enforce `SOP_MAX_BYTES`, and generate opaque UUID storage keys.
2. **Private storage adapter (`src/lib/storage/`):** implement `SOP_STORAGE_DIR` (canonical path verification guaranteeing writes stay inside root, outside `public/`) and/or private `SOP_BUCKET` adapter (with HTTP/boundary fake for tests per `§S7`), ensuring no unauthenticated direct URLs exist.
3. **Authorized download endpoint:** re-verify session + `brandId` + branch/`accessRule` permissions on every download or short-lived signed-URL mint, stream with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`, and append `AuditEntry`.
4. **Sanitized export service (`src/modules/exports/`):** build brand/branch-scoped export helpers (for authorized operational/royalty/audit/DPDP export needs) stripping disallowed cross-branch rows, internal secrets/hashes, and unneeded PII (`TS-SEC-2`), capped against unbounded rows (`§S1`).
5. **Tests:** write V5 security & export tests covering spoofed `.pdf` executables, oversized payloads, parent-directory path traversal (`dot-dot` segments, encoded slashes, null bytes), unauthorized branch SOP download (`FO-F4-F`), and cross-branch leak absence in exports (`TS-SEC-2`).

## Process
1. **Explore (read-only):** inspect `23` `SopStoragePort`, `SPEC-LOCK.md` (`FO-06`), `DEPLOYMENT.md` env config, and `TESTING_STRATEGY.md`.
2. **Plan:** reply in ≤6 bullets naming magic-byte checks, storage layout, download headers, and export scoping.
3. **Tests first:** write failing tests for MIME spoofing, traversal, oversize uploads, unauthorized SOP downloads, and export field minimization.
4. **Implement:** harden validation, private storage adapter, download route, and sanitized export helpers.
5. **Verify:** run format, lint, strict typecheck, unit/integration file-security tests, and `npm audit`.
6. **Self-review the diff:** confirm zero files written under `public/`, zero client filenames used in disk paths, and zero `Lead.contact`/SOP contents logged.

## Constraints
- Follow `01-AGENT-RULES.md`. Check npm age/license before adding any magic-byte/archive helper (or keep a small strict signature checker if `FO-06` types are simple).
- Standards for this stage: `02-STANDARDS.md §S1` (ASVS V5 magic bytes, UUID rename, private storage, traversal block, safe headers, V16 audit), `§S2` (registry check if package needed), `§S3` (data minimization in exports).
- Do not build: public file CDN/sharing links, video/media transcoding (`SCOPE.md`), or client-side direct-to-public-bucket uploads.
- Protected files: do not weaken `23` tests or edit `docs/**`.

## Acceptance (done means)
- [ ] Spoofed MIME/extensions (e.g. HTML/JS renamed `.pdf`), oversize files (`> SOP_MAX_BYTES`), and path traversal attempts fail cleanly (`FO-F4-F`)
- [ ] Stored SOP files use opaque server UUID keys outside webroot; downloads require live brand/branch/`accessRule` auth and set safe headers (`TS-SEC-2`)
- [ ] Sanitized exports enforce branch/role scope and exclude unnecessary `Lead.contact`/internal data (`TS-SEC-2`)
- [ ] `AuditEntry` records SOP uploads, downloads, exports, and denied accesses
- [ ] Format, lint, strict typecheck, all tests, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`33-files-and-storage.md`, `TS-SEC-2`)

## Failure budget
If magic-byte verification for an `FO-06` type (e.g. ZIP-based DOCX validation) or private bucket signing fails after 3 attempts, stop and report exact blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & outputs, (3) case IDs covered (`FO-F4-P`, `FO-F4-F`, `TS-SEC-2`), (4) new dependencies (registry check details if any, else `none`), (5) assumptions, (6) open questions, (7) **human review focus** (magic-byte validator, traversal guard, SOP download auth, export column allow-list). Propose commit (`feat(storage): ...`) and PR description.

## Stop and ask if
`FO-06` (`SOP_ALLOWED_TYPES`, `SOP_MAX_BYTES`, `SOP_STORAGE_DIR` vs `SOP_BUCKET`) is still open in `SPEC-LOCK.md`, malware scanning is unexpectedly requested, or a new npm package is required.
