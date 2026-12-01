# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-05` — Design and screen specification harmonization (**`COMPLETE`** — `74` unique `SCR-*` rows mapped in [`SCREEN_COVERAGE_REGISTER.md`](../specification-baseline/design/SCREEN_COVERAGE_REGISTER.md): `57` explicit Web routes + `*` fallback = `58` Web rows, `8` Mobile screens, `8` `PROPOSED / NOT_IMPLEMENTED` screens; `21/21` existing `tests/artifacts/**/*.png` indexed with `ASM-DEC-02` `react-native-web` caveat; `63` remaining uncaptured rows marked `NOT_VISUALLY_VERIFIED`; `0` `TBD`; `0` `PENDING_DOC_MIG_05` pointers in `REQUIREMENTS_TRACEABILITY.md`; `UX_UI_SPECIFICATION.md` & `SCREEN_SPECIFICATION_TEMPLATE.md` harmonized; [`OPEN-012`](../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15) visual approval `Pending`, [`CONF-11`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11) `OPEN`)  
**Next Eligible Task:** **`DOC-MIG-06` — Architecture, security & assessment specification harmonization** ONLY  
**Current Merged Baseline on `main`:** `DOC-MIG-01`..`DOC-MIG-05` + `CONF-15` cleanup merged into `main` (pre-migration runtime baseline pinned at `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Owner Decisions Relevant to `DOC-MIG-06` (Fail-Closed If Unanswered)

If the Product Owner has not explicitly resolved any of the `OPEN` conflicts below before `DOC-MIG-06` begins, **do NOT guess or edit runtime code/schema/tests** — document `CODE_OBSERVED` facts accurately at pinned SHA `48394156c20c6eee9fa0082a7247515541bf93ce` (never fabricate `REPRODUCED` unless a test or reproduction check was actually run), and keep unapproved architectural expansions marked `PROPOSAL` / `OPEN_QUESTION`:

1. **`CONF-07` (`P0`, `OPEN`) — Fail-Closed Production Defaults (`VF-01`, `VF-02`):** Inspect `apps/api/src/services/auth-service.js:L12` (`ALLOW_DEMO_PERSONA_LOGIN !== 'false'`) and `apps/api/src/security/tokens.js:L4` (`JWT_SECRET` hardcoded fallback) at pinned SHA `48394156`, record exact `CODE_OBSERVED` findings in `SECURITY_FINDINGS_REGISTER.md`, and specify fail-closed remediation requirements in `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` without editing runtime code.
2. **`CONF-08` (`P1`, `OPEN`) — Missing Root `Dockerfile` (`VF-03`):** Document `docker-compose.yml:L30-32` (`build: context: .`) vs missing `Dockerfile` accurately in `TECHNICAL_DESIGN_BASELINE.md`, `SECURITY_FINDINGS_REGISTER.md`, and active runbook [`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](../DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md).
3. **`CONF-09` (`P2`, `OPEN`) — Unused `Redis 7` ADR Policy (`VF-06`):** Confirm `0` runtime Redis dependencies (`outbox_events` + PostgreSQL + in-memory `rate-limiter.js`) and record a clear ADR comparison (PostgreSQL Outbox vs Redis/BullMQ, `OPEN_QUESTION` / `PROPOSAL` awaiting Owner selection) in `TECHNICAL_DESIGN_BASELINE.md`.
4. **`CONF-06` & `CONF-12` (`P0`, `OPEN`) — RBAC Call-Path Ownership & Assessment Concurrency (`VF-04`, `VF-08..11`):** Inspect `apps/api/src/services/ai-service.js`, `assessment-service.js`, `question-service.js`, `authz-helpers.js`, `outbox-worker.js`, `sql-repositories.js`, `packages/domain/src/question-engine.js`, and `001_canonical_schema.sql` / `002_indexes_and_guards.sql` line-by-line to classify `VF-04..11` strictly with observed evidence (`CODE_OBSERVED`, `REPORTED`, or `TEST_VERIFIED` — never fabricate `REPRODUCED`), and specify remediation/negative-race tests in `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`.
5. **`CONF-11` (`P1`, `OPEN`) — Multiscript Text & Religious Corpus Policy (`VF-05`, `VF-07`, `OPEN-001`, `OPEN-008`):** Harmonize `architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` with `question-engine.js:L666-755` (`VF-05` normalization risk) and `UX_UI_SPECIFICATION.md §§6, 7, 9`, preserving `raw_value`, grading profile flags, and primary religious corpus metadata as `PROPOSAL` / `OPEN_QUESTION`.
6. **`CONF-15` (`RESOLVED`):** Preserve `EduMotion_Specification_Baseline_Pack_v2.1.zip` untouched and unstaged (`??`) in `D:/Experimen/edumotion-comprehensive-review` and keep `docs/specification-baseline/MANIFEST.json` untouched.

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-06` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 7: DOC-MIG-06 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-06 (Architecture, security & assessment specification harmonization) in this session. Do NOT run DOC-MIG-07 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the current migration state first:
   - docs/README.md
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-04, CONF-06..09, CONF-11, CONF-12, CONF-17)
   - docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md
   - Target v2.1 documents to reconcile:
     * docs/specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md
     * docs/specification-baseline/architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md
     * docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md (VF-01..11 pinned code verification)
     * docs/specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md
     * docs/specification-baseline/product/REQUIREMENTS_TRACEABILITY.md (ONLY to resolve PENDING_DOC_MIG_06 pointers — do not alter EM-* definitions or design/*)
   - Active legacy architecture/security/ops docs to absorb & reconcile (keep files in place unless explicitly instructed to archive in DOC-MIG-07):
     * docs/CANONICAL-DATA-MODEL.md, docs/ERD.md, docs/DATABASE-IMPLEMENTATION-PLAN.md
     * docs/BACKEND-IMPLEMENTATION-PLAN.md, docs/API-AND-EVENT-CONTRACTS.md, docs/API-CONTRACT-PLAN.md, docs/API-MOBILE-COMPATIBILITY.md
     * docs/AUTH-RBAC-TENANCY-MATRIX.md, docs/FRONTEND-ARCHITECTURE.md, docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md, docs/QA-ACCEPTANCE-TEST-PLAN.md, docs/ARCHITECTURE-DECISIONS.md
   - Code & contracts to inspect (read-only at pinned SHA 48394156c20c6eee9fa0082a7247515541bf93ce):
     * contracts/openapi-v1.yaml (86 paths), contracts/*.schema.json, contracts/journey-template-catalog.json
     * apps/api/migrations/001_canonical_schema.sql, 002_indexes_and_guards.sql
     * apps/api/src/loopback-app.js, express-alt-app.js, server.js, http/api-v1-router.js, http/middlewares.js, repositories/sql-repositories.js
     * apps/api/src/security/* (tokens.js, password.js, media-validator.js, rate-limiter.js, logger.js, errors.js)
     * apps/api/src/services/* (auth-service.js, authz-helpers.js, ai-service.js, assessment-service.js, question-service.js, journey-service.js, learning-service.js, gamification-service.js, school-admin-service.js, outbox-worker.js)
     * apps/api/src/db/migrate.js, seed.js, backup-restore.js, pool.js
     * packages/domain/src/* (question-engine.js, assessment-engine.js, journey-engine.js, mastery-engine.js, gamification-engine.js, ai-pipeline.js, rbac-engine.js, state-machines.js)
     * packages/services/src/* (http-client, token manager, mock/http adapters) & docker-compose.yml

2. Record Git baseline & verify branch hygiene (NEVER commit directly to main during migration work):
   - Record repo root, current branch, starting HEAD SHA, `git status --short`, and `git remote -v`.
   - Confirm you are on `docs/edumotion-v2.1-migration` with zero dirty tracked changes (detach any sibling worktree cleanly if needed).
   - Preserve untouched and unstaged `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`CONF-15` `RESOLVED`) in `D:/Experimen/edumotion-comprehensive-review`.
   - Preserve `docs/specification-baseline/MANIFEST.json` untouched as the original v2.1 pack checksum record.

3. Audit `VF-01..11` in `docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md` & `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`:
   - Inspect every exact line/call path for `VF-01` through `VF-11` at pinned SHA `48394156c20c6eee9fa0082a7247515541bf93ce`.
   - Record honest evidence labels (`CODE_OBSERVED`, `TEST_VERIFIED`, `REPORTED`, or `MITIGATED_IN_CODE` ONLY if actually verified in source — NEVER label `REPRODUCED` unless a live reproduction command was actually run and observed!).
   - Define concrete remediation specs, negative authorization tests, concurrency/monotonic-revision/submit-expiry race tests, fail-closed startup gates, and `VF-08..11` verification cases in `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`.

4. Harmonize `docs/specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md` & `MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`:
   - Reconcile `TECHNICAL_DESIGN_BASELINE.md` with the implemented Phase 1–4 stack: LoopBack 4 + Express alt portability (`ASM-DEC-08`), PostgreSQL 16 + PGlite dual-driver (`ASM-DEC-09`), `58` SQL tables + append-only triggers (`001`/`002` migrations, `xp_ledger`, `audit_logs`), `86`-path `openapi-v1.yaml` + `ErrorEnvelope` + `Idempotency-Key` + `14` outbox events (`outbox_events` / `processed_events`), `SecureStore` Bearer + single-flight refresh (`API-MOBILE-COMPATIBILITY.md`), frontend/domain layer boundaries (`FRONTEND-ARCHITECTURE.md`), and `14` roles / `32` permissions (`AUTH-RBAC-TENANCY-MATRIX.md`, keeping `CONF-06` `OPEN`).
   - Include concrete Mermaid ERD / state-machine alignment and explicitly separate implemented architecture (`CODE_OBSERVED`) from proposed additive v2.1 schema/endpoints (Curriculum crosswalks, Courses/Assignments, Weighted Gradebook, CBT Proctor, Redis ADR comparison per `CONF-09`, `CONF-08` missing `Dockerfile` gap, `CONF-07` fail-closed startup).
   - Also align `docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` & `README.md` ONLY if correcting inaccurate runtime Redis/Dockerfile/fail-closed claims (`CONF-07`, `CONF-08`, `CONF-09`) — keep all other legacy docs intact for `DOC-MIG-07` archival.
   - Reconcile `MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` with `question-engine.js` (`VF-05` normalization, safe recursive math parser `ASM-DEC-06`) and `UX_UI_SPECIFICATION.md §§6, 7, 9`, keeping multiscript storage/grading/religious-corpus expansion marked `PROPOSAL` / `OPEN_QUESTION` (`CONF-11`, `OPEN-001`, `OPEN-008`).
   - Surgically resolve all `PENDING_DOC_MIG_06` / `REQUIRED_IN_DOC_MIG_06` pointers in `docs/specification-baseline/product/REQUIREMENTS_TRACEABILITY.md` without altering `EM-*` definitions or `design/*`.

5. Update Migration Control Artifacts:
   - Update `docs/README.md` (`architecture/` & `VF-01..11` status -> `COMPLETE`).
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-06` `COMPLETE`, add `MIGRATION_SESSION_REPORT_DOC-MIG-06.md` row).
   - Update `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` for all `DOC-MIG-06` rows.
   - Update `docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md` with `DOC-MIG-06` `CODE_OBSERVED` findings on `CONF-06..09`, `CONF-11`, `CONF-12`, `CONF-17` (keep Owner-gated conflicts `OPEN` unless explicitly decided).
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md`.
   - Update `docs/migration/HANDOFF.md` with ONE copy-ready prompt for `DOC-MIG-07` ONLY (Roadmap, task registry & agent prompt alignment).

6. Validate, Commit, Push & Fast-Forward Merge to `main`:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links/anchors across `README.md` and `docs/**`, zero `file:///` URIs across the repository, zero remaining `PENDING_DOC_MIG_06` / `REQUIRED_IN_DOC_MIG_06` placeholders in `REQUIREMENTS_TRACEABILITY.md`, `0` blank RTM cells, `docs/specification-baseline/MANIFEST.json` untouched, and zero changes to runtime code, `contracts/*`, `source-artifacts/*`, `design/*`, or `prompts/*`.
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push `origin docs/edumotion-v2.1-migration` without force-push, then fast-forward merge `docs/edumotion-v2.1-migration` into `main` in `D:/Experimen/edumotion-comprehensive-review` and push `origin main` without force-push.
   - Ensure `docs/migration/HANDOFF.md` is updated with ONE copy-ready prompt for `DOC-MIG-07` ONLY, and output both the Section 12 session report AND the copy-ready prompt for the next session directly in your final response.
```
