# Documentation Migration & Gate Handoff

- **Current Governance Status:** **Product Owner Sign-Off & Gate Release (`COMPLETE` `2026-12-05`)** on `main` / `docs/edumotion-v2.1-migration` (pinned runtime codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)
- **Documentation Migration Program:** **`COMPLETE`** (`DOC-MIG-01`..`DOC-MIG-09` finished; **NO `DOC-MIG-10` exists**)
- **Next Eligible Task:** **`EM-000b`** ONLY (`VF-08` AI Run/Item Ownership & Question-Service Security Reproduction Audit — **docs & isolated reproduction only**, via [`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`](../specification-baseline/prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md))
- **v2.1 Feature Expansion Status:** **`NO-GO / NOT_AUTHORIZED`** until `EM-000b..e` and P0 security hardening complete

---

## 1. Recorded Product Owner Decisions (`OWNER_DECISION`, `2026-12-05`)

1. **Governance & Conflict Gates (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14` -> `RESOLVED`):**
   - [`CONF-03`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03): **Dual-track split approved.** Preserve Phase 1–4 baseline (`48394156`); **`EM-000b..e` AUTHORIZED NOW** (1 task/session); P0 hardening queue **`CONDITIONALLY AUTHORIZED`** after `EM-000b..e` complete (`EM-002 -> EM-002b -> EM-004 -> EM-003 -> EM-005`, then `EM-001 -> EM-001b -> EM-011 -> EM-012 -> EM-014b`); v2.1 feature expansion remains **`NO-GO / NOT_AUTHORIZED`**.
   - [`CONF-04`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-04): Preserve all **`18`** EduMotion capabilities intact and stage the `8` institutional LMS/CBT/RTL screens behind P0 hardening.
   - [`CONF-05`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-05): Re-confirmed `ADR-001..010`, `ASM-DEC-01..10`, and `LEG-OPEN-01..05` with **no overrides**.
   - [`CONF-06`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-06) / `OPEN-003`: Retain **`14`** implemented roles (`enums.js`) + aliases for P0; defer `proctor`/`curriculum_manager`/`examiner` until `EM-012d`; resolve `AppRouter.jsx` `/school/*` guard nuance during P0 RBAC hardening.
   - [`CONF-09`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09): **Option A (PostgreSQL Outbox)** approved in [`ADR-TECH-001`](../specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06); remove unused `redis:7-alpine` (`VF-06`) during P0 hardening.
   - [`CONF-11`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11) / `OPEN-008`: Defer Arabic RTL UI, OFL fonts, Nusantara scripts, and Madrasah corpus (`EM-016..017b`) to Phase 6; prioritize early `VF-05` text comma fix (`EM-005b`).
   - [`CONF-14`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14): **Proprietary** repository license; add root `LICENSE`, `SECURITY.md`, and `THIRD_PARTY_NOTICES` before distribution or font bundling; keep `17` external repos clean-room reference only (do not run `EM-000g` unless later selected).
2. **Product & Policy Decisions (`OPEN-001..012` recorded in [`DECISIONS_AND_OPEN_QUESTIONS.md §6`](../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)):** Current institution types (`SD/SMP/SMA/Univ + B2C + Bimbel`), seeded 3 curricula, 14 question types, mock/deterministic AI (`$1.00` cap + `ADR-PROD-002` draft-only) for P0, Parent Portal + `isMinor` consent gate retained, dual B2C + B2B confirmed, weighted gradebook/AI ingestion/full CBT staged post-P0, and `21` existing `react-native-web` PNGs approved as baseline evidence while queuing `EM-020` (`63` routes) + `EM-021` (native mobile + external PostgreSQL 16).
3. **Technical Remediation & `REV-03` Honesty Caveats Intact:** `CONF-07`, `CONF-08`, and `CONF-12` (`VF-01..11`) remain `OPEN` until `EM-000b..e` + P0 hardening complete. `ASM-DEC-02`, `ASM-DEC-09`, `63/74` `NOT_VISUALLY_VERIFIED` routes, and `4` cross-suite behavioral QA IDs remain intact and unsoftened.
4. **Protected Assets:** Keep [`docs/specification-baseline/MANIFEST.json`](../specification-baseline/MANIFEST.json) (LF SHA-256 `e39b6f6ace21c560988da947c3b1d98f232b791ec2f34a5676db64e2c7cae8e5`) and untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`??`) untouched.

---

## 2. Copy-Ready Prompt for Next Session (`EM-000b` ONLY)

```text
EduMotion — Bounded Security Reproduction Audit (Session: EM-000b ONLY)
MODE: AUDIT & ISOLATED REPRODUCTION ONLY (NO PRODUCTION CODE FIXES)
Target Branch: main (or a dedicated audit branch from current HEAD; verify pinned runtime SHA 48394156c20c6eee9fa0082a7247515541bf93ce has 0 non-doc diffs)
Prerequisite Status: Product Owner authorized EM-000b..e on 2026-12-05 (CONF-03 RESOLVED). Execute ONLY EM-000b in this session.

MANDATORY RULES (FAIL-CLOSED):
1. Follow docs/specification-baseline/prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md strictly for ONE bounded task: EM-000b (VF-08 — AI run/item ownership & question-service tenant isolation).
2. Read:
   - docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md (VF-08)
   - docs/specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md (SEC-NEG-01..05, SEC-NEG-10)
   - docs/specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md (EM-000b)
3. Trace full call paths at pinned baseline 48394156:
   - apps/api/src/http/api-v1-router.js (L151-159)
   - apps/api/src/services/ai-service.js (L52-95, L122, L263-366)
   - apps/api/src/services/question-service.js (L93, L284-345)
   - apps/api/src/services/authz-helpers.js
4. Build and run the smallest safe isolated reproduction (PGlite/memory DB) testing SEC-NEG-01..05 and SEC-NEG-10 (cross-tenant getRun/getItem/cancelRun/retryItem/acceptItemToDraft/rejectItem, null-tenant fallback to 'tenant_cendekia', cross-tenant createNewVersion/archiveQuestion, and unprivileged uploadQuestionMedia).
   - Do NOT implement any runtime fix in apps/* or packages/* in this session.
   - If keeping a permanent test file would exceed audit-only scope, run an isolated/scratch Vitest reproduction or document the exact test plan & command log without modifying production source code.
   - Never mark VF-08 as REPRODUCED without an actually executed command, exact observed response, and exit code.
5. Deliverables:
   - Create docs/specification-baseline/implementation/reports/VF-08_SECURITY_REPRODUCTION.md with full SHA, paths/symbols/lines, preconditions, actor/tenant scope, command, expected vs actual, exit code, impact, confidence, and recommendation for EM-001.
   - Update docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md (VF-08 status: REPRODUCED / PARTIAL / REFUTED with exact test log), ROADMAP_AND_TASK_REGISTRY.md (EM-000b status), docs/README.md (link the new report for 100% nav coverage), and docs/migration/HANDOFF.md (pointing next session to EM-000c ONLY).
6. Hygiene & Protected Assets:
   - Do NOT modify docs/specification-baseline/MANIFEST.json.
   - Keep EduMotion_Specification_Baseline_Pack_v2.1.zip untouched and unstaged (??) — NEVER run git add .
   - Verify 0 broken links/anchors, 100% docs/README.md nav coverage, and git diff --cached --check before committing and pushing.
```