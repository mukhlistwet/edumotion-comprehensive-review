# Prompt 04 — Close Session and Prepare Next Runner

> **Stage:** `SESSION HANDOFF ONLY` (Group B — No New Implementation).

Close the current EduMotion session without starting new implementation work.

1. Verify current task scope against `ROADMAP_AND_TASK_REGISTRY.md` and classify status honestly as `COMPLETE`, `PARTIAL`, or `BLOCKED`.
2. Inspect `git status --short --branch`, current branch, full HEAD SHA, staged/unstaged diff, `git diff --cached --check`, and recent commits. Verify `EduMotion_Specification_Baseline_Pack_v2.1.zip` remains unstaged (`??`) and `docs/specification-baseline/MANIFEST.json` remains untouched.
3. Review test logs and screenshot evidence; report only commands, exit codes, and visual captures that actually executed (preserving `ASM-DEC-02` and `ASM-DEC-09` caveats).
4. Check for secrets, `file:///` URIs, broken relative Markdown links, unrelated modifications, temporary files, and missing documentation.
5. Update `ROADMAP_AND_TASK_REGISTRY.md`, `IMPLEMENTATION_STATUS.md`, decision/conflict logs, task report, and active `HANDOFF.md` (aligned with `implementation/HANDOFF_TEMPLATE.md`) BEFORE committing.
6. Stage explicit paths only (never `git add .`), commit, and record push/merge status truthfully. Never force-push or rewrite shared history.
7. Recommend the next task only after verifying prerequisites and open Owner gates (`CONF-*`, `OPEN-*`). Do not start it.
8. Generate ONE copy-ready prompt for the next single task including task ID, files to read, approved scope, dependencies, fail-closed gates, acceptance criteria, and actual `package.json` verification commands.

If the current task is incomplete or blocked, do not select a new task that depends on it. Make the handoff safe and explicit.
