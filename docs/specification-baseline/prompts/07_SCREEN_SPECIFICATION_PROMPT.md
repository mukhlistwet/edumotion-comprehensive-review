# Prompt 07 — Specify One Critical Screen

> **Stage:** `UX DESIGN SPECIFICATION ONLY` (Group B — No UI Code Implementation).

Input: Screen ID `[SCR-...]` (from the `74` registered rows in `design/SCREEN_COVERAGE_REGISTER.md`); related requirement/journey IDs (`EM-*`, `FEAT-*`, `J-*`).

1. Inspect the current screen/route (`apps/web/src/app/AppRouter.jsx`, `apps/mobile/src/screens/MobileScreens.jsx`) and exact Git SHA (`48394156c20c6eee9fa0082a7247515541bf93ce`). If unimplemented (`PROPOSED / NOT_IMPLEMENTED`, e.g., `SCR-TEA-ASM-001`, `SCR-STU-RTL-001`, `SCR-PRO-CBT-001`), state that explicitly; never infer appearance from component names or extrapolate PNGs.
2. Record current behavior and classify `PRESERVE` / `IMPROVE` / `EXTEND` / `REPLACE` / `DEPRECATE` / `UNKNOWN`.
3. Use existing `@edumotion/design-tokens`, Tailwind CSS v4, and `AppShells` as baseline (`ADR-010`). Treat `source-artifacts/*` HTML files as historical visual references only; do not invent new brand direction.
4. Produce annotated wireframe or concrete visual reference for every materially different viewport (`320px`, `375px`, `768px`, `1024px`, `1440px`, `1920px`, Mobile `390x844` noting `ASM-DEC-02` caveat) and state.
5. Specify realistic deterministic fixture data (`packages/services/src/fixtures/v1/*`), hierarchy, layout, controls, validation, role/permission guards (`14` roles / `32` permissions), navigation, loading/empty/error/success/offline/conflict/`401`/`403` states, and accessibility (`>=44x44` targets, keyboard `Tab`/`Escape`, `reducedMotion`, `highContrast`, `textScale`).
6. For Arabic/multiscript (`CONF-11`, `VF-07`, `SCR-STU-RTL-001`) include real sample strings, `dir="rtl"`, `<bdi>` isolation, self-hosted OFL font requirements (`CONF-14`), input/virtual keypad, and export requirements.
7. Link interactions to `EM-*`, `BR-*`, API endpoints, and acceptance/test IDs (`QA`, `SEC-NEG-*`, `ASM-RACE-*`, `I18N-NORM-*`).
8. Request explicit Owner approval (`OPEN-012`) before implementation if visual approval is pending or if IA, primary workflow, navigation, or visual direction changes.

Create `design/SCREEN_SPECIFICATIONS/[SCREEN-ID].md` from `design/SCREEN_SPECIFICATION_TEMPLATE.md` and update `design/SCREEN_COVERAGE_REGISTER.md`. Include wireframe/reference assets and tests. Stop after one screen. No UI code.
