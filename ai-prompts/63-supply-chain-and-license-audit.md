# 63 — Supply-Chain, Lockfile & License Audit · FranchiseOS

**Stage:** Review
**Mode:** Plan then Agent (read-only audit report; fixes only if human approves removal/replacement)  ·  **Fresh chat:** no
**Run after:** `62-independent-review.md`
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S13`), `docs/handover/HANDOVER.md`, `package.json`, `package-lock.json`, `.github/workflows/ci.yml`
**Anchor:** `package.json` & `.github/workflows/ci.yml`
**Gate:** `FO-08` (IP transfer / commercial license expectations)
**Human inputs needed:** Decision on any flagged copyleft/restrictive license or CVE exception before M3 handover.
**Produces:** Dependency & license register (ready for `72-handover-docs.md`), `npm audit` & lockfile integrity verification, CI SHA-pin verification, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior release-security engineer auditing FranchiseOS's npm supply chain, transitive licenses, lockfile reproducibility, and CI workflow pins prior to client handover.

## Context
- `docs/handover/HANDOVER.md` requires "Source repository and license/IP terms... dependency notices" and `FO-08` requires client IP handover clarity.
- `02-STANDARDS.md §S2`: verify every package exists on npm, flag packages <30 days old or single/inactive-maintainer risk, run `npm audit` (zero unaccepted critical/high CVEs), confirm `npm ci` reproducibility from a single lockfile, flag restrictive copyleft/non-commercial licenses (`GPL`, `AGPL`, `SSPL`, proprietary/unknown) that could block client handover, and verify CI actions are 40-char SHA-pinned with minimal `permissions` and zero `curl | sh` or unreviewed install scripts.

## Task
1. Run `npm ci --ignore-scripts` / `npm ci` check and `npm audit --json` (and inspect `package.json` `scripts` for risky `postinstall`/`preinstall` lifecycle hooks).
2. Enumerate **all direct dependencies** (and scan transitive licenses via npm metadata / standard Node license script or approved inspection without installing unverified packages): name, pinned version, license (SPDX), npm publish age/maintainer check (flag <30 days or deprecated), and commercial handover compatibility (`MIT`, `ISC`, `Apache-2.0`, `BSD-2-Clause`/`BSD-3-Clause` vs `GPL`/`AGPL`/`LGPL`/unknown).
3. Inspect `.github/workflows/*.yml` and `Dockerfile*` (if any) confirming 40-char commit SHA pins on all third-party actions, minimal `permissions`, and zero remote script downloads.
4. Produce a clean **Supply-Chain & License Audit Table** (saved into `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md` or handover input artifact) flagging any CVE, deprecated package, or handover-blocking license as an explicit **Finding**.

## Process
1. **Explore (read-only):** read `package.json`, `package-lock.json` metadata, `.github/workflows/ci.yml`, and `HANDOVER.md`.
2. **Plan:** reply in ≤6 bullets listing exact audit commands and checks to run.
3. **Audit & verify:** run `npm audit`, lockfile consistency check (`npm ci --dry-run` / clean `npm ci`), license extraction across `node_modules` / lockfile, and CI YAML inspection.
4. **Analyze findings:** flag any critical/high CVE, package <30 days old, suspicious lifecycle script, or handover-incompatible license.
5. **Document:** write the clean verified inventory table (`ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`) and update `PROGRESS.md`.
6. **Self-review the diff:** confirm zero product code or `package.json` changes unless expressly approved via `93-dependency-update.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Do NOT run `npx` on random unverified third-party audit tools (`§S2` slopsquatting protection); inspect installed lockfile / `npm audit` / built-in Node scripts.
- Standards for this stage: `02-STANDARDS.md §S2` (package verification, `npm audit`, lockfile, SHA-pinned CI, lifecycle script check), `§S13` (dependency & license list for handover).
- Do not build: dependency upgrades inline (route any needed update through `93-dependency-update.md`), or legal opinions on licenses (flag restrictive/unclear licenses for human/legal review).
- Protected files: do not edit `package.json`, `package-lock.json`, `.github/workflows/**`, or `docs/**`.

## Acceptance (done means)
- [ ] Every direct and transitive dependency's SPDX license checked; any handover-blocking/unknown license flagged clearly
- [ ] `npm audit` and lockfile reproducibility (`npm ci`) verified and recorded with real outputs
- [ ] Package lifecycle scripts (`postinstall`/`prepare`) and CI 40-char commit SHA pins verified clean
- [ ] `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md` created and `ai-prompts/_state/PROGRESS.md` updated
- [ ] Zero unapproved modifications to `package.json`, lockfile, or source code

## Failure budget
If registry lookups are offline/rate-limited or transitive license metadata is missing for a package after 3 checks, mark that package `NEEDS HUMAN CHECK` and stop without guessing.

## Output contract
Finish with a verification report: (1) audit artifact path, (2) exact commands & `npm audit` summary, (3) direct dependency count & license breakdown, (4) CVE / age / license / CI findings, (5) assumptions, (6) open questions for `FO-08` IP/legal check, (7) **human review focus** (any flagged licenses, CVEs, or lifecycle scripts).

## Stop and ask if
Any `critical`/`high` CVE has no patch, a `GPL`/`AGPL`/proprietary transitive dependency blocks client handover, a package is <30 days old, or a CI action uses a floating tag instead of a commit SHA.
