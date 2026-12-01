# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-03` — Reconcile Old Documentation with v2.1 (**`COMPLETE`** — Phase A & Phase B finalized; [`CONF-02`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-02), [`CONF-10`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-10), & [`CONF-13`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-13) `RESOLVED`; `docs/specification-baseline/` `36/36` manifest verified; [`docs/README.md`](../README.md) live; [`CONF-15`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-15) kept `OPEN` with untracked inputs untouched `??`)  
**Next Eligible Task:** **`DOC-MIG-04` — Product and research baseline harmonization** ONLY  
**Current Merged Baseline on `main`:** `DOC-MIG-01` (`a6eac2c3...`), archive revalidation (`7baa2d04...`), `DOC-MIG-02` (`dfe476d5...`), `DOC-MIG-03` Phase A (`5d49234f...`), and `DOC-MIG-03` Phase B (`35e7086...`) merged into `main` (pre-migration `main` was `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Owner Decisions Relevant to `DOC-MIG-04` (Fail-Closed If Unanswered)

If the Product Owner has not explicitly answered any of the `OPEN` decisions below before `DOC-MIG-04` begins, **do NOT guess or silently choose** — preserve implemented facts (`CODE_OBSERVED` / `TEST_VERIFIED`), legacy approved decisions (`OWNER_DECISION`), and v2.1 proposals (`PROPOSAL` / `OPEN_QUESTION`) cleanly side-by-side:

1. **`CONF-03` (`P0`, `OPEN`) — Readiness & Authorization Framing:** Confirm separating (a) Phase 1–4 implemented codebase verification status (pinned commit `48394156` with known gaps `CONF-07..12`) from (b) v2.1 specification hardening scope (`NOT_AUTHORIZED` for new runtime work until P0 security/spec gates pass).
2. **`CONF-04` (`P0`, `OPEN`) — Product Scope Identity:** Confirm whether all implemented Phase 1–4 differentiators (Journey Engine `6` visual templates, `14` interactive Math/Physics types, B2C/B2B/Family, Mastery vs XP separation, Counseling BK) are preserved alongside v2.1 institutional LMS expansions (attendance, assignments/gradebook, formal CBT/proctoring, multiscript, religious corpus) and clarify release scope priority.
3. **`CONF-05` (`P1`, `OPEN`) — Legacy Decisions & `LEG-OPEN-01..05` Confirmation:** Confirm retaining `ADR-001..010` and `ASM-DEC-01..10` as `OWNER_APPROVED` and re-confirm or override provisional `LEG-OPEN-01..05` alongside v2.1 `OPEN-001..012`.
4. **`CONF-06` (`P0`, `OPEN`) — RBAC Role Model:** Confirm keeping the `14` implemented canonical roles (`packages/domain/src/enums.js`) and mapping v2.1 role aliases vs adding `proctor` / tenant `curriculum_manager` (`OPEN-003`).
5. **Supporting `OPEN` Items Touched or Tracked:** `CONF-11` (multiscript/RTL/religious-corpus priority `OPEN-001`/`OPEN-008`), `CONF-14` (missing repo `LICENSE`/governance & unpinned external repo URLs), `CONF-15` (all 3 untracked inputs in `D:/Experimen/edumotion-comprehensive-review` remain `OPEN` and untouched `??`), plus non-Owner technical fixes `CONF-16` (downgrade `REPOSITORY_CATALOG.md §8` overclaims & add 7 missing repos to `LICENSE_AND_REUSE_GUARDRAILS.md`) and `CONF-17` (cross-map `FEAT-*`/`JRN-*`/`QST-*`/`AIQ-*`/`ASM-*`/`PRG-*` to `EM-*` & fix skipped section numbers).

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-04` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 5: DOC-MIG-04 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-04 (Product and research baseline harmonization) in this session. Do NOT run DOC-MIG-05 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the current migration state first:
   - docs/README.md
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-03, CONF-04, CONF-05, CONF-06, CONF-11, CONF-14, CONF-15, CONF-16, CONF-17)
   - docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md

2. Record Git baseline & verify branch hygiene (NEVER commit directly to main during migration work):
   - Record repo root, current branch, starting HEAD SHA, `git status --short`, and `git remote -v`.
   - Confirm you are on `docs/edumotion-v2.1-migration` with zero dirty tracked changes (if currently on `main`, fast-forward/sync and switch to `docs/edumotion-v2.1-migration`).
   - Preserve untouched and unstaged `EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/`, and `EduMotion_v2_1_Focused_Agent_Prompts.md` unless explicitly instructed under CONF-15.
   - Preserve `docs/specification-baseline/MANIFEST.json` untouched as the original v2.1 pack checksum record (do NOT edit or overwrite it).

3. Harmonize `docs/specification-baseline/research/` (and root guide links if needed):
   - Resolve CONF-16 in `docs/specification-baseline/research/REPOSITORY_CATALOG.md`: downgrade unpinned `"Terverifikasi (Live-Audited ...)"` / `"2.261 pytest passing"` / `"Pola yang Diadopsi"` overclaims in §8 to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` candidate patterns until pinned-commit audits occur, and keep all unpinned external repository URLs honestly labeled per `SOURCES_AND_VERIFICATION.md` and `SOURCE_CODE_AUDIT_PROTOCOL.md` (CONF-14).
   - Update `docs/specification-baseline/research/LICENSE_AND_REUSE_GUARDRAILS.md`: add explicit rows and license signals for all 7 §8 repositories (`frappe/lms`, `garudacbt/cbt`, `bobb34/QST`, `robyn-collie/quizweaver`, `mk-knight23/MK-QuizFlow`, `cgrevisse/moodle-qbank_genai`, `vosslab/qti_package_maker`), and note the missing root repository `LICENSE` / `NOTICE` gap (CONF-14).
   - Reconcile `docs/specification-baseline/research/FEATURE_COMPARISON.md` with `docs/FEATURE-WORKFLOW-SPECIFICATION.md` without promoting `PUBLICLY_DOCUMENTED` capabilities to implemented.
   - Defer `docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md` code-path audit (`VF-01..11`) to DOC-MIG-06.

4. Harmonize `docs/specification-baseline/product/` (Fail-Closed on Unapproved Owner Decisions CONF-03..06):
   - Ground `docs/specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` against pinned HEAD SHA source/contracts/tests (`packages/domain/`, `packages/services/`, `apps/web/`, `apps/mobile/`, `apps/api/`, `contracts/`, `tests/`): replace all 16 `UNKNOWN` rows with verified `CODE_OBSERVED` / `TEST_VERIFIED` file paths and explicitly preserve Journey Engine (6 templates, immutable snapshot), B2C/B2B/Family, 14 question types (`essay` -> `worked_solution`), Mastery vs XP separation, and Counseling BK (CONF-04).
   - Absorb CONF-05 legacy Owner decisions into `docs/specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md`: import `ADR-001..010` (`docs/ARCHITECTURE-DECISIONS.md`), `ASM-DEC-01..10` (`docs/assumptions-and-open-decisions.md`), Phase 2–4 gate approvals (`docs/PHASE-2-APPROVAL-PACKAGE.md`, `docs/phase-gates.md`), and legacy `OPEN-01..05` renamed to non-colliding `LEG-OPEN-01..05` (`PROVISIONAL_APPLIED_PHASE_2_4`), alongside v2.1 `ADR-PROD-001..005` and `OPEN-001..012`. Apply any explicit Owner decisions if provided; otherwise mark unapproved CONF-03..06 questions cleanly as `OPEN_QUESTION` / `PROPOSAL`.
   - Harmonize `docs/specification-baseline/product/PRD.md`, `USER_JOURNEYS.md`, `BUSINESS_RULES.md`, `REQUIREMENTS_TRACEABILITY.md`, and `RTM_SCHEMA_AND_COMPLETENESS_RULES.md`:
     * Enforce honest evidence labels (`OWNER_DECISION`, `CODE_OBSERVED`, `TEST_VERIFIED`, `SOURCE_OBSERVED`, `PROPOSAL`, `PUBLICLY_DOCUMENTED`, `OPEN_QUESTION`).
     * Preserve all 14 implemented RBAC roles (`packages/domain/src/enums.js`) and flag v2.1 role differences (`CONF-06`) for Owner confirmation rather than silently replacing them.
     * Reconcile `CONF-03` status notes honestly (separate Phase 1–4 implemented status from v2.1 target hardening `NOT_AUTHORIZED` gate) in `README_FIRST.md` / `AUDIT_COMPARISON_AND_UPGRADE_NOTES.md` / `product/` without erasing historical approvals.
     * Cross-map CONF-17 tested legacy IDs (`FEAT-*`, `JRN-001..015`, `QST-001..010`, `AIQ-001..010`, `ASM-001..008`, `PRG-001..007`) to `EM-*` RTM rows without breaking existing test IDs, respect `RTM_SCHEMA_AND_COMPLETENESS_RULES.md` orphan rules, and fix skipped section headings (`PRD.md` `## 9. -> ## 12.`, `REQUIREMENTS_TRACEABILITY.md` `## 3. -> ## 8.`).

5. Update Migration Control Artifacts:
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-04` `COMPLETE`).
   - Update `docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md` (mark `CONF-16` `RESOLVED`, update `CONF-03..06`, `CONF-14`, `CONF-17` accurately).
   - Update `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` for completed `DOC-MIG-04` rows.
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md`.
   - Update `docs/migration/HANDOFF.md` with ONE copy-ready prompt for `DOC-MIG-05` ONLY (Design and screen specification harmonization).

6. Validate, Commit, Push & Fast-Forward Merge to `main`:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links across `README.md` and `docs/**`, zero `file:///` URIs across the repository, ID/RTM consistency across `product/` and `research/`, `docs/specification-baseline/MANIFEST.json` untouched as original pack checksum record, and zero changes to runtime code or `contracts/*`.
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push `origin docs/edumotion-v2.1-migration` without force-push, then fast-forward merge `docs/edumotion-v2.1-migration` into `main` and push `origin main` without force-push.
   - Ensure `docs/migration/HANDOFF.md` is updated with ONE copy-ready prompt for `DOC-MIG-05` ONLY, and output both the Section 12 session report AND the copy-ready prompt for the next session directly in your final response.
```
