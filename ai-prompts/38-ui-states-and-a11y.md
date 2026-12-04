# 38 — UI States, Mobile Branch Screens & Accessibility · FranchiseOS

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `35-background-work.md` (completes core UI Polish across `20`–`23`)
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S6`, `§S12`), `docs/product/PRD.md` (`§Non-functional baseline`), `docs/product/PILOT_SPEC.md` (`§2`), `docs/product/SCOPE.md`
**Anchor:** `src/app/(app)/branches/` (golden UI from `20-feature-F1.md`)
**Gate:** none
**Human inputs needed:** none
**Produces:** Shared UI feedback/form/navigation primitives, updated `F1`–`F4` screens with full empty/loading/error/denied states, WCAG 2.2 AA & 320 px mobile branch responsiveness fixes, UI component tests, update `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend engineer polishing FranchiseOS's Next.js interface so branch managers/staff on low-end mobile devices and keyboard-only users get fast, clear, accessible workflows.

## Context
- `PRD.md` §"Non-functional baseline": "UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable branch screens."
- `PILOT_SPEC.md` §2 defines exact empty, error, and permission-denied states for `F1` (no branches), `F2` (no branch users), `F3` (no sales/no royalty due), and `F4` (no transfers/SOPs/leads).
- `02-STANDARDS.md §S4` (WCAG 2.2 Level AA): full keyboard navigation, unobstructed visible focus rings, ≥4.5:1 / ≥3:1 contrast, non-color-only state badges (`sales_draft`, `submitted`, `approved`, `royalty_due`, `settled`, `transfer_requested`, `dispatched`, `received`), programmatic `<label>`s, descriptive validation suggestions, `aria-live` status announcements, ≥24×24 CSS px tap targets, clean reflow at `320 px` width & `200%` zoom, `prefers-reduced-motion`, and lean mobile JS bundles.
- `§S6`: display all timestamps in `Asia/Kolkata` and money as formatted `INR` from integer paise.

## Task
1. **Shared UI state & formatting primitives (`src/components/ui/`):** create reusable accessible components for `EmptyState`, `ErrorAlert` (with retry button), `AccessDeniedState`, `StatusBadge` (icon/text + contrast), `FormField` (programmatic `<label>`, `aria-describedby` error text), `LiveAnnouncer` (`aria-live="polite"`), and `formatInrFromPaise` / `formatIstTimestamp` helpers.
2. **Audit & upgrade `F1`–`F4` + Auth screens:** ensure every screen renders loading skeletons/indicators, true `PILOT_SPEC.md` empty states, inline retryable error alerts preserving user form inputs on failure, semantic landmarks (`header`, `nav`, `main`, skip link), responsive card/table layouts at `320 px`, and clear "Manual settlement — no bank transfer" labelling on `F3`.
3. **Keyboard & focus pass:** verify logical tab order, modal/dialog focus trapping and `Escape` close (if modals exist), no focus hidden behind sticky nav, and zero drag-only controls.
4. **Component/UI tests:** add tests verifying empty/loading/error/denied rendering, `formatInrFromPaise` / `formatIstTimestamp`, accessible field labels/error association, and live-region announcements.

## Process
1. **Explore (read-only):** inspect all `src/app/**` pages and components from `15` and `20`–`23`.
2. **Plan:** reply in ≤6 bullets listing shared UI components, screen gaps found, and responsive layout adjustments.
3. **Tests first:** write component tests for `StatusBadge`, `FormField` error linkage, `formatInrFromPaise` (e.g. `1750000` -> `₹17,500.00`), `formatIstTimestamp`, and key screen empty/error states before editing UI files.
4. **Implement:** create shared UI primitives and update `15`, `20`–`23` screens minimally.
5. **Verify:** run format, lint, strict typecheck, tests, `npm run build` (inspecting bundle sizes), and `npm audit`.
6. **Self-review the diff:** confirm zero client-side business logic bypasses server authorization, zero `dangerouslySetInnerHTML`, and clean minimal CSS/Tailwind.

## Constraints
- Follow `01-AGENT-RULES.md`. Keep UI components plain and readable; do not install bloated component frameworks not in `PLAN.md`.
- Standards for this stage: `02-STANDARDS.md §S4` (WCAG 2.2 AA rules), `§S6` (`Asia/Kolkata` display, paise->INR display), `§S12` (lean mobile bundles).
- Do not build: public branch portals, native mobile app wrappers, dark-pattern pre-checked consent boxes, or custom chart/ERP dashboards (`SCOPE.md`).
- Protected files: do not edit backend security tests or `docs/**`.

## Acceptance (done means)
- [ ] Every `F1`–`F4` page displays distinct loading, `PILOT_SPEC.md`-aligned empty, retryable error, and permission-denied states
- [ ] All inputs have programmatic `<label>`s, clear error text, ≥24×24 px targets, visible focus rings, and non-color-only state indicators
- [ ] Tables/forms reflow cleanly at `320 px` width without horizontal overflow; money displays in INR and timestamps in `Asia/Kolkata`
- [ ] Component tests, format, lint, strict typecheck, Next.js build, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated (`38-ui-states-and-a11y.md`)

## Failure budget
If layout reflow at `320 px`, contrast checks, or component test hydration issues persist after 3 attempts, stop and report exact DOM/CSS blocker.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands & Next.js build route-size output, (3) case IDs supported (`UI readiness for FO-F1..F4`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) human review focus (accessibility semantics, `Asia/Kolkata`/paise display, manual-settlement wording). Propose commit (`feat(ui): ...`) and PR description.

## Stop and ask if
A new UI dependency not in `PLAN.md` appears necessary, or an `F1`–`F4` state label in `PILOT_SPEC.md` conflicts with `SPEC-LOCK.md`.
