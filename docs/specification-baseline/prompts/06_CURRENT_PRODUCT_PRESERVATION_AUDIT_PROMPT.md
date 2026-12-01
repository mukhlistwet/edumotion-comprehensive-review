# Prompt 06 — Audit One Current Product Capability

MODE: INVENTORY/SPECIFICATION ONLY. Do not implement or redesign.

Input: one bounded capability slice, e.g. Journey Engine, B2C, B2B, parent/family, Math/Physics, question types, AI generator, mobile or API contracts.

1. Record branch, dirty state and full HEAD SHA.
2. Inspect routes, navigation, domain modules, schema/migrations, services, API contracts, tests and visible UI for this slice.
3. Distinguish documented claim, code present, tested behavior and production readiness.
4. Capture current screenshots or mark `NOT_VISUALLY_VERIFIED` with reason.
5. Classify `PRESERVE`, `IMPROVE`, `EXTEND`, `REPLACE`, `DEPRECATE` or `UNKNOWN`.
6. Never recommend removal/flattening without explicit owner decision and compatibility analysis.

Update `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` and create `implementation/reports/[SLICE]_CURRENT_PRODUCT_AUDIT.md`. Map capability to requirement, route/screen, domain/API, tests, data and owner decision. Stop after the selected slice.
