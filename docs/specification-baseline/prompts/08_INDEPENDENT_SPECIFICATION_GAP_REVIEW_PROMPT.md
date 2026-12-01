# Prompt 08 — Independent Specification Gap Review

MODE: REVIEW ONLY. Do not implement or silently overwrite owner decisions.

Review one bounded release slice/feature group at a time. Check:

- Evidence: pinned commits, source paths/lines, tests, licenses and confidence.
- Product preservation: existing capability classifications and owner-approved changes.
- Requirements: unique/testable IDs, actors, priorities, positive and negative acceptance.
- Journeys/business rules: happy, error, permission, retry and recovery paths.
- Design: screen coverage, wireframes, visual references, role navigation, responsive/accessibility/RTL.
- Architecture: domain boundaries, ERD, API contracts, authz, lifecycle/state machines, migration/rollback.
- Security: tenant/object ownership, BOLA/IDOR, published-only delivery, secrets, files, jobs and audit.
- AI: real provider behavior, provenance, validation, quota/cost, retry/idempotency and human approval.
- Multiscript: raw text preservation, versioned normalization, script-specific input/render/search/grading/export tests.
- Execution: task sizing, dependency graph, acceptance/test/rollback and one-task-per-session.

Create `implementation/reports/SPEC_GAP_REVIEW_[SCOPE].md` with severity, evidence, consequence, recommendation, owner decision, affected IDs and whether it blocks implementation. Identify forward and reverse orphans. End with GO, CONDITIONAL GO or NO-GO and explicit criteria. Stop after the selected scope.
