# Documentation Cleanup Changelog (`DOC-MIG-02`)

**Executed At:** 2026-12-01T21:35+07:00  
**Branch:** `docs/edumotion-v2.1-migration`  
**Starting `HEAD` SHA:** `7baa2d04443a46b90a78385dba13a84349cbedc0`  
**Scope Executed:** **Tier A Safe Cleanup ONLY** (`5` actions: `1` duplicate removal + `4` historical/superseded document archives + surgical path/link updates on `4` active referrers).  
**Owner-Gated Tier B Status:** Not executed in this session because Product Owner decisions [`CONF-02`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-02) (canonical layout) and [`CONF-15`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-15) (untracked input disposal/tracking) remain `OPEN`.

---

## 1. Removed & Archived Documents (Tier A — 5 / 5)

| Doc ID | Old Path | New Path / Disposition | Git Status | Content Coverage & Verification Evidence | Referrers Updated | Deferred / Non-Broken Referrers | Rationale |
|---|---|---|---|---|---|---|---|
| `DOC-PRO-01` | `prototypes/journey-experience-engine.html` | `REMOVED` — canonical copy retained at [`source-artifacts/edumotion-journey-engine/journey-experience-engine.html`](../../../source-artifacts/edumotion-journey-engine/journey-experience-engine.html) | `D  prototypes/journey-experience-engine.html` | Byte-for-byte identical (`21,281` B, SHA-256 `6d0f5fc15b96907ca10400810612104c82c09b2781e70c67e6eeffacd55591a1`); zero unique bytes. | [`README.md`](../../../README.md#L66) | [`eslint.config.js`](../../../eslint.config.js#L16) (`'prototypes/**'` ignore glob left untouched per non-code rule); [`source-artifacts/edumotion-journey-engine/README.md`](../../../source-artifacts/edumotion-journey-engine/README.md) & spec refer to sibling copy. | Eliminates exact duplicate HTML prototype creating a parallel root folder. |
| `DOC-LEG-12` | `docs/FE-FINAL-REVIEW.md` | [`docs/migration/archive/phase-1-4/FE-FINAL-REVIEW.md`](../archive/phase-1-4/FE-FINAL-REVIEW.md) | `R  docs/FE-FINAL-REVIEW.md -> docs/migration/archive/phase-1-4/FE-FINAL-REVIEW.md` | Full text preserved (`FE-REV-01..06` audit findings + Phase 2 archive banner added). `0` internal links broken. | [`docs/migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md), [`docs/implementation-status.md`](../../implementation-status.md), [`docs/phase-gates.md`](../../phase-gates.md) | `edumotion-master-implementation-prompt.md` (legacy prompt frozen until `DOC-MIG-07`). | Historical Phase 2 closure milestone moved out of active `docs/` into archive. |
| `DOC-LEG-19` | `docs/PHASE-1-FE-COMPLETION-REPORT.md` | [`docs/migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md`](../archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md) | `R  docs/PHASE-1-FE-COMPLETION-REPORT.md -> docs/migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md` | Full text preserved + archive banner; `3` `file:///` URIs converted to portable relative links (`MOCK-DATA-CATALOG.md`, `assumptions-and-open-decisions.md`, `phase-gates.md`). | [`README.md`](../../../README.md#L403), [`docs/implementation-status.md`](../../implementation-status.md), [`docs/phase-gates.md`](../../phase-gates.md) | `edumotion-master-implementation-prompt.md` (deferred to `DOC-MIG-07`). | Historical Phase 1 milestone snapshot archived with intact audit evidence. |
| `DOC-LEG-21` | `docs/PHASE-3-BE-DB-COMPLETION-REPORT.md` | [`docs/migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md`](../archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md) | `R  docs/PHASE-3-BE-DB-COMPLETION-REPORT.md -> docs/migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md` | Full text preserved + archive banner (noting stale `13 user` count vs `17` in `48394156`); `8` `file:///` URIs converted to portable relative links (`apps/api/*`, `contracts/*`, `docker-compose.yml`, `tests/*`). | [`README.md`](../../../README.md#L403), [`docs/implementation-status.md`](../../implementation-status.md), [`docs/phase-gates.md`](../../phase-gates.md) | `edumotion-master-implementation-prompt.md` (deferred to `DOC-MIG-07`). | Historical Phase 3 milestone snapshot archived to remove competing status/count claims from active `docs/`. |
| `DOC-LEG-16` | `docs/IMPLEMENTATION-ROADMAP.md` | [`docs/migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md`](../archive/legacy-plans/IMPLEMENTATION-ROADMAP.md) | `R  docs/IMPLEMENTATION-ROADMAP.md -> docs/migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md` | Full `37`-line pre-Phase-1 text preserved + archive banner; durable principles already covered in `IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md` & `ARCHITECTURE-DECISIONS.md`. | None needed (`0` code/test refs; `0` active `docs/` refs) | `edumotion-master-implementation-prompt.md` (`1` historical mention, deferred to `DOC-MIG-07`). | Superseded pre-Phase-1 outline archived to avoid confusion with v2.1 `ROADMAP_AND_TASK_REGISTRY.md`. |

---

## 2. Surgical Reference Updates in Active Documentation

Only exact path/link targets affected by Tier A actions were updated; **zero** owner approvals, architectural decisions, or status assessments were rewritten in this cleanup step (reconciliation happens in `DOC-MIG-03`..`07`):

| File Updated | Lines | Old Reference | New Reference | Content Integrity Check |
|---|---|---|---|---|
| [`README.md`](../../../README.md) | L66 | ``- `prototypes/` & `source-artifacts/`: ...`` | Updated to point directly to `source-artifacts/` (including Journey Experience Engine) without referencing deleted `prototypes/`. | Preserved all other README sections unchanged. |
| [`README.md`](../../../README.md) | L403 | Plain code paths to `docs/PHASE-1-FE-COMPLETION-REPORT.md` and `docs/PHASE-3-BE-DB-COMPLETION-REPORT.md` | Relative links to `docs/migration/archive/phase-1-4/...` *(arsip)* and active `docs/PHASE-2-APPROVAL-PACKAGE.md`, `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`. | All links resolve cleanly. |
| [`docs/PHASE-2-APPROVAL-PACKAGE.md` *(archived)*](../archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) | L13 | Hardcoded local `file:///` link targeting `docs/FE-FINAL-REVIEW.md` | Relative link targeting `FE-FINAL-REVIEW.md` | Owner approval statement preserved verbatim; remaining `14` `file:///` links to non-moved files converted in `DOC-MIG-03`. |
| [`docs/implementation-status.md`](../../implementation-status.md) | L24, L27, L32 | Unlinked filenames `PHASE-1-FE-COMPLETION-REPORT.md`, `FE-FINAL-REVIEW.md`, `PHASE-3-BE-DB-COMPLETION-REPORT.md` | Relative links to `migration/archive/phase-1-4/...` *(arsip)*. | Conflicting `RELEASE READY` status preserved untouched for `DOC-MIG-03`/`04` reconciliation. |
| [`docs/phase-gates.md`](../../phase-gates.md) | L23, L29, L43 | Old `docs/...` paths to the 3 archived Phase 1–3 docs | Relative links to `migration/archive/phase-1-4/...` *(arsip)*. | Gate approval records preserved verbatim. |

---

## 3. `file:///` URI Reduction Progress (`CONF-13`)

- Baseline count identified in `DOC-MIG-01`: **`47`** hardcoded Windows `file:///d:/Experimen/edumotion-comprehensive-review/...` URIs across `11` files in `docs/`.
- Fixed in `DOC-MIG-02`: **`12`** URIs converted to portable relative links (`3` in archived `PHASE-1-FE-COMPLETION-REPORT.md`, `8` in archived `PHASE-3-BE-DB-COMPLETION-REPORT.md`, `1` in `PHASE-2-APPROVAL-PACKAGE.md:13`).
- Remaining count in active untouched `docs/*.md`: **`35`** URIs across `9` files (`API-CONTRACT-PLAN.md` [4], `API-MOBILE-COMPATIBILITY.md` [4], `AUTH-RBAC-TENANCY-MATRIX.md` [2], `DATABASE-IMPLEMENTATION-PLAN.md` [1], `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` [3], `FRONTEND-ARCHITECTURE.md` [3], `PHASE-2-APPROVAL-PACKAGE.md` [14], `PHASE-4-INTEGRATION-COMPLETION-REPORT.md` [1], `implementation-status.md` [3]) — deferred to `DOC-MIG-03` reconciliation.

---

## 4. Untouched & Protected Categories (Tier B & Tier C Verification)

| Category | Protected Artifacts | Action in `DOC-MIG-02` |
|---|---|---|
| **Tier B (Owner Gate `CONF-02` & `CONF-15` `OPEN`)** | `EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/` (37 files), `EduMotion_v2_1_Focused_Agent_Prompts.md` | **UNTOUCHED & UNSTAGED** (`??`). No `docs/specification-baseline/` or `docs/README.md` created without Owner approval. |
| **`OWNER_APPROVED` Docs** | `docs/ARCHITECTURE-DECISIONS.md`, `docs/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`, `docs/PHASE-2-APPROVAL-PACKAGE.md` (content), `docs/assumptions-and-open-decisions.md`, `docs/phase-gates.md` (content) | Preserved intact (only 4 archived-target link paths updated). |
| **`CONFLICTING` Active Docs** | `docs/API-CONTRACT-PLAN.md`, `docs/AUTH-RBAC-TENANCY-MATRIX.md`, `docs/COMPREHENSIVE-AUDIT-AND-REVIEW.md`, `docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`, `docs/MOCK-DATA-CATALOG.md`, `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`, `docs/feature-workflow-inventory.md`, `docs/implementation-status.md` (content), `docs/route-and-role-matrix.md` | Preserved for `DOC-MIG-03`..`06` reconciliation. |
| **Legacy Master Prompt** | `edumotion-master-implementation-prompt.md` | Preserved untouched until `DOC-MIG-07` merges useful constraints into v2.1 prompts. |
| **Code-Coupled Contracts & Source Artifacts** | `contracts/*` (`5` files), `source-artifacts/*` (`24` files), runtime code (`apps/`, `packages/`, `tests/`, `eslint.config.js`) | **UNTOUCHED** (`0` modifications). |

---

## 5. Post-`DOC-MIG-04` Safe Archival & `CONF-15` Duplicate Cleanup (`2026-12-01`)

Following Product Owner approval after `DOC-MIG-04` completion, the `6` legacy documents fully absorbed into `docs/specification-baseline/product/` and `research/` were archived via `git mv`, and redundant untracked `CONF-15` duplicates in `D:/Experimen/edumotion-comprehensive-review` were removed while preserving the `.zip` archive locally:

### 5.1 Archived `DOC-MIG-04`-Absorbed Legacy Documents (`6` Files via `git mv`)
| Doc ID | Old Path | New Archive Path | Harmonized Destination & Provenance |
|---|---|---|---|
| `DOC-LEG-08` | `docs/COMPREHENSIVE-AUDIT-AND-REVIEW.md` | [`docs/migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md`](../archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md) | [`AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`](../../specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md), [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../../specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) |
| `DOC-LEG-14` | `docs/FEATURE-WORKFLOW-SPECIFICATION.md` | [`docs/migration/archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md`](../archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md) | [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../../specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md), [`PRD.md`](../../specification-baseline/product/PRD.md), [`USER_JOURNEYS.md`](../../specification-baseline/product/USER_JOURNEYS.md), [`FEATURE_COMPARISON.md`](../../specification-baseline/research/FEATURE_COMPARISON.md) |
| `DOC-LEG-26` | `docs/feature-workflow-inventory.md` | [`docs/migration/archive/phase-1-4/feature-workflow-inventory.md`](../archive/phase-1-4/feature-workflow-inventory.md) | [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../../specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md), [`REQUIREMENTS_TRACEABILITY.md §3.1`](../../specification-baseline/product/REQUIREMENTS_TRACEABILITY.md#31-all-37-legacy-feat--feature-groups-docsfeature-workflow-inventorymd--fe-to-api-traceabilitymd) |
| `DOC-LEG-13` | `docs/FE-TO-API-TRACEABILITY.md` | [`docs/migration/archive/phase-1-4/FE-TO-API-TRACEABILITY.md`](../archive/phase-1-4/FE-TO-API-TRACEABILITY.md) | [`REQUIREMENTS_TRACEABILITY.md`](../../specification-baseline/product/REQUIREMENTS_TRACEABILITY.md) |
| `DOC-LEG-25` | `docs/assumptions-and-open-decisions.md` | [`docs/migration/archive/phase-1-4/assumptions-and-open-decisions.md`](../archive/phase-1-4/assumptions-and-open-decisions.md) | [`DECISIONS_AND_OPEN_QUESTIONS.md §§2–4`](../../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md) (`ASM-DEC-01..10`, `LEG-OPEN-01..05`) |
| `DOC-LEG-20` | `docs/PHASE-2-APPROVAL-PACKAGE.md` | [`docs/migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) | [`DECISIONS_AND_OPEN_QUESTIONS.md §3`](../../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#3-historical-phase-14-owner-gate-approvals--readiness-reconciliation-conf-03-open_question) (internal links updated for archive depth) |

### 5.2 Untracked `CONF-15` Cleanup (`CONF-15` -> **`RESOLVED`**)
- **`docs v2/` (`37` untracked files):** Removed from `D:/Experimen/edumotion-comprehensive-review` after confirming `37/37` files matched verified `EduMotion_Specification_Baseline_Pack_v2.1.zip` and `docs/specification-baseline/` is tracked in Git.
- **`EduMotion_v2_1_Focused_Agent_Prompts.md` (`17,076` B, SHA-256 `f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`):** Removed from `D:/Experimen/edumotion-comprehensive-review`; byte-identical copy preserved in [`docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md`](../../specification-baseline/prompts/ALL_AGENT_PROMPTS.md).
- **`EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`):** **PRESERVED** locally untracked & unstaged (`??`) in `D:/Experimen/edumotion-comprehensive-review` as local backup per Owner instruction.
- **Remaining Active `docs/*.md` (`19` Files):** Kept in place for `DOC-MIG-05` (`UX-AND-RESPONSIVE-AUDIT.md`, `route-and-role-matrix.md`, `MOCK-DATA-CATALOG.md`), `DOC-MIG-06`, and `DOC-MIG-07`.
