# Prompt 06 — Audit One Current Product Capability

> **Stage:** `AUDIT ONLY` (`Product Preservation / Inventory` — Group A). Do not implement code or redesign existing capabilities.

Input: one bounded capability slice from the `18` grounded capabilities in `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` (e.g., Journey Engine `ADR-001..005`, B2C/Onboarding, B2B School Portal, Parent/Family & Counseling BK, Math/Physics `14` question types `ADR-006..007`, AI Generator `9`-stage pipeline, Mastery vs XP `ADR-008`, Formal Assessment `ADR-009`, Mobile `SecureStore` `ASM-DEC-02`, or OpenAPI `/api/v1` portability `ASM-DEC-08`).

1. Record branch, dirty state, and full HEAD SHA (`48394156c20c6eee9fa0082a7247515541bf93ce`).
2. Inspect routes, navigation, domain modules (`packages/domain/`), schema/migrations (`001`, `002`), services (`@edumotion/services`), API contracts (`contracts/*`), automated tests (`44` Vitest), and visible UI for this slice.
3. Distinguish documented claim, code present (`CODE_OBSERVED`), tested behavior (`TEST_VERIFIED`), and production readiness (`CONF-03` / `CONF-04` / `CONF-05`).
4. Cross-check preserved Owner decisions (`ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`).
5. Reference verified existing PNGs (`tests/artifacts/*`) or mark `NOT_VISUALLY_VERIFIED` with exact reason; preserve `ASM-DEC-02` `react-native-web` caveat.
6. Classify `PRESERVE`, `IMPROVE`, `EXTEND`, `REPLACE`, `DEPRECATE`, or `UNKNOWN`.
7. Never recommend removal or flattening of an existing capability without explicit Owner decision and compatibility impact analysis.

Update `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` and create `implementation/reports/[SLICE]_CURRENT_PRODUCT_AUDIT.md`. Map capability to `EM-*` / `FEAT-*` / QA IDs, `SCR-*` screens, domain/API, tests, data, and Owner decision. Stop after the selected slice.
