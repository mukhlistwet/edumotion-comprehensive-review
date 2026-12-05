# EduMotion — Specification Baseline Pack v2.1

**Version:** `2.1.0-hardening-overlay` (reconciled & independently reviewed through `DOC-MIG-09`, `2026-12-05` — status: `READY_FOR_OWNER_REVIEW`)
**Prepared:** 1 December 2026  
**Primary project repository:** https://github.com/mukhlistwet/edumotion-comprehensive-review  
**Pinned Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)  
**Purpose:** specification hardening before target expansion implementation; this package does not authorize new runtime changes by itself.

> [!NOTE]
> **`DOC-MIG-04` Readiness & Harmonization Note (`CONF-03` `OPEN_QUESTION` — Fail-Closed Separation):**
> - **(a) Existing Phase 1–4 Implemented Codebase Baseline:** Grounded at pinned runtime commit `48394156c20c6eee9fa0082a7247515541bf93ce` (`10/10` Vitest test files, `44/44` tests `TEST_VERIFIED` on `2026-12-01` in [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md)). Historical Phase 1–4 Owner approvals are preserved in [`../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) *(archived)*, [`../migration/archive/phase-1-4/phase-gates.md`](../migration/archive/phase-1-4/phase-gates.md) *(archived)*, and [`../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) *(archived)*. Open security, container, Redis, and assessment-concurrency review items ([`CONF-07`..`CONF-12`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-07)) were audited in [`DOC-MIG-06`](../migration/DOCUMENTATION_MIGRATION_TASKS.md#3-task-register-doc-mig-01-through-doc-mig-09) (`research/SECURITY_FINDINGS_REGISTER.md`) with runtime remediation queued.
> - **(b) v2.1 Target Hardening & Expansion Scope:** **`NOT_AUTHORIZED`** for new runtime feature implementation until Section 4 no-go gates and pending Owner decisions ([`CONF-03`..`CONF-06`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`OPEN-001`..`OPEN-012`](product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) are explicitly resolved.

## 1. What changed in v2.1

This release preserves the v2.0 research and specification baseline, while adding corrective controls for audit status, current-product preservation, security findings, assessment lifecycle, Arabic/Unicode handling, traceability, screen-level design, task sizing, and agent execution.

Key additions:

- [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) — consolidated findings `VF-01`–`VF-11` (source-path audit completed in `DOC-MIG-06` at `48394156`: `7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED`).
- [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) — inventory preserving existing EduMotion capabilities (`CODE_OBSERVED` / `TEST_VERIFIED` at pinned SHA `48394156c20c6eee9fa0082a7247515541bf93ce`) before adding generic LMS workflows.
- [`product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md`](product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md) — required end-to-end traceability fields and orphan checks.
- [`design/SCREEN_SPECIFICATION_TEMPLATE.md`](design/SCREEN_SPECIFICATION_TEMPLATE.md) and [`design/SCREEN_COVERAGE_REGISTER.md`](design/SCREEN_COVERAGE_REGISTER.md) — screen-by-screen design contract (`DOC-MIG-05` `COMPLETE`: `74` `SCR-*`, `21/21` PNGs).
- [`architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) — non-destructive Unicode, Arabic, BiDi, and regional-script rules (`DOC-MIG-06` `COMPLETE`).
- [`implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) — security and exam lifecycle requirements/tests (`DOC-MIG-06` `COMPLETE`).
- Focused prompts under [`prompts/`](prompts/00_MASTER_PLANNING_PROMPT.md) splitting source audit, product preservation, security reproduction, screen specification, and independent gap review into bounded sessions (`DOC-MIG-07` `COMPLETE`).

## 2. Evidence status — read this before relying on claims

This pack intentionally distinguishes four different activities:

| Activity | Status in this working baseline | Meaning |
|---|---|---|
| Public repository/README research | `PARTIAL` (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`) | Repository identity and public feature claims were collected (unpinned discovery URLs); not a complete source audit. |
| EduMotion source inspection | `GROUNDED FOR PRODUCT CAPABILITIES` (`DOC-MIG-04`); `SOURCE-PATH AUDITED FOR VF-01..11` (`DOC-MIG-06`) | [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) is grounded via `CODE_OBSERVED` / `TEST_VERIFIED` at pinned SHA `48394156c20c6eee9fa0082a7247515541bf93ce` (`Vitest 44/44 PASS` on `2026-12-01`). `VF-01`–`VF-11` source call paths were audited in `DOC-MIG-06` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`). |
| Reproduction through automated tests | `PARTIAL` (`44/44` Vitest passed; `0` live `VF-01..11` `REPRODUCED`) | Phase 1–4 domain/contract/backend/integration Vitest suite passes on pinned codebase; bounded live security & concurrency reproduction audits (`EM-000b..e`) remain `READY` pending authorization. |
| Full reference-repository source and license audit | `NOT_COMPLETE` | Exact commit pinning, file-level review, dependency/license checks, and local test evidence remain required before any reuse (`CONF-14`, `CONF-16`). |

**Do not treat `VF-01`–`VF-11` as eleven proven exploitable vulnerabilities.** They are pinned source observations and `RISK_PATH_CONFIRMED` call paths governed by [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) (`DOC-MIG-06` complete; `0` `REPRODUCED`). Exploitability and severity depend on call paths, deployment configuration, authorization model, and isolated reproduction tests (`EM-000b..e`).

The v2.0 README had inconsistent language: it described a direct source inspection while `IMPLEMENTATION_STATUS.md` said the current-code audit had not started. v2.1 resolves this by separating preliminary observations from independently reproducible evidence, and `DOC-MIG-04` grounds the current product capabilities cleanly at commit `48394156c20c6eee9fa0082a7247515541bf93ce`.

## 3. How to apply this package to the repository

This working copy lives in `docs/specification-baseline/` per Owner decision [`CONF-02`](../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-02). Reconcile domain by domain through the bounded migration sequence in [`../migration/DOCUMENTATION_MIGRATION_TASKS.md`](../migration/DOCUMENTATION_MIGRATION_TASKS.md):

1. Keep [`MANIFEST.json`](MANIFEST.json) untouched as the original extracted v2.1 checksum record.
2. Harmonize `research/` and `product/` (`DOC-MIG-04` — complete).
3. Harmonize `design/` (`DOC-MIG-05` — complete), `architecture/` and security (`DOC-MIG-06` — complete), and `implementation/` and `prompts/` (`DOC-MIG-07` — complete).
4. Run cross-document traceability/link validation (`DOC-MIG-08` — complete) and [`prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`](prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md) (`DOC-MIG-09` — complete; see [`../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md)).
5. Read [`implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md`](implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md) before running implementation prompts.
6. Only after the owner-approved gates pass (`CONF-03..06`, `CONF-11`, `OPEN-001..012`) may any agent use [`prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md`](prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md).

## 4. No-go conditions before new target implementation

Do not start new v2.1 runtime feature implementation while any of the following applies:

- P0 security findings (`VF-01..11`) are `CONFIRMED` / `REPRODUCED` and unfixed/unaccepted.
- Authentication, tenant scope, object ownership, participant eligibility, or draft/published boundaries are unspecified.
- Assessment question snapshots and attempt lifecycle are not immutable/reproducible by design.
- Existing EduMotion capability inventory has not been reconciled against source and owner intent.
- Critical screens have no approved screen specification and visual reference.
- Requirements cannot be traced to business rules, screen/domain/API, acceptance criteria, tests, and one task.
- Open product decisions that change user-visible behavior (`CONF-03..06`, `CONF-11`, `OPEN-001..012`) remain unresolved.
- Task scope is larger than one independently testable session.

## 5. Source and reuse guardrails

Research repositories are references, not implementation dependencies by default. Default to behavioral/architectural learning. Do not copy source, assets, fonts, stylesheets, icons, docs, or tests without file-level license and notice review. A permissive repository license does not automatically clear its dependencies or assets. See [`research/LICENSE_AND_REUSE_GUARDRAILS.md`](research/LICENSE_AND_REUSE_GUARDRAILS.md).

## 6. Core files

| Area | Key files |
|---|---|
| Research (`DOC-MIG-04` / `DOC-MIG-06` `COMPLETE`) | [`research/REPOSITORY_CATALOG.md`](research/REPOSITORY_CATALOG.md) · [`research/FEATURE_COMPARISON.md`](research/FEATURE_COMPARISON.md) · [`research/LICENSE_AND_REUSE_GUARDRAILS.md`](research/LICENSE_AND_REUSE_GUARDRAILS.md) · [`research/SOURCE_CODE_AUDIT_PROTOCOL.md`](research/SOURCE_CODE_AUDIT_PROTOCOL.md) · [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md) |
| Product (`DOC-MIG-04`–`07` `COMPLETE`) | [`product/PRD.md`](product/PRD.md) · [`product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) · [`product/DECISIONS_AND_OPEN_QUESTIONS.md`](product/DECISIONS_AND_OPEN_QUESTIONS.md) · [`product/REQUIREMENTS_TRACEABILITY.md`](product/REQUIREMENTS_TRACEABILITY.md) · [`product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md`](product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md) · [`product/USER_JOURNEYS.md`](product/USER_JOURNEYS.md) · [`product/BUSINESS_RULES.md`](product/BUSINESS_RULES.md) |
| Design (`DOC-MIG-05` `COMPLETE`) | [`design/UX_UI_SPECIFICATION.md`](design/UX_UI_SPECIFICATION.md) · [`design/SCREEN_SPECIFICATION_TEMPLATE.md`](design/SCREEN_SPECIFICATION_TEMPLATE.md) · [`design/SCREEN_COVERAGE_REGISTER.md`](design/SCREEN_COVERAGE_REGISTER.md) |
| Architecture (`DOC-MIG-06` `COMPLETE`) | [`architecture/TECHNICAL_DESIGN_BASELINE.md`](architecture/TECHNICAL_DESIGN_BASELINE.md) · [`architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) |
| Implementation governance (`DOC-MIG-06` / `DOC-MIG-07` `COMPLETE`) | [`implementation/ROADMAP_AND_TASK_REGISTRY.md`](implementation/ROADMAP_AND_TASK_REGISTRY.md) · [`implementation/EXECUTION_PROTOCOL.md`](implementation/EXECUTION_PROTOCOL.md) · [`implementation/IMPLEMENTATION_STATUS.md`](implementation/IMPLEMENTATION_STATUS.md) · [`implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) |
| Prompts (`DOC-MIG-07` `COMPLETE`) | [`prompts/00_MASTER_PLANNING_PROMPT.md`](prompts/00_MASTER_PLANNING_PROMPT.md) and focused prompts [`05`](prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md)–[`08`](prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md) |

## 7. Integrity

[`MANIFEST.json`](MANIFEST.json) is preserved untouched as the original extracted v2.1 pack checksum record (`36/36` files, byte count and SHA-256 verified before `DOC-MIG-04` harmonization edits). Working-copy reconciliation updates in `docs/specification-baseline/` during `DOC-MIG-04`–`DOC-MIG-08` are tracked via Git commits and validated in `DOC-MIG-08` / `DOC-MIG-09` without altering `MANIFEST.json`.
