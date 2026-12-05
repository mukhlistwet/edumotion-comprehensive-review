# EduMotion — Canonical Documentation Entrypoint

**Canonical Layout Decision:** [`CONF-02`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-02) **`RESOLVED`** (`2026-12-01`, `DOC-MIG-03` Phase B on branch `docs/edumotion-v2.1-migration`)  
**Pre-Migration Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)  
**Current Harmonization Status:** `docs/specification-baseline/` holds the working v2.1 baseline (`2.1.0-hardening-overlay`, original pack `MANIFEST.json` `36/36` preserved untouched). **`DOC-MIG-04` (`research/` & `product/`), `DOC-MIG-05` (`design/`), and `DOC-MIG-06` (`architecture/`, `VF-01..11` in `SECURITY_FINDINGS_REGISTER.md`, & `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`) are `COMPLETE`** (`CONF-15` & `CONF-16` `RESOLVED`; `18` capabilities grounded `CODE_OBSERVED` / `TEST_VERIFIED` with `0` `UNKNOWN`; `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05` absorbed; `50` RTM rows + `37` `FEAT-*` + `50` QA IDs + `74` `SCR-*` screens cross-mapped; `21/21` existing PNGs indexed; `VF-01..11` audited at pinned SHA `48394156` with `ADR-TECH-001` & `0` remaining `PENDING_DOC_MIG_06` pointers). Remaining `implementation/` roadmap/protocol & `prompts/` await [`DOC-MIG-07`..`DOC-MIG-09`](migration/DOCUMENTATION_MIGRATION_TASKS.md#3-task-register-doc-mig-01-through-doc-mig-09). Unresolved Owner decisions ([`CONF-03`..`06`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`OPEN-001`..`012`](specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) remain fail-closed.

> [!NOTE]
> **Authority & Precedence Order (Non-Negotiable):**
> 1. **Explicit latest Product Owner decisions / accepted ADRs** (`OWNER_DECISION`)
> 2. **Current repository source code & automated tests** at pinned baseline SHA (`CODE_OBSERVED` / `TEST_VERIFIED` — implementation truth only)
> 3. **Current approved contracts** under [`../contracts/`](../contracts/openapi-v1.yaml) (code-coupled, kept in place)
> 4. **Working v2.1 Specification Baseline** under [`specification-baseline/`](specification-baseline/README_FIRST.md) (unharmonized target baseline until `DOC-MIG-04..07` complete)
> 5. **Active legacy Phase 1–4 `docs/*.md` and historical `source-artifacts/`**
> 6. **Unapproved drafts, proposals, and unverified external claims** (`PROPOSAL` / `PUBLICLY_DOCUMENTED` / `NOT_VERIFIED`)

---

## 1. Specification Baseline (`docs/specification-baseline/`)

Working copy extracted verbatim from verified `EduMotion_Specification_Baseline_Pack_v2.1.zip`. **Do not assume unverified v2.1 target statements override implemented Phase 1–4 behavior or Owner decisions** until `DOC-MIG-04` through `DOC-MIG-07` reconcile each domain. [`MANIFEST.json`](specification-baseline/MANIFEST.json) is preserved untouched as the original v2.1 pack checksum record (`36/36` SHA-256 verified).

### Root Baseline Guides & Checksums
| Document | Purpose | Harmonization Wave |
|---|---|---|
| [`specification-baseline/README_FIRST.md`](specification-baseline/README_FIRST.md) | v2.1 overview, evidence rules, NO-GO gates, and safe merge guidance | `DOC-MIG-04` (`COMPLETE`); `DOC-MIG-08` |
| [`specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`](specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md) | Upgrade notes from v1/v2.0 to `2.1.0-hardening-overlay` | `DOC-MIG-04` (`COMPLETE`); `DOC-MIG-08` |
| [`specification-baseline/SOURCES_AND_VERIFICATION.md`](specification-baseline/SOURCES_AND_VERIFICATION.md) | External research & verification methodology (`CONF-14` unpinned URL caveats) | `DOC-MIG-04` (`COMPLETE`) |
| [`specification-baseline/MANIFEST.json`](specification-baseline/MANIFEST.json) | Original v2.1 pack byte-size & SHA-256 manifest (**preserve untouched**) | `DOC-MIG-03` / `DOC-MIG-09` |

### Subdirectories (`33` Files Across `6` Areas)
| Area | Documents | Harmonization Wave |
|---|---|---|
| **`research/` (`5`)** | [`REPOSITORY_CATALOG.md`](specification-baseline/research/REPOSITORY_CATALOG.md) · [`FEATURE_COMPARISON.md`](specification-baseline/research/FEATURE_COMPARISON.md) · [`LICENSE_AND_REUSE_GUARDRAILS.md`](specification-baseline/research/LICENSE_AND_REUSE_GUARDRAILS.md) · [`SOURCE_CODE_AUDIT_PROTOCOL.md`](specification-baseline/research/SOURCE_CODE_AUDIT_PROTOCOL.md) · [`SECURITY_FINDINGS_REGISTER.md`](specification-baseline/research/SECURITY_FINDINGS_REGISTER.md) | `DOC-MIG-04` **`COMPLETE`** (`CONF-16` `RESOLVED`, `CONF-14` tracked); `DOC-MIG-06` **`COMPLETE`** (`VF-01..11` pinned to `48394156`) |
| **`product/` (`7`)** | [`PRD.md`](specification-baseline/product/PRD.md) · [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) · [`USER_JOURNEYS.md`](specification-baseline/product/USER_JOURNEYS.md) · [`BUSINESS_RULES.md`](specification-baseline/product/BUSINESS_RULES.md) · [`DECISIONS_AND_OPEN_QUESTIONS.md`](specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md) · [`REQUIREMENTS_TRACEABILITY.md`](specification-baseline/product/REQUIREMENTS_TRACEABILITY.md) · [`RTM_SCHEMA_AND_COMPLETENESS_RULES.md`](specification-baseline/product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md) | `DOC-MIG-04` **`COMPLETE`** (`DOC-MIG-05` `SCR-*` & `DOC-MIG-06` API/security pointers resolved) |
| **`design/` (`3`)** | [`UX_UI_SPECIFICATION.md`](specification-baseline/design/UX_UI_SPECIFICATION.md) · [`SCREEN_SPECIFICATION_TEMPLATE.md`](specification-baseline/design/SCREEN_SPECIFICATION_TEMPLATE.md) · [`SCREEN_COVERAGE_REGISTER.md`](specification-baseline/design/SCREEN_COVERAGE_REGISTER.md) | `DOC-MIG-05` **`COMPLETE`** (`74` `SCR-*` rows: `57` explicit Web + `*`, `8` Mobile, `8` Proposed; `21` PNGs mapped; `CONF-11` / `OPEN-012` fail-closed) |
| **`architecture/` (`2`)** | [`TECHNICAL_DESIGN_BASELINE.md`](specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md) · [`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](specification-baseline/architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) | `DOC-MIG-06` **`COMPLETE`** (`58`-table ERD, `86` OpenAPI paths, `14` outbox events, `ADR-TECH-001` Redis ADR, `CONF-07..12`) |
| **`implementation/` (`6`)** | [`ROADMAP_AND_TASK_REGISTRY.md`](specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md) · [`EXECUTION_PROTOCOL.md`](specification-baseline/implementation/EXECUTION_PROTOCOL.md) · [`IMPLEMENTATION_STATUS.md`](specification-baseline/implementation/IMPLEMENTATION_STATUS.md) · [`HANDOFF_TEMPLATE.md`](specification-baseline/implementation/HANDOFF_TEMPLATE.md) · [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) · [`V2_1_CHANGELOG_AND_MERGE_GUIDE.md`](specification-baseline/implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md) | `DOC-MIG-06` **`COMPLETE`** (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`); `DOC-MIG-07` (remaining `5` files) |
| **`prompts/` (`10`)** | [`00_MASTER_PLANNING_PROMPT.md`](specification-baseline/prompts/00_MASTER_PLANNING_PROMPT.md) · [`01_REFERENCE_REPOSITORY_AUDIT_PROMPT.md`](specification-baseline/prompts/01_REFERENCE_REPOSITORY_AUDIT_PROMPT.md) · [`02_SPECIFICATION_GAP_REVIEW_PROMPT.md`](specification-baseline/prompts/02_SPECIFICATION_GAP_REVIEW_PROMPT.md) · [`03_ONE_TASK_IMPLEMENTATION_PROMPT.md`](specification-baseline/prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md) · [`04_SESSION_HANDOFF_PROMPT.md`](specification-baseline/prompts/04_SESSION_HANDOFF_PROMPT.md) · [`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`](specification-baseline/prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md) · [`06_CURRENT_PRODUCT_PRESERVATION_AUDIT_PROMPT.md`](specification-baseline/prompts/06_CURRENT_PRODUCT_PRESERVATION_AUDIT_PROMPT.md) · [`07_SCREEN_SPECIFICATION_PROMPT.md`](specification-baseline/prompts/07_SCREEN_SPECIFICATION_PROMPT.md) · [`08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`](specification-baseline/prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md) · [`ALL_AGENT_PROMPTS.md`](specification-baseline/prompts/ALL_AGENT_PROMPTS.md) | `DOC-MIG-07` |

---

## 2. Active Phase 1–4 Documentation (`19` Active `docs/*.md` Files — Pending `DOC-MIG-05`–`07`)

These `19` active legacy files remain in place until their design, architecture/API/DB/security, or roadmap/runbook details are harmonized into `docs/specification-baseline/` during `DOC-MIG-05`–`DOC-MIG-07` (`6` legacy docs absorbed in `DOC-MIG-04` were safely moved to `docs/migration/archive/phase-1-4/`, see [`LEGACY_TO_V21_MAPPING.md`](migration/mappings/LEGACY_TO_V21_MAPPING.md)):

| Group / Wave | Active Document | Authority / Reconciliation Note |
|---|---|---|
| **Owner Decisions & Status (`DOC-MIG-06` / `DOC-MIG-07`)** | [`ARCHITECTURE-DECISIONS.md`](ARCHITECTURE-DECISIONS.md) | `OWNER_APPROVED` (`ADR-001..010` imported in `DECISIONS_AND_OPEN_QUESTIONS.md`; technical architecture harmonized in `DOC-MIG-06`; archive in `DOC-MIG-07`) |
| | [`phase-gates.md`](phase-gates.md) | `OWNER_APPROVED` Phase 1–4 gate records (`CONF-03`, `CONF-10` annotated; archive after `DOC-MIG-07`) |
| | [`IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`](IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md) | `OWNER_APPROVED` FE-first & portable facade strategy (`DOC-MIG-07`) |
| | [`implementation-status.md`](implementation-status.md) | `CONFLICTING` (`CONF-03`: Phase 1–4 `RELEASE READY` vs v2.1 hardening `NO-GO`; reconcile in `DOC-MIG-07`) |
| | [`PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](PHASE-4-INTEGRATION-COMPLETION-REPORT.md) | Phase 4 test evidence & `RELEASE READY` claim (`CONF-03`, `CONF-12`; archive after `DOC-MIG-07`) |
| **QA Acceptance (`DOC-MIG-06` Harmonized)** | [`QA-ACCEPTANCE-TEST-PLAN.md`](QA-ACCEPTANCE-TEST-PLAN.md) | `50` QA IDs cross-mapped in `REQUIREMENTS_TRACEABILITY.md`; RBAC & non-functional hardening absorbed in `DOC-MIG-06` (pending `DOC-MIG-07` archival) |
| **Design & Screens (`DOC-MIG-05` Harmonized)** | [`UX-AND-RESPONSIVE-AUDIT.md`](UX-AND-RESPONSIVE-AUDIT.md) | Viewport (`320px`–`1920px`, `390x844` caveat) & `15` viewport PNGs harmonized into `design/` (`CONF-11` fail-closed) |
| | [`route-and-role-matrix.md`](route-and-role-matrix.md) | `57` Web routes + `8` Mobile screens mapped to `14` roles in `SCREEN_COVERAGE_REGISTER.md` (`AppRouter` guard nuance & `CONF-06` tracked) |
| | [`MOCK-DATA-CATALOG.md`](MOCK-DATA-CATALOG.md) | `8` JSON fixtures & `17` personas across `14` roles (`CONF-10` `RESOLVED`; design refs harmonized in `DOC-MIG-05`, API/service refs in `DOC-MIG-06`) |
| **Architecture, Security & Ops (`DOC-MIG-06` Harmonized)** | [`AUTH-RBAC-TENANCY-MATRIX.md`](AUTH-RBAC-TENANCY-MATRIX.md) | `14` roles, `32` permissions, tenant scopes absorbed in `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` (`CONF-06`) |
| | [`CANONICAL-DATA-MODEL.md`](CANONICAL-DATA-MODEL.md) | Absorbed in `TECHNICAL_DESIGN_BASELINE.md §3` (4-table SQL drift noted; pending `DOC-MIG-07` archival) |
| | [`ERD.md`](ERD.md) | Reconciled in `TECHNICAL_DESIGN_BASELINE.md §3.2` (pending `DOC-MIG-07` archival) |
| | [`DATABASE-IMPLEMENTATION-PLAN.md`](DATABASE-IMPLEMENTATION-PLAN.md) | Absorbed in `TECHNICAL_DESIGN_BASELINE.md §§3, 9` (triggers, ACID, retention) |
| | [`BACKEND-IMPLEMENTATION-PLAN.md`](BACKEND-IMPLEMENTATION-PLAN.md) | Absorbed in `TECHNICAL_DESIGN_BASELINE.md §§1, 2, 7, 8` (LoopBack 4 + Express alt, outbox worker, security) |
| | [`API-AND-EVENT-CONTRACTS.md`](API-AND-EVENT-CONTRACTS.md) | `14` canonical outbox event names & endpoint semantics absorbed in `TECHNICAL_DESIGN_BASELINE.md §5` |
| | [`API-CONTRACT-PLAN.md`](API-CONTRACT-PLAN.md) | `ErrorEnvelope`, `Idempotency-Key`, upload & timer error codes absorbed in `TECHNICAL_DESIGN_BASELINE.md §5` (`CONF-12`) |
| | [`API-MOBILE-COMPATIBILITY.md`](API-MOBILE-COMPATIBILITY.md) | `SecureStore` Bearer + single-flight refresh portability absorbed in `TECHNICAL_DESIGN_BASELINE.md §5.2` |
| | [`FRONTEND-ARCHITECTURE.md`](FRONTEND-ARCHITECTURE.md) | Monorepo UI boundaries, Tailwind rule, lazy loading absorbed in `TECHNICAL_DESIGN_BASELINE.md §1.2` |
| | [`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md) | Active deployment, health/ready/metrics, backup/restore & rollback (reconciled for `CONF-07..09` in `DOC-MIG-06`) |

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
- **Merge Matrix (`DOC-MIG-03`):** [`migration/mappings/LEGACY_TO_V21_MAPPING.md`](migration/mappings/LEGACY_TO_V21_MAPPING.md)
- **Conflict Register & Baseline Audits:** [`migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md`](migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md) · [`DOC_MIG_01_DOCUMENT_INVENTORY.md`](migration/reports/DOC_MIG_01_DOCUMENT_INVENTORY.md) · [`DOC_MIG_01_SOURCE_MATRIX.csv`](migration/reports/DOC_MIG_01_SOURCE_MATRIX.csv) · [`DOC_MIG_01_V21_PACKAGE_VALIDATION.md`](migration/reports/DOC_MIG_01_V21_PACKAGE_VALIDATION.md) · [`CLEANUP_CHANGELOG.md`](migration/reports/CLEANUP_CHANGELOG.md)
- **Session Reports:** [`MIGRATION_SESSION_REPORT_DOC-MIG-01.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-01.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-02.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-02.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-03.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-03-PHASE-B.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-04.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-04.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-05.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-05.md) · [`MIGRATION_SESSION_REPORT_DOC-MIG-06.md`](migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-06.md)
- **Archived Phase 1–4 & Legacy Milestones (`10` files):** [`FE-FINAL-REVIEW.md`](migration/archive/phase-1-4/FE-FINAL-REVIEW.md) · [`PHASE-1-FE-COMPLETION-REPORT.md`](migration/archive/phase-1-4/PHASE-1-FE-COMPLETION-REPORT.md) · [`PHASE-2-APPROVAL-PACKAGE.md`](migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) · [`PHASE-3-BE-DB-COMPLETION-REPORT.md`](migration/archive/phase-1-4/PHASE-3-BE-DB-COMPLETION-REPORT.md) · [`COMPREHENSIVE-AUDIT-AND-REVIEW.md`](migration/archive/phase-1-4/COMPREHENSIVE-AUDIT-AND-REVIEW.md) · [`FEATURE-WORKFLOW-SPECIFICATION.md`](migration/archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md) · [`feature-workflow-inventory.md`](migration/archive/phase-1-4/feature-workflow-inventory.md) · [`FE-TO-API-TRACEABILITY.md`](migration/archive/phase-1-4/FE-TO-API-TRACEABILITY.md) · [`assumptions-and-open-decisions.md`](migration/archive/phase-1-4/assumptions-and-open-decisions.md) · [`IMPLEMENTATION-ROADMAP.md`](migration/archive/legacy-plans/IMPLEMENTATION-ROADMAP.md)
- **Root Untracked Pack Policy (`CONF-15` `RESOLVED`):** Redundant `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` removed from primary worktree; `EduMotion_Specification_Baseline_Pack_v2.1.zip` retained locally untracked (`??`).

---

## 6. Repository Root References

- [`../README.md`](../README.md) — Monorepo setup, 17-actor seed catalog, testing flows, and deployment quickstart
- [`../edumotion-master-implementation-prompt.md`](../edumotion-master-implementation-prompt.md) — Historical Phase 1–4 master implementation prompt (preserved untouched until `DOC-MIG-07` merges its constraints into `specification-baseline/prompts/`)
