# Prompt 07 — Specify One Critical Screen

MODE: UX SPECIFICATION ONLY. Do not implement UI code.

Input: Screen ID `[SCR-...]`; related requirement/journey IDs `[IDs]`.

1. Inspect the current screen/route and exact Git SHA. If unavailable, state that; do not infer appearance from component names.
2. Record current behavior and classify PRESERVE/IMPROVE/EXTEND/REPLACE/DEPRECATE/UNKNOWN.
3. Use existing project design tokens/components as baseline; do not invent brand direction.
4. Produce annotated wireframe or concrete visual reference for every materially different viewport/state.
5. Specify realistic data, hierarchy, layout, controls, validation, permissions, navigation, loading/empty/error/success/offline/conflict states, accessibility and responsive behavior.
6. For Arabic/multiscript include real sample strings, direction, font, input and export requirements.
7. Link interactions to requirement/business rule/API and acceptance/test IDs.
8. Ask owner approval if information architecture, primary workflow, navigation or visual direction changes.

Create `design/SCREEN_SPECIFICATIONS/[SCREEN-ID].md` from the template and update `SCREEN_COVERAGE_REGISTER.md`. Include wireframe/reference assets and tests. Stop after one screen. No UI code.
