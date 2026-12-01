# Documentation Migration Handoff

**Current Task Completed:** `DOC-MIG-01` — Repository Inventory, Archive Revalidation & Package Validation (`COMPLETE`)  
**Next Eligible Task:** `DOC-MIG-02` — Safe Cleanup of Obsolete and Duplicate Documents (`NOT_STARTED`)  
**Migration Branch:** `docs/edumotion-v2.1-migration`  
**Pre-Migration Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (initial `DOC-MIG-01` commit `a6eac2c39960ae2b2853350dd88d0600c45f097b`; revalidation commit recorded on `docs/edumotion-v2.1-migration` git log)  
**Target Pack Status:** `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`) validated (`CRC PASS`, `36/36` manifest SHA-256 `PASS`, `37/37` exact match with `docs v2/`). [`CONF-01`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-01) is **`RESOLVED`**.

---

## 1. Pre-Flight Owner Decisions Still Required Before Tier B Actions in `DOC-MIG-02`

1. **`CONF-02` (Canonical Directory Structure — `OPEN`):** Confirm the proposed layout:
   - `docs/specification-baseline/` for the working copy of the verified v2.1 baseline,
   - `docs/README.md` as the single canonical entrypoint,
   - `docs/migration/archive/` for retained Phase 1–4 historical reports/superseded plans,
   - `contracts/` kept in place (directly loaded by API/domain/tests),
   - `source-artifacts/` retained as historical pre-Phase-1 prototype references.
2. **`CONF-15` (Untracked v2.1 Input Artifact Policy — `OPEN`):** Specify what `DOC-MIG-02` / later sessions may do with the three untracked root inputs once working copies are placed in `docs/specification-baseline/`:
   - `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, `??` untracked — keep untracked/ignored, archive, or remove locally? Never commit/move/delete without approval),
   - `docs v2/` (`37` files, `??` untracked — retain untracked or remove once copied into `docs/specification-baseline/`?),
   - `EduMotion_v2_1_Focused_Agent_Prompts.md` (`17,076` B, `??` untracked, byte-identical duplicate of `ALL_AGENT_PROMPTS.md` — confirm removal after working copy is created).

*(If the Product Owner has not yet answered `CONF-02` / `CONF-15` when `DOC-MIG-02` starts, `DOC-MIG-02` must execute **Tier A only**, leave `EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/`, and `EduMotion_v2_1_Focused_Agent_Prompts.md` untouched and unstaged, and keep `CONF-02` / `CONF-15` open.)*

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
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-01 is RESOLVED; check OPEN Owner gates CONF-02 and CONF-15, plus CONF-13)
   - docs/migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md

2. Record Git baseline (repo root, branch, starting HEAD SHA, git status --short, remote). Ensure you are on docs/edumotion-v2.1-migration with zero dirty tracked changes. Never stage, commit, move, or delete EduMotion_Specification_Baseline_Pack_v2.1.zip, docs v2/, or EduMotion_v2_1_Focused_Agent_Prompts.md unless explicitly authorized under step 3.

3. Check OPEN Owner Decision gates (CONF-02 and CONF-15):
   - If the Product Owner explicitly approves CONF-02 (`docs/specification-baseline/` + `docs/README.md` canonical layout):
     a) Populate `docs/specification-baseline/` with an unmodified working copy extracted from the verified `EduMotion_Specification_Baseline_Pack_v2.1.zip` (or identical `docs v2/`), preserving `docs/specification-baseline/MANIFEST.json` untouched.
     b) Scaffold `docs/README.md` as the single canonical entrypoint linking to active docs, `docs/specification-baseline/`, `contracts/`, and `docs/migration/`.
   - Only if the Product Owner explicitly approves CONF-15 disposal/removal actions:
     a) Remove `EduMotion_v2_1_Focused_Agent_Prompts.md` ONLY after verifying `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md` exists and matches SHA-256 `f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`.
     b) Apply the Owner's exact disposition for `EduMotion_Specification_Baseline_Pack_v2.1.zip` and `docs v2/` (never commit the ZIP without explicit Owner approval).
   - If the Product Owner has NOT answered CONF-02 / CONF-15, leave all three untracked inputs untouched and unstaged, and execute Tier A ONLY.

4. Execute Tier A Safe Cleanup ONLY (listed in DOC_MIG_01_DOCUMENT_INVENTORY.md §3):
   - REMOVE `prototypes/journey-experience-engine.html` (and empty `prototypes/` dir if empty) after re-verifying SHA-256 equality (`6d0f5fc15b96907ca10400810612104c82c09b2781e70c67e6eeffacd55591a1`) with `source-artifacts/edumotion-journey-engine/journey-experience-engine.html`. Update `README.md:66` reference accordingly (do not modify `eslint.config.js`).
   - MOVE_TO_ARCHIVE `docs/FE-FINAL-REVIEW.md` -> `docs/migration/archive/phase-1-4/FE-FINAL-REVIEW.md`.
   - MOVE_TO_ARCHIVE `docs/PHASE-1-FE-COMPLETION-REPORT.md` -> `docs/migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md`.
   - MOVE_TO_ARCHIVE `docs/PHASE-3-BE-DB-COMPLETION-REPORT.md` -> `docs/migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md`.
   - MOVE_TO_ARCHIVE `docs/IMPLEMENTATION-ROADMAP.md` -> `docs/migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md`.
   - Update broken relative links or stale references in `README.md` and active `docs/*` pointing to archived/removed paths (use relative links only inside repo Markdown; never `file:///` URIs).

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
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push without force-push, and output the Section 12 session report.
```
