# Prompt 05 — Reproduce One Security Finding

MODE: AUDIT ONLY. Do not implement a fix in this session.

Input: Finding ID `[VF-XX]`; EduMotion repository/branch `[URL / branch]`.

1. Record exact current HEAD SHA and dirty Git state.
2. Read the finding in `research/SECURITY_FINDINGS_REGISTER.md`.
3. Trace route/controller -> middleware/guard -> service -> query/DB policy -> response/side effect. Check every caller; do not assume a snippet is the whole path.
4. Identify attacker preconditions, actor, tenant, owner and assigned scope.
5. Build the smallest safe reproduction in isolated test fixtures. Never run destructive tests against production data.
6. If adding a test would change repository scope, provide a test plan instead and stop for approval.
7. Classify as REPRODUCED, REFUTED, PARTIAL or UNKNOWN. Separate code observation, reachability and exploitability.

Where applicable test cross-tenant ID, cross-user ID, missing tenant, wrong role, unassigned participant, revoked permission and background worker path.

Deliver `implementation/reports/[VF-ID]_SECURITY_REPRODUCTION.md` and update the finding register with full SHA, paths/symbols/lines, command, expected/actual, exit code, impact, preconditions and confidence. Recommend a separate remediation task only if reproduced. Stop after this one finding.
