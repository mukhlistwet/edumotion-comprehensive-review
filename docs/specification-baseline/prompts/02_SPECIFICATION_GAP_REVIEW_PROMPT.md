# Prompt — Specification Gap and Drift Review

Act as an independent principal reviewer. Read the complete EduMotion research, PRD, requirement traceability, user journeys, business rules, UX/UI, architecture, ADRs, task registry and current code audit.

Do not implement code. Find contradictions, omissions, ambiguous terms, unsupported assumptions and gaps likely to cause an AI coding agent to build the wrong product.

Check at minimum:

- Each role has explicit permissions and screens.
- Every user journey has start/end states, exception paths and API/domain coverage.
- Question/assessment/attempt/AI job lifecycles are explicit and consistent.
- Published snapshots are immutable and historical results reproducible.
- Tenant/object ownership applies to synchronous and background operations.
- Curriculum versions and outcome mappings survive historical changes.
- AI-generated content has source provenance, validation, human review and no bypass around publication.
- Arabic RTL, harakat, mixed direction and regional scripts are tested beyond Unicode storage.
- Screen specs include responsive, loading, empty, error, disabled and accessibility states.
- Design references and critical visual decisions have owner approval.
- Every requirement maps to a screen, API/domain element, task and test.
- Every task is scoped to one agent session with acceptance criteria and rollback.
- Licenses and external dependencies are reviewed.

Create a prioritized gap report with severity, concrete example, affected document IDs, recommended patch and whether owner decision is needed. Update traceability only after recording the change rationale. Do not invent answers to open questions. The output must end with a GO / CONDITIONAL GO / NO-GO recommendation for implementation readiness and a list of blockers.
