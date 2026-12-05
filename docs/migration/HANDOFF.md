# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-06` — Architecture, security & assessment specification harmonization (**`COMPLETE`** — `VF-01..11` audited at pinned SHA `48394156` in [`SECURITY_FINDINGS_REGISTER.md`](../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md) with `7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` fabricated `REPRODUCED`; [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](../specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) completed with `14`-role/`32`-perm object matrix, `CFG-FAIL-01..05`, `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`, `AI-HARD-01..03`, `OPS-OUTBOX-01..03`; [`TECHNICAL_DESIGN_BASELINE.md`](../specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md) & [`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](../specification-baseline/architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) harmonized with `58` SQL tables, `86` OpenAPI paths, `14` outbox events, Mermaid `erDiagram` & `stateDiagram-v2`, `ADR-TECH-001` Redis ADR, `I18N-NORM-01..05`; `0` remaining `PENDING_DOC_MIG_06` / `REQUIRED_IN_DOC_MIG_06` in `REQUIREMENTS_TRACEABILITY.md`; targeted `CONF-07..09` notes applied to `README.md` & `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`)
**Next Eligible Task:** **`DOC-MIG-07` — Roadmap, task registry & agent prompt alignment** ONLY
**Current Merged Baseline on `main`:** `DOC-MIG-01`..`DOC-MIG-06` + `CONF-15` cleanup merged into `main` (pre-migration runtime baseline pinned at `48394156c20c6eee9fa0082a7247515541bf93ce`)
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Owner Decisions & Guardrails Relevant to `DOC-MIG-07` (Fail-Closed)

1. **`CONF-03` (`P0`, `OPEN`) — `RELEASE READY` vs `NO-GO` (`IMPLEMENTATION_STATUS.md`):** Preserve the exact separation established in `DOC-MIG-04` and `DOC-MIG-06`: Phase 1–4 codebase (`48394156`, `44/44` Vitest) is verified as the implemented baseline, while `VF-01..11` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`) and unapproved v2.1 LMS/CBT/Multiscript items keep v2.1 target implementation `NOT_AUTHORIZED` (`NO-GO` until `EM-000..002` hardening & Owner decisions clear). Do NOT promote status to `APPROVED_FOR_IMPLEMENTATION`.
2. **`CONF-05` (`P1`, `OPEN`) & `DOC-ROOT-02` (`edumotion-master-implementation-prompt.md`):** Absorb all non-conflicting FE-first, backend-portable (`@edumotion/domain` + `@edumotion/services`), prototype non-authorship, and single-task rules from `edumotion-master-implementation-prompt.md` and `docs/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md` / `docs/phase-gates.md` into `implementation/EXECUTION_PROTOCOL.md`, `prompts/00_MASTER_PLANNING_PROMPT.md`, `prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md`, and `prompts/ALL_AGENT_PROMPTS.md` BEFORE archiving `edumotion-master-implementation-prompt.md` (if archiving) or absorbed Phase 1–4 legacy docs.
3. **`CONF-17` (`P1`, `OPEN`) — Bounded Tasks & Bidirectional IDs (`ROADMAP_AND_TASK_REGISTRY.md`):** Reconcile `ROADMAP_AND_TASK_REGISTRY.md` task IDs (`EM-000..021`, `EM-000a..h`, `EM-002b`, `EM-005b`, `EM-012f`, `EM-014b`, `EM-017b`) with `REQUIREMENTS_TRACEABILITY.md`, `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` test IDs (`CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*`, `OPS-OUTBOX-*`, `I18N-NORM-*`), and `SCREEN_COVERAGE_REGISTER.md` (`SCR-*`). Split/bound any broad tasks so every task is single-session executable with explicit dependencies, acceptance criteria, verification commands, and rollback plan.
4. **Safe Archival of Absorbed Phase 1–4 Legacy Docs:** Move absorbed Phase 1–4 legacy docs (e.g., `ARCHITECTURE-DECISIONS.md`, `phase-gates.md`, `implementation-status.md`, `PHASE-4-INTEGRATION-COMPLETION-REPORT.md`, `QA-ACCEPTANCE-TEST-PLAN.md`, `UX-AND-RESPONSIVE-AUDIT.md`, `route-and-role-matrix.md`, `MOCK-DATA-CATALOG.md`, `AUTH-RBAC-TENANCY-MATRIX.md`, `CANONICAL-DATA-MODEL.md`, `ERD.md`, `DATABASE-IMPLEMENTATION-PLAN.md`, `BACKEND-IMPLEMENTATION-PLAN.md`, `API-AND-EVENT-CONTRACTS.md`, `API-CONTRACT-PLAN.md`, `API-MOBILE-COMPATIBILITY.md`, `FRONTEND-ARCHITECTURE.md`, `IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`, and `edumotion-master-implementation-prompt.md` after constraint absorption) into `docs/migration/archive/` while keeping `docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` active alongside `docs/README.md` & `docs/specification-baseline/`, and updating **every** inbound relative link in `README.md`, `docs/README.md`, `docs/specification-baseline/**`, and `docs/migration/**` so `0` broken links exist!
5. **`CONF-15` (`RESOLVED`):** Preserve `EduMotion_Specification_Baseline_Pack_v2.1.zip` untouched and unstaged (`??`), and keep `docs/specification-baseline/MANIFEST.json` untouched.

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-07` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 8: DOC-MIG-07 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-07 (Roadmap, task registry & agent prompt alignment + safe archival of absorbed Phase 1–4 docs) in this session. Do NOT start DOC-MIG-08 or DOC-MIG-09, and do NOT modify any runtime source code, database schema, migrations, tests, dependencies, contracts/*, source-artifacts/*, research/*, product/*, design/*, or architecture/* (except updating relative links if a referenced legacy doc is archived into docs/migration/archive/).

MANDATORY SESSION RULES (NON-NEGOTIABLE):
1. Strictly ONE task in this session: DOC-MIG-07 ONLY.
2. TEST / VALIDATE before commit: run an automated Python validator verifying UTF-8 decoding, balanced Markdown code fences, 0 broken relative links/anchors across README.md and docs/**, 0 file:/// URIs across the repo, 0 dangling task IDs between REQUIREMENTS_TRACEABILITY.md and ROADMAP_AND_TASK_REGISTRY.md, 0 remaining PENDING_DOC_MIG_07 markers in REQUIREMENTS_TRACEABILITY.md §5.1, docs/specification-baseline/MANIFEST.json untouched (SHA-256 intact), and 0 out-of-scope file modifications.
3. COMMIT & PUSH BRANCH: work on branch docs/edumotion-v2.1-migration (never commit directly on main), stage ONLY explicit DOC-MIG-07 documentation/archive changes (NEVER run git add . so untracked EduMotion_Specification_Baseline_Pack_v2.1.zip stays unstaged ??), verify git diff --cached and git diff --check, commit cleanly, and push to origin docs/edumotion-v2.1-migration (no --force).
4. MERGE TO MAIN & PUSH MAIN: checkout main in D:/Experimen/edumotion-comprehensive-review, run git merge --ff-only docs/edumotion-v2.1-migration, and push origin main (no --force) so main and origin/main stay synced.
5. GIVE PROMPT FOR NEXT SESSION: update docs/migration/HANDOFF.md BEFORE committing with ONE copy-ready prompt for DOC-MIG-08 ONLY (preserving the mandatory TEST -> PUSH -> MERGE MAIN -> NEXT PROMPT rules), and print both the DOC-MIG-07 session report AND the copy-ready DOC-MIG-08 prompt directly in your final chat response.

EXECUTION STEPS FOR DOC-MIG-07:
1. Read current state & inputs:
   - docs/README.md, docs/migration/DOCUMENTATION_MIGRATION_TASKS.md, docs/migration/HANDOFF.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-03, CONF-05, CONF-17)
   - docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md
   - Root master prompt & active Phase 1–4 docs to absorb/archive cleanly:
     * edumotion-master-implementation-prompt.md (DOC-ROOT-02 — absorb unique FE-first, service-facade portability & prototype rules BEFORE archiving to docs/migration/archive/legacy-prompts/)
     * docs/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md, docs/phase-gates.md, docs/implementation-status.md, docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md, and remaining DOC-MIG-04..06 absorbed docs in docs/*.md (keep docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md active at docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md)
   - Target v2.1 implementation/* & prompts/* files to harmonize:
     * docs/specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md
     * docs/specification-baseline/implementation/EXECUTION_PROTOCOL.md
     * docs/specification-baseline/implementation/IMPLEMENTATION_STATUS.md
     * docs/specification-baseline/implementation/HANDOFF_TEMPLATE.md
     * docs/specification-baseline/implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md
     * docs/specification-baseline/prompts/00_MASTER_PLANNING_PROMPT.md through 08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md and ALL_AGENT_PROMPTS.md
     * docs/specification-baseline/product/REQUIREMENTS_TRACEABILITY.md §5.1 (resolve PENDING_DOC_MIG_07 task-orphan check ONLY — do not alter EM-* rows)

2. Harmonize docs/specification-baseline/implementation/*:
   - Reconcile IMPLEMENTATION_STATUS.md with CONF-03 (clearly separate implemented Phase 1–4 baseline at pinned SHA 48394156 + 44/44 Vitest PASS from v2.1 hardening NO-GO / NOT_AUTHORIZED due to VF-01..11 and open Owner decisions CONF-03..06, CONF-09, CONF-11, CONF-14, OPEN-001..012).
   - Reconcile ROADMAP_AND_TASK_REGISTRY.md so EVERY task ID referenced in REQUIREMENTS_TRACEABILITY.md (EM-000a..h, EM-001..021, EM-002b, EM-005b, EM-012f, EM-014b, EM-017b) exists with unique stable ID, single-session bounded scope, explicit prerequisites/dependencies, acceptance criteria, hardening test IDs (CFG-FAIL-*, SEC-NEG-*, ASM-SNAP-*, ASM-RACE-*, AI-HARD-*, OPS-OUTBOX-*, I18N-NORM-*), verification commands, and rollback plan. Split any oversized task into bounded subtasks.
   - Reconcile EXECUTION_PROTOCOL.md, HANDOFF_TEMPLATE.md, and V2_1_CHANGELOG_AND_MERGE_GUIDE.md with legacy FE-first/portability rules, single-task enforcement, and DOC-MIG-01..07 migration history.

3. Harmonize docs/specification-baseline/prompts/* & Archive Absorbed Legacy Docs:
   - Absorb unique constraints from edumotion-master-implementation-prompt.md into 00_MASTER_PLANNING_PROMPT.md, 03_ONE_TASK_IMPLEMENTATION_PROMPT.md (fail-closed single-task guardrails, zero unverified claims, require STOP on open Owner gates), and ALL_AGENT_PROMPTS.md; separate planning/audit prompts (00, 01, 02, 05, 06, 08) cleanly from execution/handoff/screen prompts (03, 04, 07).
   - Safely move absorbed Phase 1–4 legacy docs (and edumotion-master-implementation-prompt.md) into docs/migration/archive/ (preserving docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md as active ops runbook), log every move in docs/migration/reports/CLEANUP_CHANGELOG.md, and update all relative Markdown links across README.md and docs/** so zero broken links remain.

4. Update migration control artifacts (docs/README.md, DOCUMENTATION_MIGRATION_TASKS.md, LEGACY_TO_V21_MAPPING.md, DOC_MIG_01_CONFLICT_REGISTER.md, MIGRATION_SESSION_REPORT_DOC-MIG-07.md, and HANDOFF.md for DOC-MIG-08 ONLY), run full validation (exit code 0), commit & push docs/edumotion-v2.1-migration, fast-forward merge & push main, and output the session report + copy-ready DOC-MIG-08 prompt.
```
