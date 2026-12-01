# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-03` — Reconcile Old Documentation with v2.1 (`PARTIAL` — Phase A reconciliation matrix, `CONF-10`, & `CONF-13` complete; Phase B physical instantiation of `docs/specification-baseline/` + `docs/README.md` blocked on Owner approval of `CONF-02` & `CONF-15`)  
**Next Eligible Task:** Complete **`DOC-MIG-03` (Phase B: Physical Baseline Instantiation & Final Merge Check)** *(so `DOC-MIG-04` can then harmonize `docs/specification-baseline/research/` and `product/`)*  
**Current Merged Baseline on `main`:** `DOC-MIG-01` (`a6eac2c3...`), archive revalidation (`7baa2d04...`), `DOC-MIG-02` (`dfe476d5...`), and `DOC-MIG-03` Phase A (`5d49234f...`) merged into `main` (pre-migration `main` was `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Owner Decisions Blocking `DOC-MIG-03` Phase B (and `DOC-MIG-04`)

Before the next agent creates `docs/specification-baseline/` and `docs/README.md`, the Product Owner needs to confirm:

1. **`CONF-02` (Canonical Directory Layout — `OPEN`):** Approve creating:
   - `docs/specification-baseline/` (working copy of verified `EduMotion_Specification_Baseline_Pack_v2.1.zip` / `docs v2/`),
   - `docs/README.md` (single canonical documentation entrypoint),
   - while keeping `docs/migration/archive/` for retired reports, `contracts/` in place (code-coupled), and `source-artifacts/` as historical visual references.
2. **`CONF-15` (Untracked v2.1 Input Artifact Policy — `OPEN`):** Confirm exact disposition for the three untracked root inputs once `docs/specification-baseline/` exists:
   - `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, `??` untracked — e.g., keep untracked/local, add to `.gitignore`, move to `docs/migration/archive/`, or delete locally?),
   - `docs v2/` (`37` files, `??` untracked — retain untouched or remove once copied into `docs/specification-baseline/`?),
   - `EduMotion_v2_1_Focused_Agent_Prompts.md` (`17,076` B, `??` untracked, byte-identical duplicate of `ALL_AGENT_PROMPTS.md` — remove once `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md` exists?).

*(Tip — quick Owner reply format for starting the next session: e.g. `"Approve CONF-02 (use docs/specification-baseline/ + docs/README.md). For CONF-15: keep EduMotion_Specification_Baseline_Pack_v2.1.zip untracked, remove docs v2/ and EduMotion_v2_1_Focused_Agent_Prompts.md after verifying copies in docs/specification-baseline/."`)*

---

## 2. Copy-Ready Prompt for Next Session (Complete `DOC-MIG-03` Phase B ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 4: Complete DOC-MIG-03 Phase B ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration (synced from main)
Execution policy: Execute ONLY DOC-MIG-03 Phase B in this session to finalize DOC-MIG-03 -> COMPLETE. Do NOT run DOC-MIG-04 or later tasks, and do not modify any runtime source code, database schema, migrations, tests, dependencies, or UI.

1. Read the current migration state first:
   - docs/migration/DOCUMENTATION_MIGRATION_TASKS.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md (CONF-02, CONF-05, CONF-15, CONF-16, CONF-17)
   - docs/migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md
   - docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md

2. Record Git baseline & ensure branch hygiene (NEVER commit directly to main during migration work):
   - Record repo root, current branch, starting HEAD SHA, `git status --short`, and `git remote -v`.
   - Confirm zero dirty tracked changes. If currently on `main`, fast-forward/sync and switch to the migration branch (`git checkout -B docs/edumotion-v2.1-migration main`, or `git checkout docs/edumotion-v2.1-migration` if already ahead/synced with `main`).
   - Preserve untouched & unstaged `EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/`, and `EduMotion_v2_1_Focused_Agent_Prompts.md` unless explicitly authorized under CONF-15.

3. Enforce Owner Gates (CONF-02 & CONF-15) — FAIL CLOSED if CONF-02 is still unapproved:
   - If the Product Owner explicitly approves CONF-02 in the prompt:
     a) Populate `docs/specification-baseline/` with an exact working copy extracted from verified `EduMotion_Specification_Baseline_Pack_v2.1.zip` (or identical `docs v2/`), preserving `docs/specification-baseline/MANIFEST.json` untouched (`36/36` SHA-256 verified) as the original v2.1 pack checksum record.
     b) Create `docs/README.md` as the single canonical documentation entrypoint linking to `docs/specification-baseline/`, active `docs/*.md` pending DOC-MIG-04..07 merges, `contracts/`, `source-artifacts/`, and `docs/migration/`.
     c) Update `README.md` links to reference `docs/README.md` and `docs/specification-baseline/` accurately without altering runtime/deploy instructions yet.
     d) Update `CONF-02` status in `DOC_MIG_01_CONFLICT_REGISTER.md` to `RESOLVED`.
   - Apply ONLY the Owner's explicit CONF-15 instruction for `EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/`, and `EduMotion_v2_1_Focused_Agent_Prompts.md` (and NEVER delete `EduMotion_v2_1_Focused_Agent_Prompts.md` before verifying `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md` SHA-256 `f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`). If CONF-15 was not explicitly answered, leave all three untracked inputs untouched and unstaged (`??`) and keep `CONF-15` `OPEN`.
   - If the Product Owner did NOT approve CONF-02 in this session, stop immediately and report `DOC-MIG-03` `BLOCKED` on `CONF-02`.

4. Finalize DOC-MIG-03 Reconciliation Verification:
   - Update `docs/migration/mappings/LEGACY_TO_V21_MAPPING.md` to replace `PLANNED_PENDING_CONF_02` statuses with verified relative links into `docs/specification-baseline/...`.
   - Confirm all 14 mandatory topics and `CONF-05` legacy Owner decisions (`ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, Phase 2-4 gate approvals) remain intact and traced to their DOC-MIG-04..07 targets.

5. Update Migration Control Artifacts:
   - Update `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` (mark `DOC-MIG-03` `COMPLETE`, `docs/README.md` `COMPLETE`).
   - Update `docs/migration/reports/CLEANUP_CHANGELOG.md` if any CONF-15 untracked file was removed/moved.
   - Create `docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md` (or update the DOC-MIG-03 completion status cleanly).
   - Update `docs/migration/HANDOFF.md` with ONE copy-ready prompt for `DOC-MIG-04` ONLY (Product and research baseline harmonization).

6. Validate & Commit:
   - Verify UTF-8 decoding, balanced Markdown code fences, zero broken relative links across `README.md` and `docs/**`, zero `file:///` URIs across the repository, `36/36` manifest SHA-256 intact inside `docs/specification-baseline/`, and zero changes to runtime code or `contracts/*`.
   - Stage only approved documentation changes (never run `git add .`), review `git diff --cached`, commit on `docs/edumotion-v2.1-migration`, push without force-push, and output the Section 12 session report.
```
