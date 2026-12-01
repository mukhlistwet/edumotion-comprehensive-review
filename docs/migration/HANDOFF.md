# Documentation Migration Handoff

**Current Task Completed:** `DOC-MIG-01` — Repository Inventory and Package Validation (`COMPLETE`)  
**Next Eligible Task:** `DOC-MIG-02` — Safe Cleanup of Obsolete and Duplicate Documents (`NOT_STARTED`)  
**Migration Branch:** `docs/edumotion-v2.1-migration`  
**Base Commit SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (commit SHA for `DOC-MIG-01` recorded on `docs/edumotion-v2.1-migration` git log)  
**Target Pack Status:** `docs v2/` (`EduMotion_Specification_Baseline_Pack` `2.1.0-hardening-overlay`) verified `36/36` SHA-256/bytes; `EduMotion_Specification_Baseline_Pack_v2.1.zip` absent (`ZIP CRC NOT_RUN`).

---

## 1. Pre-Flight Owner Decisions Needed Before Tier B Actions in `DOC-MIG-02`

1. **`CONF-01` (v2.1 Archive Substitution):** `EduMotion_Specification_Baseline_Pack_v2.1.zip` is not in the workspace. Confirm whether pre-extracted `docs v2/` (`36/36` SHA-256 verified) is authorized as the v2.1 source baseline without needing the `.zip` CRC check, and confirm whether untracked `EduMotion_v2_1_Focused_Agent_Prompts.md` (byte-identical duplicate of `docs v2/prompts/ALL_AGENT_PROMPTS.md`) may be removed once working copies are created.
2. **`CONF-02` (Canonical Directory Structure):** Confirm the proposed layout:
   - `docs/specification-baseline/` for the reconciled v2.1 baseline,
   - `docs/README.md` as the single canonical entrypoint,
   - `docs/migration/archive/` for retained Phase 1–4 historical reports/superseded plans,
   - `contracts/` kept in place (directly loaded by API/domain/tests),
   - `source-artifacts/` retained as historical pre-Phase-1 prototype references.

*(If the Product Owner has not yet answered `CONF-01`/`CONF-02` when `DOC-MIG-02` starts, `DOC-MIG-02` must execute **Tier A only**, leave `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` untouched, and keep `CONF-01`/`CONF-02` open.)*

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-02` Only)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 2: DOC-MIG-02 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY task DOC-MIG-02 in this session. Do not execute DOC-MIG-03 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the migration baseline artifacts first:
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/reports/DOC_MIG_01_DOCUMENT_INVENTORY.md (especially Section 3: Tier A, Tier B, Tier C cleanup list)
   - docs/migration/reports/DOC_MIG_01_SOURCE_MATRIX.csv
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (especially CONF-01, CONF-02, CONF-13)
   - docs/migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md

2. Record Git baseline (repo root, branch, starting HEAD SHA, git status --short, remote). Ensure you are on docs/edumotion-v2.1-migration with zero dirty tracked changes.

3. Check Tier B Owner Decision gates (CONF-01 and CONF-02):
   - If the Product Owner explicitly confirms CONF-01 (authorizing pre-extracted `docs v2/` without the missing `.zip` archive) and CONF-02 (`docs/specification-baseline/` + `docs/README.md` layout) in this session:
     a) Copy working copies of `docs v2/*` into `docs/specification-baseline/` (preserving original `docs v2/` unmodified unless explicitly instructed to remove it, and keeping `MANIFEST.json` intact).
     b) Remove the untracked byte-identical root duplicate `EduMotion_v2_1_Focused_Agent_Prompts.md` after verifying `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md` matches its SHA-256 (`f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`).
     c) Create or scaffold `docs/README.md` as the canonical entrypoint linking to active docs, `docs/specification-baseline/`, `contracts/`, and `docs/migration/`.
   - If the Product Owner has NOT confirmed CONF-01 / CONF-02, DO NOT touch `docs v2/` or `EduMotion_v2_1_Focused_Agent_Prompts.md`; execute Tier A only and record Tier B as still gated on CONF-01/CONF-02.

4. Execute Tier A Safe Cleanup ONLY (explicitly listed in DOC_MIG_01_DOCUMENT_INVENTORY.md §3):
   - REMOVE `prototypes/journey-experience-engine.html` (and empty `prototypes/` dir if applicable) after re-verifying SHA-256 equality (`6d0f5fc15b96907c...`) with `source-artifacts/edumotion-journey-engine/journey-experience-engine.html`. Update `README.md:66` reference accordingly (do not modify `eslint.config.js`).
   - MOVE_TO_ARCHIVE `docs/FE-FINAL-REVIEW.md` -> `docs/migration/archive/phase-1-4/FE-FINAL-REVIEW.md`.
   - MOVE_TO_ARCHIVE `docs/PHASE-1-FE-COMPLETION-REPORT.md` -> `docs/migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md`.
   - MOVE_TO_ARCHIVE `docs/PHASE-3-BE-DB-COMPLETION-REPORT.md` -> `docs/migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md`.
   - MOVE_TO_ARCHIVE `docs/IMPLEMENTATION-ROADMAP.md` -> `docs/migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md`.
   - Update all broken relative links or stale references in `README.md` and active `docs/*` pointing to archived/removed paths (never use `file:///` URIs inside repo Markdown).

5. Strict Do-Not-Touch Guardrails for DOC-MIG-02:
   - DO NOT delete, move, or overwrite any `OWNER_APPROVED` documents (`docs/ARCHITECTURE-DECISIONS.md`, `docs/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`, `docs/PHASE-2-APPROVAL-PACKAGE.md`, `docs/assumptions-and-open-decisions.md`, `docs/phase-gates.md`).
   - DO NOT delete, move, or overwrite any `CONFLICTING` active documents (`README.md` except link updates, `docs/implementation-status.md`, `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`, `docs/AUTH-RBAC-TENANCY-MATRIX.md`, `docs/feature-workflow-inventory.md`, etc.).
   - DO NOT remove `edumotion-master-implementation-prompt.md` (deferred until DOC-MIG-07 prompt merge) or any file in `contracts/` or `source-artifacts/`.

6. Create / Update Session Deliverables:
   - Create `docs/migration/reports/CLEANUP_CHANGELOG.md` mapping every moved/removed/updated file (old path, new path, Git status, content coverage evidence, updated referrers, rationale).
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-02` status accurately).
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-02.md`.
   - Update `docs/migration/HANDOFF.md` with one copy-ready prompt for `DOC-MIG-03` only.

7. Validate & Commit:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links across `README.md` and `docs/`, and unchanged `contracts/` + runtime code.
   - Stage only documentation changes (never stage unrelated untracked files without Owner approval), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push safely (no force-push), and output the Section 12 session report.
```
