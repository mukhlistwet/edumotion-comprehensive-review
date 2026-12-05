# Audit Comparison and Upgrade Notes — v1 → v2.0 → v2.1

**Reconciled through `DOC-MIG-08`:** `2026-12-05` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)

## 1. Purpose

This file records how the specification pack changed over time. It is a change history and harmonization status note, not an independent audit report and not proof that every source-code observation has been reproduced. The pre-Phase-1 design audit baseline is archived at [`../migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md`](../migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md) *(whose Journey consolidation recommendations became `OWNER_DECISION` [`ADR-001`](product/DECISIONS_AND_OPEN_QUESTIONS.md#1-preserved-legacy-approved-architecture-decisions-adr-001adr-010))*.

## 2. v2.0 changes inherited into v2.1

The v2.0 pack expanded the reference catalog, added source-path observations for EduMotion, added curriculum/LMS/CBT/AI requirements, and introduced more detailed Arabic and regional-script considerations. It also recorded candidate concerns `VF-01` through `VF-07` and added task candidates such as `EM-002b`, `EM-005b`, `EM-012b`, `EM-014b`, `EM-016b`, and `EM-017b`.

**Evidence qualification:** the v2.0 narrative used stronger wording such as “confirmed” and assigned P0/P1 severity, and [`research/REPOSITORY_CATALOG.md §8`](research/REPOSITORY_CATALOG.md#8-pembaruan-v20--repositori-referensi-tambahan-discovery-only--publicly_documented--not_inspected) originally used unpinned `"Terverifikasi (Live-Audited)"` labels. v2.1 treats `VF-01..11` as pinned source observations and `RISK_PATH_CONFIRMED` call paths audited in [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) during `DOC-MIG-06` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` live-reproduced `REPRODUCED` pending `EM-000b..e`), and `DOC-MIG-04` downgraded all unpinned §8 repository claims to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` ([`CONF-16`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-16) `RESOLVED`).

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

## 4. Known limitations & harmonization status (`DOC-MIG-04`..`DOC-MIG-08`)

- **Completed in `DOC-MIG-04`–`DOC-MIG-08` (`2026-12-01`..`2026-12-05`):**
  - `DOC-MIG-04`: All `18` current-product capabilities in [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) (`0` `UNKNOWN` remaining) grounded with `CODE_OBSERVED` file/symbol/line references and `TEST_VERIFIED` automated Vitest evidence (`npm test`: `10/10` files, `44/44` tests PASS at pinned runtime SHA `48394156c20c6eee9fa0082a7247515541bf93ce`); legacy Owner decisions (`ADR-001..010`, `ASM-DEC-01..10`, Phase 2–4 gate approvals, `LEG-OPEN-01..05`) absorbed cleanly into [`product/DECISIONS_AND_OPEN_QUESTIONS.md`](product/DECISIONS_AND_OPEN_QUESTIONS.md) (`CONF-05`); all `7` unpinned §8 repository entries downgraded to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`, and [`research/LICENSE_AND_REUSE_GUARDRAILS.md`](research/LICENSE_AND_REUSE_GUARDRAILS.md) expanded to all `17` cataloged repos (`CONF-16` `RESOLVED`); `CONF-15` duplicate cleanup completed.
  - `DOC-MIG-05`: [`design/SCREEN_COVERAGE_REGISTER.md`](design/SCREEN_COVERAGE_REGISTER.md) harmonized with `74` unique `SCR-*` rows (`57` explicit Web + `*`, `8` Mobile, `8` Proposed), `21/21` on-disk PNGs indexed (`ASM-DEC-02` `react-native-web` caveat), `63` `NOT_VISUALLY_VERIFIED` rows, `10` anchored mini-specs, and `0` RTL/OFL fonts disclosed (`VF-07`).
  - `DOC-MIG-06`: [`architecture/TECHNICAL_DESIGN_BASELINE.md`](architecture/TECHNICAL_DESIGN_BASELINE.md) (`58`-table ERD, `86` OpenAPI paths, `14` outbox events, `ADR-TECH-001`), [`architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) (`I18N-NORM-01..05`), [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) (`VF-01..11` pinned to `48394156`: `7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED`), and [`implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) (`14`-role/`32`-perm matrix + `33` security/assessment test IDs) harmonized.
  - `DOC-MIG-07`: [`implementation/ROADMAP_AND_TASK_REGISTRY.md`](implementation/ROADMAP_AND_TASK_REGISTRY.md) (`43` bounded tasks, acyclic DAG, all `38` hardening/multiscript IDs), [`implementation/IMPLEMENTATION_STATUS.md`](implementation/IMPLEMENTATION_STATUS.md) (`CONF-03` dual-track), [`implementation/EXECUTION_PROTOCOL.md §9`](implementation/EXECUTION_PROTOCOL.md#9-absorbed-architectural-fe-first--portability-invariants-owner_approved-phase-14-strategy--legacy-master-prompt), and stage-separated [`prompts/00..08`](prompts/00_MASTER_PLANNING_PROMPT.md) + [`ALL_AGENT_PROMPTS.md`](prompts/ALL_AGENT_PROMPTS.md) harmonized; `19` absorbed legacy docs archived into `docs/migration/archive/`.
  - `DOC-MIG-08`: Automated cross-document consistency, relative link/anchor, and bidirectional traceability audit passed with `0` errors (`CONF-17` `RESOLVED`).
- **Still open after `DOC-MIG-08` (tracked for `DOC-MIG-09` independent review and Owner decisions):**
  - `DOC-MIG-04`..`08` did not re-run Playwright browser E2E (`test:e2e`, `test:e2e:integration`); `21` existing PNGs in `tests/artifacts/` remain historical `SOURCE_OBSERVED` Phase 4 artifacts and `63` routes/screens remain `NOT_VISUALLY_VERIFIED` pending [`OPEN-012`](product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15).
  - Full pinned-commit source and license audits of external LMS, CBT, and AI reference repositories remain incomplete (`NOT_INSPECTED`, `CONF-14`).
  - Live exploit reproduction (`EM-000b..e`) and runtime remediation (`EM-001..005c`, `EM-011..014b`) for `VF-01`–`VF-11` remain queued behind `CONF-03` authorization.
  - Unresolved Owner product/governance decisions ([`CONF-03..06`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`OPEN-001..012`](product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) remain fail-closed as `OPEN_QUESTION`.

## 5. Combined readiness position (`CONF-03`)

- **Historical Phase 1–4 Baseline:** Phase 1–4 Gate sign-offs ([`../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) *(archived)*, [`../migration/archive/phase-1-4/phase-gates.md`](../migration/archive/phase-1-4/phase-gates.md) *(archived)*) and Phase 4 integration test records ([`../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) *(archived)*) are preserved as historical records of the existing codebase (`48394156c20c6eee9fa0082a7247515541bf93ce`), alongside open technical hardening items `CONF-07..12` audited in `DOC-MIG-06`.
- **v2.1 Target Hardening & Scope Expansion:** Independent final documentation review remains pending (`DOC-MIG-09`). New v2.1 runtime feature implementation remains **NO-GO / `NOT_AUTHORIZED`** until the owner-approved gates in [`README_FIRST.md`](README_FIRST.md#4-no-go-conditions-before-new-target-implementation) are satisfied or an explicit Owner risk/exception decision resolves `CONF-03`.
