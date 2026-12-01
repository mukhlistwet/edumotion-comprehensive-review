# RTM Schema and Completeness Rules

Normative companion to `REQUIREMENTS_TRACEABILITY.md`.

## Required fields per requirement

| Field | Rule |
|---|---|
| Requirement ID | Stable immutable ID. |
| Requirement statement | One testable behavior/quality outcome. |
| Category and priority | Functional/security/data/accessibility/performance/operational/compatibility; approved priority scheme. |
| Persona and tenant scope | Actor and institution/personal scope. |
| Evidence class | Source fact, owner decision, inference, proposal or open question. |
| Source reference | Repo URL + full commit SHA + path/symbol/line, or explicit `OWNER_DECISION`. |
| Business rule | BR-ID and approved decision ID. |
| Journey and screen | J-ID and SCR-ID, or explicit N/A with rationale. |
| Domain/API/event/state/ADR | IDs or explicit N/A. |
| Security/data policy | Tenant/object authorization, data class, retention and audit needs. |
| Acceptance criteria | Deterministic observable positive and negative outcomes. |
| Test IDs | Unit/integration/API/E2E/accessibility/security/performance as relevant. |
| Implementation task | One primary EM task; shared dependencies mapped explicitly. |
| Evidence/status | Test output, screenshot, report, commit SHA and status. |
| Owner approval | Required for material user-facing, policy, scope and data decisions. |

## Readiness rule

A requirement is `READY_FOR_IMPLEMENTATION` only when actor/scope, business rule, UX, domain/API, acceptance criteria, negative tests, task, dependencies and owner decisions are resolved. `TBD` is not approval; use `BLOCKED` or `NEEDS_OWNER_DECISION`.

## Bidirectional orphan checks

- Requirement without journey/business rule/acceptance/test.
- Screen without requirement, persona, permission or UI states.
- API without authz, validation, error contract or test.
- Entity without owner/tenant scope, lifecycle and retention/deletion rule.
- State transition without actor, guard, side effect and test.
- Task without requirement, bounded scope, dependency, acceptance, test and rollback.
- Reused reference without pinned commit and license decision.
- Screenshot without screen ID, viewport, fixture/state and approval status.

Check both forward and reverse mapping: every requirement maps to implementation, and every implementation artifact maps back to a requirement or documented technical-enabler rationale.

Suggested statuses: `DRAFT`, `NEEDS_EVIDENCE`, `NEEDS_OWNER_DECISION`, `DESIGN_READY`, `READY_FOR_IMPLEMENTATION`, `IMPLEMENTED`, `VERIFIED`, `DEFERRED`, `REJECTED`.
