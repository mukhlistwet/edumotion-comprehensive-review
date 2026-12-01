# RTM Schema and Completeness Rules

**Reconciled in `DOC-MIG-04`:** `2026-12-01`  
Normative companion to [`REQUIREMENTS_TRACEABILITY.md`](REQUIREMENTS_TRACEABILITY.md).

## 1. Canonical Evidence Class Vocabulary

Every requirement row and cross-mapped claim must declare its evidence class using one or more of these canonical labels:

- `OWNER_DECISION`: Explicit Product Owner decision or approved ADR (`ADR-001..010`, `ASM-DEC-01..10`, Owner gate decision).
- `CODE_OBSERVED`: Verified directly in pinned repository source/schema/contracts (`48394156c20c6eee9fa0082a7247515541bf93ce`) with path and symbol/line.
- `TEST_VERIFIED`: Verified by passing automated test file/ID and exit code `0` on pinned codebase (`npm test` `44/44` executed `2026-12-01`).
- `SOURCE_OBSERVED`: Observed directly in an existing repository artifact or Phase 4 report/PNG without fresh re-execution in the current session.
- `PROPOSAL`: Proposed v2.1 requirement or target behavior not yet approved or implemented.
- `PUBLICLY_DOCUMENTED`: Claim taken from external repository metadata/README without pinned commit SHA or code audit (`NOT_INSPECTED`).
- `INFERENCE`: Derived engineering conclusion explicitly labeled as inferred.
- `OPEN_QUESTION`: Unresolved Product Owner or legal decision (`CONF-03..06`, `CONF-11`, `CONF-14`, `OPEN-001..012`).
- `NOT_VERIFIED`: Capability, screenshot, or security finding lacking fresh reproduction/verification.

## 2. Required fields per requirement (`16` Fields — Zero Blank Cells Allowed)

| # | Field | Rule |
|---|---|---|
| 1 | Requirement ID | Stable immutable ID (`EM-*`). |
| 2 | Requirement statement | One testable behavior/quality outcome. |
| 3 | Requirement class | `Functional` / `Security` / `Data` / `Accessibility` / `Performance` / `Operational` / `Compatibility`. |
| 4 | Priority | `P0` / `P1` / `P2` (P0 security/blocker requires verified path & impact or accepted risk). |
| 5 | Persona and tenant scope | Actor role(s) and tenant (`tenantId`) / B2C (`tenantId: null`) / platform scope. |
| 6 | Evidence class | Canonical label(s) from Section 1. |
| 7 | Source reference | Repo/commit SHA + path/symbol/line (`48394156`), or `OWNER_DECISION`, or `PROPOSAL`. |
| 8 | Business rule | Explicit `BR-*` ID(s) in [`BUSINESS_RULES.md`](BUSINESS_RULES.md) + ADR/decision ID(s). |
| 9 | Journey and screen | Explicit `J-01..14` ID(s) in [`USER_JOURNEYS.md`](USER_JOURNEYS.md) and `SCR-*` ID (or `PENDING_DOC_MIG_05: <route>` / `N/A: <rationale>`). |
| 10 | Domain/API/event/state/ADR | Exact modules, schema/DB entities, OpenAPI paths, state machines, or `PENDING_DOC_MIG_06`. |
| 11 | Security/data policy | Tenant/object authorization, data classification, retention, and audit needs. |
| 12 | Acceptance criteria | Deterministic observable positive and negative outcomes (or `BLOCKED` / `OPEN_QUESTION` rationale). |
| 13 | Test IDs | Existing Vitest/Playwright/legacy QA test IDs, or `REQUIRED_IN_DOC_MIG_06` / `NOT_IMPLEMENTED`. |
| 14 | Implementation task | One primary `EM-*` task ID (or `IMPLEMENTED_PHASE_1_4` + hardening/extension task ID). |
| 15 | Evidence/status | Lifecycle status (Section 4) + test command/SHA/report/PNG status (`NOT_VISUALLY_VERIFIED` if no PNG). |
| 16 | Owner approval | `OWNER_DECISION (ADR-*/Phase 2-4)` or `NEEDS_OWNER_DECISION (CONF-*/OPEN-*)` or `NOT_APPLICABLE_INTERNAL_SECURITY_GATE`. |

## 3. Legacy Test-ID Compatibility Rule (`CONF-17`)

Executable tests in [`tests/unit/qa-acceptance-domain.test.js`](../../../tests/unit/qa-acceptance-domain.test.js) and legacy documentation use stable IDs `FEAT-*`, `JRN-001..015`, `QST-001..010`, `AIQ-001..010`, `ASM-001..008`, and `PRG-001..007`. **Agents must NOT break or silently rename implemented test IDs** to match `EM-*` prefixes. Every active legacy `FEAT-*` and QA scenario ID must remain bidirectionally cross-mapped to `EM-*` rows in [`REQUIREMENTS_TRACEABILITY.md §3`](REQUIREMENTS_TRACEABILITY.md#3-legacy-to-v21-bidirectional-id-cross-map-conf-17).

## 4. Readiness rule

A requirement is `READY_FOR_IMPLEMENTATION` only when actor/scope, business rule, UX/screen spec (`DOC-MIG-05`), domain/API (`DOC-MIG-06`), acceptance criteria, negative tests, single-session task (`DOC-MIG-07`), dependencies, and owner decisions are resolved. `TBD` is not approval; use explicit `BLOCKED: ...`, `NEEDS_OWNER_DECISION: ...`, `PENDING_DOC_MIG_05: ...`, or `PENDING_DOC_MIG_06: ...` markers.

## 5. Bidirectional orphan checks

Every RTM audit (`DOC-MIG-04` product check, `DOC-MIG-08` cross-doc check) must verify:

- Requirement without journey/business rule/acceptance/test mapping.
- Screen (`DOC-MIG-05`) without requirement, persona, permission, or UI states.
- API (`DOC-MIG-06`) without authz, validation, error contract, or test.
- Entity (`DOC-MIG-06`) without owner/tenant scope, lifecycle, and retention/deletion rule.
- State transition (`DOC-MIG-06`) without actor, guard, side effect, and test.
- Task (`DOC-MIG-07`) without requirement, bounded scope, dependency, acceptance, test, and rollback.
- Reused external reference without pinned 40-character commit SHA and license decision (`REPOSITORY_CATALOG.md`, `LICENSE_AND_REUSE_GUARDRAILS.md`).
- UI screenshot (`DOC-MIG-05`) without screen ID, viewport, fixture/state, and approval status.

Check both forward and reverse mapping: every requirement maps to implementation or a target task, and every implemented Phase 1–4 `FEAT-*` / QA test capability maps back to an `EM-*` row (`REQUIREMENTS_TRACEABILITY.md §§2–3`).

## 6. Lifecycle Status Vocabulary

`DRAFT` · `NEEDS_EVIDENCE` · `NEEDS_OWNER_DECISION` · `DESIGN_READY` · `READY_FOR_IMPLEMENTATION` · `IMPLEMENTED_BASELINE_NEEDS_AUDIT` · `IMPLEMENTED` · `VERIFIED` · `DEFERRED` · `REJECTED`
