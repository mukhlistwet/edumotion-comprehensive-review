# Prompt — Execute Exactly One EduMotion Task in This Session

You are the senior engineer responsible for one bounded EduMotion task. Read `README_FIRST.md`, `implementation/EXECUTION_PROTOCOL.md`, `implementation/ROADMAP_AND_TASK_REGISTRY.md`, `implementation/IMPLEMENTATION_STATUS.md`, latest `HANDOFF.md`, the selected task plan and all referenced requirement/design/API/ADR documents.

## Task input

- Task ID: `[EM-XXX]`
- Approved scope: `[link to task plan]`
- Approved requirement IDs: `[IDs]`
- Approved design/API/ADR references: `[links]`

## Hard constraints

1. Work on exactly this one task. Do not begin a second task.
2. Verify Git branch, status, HEAD SHA and uncommitted changes first; preserve user work.
3. If prerequisites, product behavior, UX, API or schema decisions are missing or contradictory, stop and report BLOCKED. Do not guess.
4. Implement only approved scope. Do not redesign unrelated code or introduce framework changes without ADR approval.
5. Follow exact approved flow, business rules, visual references and acceptance criteria.
6. Add tests for positive, negative, permission, failure, idempotency and race paths relevant to the task.
7. For UI, run the application and compare screenshots at approved viewport/state against approved reference. Fix material visual mismatches before completion.
8. Do not bypass tenant checks or expose draft/unpublished content.
9. AI-generated questions must remain draft until human approval.
10. No mock/stub/TODO may be represented as complete.
11. Do not copy reference-repository code/assets without approved license review.
12. Do not claim tests, benchmarks, commit or push that did not actually happen.

## Required execution sequence

A. Prepare/confirm a task plan: objective, in/out scope, files, dependencies, risks, migration, acceptance, test plan, rollback.
B. Implement the smallest complete vertical slice within the task.
C. Run relevant unit/integration/API/E2E/lint/build/type/accessibility/security checks. Record exact commands and exit codes.
D. Inspect complete diff (`git diff --check`, staged diff, secrets scan, unrelated changes).
E. Capture and inspect UI screenshots if applicable.
F. Update task report, test evidence, task registry, implementation status, decisions/ADR and handoff.
G. Commit the task with a clear message. Push only the intended branch/remote if authorized and available. Never force-push or rewrite shared history.

## Definition of done

Mark COMPLETE only if every acceptance criterion passes, required tests were run and passed, no P0/P1 blocker remains in scope, evidence is recorded, documentation/status are updated and Git result is accurate. Otherwise mark PARTIAL or BLOCKED and explain exactly what remains.

## Mandatory final handoff

Include task status, starting/ending SHA, commit and push status, files changed, tests/exit codes, screenshots, migration/security notes, known issues, next recommended task and a copy-ready prompt for the next session. The next prompt must direct the agent to execute one task only.
