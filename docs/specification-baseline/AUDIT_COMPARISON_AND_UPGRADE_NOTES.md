# Audit Comparison and Upgrade Notes — v1 → v2.0 → v2.1

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)

## 1. Purpose

This file records how the specification pack changed over time. It is a change history and harmonization status note, not an independent audit report and not proof that every source-code observation has been reproduced. The pre-Phase-1 design audit baseline is archived at [`../migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md`](../migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md) *(whose Journey consolidation recommendations became `OWNER_DECISION` [`ADR-001`](product/DECISIONS_AND_OPEN_QUESTIONS.md#1-preserved-legacy-approved-architecture-decisions-adr-001adr-010))*.

## 2. v2.0 changes inherited into v2.1

The v2.0 pack expanded the reference catalog, added source-path observations for EduMotion, added curriculum/LMS/CBT/AI requirements, and introduced more detailed Arabic and regional-script considerations. It also recorded candidate concerns `VF-01` through `VF-07` and added task candidates such as `EM-002b`, `EM-005b`, `EM-012b`, `EM-014b`, `EM-016b`, and `EM-017b`.

**Evidence qualification:** the v2.0 narrative used stronger wording such as “confirmed” and assigned P0/P1 severity, and [`research/REPOSITORY_CATALOG.md §8`](research/REPOSITORY_CATALOG.md#8-pembaruan-v20--repositori-referensi-tambahan-discovery-only--publicly_documented--not_inspected) originally used unpinned `"Terverifikasi (Live-Audited)"` labels. v2.1 treats `VF-01..11` as reported source observations until the full pinned commit, call path, deployment configuration, and test evidence are reviewed in [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) (`DOC-MIG-06`), and `DOC-MIG-04` downgraded all unpinned §8 repository claims to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` ([`CONF-16`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-16) `RESOLVED`).

## 3. v2.1 hardening corrections

1. Resolved conflicting audit statuses by classifying source inspection as preliminary/partial, not a completed full audit.
2. Replaced the old standalone claim list with a central `VF-01`–`VF-11` finding register and status/evidence taxonomy.
3. Added security reproduction tasks for AI run/item object ownership and assessment authorization.
4. Added assessment snapshot/version pinning, participant eligibility, attempt state transitions, autosave concurrency, and submit/expiry race requirements.
5. Removed universal destructive Arabic folding recommendations. Raw text is preserved; grading normalization is profile-specific, versioned, and tested.
6. Added current-product capability inventory so existing adaptive learning, B2C/B2B, family, academic mastery, gamification, Math/Physics, question types, counseling BK, mobile, and API capabilities are evaluated before replacement or removal.
7. Added RTM completeness schema and bidirectional orphan checks.
8. Added screen-specification template and screen coverage register; prose-only UI policy is not sufficient for visual implementation.
9. Split oversized CBT/session/proctor/offline tasks. Redis/BullMQ is now an ADR decision, not a mandatory assumption.
10. Reworked master planning into an orchestrator and added focused prompts for security reproduction, current-product preservation, single-screen design, and independent gap review.
11. Preserved `MANIFEST.json` untouched as the original extracted pack checksum record (`36/36` files).

## 4. Known limitations & `DOC-MIG-04` harmonization status

- **Completed in `DOC-MIG-04` (`2026-12-01`):**
  - All candidate current-product capabilities in [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) (`18` rows, `0` `UNKNOWN` remaining) are now grounded with `CODE_OBSERVED` file/symbol/line references and `TEST_VERIFIED` automated Vitest evidence (`npm test`: `10/10` files, `44/44` tests PASS at pinned runtime SHA `48394156c20c6eee9fa0082a7247515541bf93ce`).
  - Legacy Owner decisions (`ADR-001..010`, `ASM-DEC-01..10`, Phase 2–4 gate approvals, `LEG-OPEN-01..05`) are absorbed cleanly into [`product/DECISIONS_AND_OPEN_QUESTIONS.md`](product/DECISIONS_AND_OPEN_QUESTIONS.md) (`CONF-05`).
  - All `7` unpinned §8 repository entries in [`research/REPOSITORY_CATALOG.md`](research/REPOSITORY_CATALOG.md) are downgraded to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`, and [`research/LICENSE_AND_REUSE_GUARDRAILS.md`](research/LICENSE_AND_REUSE_GUARDRAILS.md) covers all `17` cataloged repos plus the missing root `LICENSE` / `NOTICE` gap (`CONF-16` `RESOLVED`; `CONF-14` tracked).
- **Still open after `DOC-MIG-04` (tracked for `DOC-MIG-05..09` and Owner review):**
  - `DOC-MIG-04` did not re-run Playwright browser E2E (`test:e2e`, `test:e2e:integration`); existing PNGs in `tests/artifacts/` are historical `SOURCE_OBSERVED` Phase 4 artifacts pending [`DOC-MIG-05`](../migration/DOCUMENTATION_MIGRATION_TASKS.md#3-task-register-doc-mig-01-through-doc-mig-09) screen verification.
  - Full pinned-commit source and license audits of external LMS, CBT, and AI reference repositories remain incomplete (`NOT_INSPECTED`, `CONF-14`).
  - `VF-01`–`VF-11` code-path inspection and reproduction remain deferred to `DOC-MIG-06` (`research/SECURITY_FINDINGS_REGISTER.md`).
  - Screen coverage entries in [`design/SCREEN_COVERAGE_REGISTER.md`](design/SCREEN_COVERAGE_REGISTER.md) remain template rows until `DOC-MIG-05` maps all `57` explicit web routes (`+ *`) and `8` mobile screens.
  - Unresolved Owner product/governance decisions ([`CONF-03..06`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-11`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`CONF-15`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-15), [`OPEN-001..012`](product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) remain fail-closed as `OPEN_QUESTION`.

## 5. Combined readiness position (`CONF-03`)

- **Historical Phase 1–4 Baseline:** Phase 1–4 Gate sign-offs ([`../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) *(archived)*, [`../phase-gates.md`](../migration/archive/phase-1-4/phase-gates.md)) and Phase 4 integration test records ([`../PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md)) are preserved as historical records of the existing codebase (`48394156c20c6eee9fa0082a7247515541bf93ce`), alongside open technical hardening items `CONF-07..12` deferred to `DOC-MIG-06`.
- **v2.1 Target Hardening & Scope Expansion:** Planning and documentation harmonization work may proceed (`DOC-MIG-05..09`). New v2.1 runtime feature implementation remains **NO-GO / `NOT_AUTHORIZED`** until the owner-approved gates in [`README_FIRST.md`](README_FIRST.md#4-no-go-conditions-before-new-target-implementation) are satisfied or an explicit Owner risk/exception decision resolves `CONF-03`.
