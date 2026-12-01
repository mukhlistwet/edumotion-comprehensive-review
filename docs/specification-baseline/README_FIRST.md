# EduMotion — Specification Baseline Pack v2.1

**Version:** 2.1.0-hardening-overlay  
**Prepared:** 1 December 2026  
**Primary project repository:** https://github.com/mukhlistwet/edumotion-comprehensive-review  
**Purpose:** specification hardening before implementation; this package does not authorize runtime changes by itself.

## 1. What changed in v2.1

This release preserves the v2.0 research and specification baseline, while adding corrective controls for audit status, current-product preservation, security findings, assessment lifecycle, Arabic/Unicode handling, traceability, screen-level design, task sizing, and agent execution.

Key additions:

- `research/SECURITY_FINDINGS_REGISTER.md` — consolidated preliminary findings VF-01–VF-11 with evidence/reproduction requirements.
- `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` — inventory to preserve existing EduMotion capabilities before adding generic LMS workflows.
- `product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md` — required end-to-end traceability fields and orphan checks.
- `design/SCREEN_SPECIFICATION_TEMPLATE.md` and `design/SCREEN_COVERAGE_REGISTER.md` — screen-by-screen design contract.
- `architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` — non-destructive Unicode, Arabic, BiDi, and regional-script rules.
- `implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` — security and exam lifecycle requirements/tests.
- New prompts that split source audit, product preservation, security reproduction, screen specification, and independent gap review into bounded sessions.

## 2. Evidence status — read this before relying on claims

This pack intentionally distinguishes four different activities:

| Activity | Status in this package | Meaning |
|---|---|---|
| Public repository/README research | `PARTIAL` | Repository identity and public feature claims were collected; not a complete source audit. |
| EduMotion source inspection | `PRELIMINARY / PARTIAL` | Some source paths and code patterns were inspected in the v2 preparation. The inspection is not represented as a complete, independently reproducible audit. |
| Reproduction through automated tests | `NOT VERIFIED` | No claim that all security or business-flow concerns were reproduced through tests. |
| Full reference-repository source and license audit | `NOT COMPLETE` | Exact commit pinning, file-level review, dependency/license checks, and test evidence remain required. |

**Do not treat `VF-01`–`VF-11` as eleven proven exploitable vulnerabilities.** They are code observations or risk hypotheses that require the status and evidence procedure in `research/SECURITY_FINDINGS_REGISTER.md`. Some may be confirmed code defects; exploitability and severity depend on call paths, deployment configuration, authorization model, and tests.

The v2.0 README had inconsistent language: it described a direct source inspection while `IMPLEMENTATION_STATUS.md` said the current-code audit had not started. v2.1 resolves this by recording the work as preliminary/partial and requiring reproducible evidence before confirmation.

## 3. How to apply this package to the repository

This is a **full package**: it contains the v2.0 documents plus v2.1 edits and additions.

1. Extract the ZIP to a temporary directory.
2. Compare the package against the existing `docs/specification-baseline/` in EduMotion. Do not overwrite owner changes blindly.
3. Copy/merge the contents into `docs/specification-baseline/` while preserving existing project-specific decisions and evidence.
4. Read `implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md` before running any prompt.
5. Start with `prompts/00_MASTER_PLANNING_PROMPT.md` in planning-only mode. It now acts as an orchestrator and must create bounded audit tasks/reports rather than trying to audit everything in one session.
6. Run the focused prompts for current-product inventory and security reproduction.
7. Complete and approve PRD, journeys, business rules, RTM, screen specifications, technical design, security findings, and task dependencies.
8. Run `prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`.
9. Only after the owner-approved gates pass may the agent use `prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md`.

## 4. No-go conditions before implementation

Do not start feature implementation while any of the following applies:

- P0 security findings are `CONFIRMED` and unfixed/unaccepted.
- Authentication, tenant scope, object ownership, participant eligibility, or draft/published boundaries are unspecified.
- Assessment question snapshots and attempt lifecycle are not immutable/reproducible by design.
- Existing EduMotion capability inventory has not been reconciled against source and owner intent.
- Critical screens have no approved screen specification and visual reference.
- Requirements cannot be traced to business rules, screen/domain/API, acceptance criteria, tests, and one task.
- Open product decisions that change user-visible behavior remain unresolved.
- Task scope is larger than one independently testable session.

## 5. Source and reuse guardrails

Research repositories are references, not implementation dependencies by default. Default to behavioral/architectural learning. Do not copy source, assets, fonts, stylesheets, icons, docs, or tests without file-level license and notice review. A permissive repository license does not automatically clear its dependencies or assets.

## 6. Core files

| Area | Key files |
|---|---|
| Research | `research/REPOSITORY_CATALOG.md`, `FEATURE_COMPARISON.md`, `SOURCE_CODE_AUDIT_PROTOCOL.md`, `SECURITY_FINDINGS_REGISTER.md` |
| Product | `product/PRD.md`, `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`, `REQUIREMENTS_TRACEABILITY.md`, `RTM_SCHEMA_AND_COMPLETENESS_RULES.md`, `USER_JOURNEYS.md`, `BUSINESS_RULES.md` |
| Design | `design/UX_UI_SPECIFICATION.md`, `SCREEN_SPECIFICATION_TEMPLATE.md`, `SCREEN_COVERAGE_REGISTER.md` |
| Architecture | `architecture/TECHNICAL_DESIGN_BASELINE.md`, `MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` |
| Implementation governance | `implementation/ROADMAP_AND_TASK_REGISTRY.md`, `EXECUTION_PROTOCOL.md`, `IMPLEMENTATION_STATUS.md`, `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` |
| Prompts | `prompts/00_MASTER_PLANNING_PROMPT.md` and focused prompts `05`–`08` |

## 7. Integrity

`MANIFEST.json` lists every documentation file except itself, with byte count and SHA-256. Verify it after extraction using the command in `implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md`. ZIP CRC validation and manifest SHA-256 validation are separate checks; both should pass.
