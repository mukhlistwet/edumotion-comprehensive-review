# Documentation Migration Handoff

**Current Task Completed:** `DOC-MIG-02` — Safe Cleanup of Obsolete and Duplicate Documents (`COMPLETE` — Tier A executed; Tier B deferred pending `CONF-02` & `CONF-15`)  
**Next Eligible Task:** `DOC-MIG-03` — Reconcile Old Documentation with v2.1 (`NOT_STARTED`)  
**Migration Branch:** `docs/edumotion-v2.1-migration`  
**Pre-Migration Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (commit history: `DOC-MIG-01` `a6eac2c3...`, archive revalidation `7baa2d04...`, `DOC-MIG-02` recorded on branch log)  
**Target Pack Status:** `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`) & `docs v2/` (`37/37` exact match) verified and untouched (`CONF-01` **`RESOLVED`**).

---

## 1. Pre-Flight Owner Decisions Carried Forward to `DOC-MIG-03`

1. **`CONF-02` (Canonical Directory Structure — `OPEN`):** Required before creating `docs/specification-baseline/` and `docs/README.md`:
   - `docs/specification-baseline/` for the reconciled v2.1 specification baseline,
   - `docs/README.md` as the single canonical documentation entrypoint,
   - `docs/migration/archive/` for retained Phase 1–4 historical reports/superseded plans (already created in `DOC-MIG-02`),
   - `contracts/` kept in place (directly loaded by API/domain/tests),
   - `source-artifacts/` retained as historical pre-Phase-1 prototype references.
2. **`CONF-15` (Untracked v2.1 Input Artifact Policy — `OPEN`):** Confirm exact handling once working copies exist in `docs/specification-baseline/`:
   - `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, `??` untracked — keep untracked/ignored, archive, or remove locally?),
   - `docs v2/` (`37` files, `??` untracked — keep untracked or remove once copied into `docs/specification-baseline/`?),
   - `EduMotion_v2_1_Focused_Agent_Prompts.md` (`17,076` B, `??` untracked, byte-identical duplicate of `ALL_AGENT_PROMPTS.md` — remove after working copy is installed?).

*(Note: If `CONF-02` is still unanswered when `DOC-MIG-03` runs, do NOT create `docs/specification-baseline/` or touch the 3 untracked inputs; complete the read-only document-by-document merge matrix `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` against `docs v2/` + fix remaining `35` `file:///` URIs in `docs/*.md`, mark `DOC-MIG-03` `PARTIAL` / `BLOCKED` on `CONF-02`, and hand off.)*

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-03` Only)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 3: DOC-MIG-03 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY task DOC-MIG-03 in this session. Do not execute DOC-MIG-04 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the migration baseline & cleanup artifacts first:
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/reports/CLEANUP_CHANGELOG.md
   - docs/migration/reports/DOC_MIG_01_DOCUMENT_INVENTORY.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-02, CONF-05, CONF-10, CONF-13, CONF-15)
   - docs/migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md

2. Record Git baseline (repo root, branch, starting HEAD SHA, git status --short, remote). Ensure you are on docs/edumotion-v2.1-migration with zero dirty tracked changes. Never stage, commit, move, or delete EduMotion_Specification_Baseline_Pack_v2.1.zip, docs v2/, or EduMotion_v2_1_Focused_Agent_Prompts.md unless explicitly authorized under CONF-15.

3. Check OPEN Owner gates (CONF-02 & CONF-15) before creating target directories:
   - If the Product Owner explicitly approves CONF-02 (`docs/specification-baseline/` + `docs/README.md` layout):
     a) Copy the verified v2.1 pack (`docs v2/*`) as working baseline files into `docs/specification-baseline/` (preserving `docs/specification-baseline/MANIFEST.json` untouched as original v2.1 pack metadata).
     b) Scaffold/populate `docs/README.md` as the single canonical entrypoint.
     c) Execute any explicitly Owner-approved CONF-15 untracked cleanup (e.g., remove `EduMotion_v2_1_Focused_Agent_Prompts.md` only after verifying `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md` SHA-256 `f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`).
   - If CONF-02 is NOT approved by the Owner in this session:
     - Do NOT create `docs/specification-baseline/` or touch untracked files; perform analysis & create `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` read-only against `docs v2/` and mark `DOC-MIG-03` PARTIAL awaiting CONF-02.

4. Reconcile legacy/current documentation with v2.1 (Document-by-Document Merge Matrix):
   - Create `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` using the required table columns:
     `Legacy/current source | v2.1 source | Unique content found | Conflict | Merge destination | Resolution/status | Evidence`
   - Cover all active legacy `docs/*.md` files, `README.md`, `contracts/*`, `source-artifacts/*`, and `edumotion-master-implementation-prompt.md` (read-only until DOC-MIG-07).
   - Required preservation & reconciliation checks:
     * Preserve all `OWNER_APPROVED` decisions (`ADR-001..010` in `docs/ARCHITECTURE-DECISIONS.md`, `ASM-DEC-01..10`, `OPEN-01..05` in `docs/assumptions-and-open-decisions.md`, and Phase 2-4 approvals in `PHASE-2-APPROVAL-PACKAGE.md` & `phase-gates.md`). Resolve the ID collision between legacy `OPEN-01..05` and v2.1 `OPEN-001..012` cleanly without discarding any legacy resolution.
     * Reconcile persona/user count drift (`13` -> `17` across `14` roles per commit `48394156`, `CONF-10`).
     * Convert the remaining `35` hardcoded Windows `file:///` URIs across the `9` legacy `docs/*.md` files (`CONF-13`) into valid relative links.
     * Distinguish clearly between `CODE_OBSERVED` / `TEST_VERIFIED` existing behavior, `PROPOSAL` (v2.1 target), `INFERENCE`, and `OWNER_DECISION`. Record unresolved contradictions (e.g., `CONF-03`, `CONF-04`, `CONF-06`, `CONF-07..12`) in `DOC_MIG_01_CONFLICT_REGISTER.md` rather than silently choosing.

5. Create / Update Session Deliverables:
   - Create `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md`.
   - Update `docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md` (with any newly surfaced conflicts and updated `CONF-13` status).
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-03` status accurately).
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md`.
   - Update `docs/migration/HANDOFF.md` with one copy-ready prompt for `DOC-MIG-04` only.

6. Validate & Commit:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links, zero remaining `file:///` URIs in migrated/updated files, and zero changes to runtime code or `contracts/*`.
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push without force-push, and output the Section 12 session report.
```
