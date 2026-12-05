# Prompt 05 — Reproduce One Security Finding

> **Stage:** `AUDIT ONLY` (`Security Reproduction` — Group A). Do not implement a runtime fix in this session.

Input: Finding ID `[VF-XX]` (`VF-01..VF-11` in `research/SECURITY_FINDINGS_REGISTER.md`); EduMotion repository/branch `[URL / branch]`; mapped audit task (`EM-000b..e`).

1. Record exact current HEAD SHA (baseline `48394156c20c6eee9fa0082a7247515541bf93ce`) and dirty Git state.
2. Read the finding in `research/SECURITY_FINDINGS_REGISTER.md` and its paired negative/race test IDs in `implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` (`CFG-FAIL-01..05`, `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`, `AI-HARD-01..03`, `OPS-OUTBOX-01..03`).
3. Trace `route/controller -> middleware/guard -> service -> query/DB policy -> response/side effect`. Check every caller; do not assume a snippet is the whole path.
4. Identify attacker preconditions, actor (`14` canonical roles), tenant (`tenantId` vs `null` B2C), creator/owner, and assigned class/student scope.
5. Build the smallest safe reproduction in isolated test fixtures (PGlite/memory DB). Never run destructive tests against production data.
6. If adding a test file would exceed documentation-only session scope, provide an exact test plan instead and stop for authorization.
7. Classify as `REPRODUCED`, `REFUTED`, `PARTIAL`, or `UNKNOWN`. Separate `CODE_OBSERVED`, `RISK_PATH_CONFIRMED`, reachability, and exploitability (`REPRODUCED`). Never mark `REPRODUCED` without an executed command and exit code.

Where applicable test cross-tenant ID, cross-user ID, missing/null tenant, wrong role, unassigned participant, revoked permission, stale autosave revision, submit-vs-expiry race, and background worker path.

Deliver `implementation/reports/[VF-ID]_SECURITY_REPRODUCTION.md` and update `research/SECURITY_FINDINGS_REGISTER.md` with full SHA, paths/symbols/lines, command, expected/actual, exit code, impact, preconditions and confidence. Recommend a separate remediation task (`EM-001`, `EM-001b`, `EM-002`, `EM-002b`, `EM-003`, `EM-011`, `EM-012`, `EM-014b`) only if reproduced. Stop after this one finding.
