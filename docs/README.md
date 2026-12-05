# EduMotion — Canonical Documentation Entrypoint

**Canonical Layout Decision:** [`CONF-02`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-02) **`RESOLVED`** (`2026-12-01`, `DOC-MIG-03` Phase B on branch `docs/edumotion-v2.1-migration`)  
**Pre-Migration Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)  
**Current Harmonization Status:** `docs/specification-baseline/` holds the harmonized v2.1 baseline (`2.1.0-hardening-overlay`, original pack `MANIFEST.json` `36/36` preserved untouched). **`DOC-MIG-01`..`DOC-MIG-09` are `COMPLETE`** (`CONF-15`, `CONF-16`, & `CONF-17` `RESOLVED`; `18` capabilities grounded `CODE_OBSERVED` / `TEST_VERIFIED` with `0` `UNKNOWN`; `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05` absorbed; `50` RTM rows + `58` `BR-*` [`53` non-I18N + `5` `BR-I18N-01..05`] + `14` `J-*` + `37` `FEAT-*` + `50` QA IDs + `74` `SCR-*` screens + `43` bounded tasks cross-mapped with `0` dangling IDs; `21/21` existing PNGs indexed; `VF-01..11` audited at pinned `48394156`). Independent final review completed in [`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md) with Documentation Baseline status **`READY_FOR_OWNER_REVIEW`**. Unresolved Owner decisions ([`CONF-03`..`06`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`OPEN-001`..`012`](specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) remain fail-closed (`NOT_AUTHORIZED`).

> [!NOTE]
> **Authority & Precedence Order (Non-Negotiable):**
> 1. **Explicit latest Product Owner decisions / accepted ADRs** (`OWNER_DECISION`)
> 2. **Current repository source code & automated tests** at pinned baseline SHA (`CODE_OBSERVED` / `TEST_VERIFIED` — implementation truth only)
> 3. **Current approved contracts** under [`../contracts/`](../contracts/openapi-v1.yaml) (code-coupled, kept in place)
> 4. **Harmonized v2.1 Specification Baseline** under [`specification-baseline/`](specification-baseline/README_FIRST.md) (`DOC-MIG-09` independent review `COMPLETE` -> `READY_FOR_OWNER_REVIEW`; awaiting Owner sign-off)
> 5. **Active operational runbook** ([`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md)) & archived historical Phase 1–4 docs (`docs/migration/archive/`)
> 6. **Historical `source-artifacts/` visual prototypes and unapproved proposals** (`PROPOSAL` / `PUBLICLY_DOCUMENTED` / `NOT_VERIFIED`)

---

## 1. Specification Baseline (`docs/specification-baseline/`)

Harmonized working copy instantiated from verified `EduMotion_Specification_Baseline_Pack_v2.1.zip`. [`MANIFEST.json`](specification-baseline/MANIFEST.json) is preserved untouched as the original v2.1 pack checksum record (`36/36` SHA-256 verified).

### Root Baseline Guides & Checksums
| Document | Purpose | Harmonization Wave |
|---|---|---|
| [`specification-baseline/README_FIRST.md`](specification-baseline/README_FIRST.md) | v2.1 overview, evidence rules, NO-GO gates, and safe merge guidance | `DOC-MIG-04` (`COMPLETE`); `DOC-MIG-08` (`COMPLETE`) |
| [`specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`](specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md) | Upgrade notes from v1/v2.0 to `2.1.0-hardening-overlay` | `DOC-MIG-04` (`COMPLETE`); `DOC-MIG-08` (`COMPLETE`) |
| [`specification-baseline/SOURCES_AND_VERIFICATION.md`](specification-baseline/SOURCES_AND_VERIFICATION.md) | External research & verification methodology (`CONF-14` unpinned URL caveats) | `DOC-MIG-04` (`COMPLETE`) |
| [`specification-baseline/MANIFEST.json`](specification-baseline/MANIFEST.json) | Original v2.1 pack byte-size & SHA-256 manifest (**preserve untouched**) | `DOC-MIG-03` / `DOC-MIG-09` **`COMPLETE`** (verified untouched; harmonized docs manifest at [`DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](migration/reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json)) |

### Subdirectories (`33` Files Across `6` Areas)
| Area | Documents | Harmonization Wave |
|---|---|---|
| **`research/` (`5`)** | [`REPOSITORY_CATALOG.md`](specification-baseline/research/REPOSITORY_CATALOG.md) · [`FEATURE_COMPARISON.md`](specification-baseline/research/FEATURE_COMPARISON.md) · [`LICENSE_AND_REUSE_GUARDRAILS.md`](specification-baseline/research/LICENSE_AND_REUSE_GUARDRAILS.md) · [`SOURCE_CODE_AUDIT_PROTOCOL.md`](specification-baseline/research/SOURCE_CODE_AUDIT_PROTOCOL.md) · [`SECURITY_FINDINGS_REGISTER.md`](specification-baseline/research/SECURITY_FINDINGS_REGISTER.md) | `DOC-MIG-04` **`COMPLETE`** (`CONF-16` `RESOLVED`, `CONF-14` tracked); `DOC-MIG-06` **`COMPLETE`** (`VF-01..11` pinned to `48394156`) |
| **`product/` (`7`)** | [`PRD.md`](specification-baseline/product/PRD.md) · [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) · [`USER_JOURNEYS.md`](specification-baseline/product/USER_JOURNEYS.md) · [`BUSINESS_RULES.md`](specification-baseline/product/BUSINESS_RULES.md) · [`DECISIONS_AND_OPEN_QUESTIONS.md`](specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md) · [`REQUIREMENTS_TRACEABILITY.md`](specification-baseline/product/REQUIREMENTS_TRACEABILITY.md) · [`RTM_SCHEMA_AND_COMPLETENESS_RULES.md`](specification-baseline/product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md) | `DOC-MIG-04..07` **`COMPLETE`** (`DOC-MIG-05` `SCR-*`, `DOC-MIG-06` API/security, & `DOC-MIG-07` task-orphan checks resolved) |
| **`design/` (`3`)** | [`UX_UI_SPECIFICATION.md`](specification-baseline/design/UX_UI_SPECIFICATION.md) · [`SCREEN_SPECIFICATION_TEMPLATE.md`](specification-baseline/design/SCREEN_SPECIFICATION_TEMPLATE.md) · [`SCREEN_COVERAGE_REGISTER.md`](specification-baseline/design/SCREEN_COVERAGE_REGISTER.md) | `DOC-MIG-05` **`COMPLETE`** (`74` `SCR-*` rows: `57` explicit Web + `*`, `8` Mobile, `8` Proposed; `21` PNGs mapped; `CONF-11` / `OPEN-012` fail-closed) |
| **`architecture/` (`2`)** | [`TECHNICAL_DESIGN_BASELINE.md`](specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md) · [`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](specification-baseline/architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) | `DOC-MIG-06` **`COMPLETE`** (`58`-table ERD, `86` OpenAPI paths, `14` outbox events, `ADR-TECH-001` Redis ADR, `CONF-07..12`) |
| **`implementation/` (`6`)** | [`ROADMAP_AND_TASK_REGISTRY.md`](specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md) · [`EXECUTION_PROTOCOL.md`](specification-baseline/implementation/EXECUTION_PROTOCOL.md) · [`IMPLEMENTATION_STATUS.md`](specification-baseline/implementation/IMPLEMENTATION_STATUS.md) · [`HANDOFF_TEMPLATE.md`](specification-baseline/implementation/HANDOFF_TEMPLATE.md) · [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) · [`V2_1_CHANGELOG_AND_MERGE_GUIDE.md`](specification-baseline/implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md) | `DOC-MIG-06` **`COMPLETE`** (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`); `DOC-MIG-07` **`COMPLETE`** (`43` bounded tasks, `CONF-03` dual-track status, FE-first/portability protocol, `0` dangling task IDs) |
| **`prompts/` (`10`)** | [`00_MASTER_PLANNING_PROMPT.md`](specification-baseline/prompts/00_MASTER_PLANNING_PROMPT.md) · [`01_REFERENCE_REPOSITORY_AUDIT_PROMPT.md`](specification-baseline/prompts/01_REFERENCE_REPOSITORY_AUDIT_PROMPT.md) · [`02_SPECIFICATION_GAP_REVIEW_PROMPT.md`](specification-baseline/prompts/02_SPECIFICATION_GAP_REVIEW_PROMPT.md) · [`03_ONE_TASK_IMPLEMENTATION_PROMPT.md`](specification-baseline/prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md) · [`04_SESSION_HANDOFF_PROMPT.md`](specification-baseline/prompts/04_SESSION_HANDOFF_PROMPT.md) · [`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`](specification-baseline/prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md) · [`06_CURRENT_PRODUCT_PRESERVATION_AUDIT_PROMPT.md`](specification-baseline/prompts/06_CURRENT_PRODUCT_PRESERVATION_AUDIT_PROMPT.md) · [`07_SCREEN_SPECIFICATION_PROMPT.md`](specification-baseline/prompts/07_SCREEN_SPECIFICATION_PROMPT.md) · [`08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`](specification-baseline/prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md) · [`ALL_AGENT_PROMPTS.md`](specification-baseline/prompts/ALL_AGENT_PROMPTS.md) | `DOC-MIG-07` **`COMPLETE`** (stage-separated Group A planning/audit vs Group B execution/handoff/screen, fail-closed single-task guardrails, `DOC-ROOT-02` absorbed) |

---

## 2. Active Operational Runbook (`1` Active `docs/*.md` File Alongside `docs/README.md`)

All `18` absorbed Phase 1–4 `docs/*.md` documents (plus `edumotion-master-implementation-prompt.md`) were safely archived into [`docs/migration/archive/`](migration/reports/CLEANUP_CHANGELOG.md#6-doc-mig-07-safe-archival-of-19-absorbed-legacy-documents-2026-12-05) during `DOC-MIG-07`. Only the active deployment/operations runbook remains directly under `docs/`:

| Active Document | Role & Reconciliation Note |
|---|---|
| [`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md) | Active deployment, health/ready/metrics, backup/restore & rollback runbook (reconciled for `CONF-07..09` fail-closed `ALLOW_DEMO_PERSONA_LOGIN`/`JWT_SECRET`, missing `Dockerfile`, and unused Redis notes in `DOC-MIG-06`). |

---

## 3. Code-Coupled Contracts (`contracts/`, Kept in Place)

Read directly at runtime/test time by `apps/api/src/loopback-app.js`, `packages/domain/src/question-engine.js`, and `tests/contracts/*`:

- [`../contracts/openapi-v1.yaml`](../contracts/openapi-v1.yaml) — OpenAPI `3.0.3` REST contract (`86` paths)
- [`../contracts/journey-view-v1.schema.json`](../contracts/journey-view-v1.schema.json) — Journey View Model JSON Schema
- [`../contracts/journey-template-catalog.json`](../contracts/journey-template-catalog.json) — `6` Journey visual templates & hybrid unlock catalog
- [`../contracts/question-authoring-v1.schema.json`](../contracts/question-authoring-v1.schema.json) — Question Authoring Schema (`14` question types)
- [`../contracts/question-student-delivery-v1.schema.json`](../contracts/question-student-delivery-v1.schema.json) — Zero-leakage Student Delivery DTO Schema

---

## 4. Historical Visual & Prototype References (`source-artifacts/`)

Pre-Phase-1 design notes and standalone HTML visual prototypes retained as historical reference (`KEEP_HISTORICAL_REFERENCE` — linked from [`design/UX_UI_SPECIFICATION.md §5`](specification-baseline/design/UX_UI_SPECIFICATION.md#5-visual-reference-anti-drift-gate--historical-source-artifacts-policy) and [`SCREEN_COVERAGE_REGISTER.md §2.3`](specification-baseline/design/SCREEN_COVERAGE_REGISTER.md#23-historical-visual-prototypes-source-artifacts--keep_historical_reference); non-authoritative for runtime code):

- [`../source-artifacts/edumotion_design/design.md`](../source-artifacts/edumotion_design/design.md) & [`admin-roles-and-permissions.md`](../source-artifacts/edumotion_design/admin-roles-and-permissions.md) (`+ 3` HTML references)
- [`../source-artifacts/edumotion_quiz_templates/quiz-ui-specification.md`](../source-artifacts/edumotion_quiz_templates/quiz-ui-specification.md) (`+ quiz-interaktif-reference.html`)
- [`../source-artifacts/edumotion-interactive-gallery/interactive-question-patterns.md`](../source-artifacts/edumotion-interactive-gallery/interactive-question-patterns.md) (`+ edumotion-interactive-gallery.html`)
- [`../source-artifacts/edumotion-question-builder/README.md`](../source-artifacts/edumotion-question-builder/README.md) (`+ spec & manual-question-builder.html`)
- [`../source-artifacts/edumotion-ai-question-generator/README.md`](../source-artifacts/edumotion-ai-question-generator/README.md) (`+ spec & ai-question-generator.html`)
- [`../source-artifacts/edumotion-journey-engine/README.md`](../source-artifacts/edumotion-journey-engine/README.md) (`+ spec & journey-experience-engine.html`)
- [`../source-artifacts/edumotion-achievement-path/README.md`](../source-artifacts/edumotion-achievement-path/README.md) & [`../source-artifacts/edumotion-achievement-adventure/README.md`](../source-artifacts/edumotion-achievement-adventure/README.md) *(superseded by `ADR-001` into Journey Engine)*

---

## 5. Migration Control, Audit Reports & Archive (`docs/migration/`)

- **Task Register & Next-Session Handoff:** [`migration/DOCUMENTATION_MIGRATION_TASKS.md`](migration/DOCUMENTATION_MIGRATION_TASKS.md) · [`migration/HANDOFF.md`](migration/HANDOFF.md)
- **Merge Matrix (`DOC-MIG-03`..`07`):** [`migration/mappings/LEGACY_TO_V21_MAPPING.md`](migration/mappings/LEGACY_TO_V21_MAPPING.md)
- **Conflict Register & Baseline Audits:** [`migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md) · [`DOC_MIG_01_DOCUMENT_INVENTORY.md`](migration/reports/DOC_MIG_01_DOCUMENT_INVENTORY.md) · [`DOC_MIG_01_SOURCE_MATRIX.csv`](migration/reports/DOC_MIG_01_SOURCE_MATRIX.csv) · [`DOC_MIG_01_V21_PACKAGE_VALIDATION.md`](migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md) · [`CLEANUP_CHANGELOG.md`](migration/reports/CLEANUP_CHANGELOG.md)
- **Session Reports & Final Review:** [`MIGRATION_SESSION_REPORT_DOC-MIG-01.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-01.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-02.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-02.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-03.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-04.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-05.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-06.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-07.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-07.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-08.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-08.md) · [`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md) · [`DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](migration/reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json)
- **Archived Phase 1–4 Milestones & Plans (`27` in `phase-1-4/`, `1` in `legacy-plans/`, `1` in `legacy-prompts/`):**
  - *Milestones, Status & Governance:* [`PHASE-1-FE-COMPLETION-REPORT.md`](migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md) · [`FE-FINAL-REVIEW.md`](migration/archive/phase-1-4/FE-FINAL-REVIEW.md) · [`PHASE-2-APPROVAL-PACKAGE.md`](migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) · [`PHASE-3-BE-DB-COMPLETION-REPORT.md`](migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md) · [`PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) · [`implementation-status.md`](migration/archive/phase-1-4/implementation-status.md) · [`phase-gates.md`](migration/archive/phase-1-4/phase-gates.md) · [`ARCHITECTURE-DECISIONS.md`](migration/archive/phase-1-4/ARCHITECTURE-DECISIONS.md) · [`assumptions-and-open-decisions.md`](migration/archive/phase-1-4/assumptions-and-open-decisions.md) · [`IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`](migration/archive/phase-1-4/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md) · [`IMPLEMENTATION-ROADMAP.md`](migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md) · [`edumotion-master-implementation-prompt.md`](migration/archive/legacy-prompts/edumotion-master-implementation-prompt.md)
  - *Product, Design, Architecture & QA:* [`COMPREHENSIVE-AUDIT-AND-REVIEW.md`](migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md) · [`FEATURE-WORKFLOW-SPECIFICATION.md`](migration/archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md) · [`feature-workflow-inventory.md`](migration/archive/phase-1-4/feature-workflow-inventory.md) · [`FE-TO-API-TRACEABILITY.md`](migration/archive/phase-1-4/FE-TO-API-TRACEABILITY.md) · [`QA-ACCEPTANCE-TEST-PLAN.md`](migration/archive/phase-1-4/QA-ACCEPTANCE-TEST-PLAN.md) · [`UX-AND-RESPONSIVE-AUDIT.md`](migration/archive/phase-1-4/UX-AND-RESPONSIVE-AUDIT.md) · [`route-and-role-matrix.md`](migration/archive/phase-1-4/route-and-role-matrix.md) · [`MOCK-DATA-CATALOG.md`](migration/archive/phase-1-4/MOCK-DATA-CATALOG.md) · [`AUTH-RBAC-TENANCY-MATRIX.md`](migration/archive/phase-1-4/AUTH-RBAC-TENANCY-MATRIX.md) · [`CANONICAL-DATA-MODEL.md`](migration/archive/phase-1-4/CANONICAL-DATA-MODEL.md) · [`ERD.md`](migration/archive/phase-1-4/ERD.md) · [`DATABASE-IMPLEMENTATION-PLAN.md`](migration/archive/phase-1-4/DATABASE-IMPLEMENTATION-PLAN.md) · [`BACKEND-IMPLEMENTATION-PLAN.md`](migration/archive/phase-1-4/BACKEND-IMPLEMENTATION-PLAN.md) · [`API-AND-EVENT-CONTRACTS.md`](migration/archive/phase-1-4/API-AND-EVENT-CONTRACTS.md) · [`API-CONTRACT-PLAN.md`](migration/archive/phase-1-4/API-CONTRACT-PLAN.md) · [`API-MOBILE-COMPATIBILITY.md`](migration/archive/phase-1-4/API-MOBILE-COMPATIBILITY.md) · [`FRONTEND-ARCHITECTURE.md`](migration/archive/phase-1-4/FRONTEND-ARCHITECTURE.md)
- **Root Untracked Pack Policy (`CONF-15` `RESOLVED`):** Redundant `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` removed from primary worktree; `EduMotion_Specification_Baseline_Pack_v2.1.zip` retained locally untracked (`??`).

---

## 6. Repository Root References

- [`../README.md`](../README.md) — Monorepo setup, 17-actor seed catalog, testing flows, and deployment quickstart
- [`edumotion-master-implementation-prompt.md`](migration/archive/legacy-prompts/edumotion-master-implementation-prompt.md) *(archived)* — Historical Phase 1–4 master implementation prompt (`DOC-ROOT-02`, absorbed into `specification-baseline/implementation/EXECUTION_PROTOCOL.md §9` & `specification-baseline/prompts/` during `DOC-MIG-07`)
