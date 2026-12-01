# Prompt — Close Session and Prepare Next Runner

Close the current EduMotion session without starting new implementation work.

1. Verify current task scope and classify status as COMPLETE, PARTIAL or BLOCKED.
2. Inspect Git status, current branch, HEAD SHA, staged/unstaged diff and recent commits.
3. Review test logs and screenshot evidence; report only what was actually run/observed.
4. Check for secrets, unrelated modifications, temporary files and missing documentation.
5. Update task registry, implementation status, decision log, task report and `HANDOFF.md`.
6. Record commit and push status truthfully. Never force-push or rewrite shared history.
7. Recommend the next task only after checking dependencies and blockers. Do not start it.
8. Generate a copy-ready prompt for the next session including task ID, files to read, approved scope, dependencies, acceptance criteria and tests.

If the current task is incomplete, do not select a new task that depends on it. Make the handoff safe and explicit.
