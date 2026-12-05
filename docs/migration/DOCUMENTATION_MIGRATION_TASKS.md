# EduMotion Documentation Migration Tasks

**Migration Branch:** `docs/edumotion-v2.1-migration`  
**Starting Baseline HEAD SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (pinned on `2026-12-01`)  
**Target Baseline Pack:** `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`, CRC `PASS`, `37/37` exact match with `docs v2/`, [`CONF-01`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-01) `RESOLVED`)  
**Execution Policy:** Strictly **one bounded task ID per agent session**. Documentation-only migration; no runtime source code, schema, migration, dependency, build config, or UI changes.

---

## 1. Canonical Documentation Structure Decision

- **Status:** **`APPROVED`** ([`CONF-02`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-02) `RESOLVED` in `DOC-MIG-03` Phase B; [`CONF-15`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-15) `RESOLVED` post-`DOC-MIG-04` on `2026-12-01`)
- **Approved Layout:**
  ```text
  docs/
  ├── README.md                         # Single canonical documentation entrypoint (created in DOC-MIG-03 Phase B)
  ├── migration/
  │   ├── DOCUMENTATION_MIGRATION_TASKS.md
  │   ├── HANDOFF.md
  │   ├── reports/
  │   ├── mappings/
  │   └── archive/                      # Retained historical Phase 1-4 milestones & superseded plans
  └── specification-baseline/           # Working copy of v2.1 baseline reconciled with legacy/current facts
      ├── README_FIRST.md
      ├── SOURCES_AND_VERIFICATION.md
      ├── research/
      ├── product/
      ├── design/
      ├── architecture/
      ├── implementation/
      └── prompts/
  ```
- **Code-Coupled & Reference Folders Kept Outside `docs/`:**
  - `contracts/` — **KEEP IN PLACE** (`apps/api/src/loopback-app.js`, `packages/domain/src/question-engine.js`, and `tests/contracts/*` read files directly from `contracts/`).
  - `source-artifacts/` — **KEEP AS HISTORICAL VISUAL/PROTOTYPE REFERENCE ARCHIVE** (`KEEP_HISTORICAL_REFERENCE`; reconciled in [`design/UX_UI_SPECIFICATION.md §5`](../specification-baseline/design/UX_UI_SPECIFICATION.md#5-visual-reference-anti-drift-gate--historical-source-artifacts-policy) and [`SCREEN_COVERAGE_REGISTER.md §2.3`](../specification-baseline/design/SCREEN_COVERAGE_REGISTER.md#23-historical-visual-prototypes-source-artifacts--keep_historical_reference)).
  - Untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` — **PRESERVED UNTOUCHED & UNSTAGED (`??`)** locally as backup per explicit Owner [`CONF-15`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-15) decision (`CONF-15` **`RESOLVED`** on `2026-12-01`: redundant `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` removed; `docs/specification-baseline/` holds the tracked baseline with original `MANIFEST.json` untouched).

---

## 2. Canonical Migration Artifact Path Mapping

Reconciles artifact filenames between Section 4 and Section 9 of the migration prompt so that only **one** canonical file exists per artifact (no empty placeholder duplicates):

| Artifact Purpose | Canonical Path | Owning Task | Status |
|---|---|---|---|
| Migration Task Register | `docs/migration/DOCUMENTATION_MIGRATION_TASKS.md` | `DOC-MIG-01` | `ACTIVE` |
| Complete Document Inventory & Cleanup List | [`docs/migration/reports/DOC_MIG_01_DOCUMENT_INVENTORY.md`](reports/DOC_MIG_01_DOCUMENT_INVENTORY.md) | `DOC-MIG-01` | `COMPLETE` |
| Machine-Readable Source Matrix (100 rows) | [`docs/migration/reports/DOC_MIG_01_SOURCE_MATRIX.csv`](reports/DOC_MIG_01_SOURCE_MATRIX.csv) | `DOC-MIG-01` | `COMPLETE` |
| v2.1 Package Integrity Validation Report | [`docs/migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md`](reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md) | `DOC-MIG-01` | `COMPLETE` |
| Conflict & Open-Decision Register | [`docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md`](reports/DOC_MIG_01_CONFLICT_REGISTER.md) | `DOC-MIG-01` | `COMPLETE` |
| Session Report (`DOC-MIG-01`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-01.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-01.md) | `DOC-MIG-01` | `COMPLETE` |
| Cleanup Changelog | [`docs/migration/reports/CLEANUP_CHANGELOG.md`](reports/CLEANUP_CHANGELOG.md) | `DOC-MIG-02` + `DOC-MIG-04` + `DOC-MIG-07` | `COMPLETE` (Tier A + `6` `DOC-MIG-04` + `CONF-15` + `19` `DOC-MIG-07` archived) |
| Session Report (`DOC-MIG-02`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-02.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-02.md) | `DOC-MIG-02` | `COMPLETE` |
| Next-Session Handoff | [`docs/migration/HANDOFF.md`](HANDOFF.md) | Every session | `ACTIVE` |
| Legacy-to-v2.1 Merge Matrix | [`docs/migration/mappings/LEGACY_TO_V21_MAPPING.md`](mappings/LEGACY_TO_V21_MAPPING.md) | `DOC-MIG-03` | `COMPLETE` |
| Session Report (`DOC-MIG-03` Phase A) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md) | `DOC-MIG-03` (Phase A) | `COMPLETE` |
| Session Report (`DOC-MIG-03` Phase B) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md) | `DOC-MIG-03` (Phase B) | `COMPLETE` |
| Session Report (`DOC-MIG-04`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md) | `DOC-MIG-04` | `COMPLETE` |
| Session Report (`DOC-MIG-05`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md) | `DOC-MIG-05` | `COMPLETE` |
| Session Report (`DOC-MIG-06`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md) | `DOC-MIG-06` | `COMPLETE` |
| Session Report (`DOC-MIG-07`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-07.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-07.md) | `DOC-MIG-07` | `COMPLETE` |
| Session Report (`DOC-MIG-08`) | [`docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-08.md`](reports/MIGRATION_SESSION_REPORT_DOC-MIG-08.md) | `DOC-MIG-08` | `COMPLETE` |
| Independent Final Review Report (`DOC-MIG-09`) | [`docs/migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md) | `DOC-MIG-09` | `COMPLETE` (`READY_FOR_OWNER_REVIEW`) |
| Canonical Documentation Checksum Manifest (`DOC-MIG-09`) | [`docs/migration/reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json) | `DOC-MIG-09` | `COMPLETE` (original `MANIFEST.json` untouched) |
| v2.1 Specification Baseline Working Copy (`37` files) | [`docs/specification-baseline/README_FIRST.md`](../specification-baseline/README_FIRST.md) | `DOC-MIG-03`–`09` | `COMPLETE` (`DOC-MIG-04..09` harmonized, audited & independently reviewed -> `READY_FOR_OWNER_REVIEW`; `MANIFEST.json` untouched) |
| Canonical Documentation Entrypoint | [`docs/README.md`](../README.md) | `DOC-MIG-03` (Phase B) | `COMPLETE` |

---

## 3. Task Register (`DOC-MIG-01` through `DOC-MIG-09`)

| Task ID | Objective | Dependencies | Scope & Guardrails | Exit Criteria | Status |
|---|---|---|---|---|---|
| `DOC-MIG-01` | Repository inventory & v2.1 package validation | None | Git baseline on `docs/edumotion-v2.1-migration`; inventory all 100 doc/archive/contract/prompt/artifact files; validate `EduMotion_Specification_Baseline_Pack_v2.1.zip` (CRC, path safety, manifest `36/36`) and compare `37/37` against `docs v2/` (`CONF-01` `RESOLVED`); list conflicts (`CONF-01..15`); produce Tier A/B/C cleanup list for `DOC-MIG-02`. Zero deletions/renames/overwrites. | Inventory covers 100% of doc & archive locations (`100` rows); ZIP CRC `PASS`; `37/37` ZIP-vs-`docs v2/` exact match; `CONF-01` resolved; all `100` files classified; conflict register complete; `HANDOFF.md` ready for `DOC-MIG-02`. | `COMPLETE` |
| `DOC-MIG-02` | Safe cleanup of obsolete & duplicate documents | `DOC-MIG-01` (Tier B also gated on `CONF-02`, `CONF-15`) | Executed Tier A cleanups (`DOC-PRO-01` duplicate HTML removal; archived `DOC-LEG-12`, `DOC-LEG-19`, `DOC-LEG-21`, `DOC-LEG-16`), updated affected links (`47` -> `35` `file:///` URIs). Tier B (`docs/specification-baseline/`, `docs/README.md`, untracked disposal) left untouched because `CONF-02` & `CONF-15` were not yet answered by Owner. Preserved all `OWNER_APPROVED`, `CONFLICTING`, and `DOC-ROOT-02` files. | Every `REMOVE`/`MOVE_TO_ARCHIVE` logged in `CLEANUP_CHANGELOG.md`; `0` broken links; `0` lost owner decisions or unique content; session report + `HANDOFF.md` updated; deferred Tier B carried to `DOC-MIG-03` pre-flight. | `COMPLETE` |
| `DOC-MIG-03` | Reconcile old documentation with v2.1 | `DOC-MIG-02` + `CONF-02` (`RESOLVED`) | **Phase A & Phase B completed:** `LEGACY_TO_V21_MAPPING.md` finalized (`64` legacy rows + `37` individual v2.1 reverse rows + `14` topic checklist + `CONF-05` preservation/ID mapping with verified relative links); resolved `CONF-10` (`13`->`17` personas), `CONF-13` (`35/35` remaining `file:///` URIs), and `CONF-02` (instantiated `docs/specification-baseline/` with `36/36` `MANIFEST.json` SHA-256 intact, created `docs/README.md`, updated `README.md` doc links); logged `CONF-16` & `CONF-17`; kept `CONF-15` `OPEN` with all 3 untracked inputs untouched & unstaged (`??`). | Every legacy doc & all `37` v2.1 files mapped with verified relative links; 0 dropped owner constraints; `CONF-02`, `CONF-10`, `CONF-13` resolved; `36/36` `MANIFEST.json` SHA-256 verified; `docs/README.md` & `README.md` doc links live; `0` broken relative links. | `COMPLETE` |
| `DOC-MIG-04` | Product & research baseline harmonization | `DOC-MIG-03` (`COMPLETE`) + `CONF-03`, `CONF-04`, `CONF-05`, `CONF-06` | Harmonized root guides, `research/`, and `product/`: grounded all `18` capabilities (`0` `UNKNOWN`) in `CURRENT_PRODUCT_CAPABILITY_BASELINE.md` against pinned SHA `48394156` + live Vitest `44/44` PASS; resolved `CONF-16` by downgrading unpinned `REPOSITORY_CATALOG.md §8` claims & expanding `LICENSE_AND_REUSE_GUARDRAILS.md` to `17` repos + root `LICENSE` gap (`CONF-14`); imported `ADR-001..010`, `ASM-DEC-01..10`, Phase 2–4 gate approvals, and `LEG-OPEN-01..05` (`CONF-05`); preserved all `14` roles (`CONF-06`); cross-mapped `50` `EM-*` rows + `37` `FEAT-*` + `50` QA IDs with `0` blank RTM cells and sequential headings (`CONF-17`). Left unanswered Owner gates (`CONF-03..06`, `CONF-11`, `CONF-14`, `OPEN-001..012`) fail-closed; deferred `VF-01..11` to `DOC-MIG-06`. | Stable IDs across PRD/BR/UJ/RTM; `18` capabilities grounded with pinned evidence (`0` `UNKNOWN`); no `PUBLICLY_DOCUMENTED` promoted to implemented; RTM orphan rules respected (`0` blank cells); `CONF-16` `RESOLVED`. | `COMPLETE` |
| `DOC-MIG-05` | Design & screen specification harmonization | `DOC-MIG-04` | Harmonized `design/` against pinned SHA `48394156`: replaced 8 `TBD` rows in `SCREEN_COVERAGE_REGISTER.md` with `74` unique `SCR-*` rows (`57` explicit Web + `*`, `8` Mobile, `8` `PROPOSED / NOT_IMPLEMENTED`), indexed all `21` on-disk PNGs (`15` viewport + `6` integration with `ASM-DEC-02` `react-native-web` caveat) and `63` `NOT_VISUALLY_VERIFIED` rows, added `10` anchored mini-specs (`§§3.1–3.10`), reconciled `UX_UI_SPECIFICATION.md` & `SCREEN_SPECIFICATION_TEMPLATE.md` (`@edumotion/design-tokens`, Tailwind v4, `AppShells`, `6` Journey + `14` Question renderers, `source-artifacts/*` historical policy, `CONF-11`/`VF-07` `0` RTL/OFL font disclosure), and resolved all `45` `PENDING_DOC_MIG_05` pointers in `product/REQUIREMENTS_TRACEABILITY.md` (`OPEN-012` remains `Pending`). | `74` `SCR-*` rows (`57+1` Web, `8` Mobile, `8` Proposed) complete with states & RTL/responsive rules; `21/21` PNGs verified; zero invented screenshots; `0` `TBD` / `0` `PENDING_DOC_MIG_05` remaining. | `COMPLETE` |
| `DOC-MIG-06` | Architecture, security & assessment specification harmonization | `DOC-MIG-04` + `CONF-07..12` | Harmonized `architecture/` (`TECHNICAL_DESIGN_BASELINE.md`, `MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`), `research/SECURITY_FINDINGS_REGISTER.md` (`VF-01..11` pinned to `48394156`), `implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` (`14`-role/`32`-perm object matrix, `CFG-FAIL-01..05`, `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`, `AI-HARD-01..03`, `OPS-OUTBOX-01..03`), `ADR-TECH-001` (`CONF-09`), targeted `CONF-07..09` accuracy updates in `README.md` & `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`, and resolved all `26` `PENDING_DOC_MIG_06` / `REQUIRED_IN_DOC_MIG_06` pointers in `REQUIREMENTS_TRACEABILITY.md`. | Architecture, `58`-table ERD, `86`-path OpenAPI, `14` outbox events, and state machines reconciled; `VF-01..11` documented honestly (`RISK_PATH_CONFIRMED` / `CODE_OBSERVED`, `0` fabricated `REPRODUCED`); multiscript raw-preservation rules consistent; `0` remaining `DOC_MIG_06` RTM placeholders. | `COMPLETE` |
| `DOC-MIG-07` | Roadmap, task registry & agent prompt alignment | `DOC-MIG-05`, `DOC-MIG-06` | Harmonized `implementation/` (`43` bounded tasks in `ROADMAP_AND_TASK_REGISTRY.md`, `CONF-03` dual-track `IMPLEMENTATION_STATUS.md`, FE-first/portability `EXECUTION_PROTOCOL.md §9`, `HANDOFF_TEMPLATE.md`, `V2_1_CHANGELOG_AND_MERGE_GUIDE.md`), stage-separated `prompts/00..08` + `ALL_AGENT_PROMPTS.md` (absorbing `edumotion-master-implementation-prompt.md`), resolved `REQUIREMENTS_TRACEABILITY.md §5.1`, safely archived `18` absorbed Phase 1–4 `docs/*.md` + `DOC-ROOT-02` into `docs/migration/archive/` while keeping `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` active, and updated all relative links. | `43` bounded single-session tasks (`0` dangling IDs, `38` hardening/multiscript IDs covered); Group A planning/audit vs Group B execution/handoff/screen prompts separated; fail-closed gate in `03`; `19` absorbed legacy docs archived with `0` broken links. | `COMPLETE` |
| `DOC-MIG-08` | Cross-document consistency, links & traceability audit | `DOC-MIG-07` | Audit all relative Markdown links and anchors; verify uniqueness & bidirectional traceability across PRD, BR, UJ, RTM, screens, APIs, ADRs, tasks, findings, and tests; verify zero `file:///` URIs, zero conflicting "latest/RELEASE READY" labels, and complete `docs/README.md` navigation. | 0 broken links/anchors; 0 dangling IDs or orphans; 0 active competing source-of-truth copies; all validation commands pass with exit code 0. | `COMPLETE` |
| `DOC-MIG-09` | Independent final review & release of documentation baseline | `DOC-MIG-08` | Performed independent adversarial review across all migrated docs, high-risk owner-decision items (`CONF-01..17`, `OPEN-001..012`), link/syntax/traceability checks, fixed objective editorial/regex-count defects (`58/58` `BR-*`), and generated separate canonical docs checksum manifest (`DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`) without altering original v2.1 `MANIFEST.json`. Final status set to `READY_FOR_OWNER_REVIEW` (never `APPROVED_FOR_IMPLEMENTATION`). | Independent review report (`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`) signed with findings, residual risks, and Owner Sign-Off Checklist; all automated checks pass (`exit 0`); status strictly `READY_FOR_OWNER_REVIEW`. | `COMPLETE` |
