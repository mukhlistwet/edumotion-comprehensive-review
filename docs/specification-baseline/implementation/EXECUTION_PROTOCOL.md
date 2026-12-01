# AI Agent Execution Protocol — One Task per Session

## 1. Core rule

**Exactly one task/runner per session.** Session starts by identifying one `READY` task. Session ends with verified status and explicit handoff. Do not opportunistically implement neighboring work.

## 2. Start-of-session checklist

1. Read `README_FIRST.md`, `TASK_REGISTRY`, `IMPLEMENTATION_STATUS` and `HANDOFF`.
2. Run `git status --short --branch`, `git log -5 --oneline`, inspect diff and current branch.
3. Preserve uncommitted user changes; never reset/clean them.
4. Read task plan, dependency and acceptance criteria.
5. Verify that the task is `READY` and prerequisites are COMPLETE.
6. Record current commit SHA and working tree state in the task plan.

## 3. Required task plan before edits

- Objective and user-visible result.
- In-scope and out-of-scope changes.
- Requirement IDs and approved design/screen/API references.
- Exact expected files/modules and dependencies.
- Domain/API/data changes and migration plan.
- Security/privacy/performance risks.
- Acceptance criteria (Given/When/Then).
- Tests to run, including negative/failure/race cases.
- Rollback and compatibility strategy.
- Expected screenshots/visual evidence where UI changes.

If required information is absent, stop and report a blocker; do not invent product behavior.

## 4. During implementation

- Follow approved specs and existing code conventions.
- Do not change framework, architecture, public API, data model or design direction without ADR/approval.
- No hidden fallback that changes security or product behavior.
- No TODO/stub/mock presented as complete behavior.
- No hard-coded demo data or credentials in production paths.
- Add tests with code changes; test negative permissions and state transitions.
- Keep diff scoped. Record new findings as separate tasks.

## 5. Verification gate

Run applicable checks:

- Unit tests.
- Integration/API tests.
- E2E tests for user journey.
- Lint/format/typecheck/build.
- Migration/seed tests.
- Security/authorization tests.
- Accessibility and visual regression/screenshot checks for UI.
- Load/benchmark only when task requires it; write workload assumptions.

Record exact commands, exit codes, relevant output, environment and skipped tests. Do not claim a test passed if it was not run. Do not suppress a failure to create a green summary.

## 6. UI-specific verification

- Run the actual app.
- Capture screenshots at the approved viewport and application state.
- Compare against approved design references, not personal taste.
- Check loading/empty/error/disabled/permission states and keyboard behavior.
- Check RTL/mixed script when relevant.
- Record visual evidence path and any known mismatch.

## 7. Git and change safety

- Never force-push, rewrite shared history, reset hard, delete untracked user files or amend a user commit.
- Inspect `git diff --check`, `git diff`, and staged diff for unrelated changes/secrets.
- Commit only the task scope with a clear message.
- Push only the intended branch and remote. If credentials, permissions, network or branch protection block push, report it exactly; do not claim push succeeded.
- Never commit secrets, personal data, raw uploads, temporary research clones or generated test artifacts that are not intended project assets.

## 8. Completion and handoff

A task is `COMPLETE` only if all acceptance criteria pass, mandatory tests run and pass, no P0/P1 blocker remains within scope, documentation/status are updated, commit exists and push status is accurately stated.

At end update:

- `IMPLEMENTATION_STATUS.md`
- `TASK_REGISTRY`
- `HANDOFF.md`
- `DECISIONS_AND_OPEN_QUESTIONS.md` and ADRs if needed
- task report and test evidence

The handoff must include the next task recommendation and a copy-ready prompt for the next session. The next session must still execute only one task.
