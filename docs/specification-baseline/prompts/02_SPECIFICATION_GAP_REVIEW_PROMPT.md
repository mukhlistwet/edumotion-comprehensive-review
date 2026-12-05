# Prompt 02 — Specification Gap and Drift Review

> **Stage:** `REVIEW ONLY` (`Documentation-Only` — Group A). Do not implement runtime code or silently invent answers to open Owner decisions.

Act as an independent principal reviewer. Read the complete EduMotion research, PRD, requirement traceability (`50` `EM-*` rows, `37` `FEAT-*` groups, `50` QA IDs), user journeys (`J-01..14`), business rules, UX/UI (`74` `SCR-*` rows), architecture (`58` SQL tables, `86` OpenAPI paths, `14` outbox events), ADRs (`ADR-001..010`, `ADR-TECH-001`, `ADR-PROD-001..005`), task registry (`43` bounded tasks), security register (`VF-01..11`), conflict register (`CONF-01..17`), and current code audit (`48394156`).

Do not implement code. Find contradictions, omissions, ambiguous terms, broken links, dangling IDs, unsupported assumptions and gaps likely to cause an AI coding agent to build the wrong product.

Check at minimum:

- Each of the `14` canonical roles has explicit permissions (`32` keys) and screens, and proposed role additions (`CONF-06` / `OPEN-003`) remain isolated as `PROPOSAL`.
- Every user journey (`J-01..14`) has start/end states, exception paths and API/domain coverage.
- Question, assessment, attempt, Journey chapter snapshot, and AI job lifecycles are explicit and consistent.
- Published snapshots are immutable (`VF-10`) and historical results/grading reproducible.
- Tenant/object ownership applies to synchronous and background operations (`VF-08`, `VF-09`, `SEC-NEG-01..12`).
- Curriculum versions and outcome mappings survive historical changes.
- AI-generated content has source provenance, validation, human review and no bypass around publication (`VF-04`, `AI-HARD-01..03`).
- Arabic RTL, harakat, mixed direction and regional scripts (`VF-05`, `VF-07`, `I18N-NORM-01..05`) are specified and tested beyond Unicode storage.
- Screen specs include responsive (`320..1920`, `390x844`), loading, empty, error, disabled and accessibility states, with `NOT_VISUALLY_VERIFIED` honest where uncaptured (`63` screens).
- Design references and critical visual decisions have owner approval (`OPEN-012`).
- Every requirement maps bidirectionally to screens, API/domain elements, tasks (`43` tasks), and tests (`0` orphans, `0` broken links, `0` `file:///` URIs, `MANIFEST.json` untouched).
- Licenses and external dependencies (`CONF-14`) are reviewed.

Create a prioritized gap report with severity, concrete example, affected document/requirement/task IDs, recommended patch and whether Owner decision is needed. Update traceability only after recording the change rationale. End with a **`GO` / `CONDITIONAL GO` / `NO-GO`** recommendation and explicit blockers.
