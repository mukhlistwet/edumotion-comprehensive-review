# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-04` — Product and research baseline harmonization (**`COMPLETE`** + Post-`DOC-MIG-04` Safe Cleanup & [`CONF-15`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-15) **`RESOLVED`** — [`CONF-16`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-16) **`RESOLVED`**; all `18` capabilities grounded with `0` `UNKNOWN` at pinned SHA `48394156c20c6eee9fa0082a7247515541bf93ce` + live Vitest `44/44` PASS; `6` `DOC-MIG-04`-absorbed legacy docs archived to `docs/migration/archive/phase-1-4/` leaving `19` active `docs/*.md` for `DOC-MIG-05..07`; redundant untracked `docs v2/` & `EduMotion_v2_1_Focused_Agent_Prompts.md` removed while keeping `EduMotion_Specification_Baseline_Pack_v2.1.zip` locally untracked `??`)  
**Next Eligible Task:** **`DOC-MIG-05` — Design and screen specification harmonization** ONLY  
**Current Merged Baseline on `main`:** `DOC-MIG-01`, archive revalidation, `DOC-MIG-02`, `DOC-MIG-03` Phase A & Phase B, and `DOC-MIG-04` merged into `main` (pre-migration `main` was `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Owner Decisions Relevant to `DOC-MIG-05` (Fail-Closed If Unanswered)

If the Product Owner has not explicitly answered any of the `OPEN` items below before `DOC-MIG-05` begins, **do NOT guess or silently choose** — keep existing Phase 1–4 visual facts grounded (`CODE_OBSERVED` / `SOURCE_OBSERVED` Phase 4 PNGs / `NOT_VISUALLY_VERIFIED`) and mark v2.1 design additions cleanly as `PROPOSAL` / `OPEN_QUESTION`:

1. **`OPEN-012` (`P1`, `OPEN_QUESTION`) — Visual Direction & Screen Approval Gate:** Screen specifications in `design/SCREEN_COVERAGE_REGISTER.md` remain `Pending` Owner approval until reviewed against real Phase 4 screenshots (`tests/artifacts/viewports/` [15] + `tests/artifacts/integration/` [6]), `source-artifacts/` historical prototypes, and responsive/accessibility requirements. Do not mark any screen `VERIFIED` or `APPROVED` without explicit evidence.
2. **`CONF-11` / `OPEN-008` (`P1`, `OPEN`) — Arabic RTL, BiDi & Indonesian Regional Script Scope:** Current UI (`apps/web/index.html`, `theme.css`, `AppShells.jsx`) uses LTR Indonesian Latin (`Nunito` / `Nunito Sans`) + KaTeX (`ASM-DEC-06`, `VF-07`) with zero RTL layout or self-hosted OFL Arabic/Nusantara fonts (`SCR-STU-RTL-001` is `PROPOSAL`). Document RTL/multiscript UI rules as target `PROPOSAL` requirements without claiming implemented support.
3. **`CONF-04` (`P0`, `OPEN`) — Target LMS / CBT Screens vs Implemented Phase 1–4 Screens:** Keep all `57` explicit (`+ *`) Web routes (`AppRouter.jsx`) and `8` Mobile screens (`MobileScreens.jsx`, `App.jsx`) intact; mark proposed screens lacking routes (e.g., Assignment/Submission, CBT Proctor Console, Weighted Gradebook, Arabic/Regional RTL Preview `SCR-STU-RTL-001`) honestly as `PROPOSED / NOT_IMPLEMENTED`.
4. **`CONF-06` (`P0`, `OPEN`) — Role Guards on Routes (`RoleScopeGuard.jsx`):** Map routes strictly to the `14` implemented roles / `32` permissions in `packages/domain/src/enums.js` and `docs/route-and-role-matrix.md`, noting proposed `Proctor` / tenant `Curriculum Manager` mappings (`OPEN-003`) as `OPEN_QUESTION`.
5. **`CONF-15` (`RESOLVED`):** Redundant `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` were removed; preserve ONLY `EduMotion_Specification_Baseline_Pack_v2.1.zip` untouched & unstaged (`??`) in `D:/Experimen/edumotion-comprehensive-review`.

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-05` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 6: DOC-MIG-05 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-05 (Design and screen specification harmonization) in this session. Do NOT run DOC-MIG-06 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the current migration state first:
   - docs/README.md
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-04, CONF-06, CONF-11, CONF-17)
   - docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md
   - docs/migration/reports/CLEANUP_CHANGELOG.md (§5 Post-DOC-MIG-04 archive & CONF-15 closure)
   - Design sources to reconcile:
     * docs/specification-baseline/design/UX_UI_SPECIFICATION.md
     * docs/specification-baseline/design/SCREEN_SPECIFICATION_TEMPLATE.md
     * docs/specification-baseline/design/SCREEN_COVERAGE_REGISTER.md
     * docs/route-and-role-matrix.md
     * docs/UX-AND-RESPONSIVE-AUDIT.md
     * docs/MOCK-DATA-CATALOG.md
     * docs/FRONTEND-ARCHITECTURE.md (design-token/Tailwind UI rules only — leave architecture/ for DOC-MIG-06)
     * docs/specification-baseline/product/REQUIREMENTS_TRACEABILITY.md & USER_JOURNEYS.md (for SCR-* ID alignment)
     * Code/assets to inspect (read-only): apps/web/src/app/AppRouter.jsx, apps/web/src/app/AppShells.jsx, apps/web/src/app/RoleScopeGuard.jsx, apps/web/src/styles/theme.css, apps/web/index.html, packages/design-tokens/, apps/mobile/App.jsx, apps/mobile/src/screens/MobileScreens.jsx, tests/artifacts/viewports/ (15 PNGs), tests/artifacts/integration/ (6 PNGs), and source-artifacts/* historical visual specs.

2. Record Git baseline & verify branch hygiene (NEVER commit directly to main during migration work):
   - Record repo root, current branch, starting HEAD SHA, `git status --short`, and `git remote -v`.
   - Confirm you are on `docs/edumotion-v2.1-migration` with zero dirty tracked changes (if a sibling worktree holds the branch cleanly or you are on main/detached, switch cleanly to `docs/edumotion-v2.1-migration`).
   - Preserve untouched and unstaged `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`CONF-15` `RESOLVED` local backup in primary worktree).
   - Preserve `docs/specification-baseline/MANIFEST.json` untouched as the original v2.1 pack checksum record (do NOT edit or overwrite it).

3. Harmonize `docs/specification-baseline/design/SCREEN_COVERAGE_REGISTER.md`:
   - Replace the 8 placeholder `TBD` rows with an exhaustive, exact source-verified route and screen inventory (`CODE_OBSERVED` at pinned codebase SHA `48394156c20c6eee9fa0082a7247515541bf93ce`):
     * All `57` explicit Web routes + `*` fallback from `apps/web/src/app/AppRouter.jsx` (`8` Public/Auth, `20` Student, `6` Studio, `12` School, `11` Platform Admin, `1` `*` 404).
     * All `8` Mobile screens from `apps/mobile/src/screens/MobileScreens.jsx` & `apps/mobile/App.jsx` (`MobileAuthScreen`, `MobileHomeScreen`, `MobileJourneyScreen`, `MobilePracticeExamScreen`, `MobileMasteryScreen`, `MobileLeaderboardScreen`, `MobileParentScreen`, `MobileProfileScreen`).
     * Proposed unimplemented v2.1 screens (such as `SCR-STU-RTL-001` Arabic/regional-script preview, proposed Assignment/Submission, Weighted Gradebook, CBT Proctor console) clearly labeled `PROPOSED / NOT_IMPLEMENTED` (`CONF-04`, `CONF-11`).
   - Assign stable, unique `SCR-*` IDs and map every row cleanly to:
     `Screen ID | Screen Name | Platform & Route/Tab | Allowed Role(s) & Guard (14 canonical roles + OPEN-003 alias notes) | Journey ID(s) (`J-01..14`) | Requirement ID(s) (`EM-*` & `FEAT-*`) | Component(s) & Domain/API Dependencies | Fixture & Interactive States (`normal`, `loading`, `empty`, `error`, `401`, `403`, `locked`) | Visual Reference (`tests/artifacts/...` exact relative path OR `NOT_VISUALLY_VERIFIED`; optional `source-artifacts/` historical ref) | Responsive / RTL / A11y Status | Approval (`Pending` / `OPEN-012`) & Implementation Status`
   - Never invent or extrapolate screenshots: cite ONLY the exact 21 PNG files verified on disk in `tests/artifacts/viewports/` (15) and `tests/artifacts/integration/` (6) (preserving `ASM-DEC-02` `react-native-web` `390x844` simulation caveat), and mark all remaining routes/screens honestly as `NOT_VISUALLY_VERIFIED`.

4. Harmonize `docs/specification-baseline/design/UX_UI_SPECIFICATION.md` and `SCREEN_SPECIFICATION_TEMPLATE.md`:
   - Reconcile `UX_UI_SPECIFICATION.md` with implemented `@edumotion/design-tokens`, Tailwind CSS v4 (`ADR-010`), `theme.css` (`reducedMotion`, `highContrast`, `textScale`, `min-h-11` / `>=44px` touch targets), `AppShells.jsx` (Desktop Sidebar, Tablet Drawer, Mobile Bottom Nav), `6` Journey visual renderers (`JourneyRenderers.jsx`), `14` Question renderers + keyboard/touch alternatives (`QuestionRenderer.jsx`, `MobileQuestionCard.jsx`, `MathInput.jsx`, `FormulaBlock.jsx`), `8` deterministic JSON fixtures / `17` personas (`MOCK-DATA-CATALOG.md`), and `UX-AND-RESPONSIVE-AUDIT.md` (`320px`, `375px`, `768px`, `1024px`, `1440px`, `1920px` + `390x844`).
   - Document `CONF-11` / `VF-07` gap honestly: current `apps/web/index.html` loads `Nunito` / `Nunito Sans` + KaTeX only (`0` RTL CSS, `0` self-hosted OFL Arabic/Javanese/Sundanese/Balinese fonts); keep Arabic RTL, `<bdi>` mixed-direction isolation, and regional-script rendering rules clearly marked `PROPOSAL` / `OPEN_QUESTION` (`OPEN-008`).
   - Reference historical visual prototypes under `source-artifacts/` (`edumotion_design/`, `edumotion_quiz_templates/`, `edumotion-interactive-gallery/`, `edumotion-question-builder/`, `edumotion-ai-question-generator/`, `edumotion-journey-engine/`, and `ADR-001`-superseded `edumotion-achievement-path/` & `edumotion-achievement-adventure/`) explicitly as non-authoritative historical visual references (`KEEP_HISTORICAL_REFERENCE`).
   - Update `SCREEN_SPECIFICATION_TEMPLATE.md` to support both implemented Web/Mobile specs (`SCR-*`, `EM-*`, `FEAT-*`, `J-*`, Tailwind tokens, 6 breakpoints + `390x844`, `tests/artifacts/` visual sign-off) and target `CONF-11` RTL/BiDi checks without breaking existing fields, and add concise completed example/anchored screen specs for critical flows inside `design/` or `SCREEN_COVERAGE_REGISTER.md` as appropriate.
   - Update `Screen ID` references (`PENDING_DOC_MIG_05: ...`) in `docs/specification-baseline/product/REQUIREMENTS_TRACEABILITY.md` ONLY if strictly resolving the `SCR-*` pointers created in `DOC-MIG-04` (do not alter `EM-*` definitions or `research/`).

5. Update Migration Control Artifacts:
   - Update `docs/README.md` (`design/` status -> `COMPLETE`).
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-05` `COMPLETE`, add `MIGRATION_SESSION_REPORT_DOC-MIG-05.md` row).
   - Update `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` for `DOC-MIG-05` rows (`UX-AND-RESPONSIVE-AUDIT.md`, `route-and-role-matrix.md`, `MOCK-DATA-CATALOG.md` design refs, `source-artifacts/*`, `design/*`).
   - Update `docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md` if `CONF-11` or `CONF-17` design notes change (keep `CONF-03..09`, `CONF-11`, `CONF-12`, `CONF-14`, `CONF-15`, `CONF-17` fail-closed until their owning waves/Owner decisions).
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md`.
   - Update `docs/migration/HANDOFF.md` with ONE copy-ready prompt for `DOC-MIG-06` ONLY (Architecture, security & assessment specification harmonization).

6. Validate, Commit, Push & Fast-Forward Merge to `main`:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links/anchors across `README.md` and `docs/**`, zero `file:///` URIs across the repository, exact `57` explicit (`+ *`) Web routes + `8` Mobile screens covered in `SCREEN_COVERAGE_REGISTER.md`, all `21` existing `tests/artifacts/**/*.png` paths resolved and zero fabricated screenshot paths, `docs/specification-baseline/MANIFEST.json` untouched, and zero changes to runtime code, `contracts/*`, `source-artifacts/*`, `architecture/*`, `implementation/*`, or `prompts/*`.
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push `origin docs/edumotion-v2.1-migration` without force-push, then fast-forward merge `docs/edumotion-v2.1-migration` into `main` in `D:/Experimen/edumotion-comprehensive-review` and push `origin main` without force-push.
   - Ensure `docs/migration/HANDOFF.md` is updated with ONE copy-ready prompt for `DOC-MIG-06` ONLY, and output both the Section 12 session report AND the copy-ready prompt for the next session directly in your final response.
```
