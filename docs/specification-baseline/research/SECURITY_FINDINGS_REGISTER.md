# EduMotion Security and Correctness Findings Register

**Status:** preliminary register; exact current commit and reproduction evidence must be added by the audit agent. A code observation is not automatically an exploitable vulnerability.

## Status vocabulary

- `REPORTED`: inherited from v2 review; not yet revalidated in current HEAD.
- `CODE_OBSERVED`: exact pattern confirmed at a pinned commit/path.
- `RISK_PATH_CONFIRMED`: reachable call path or deployment config makes the pattern relevant.
- `REPRODUCED`: automated/manual test demonstrates the failure.
- `REFUTED`: call-path analysis and tests show it does not apply under documented conditions.
- `PARTIAL`: applies only to certain routes/configurations/roles.
- `UNKNOWN`: insufficient evidence.
- `REMEDIATED`: fix merged and regression evidence passes.
- `ACCEPTED_RISK`: owner/security reviewer explicitly accepts documented residual risk.

## Findings

| ID | Concern from v2 review | Initial status | Suggested priority | Required verification |
|---|---|---|---|---|
| VF-01 | Demo persona login appears opt-out/default-enabled in auth service; development compose enables it. | REPORTED | P0 only if production path can enable it; otherwise config hardening P1 | Pin commit; trace production deployment; startup config tests; verify unauthenticated/demo access path. |
| VF-02 | JWT secret has a hardcoded fallback. | REPORTED | P0 if reachable in deployed production configuration | Trace sign/verify paths; test production startup with missing/weak secret; inspect deployment overrides. |
| VF-03 | Compose API build context may reference root Dockerfile that is absent. | REPORTED | P1 build/release blocker if supported build path fails | Reproduce `docker compose config` and `docker compose build` from clean checkout; capture exit code/log. |
| VF-04 | AI generation contains mock outputs and questionable retry/cost/type handling. | REPORTED | P1 product correctness; P0 only for demonstrated high-impact misuse | Unit/service/UI tests; trace provider implementation; distinguish mock vs live provider. |
| VF-05 | Text normalization may corrupt punctuation/Unicode/Arabic or produce inconsistent comparisons. | REPORTED | P1 correctness if relevant language/assessment is in scope | Build language-specific corpus; preserve raw input; test punctuation, whitespace, NFC and harakat. |
| VF-06 | Redis dependency appears unused; some CBT operations are absent/unclear. | REPORTED | P2 architecture/product gap until scope confirmed | Inspect runtime imports, queue/lock/cache, compose services, operational requirements and workload evidence. |
| VF-07 | UI appears to lack verified RTL/font/input coverage. | REPORTED | P1 if Arabic/script support is in release scope | Inspect running app, route coverage, bundled fonts/input support, screenshots and PDF export. |
| VF-08 | AI run/item operations may check role permission without consistently enforcing tenant/object ownership. | REPORTED | P0 candidate pending path and exploit reproduction | Inspect `ai-service.js` and every caller. Test cross-tenant/cross-user get/list/cancel/retry/accept/reject. Missing tenant context must fail closed. |
| VF-09 | Assessment start path may not enforce tenant, enrollment, assignment, schedule and eligibility consistently. | REPORTED | P0 candidate pending reproduction | Inspect services/guards/DB policies. Test arbitrary assessment ID, wrong tenant, non-enrolled student, schedule, role and attempt limit. |
| VF-10 | Attempt creation may resolve latest question version instead of approved/published version pinned at publish. | REPORTED | P0/P1 assessment-integrity risk pending lifecycle review | Trace publication and attempt paths. Add test: draft version after publish must not alter a published assessment. |
| VF-11 | Submit/autosave may lack explicit state guards or stale-write protection. | REPORTED | P0/P1 grade-integrity risk pending race tests | Test submit-vs-expiry, duplicate submit, stale autosave, multi-tab, reconnect and invalid snapshot. |

## Evidence template

```yaml
id: VF-XX
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: main
commit_sha: "<full 40-character SHA>"
checked_at: "YYYY-MM-DD"
status: REPORTED | CODE_OBSERVED | RISK_PATH_CONFIRMED | REPRODUCED | REFUTED | PARTIAL | UNKNOWN | REMEDIATED | ACCEPTED_RISK
severity: CRITICAL | HIGH | MEDIUM | LOW | UNASSIGNED
confidence: HIGH | MEDIUM | LOW
preconditions: []
source_evidence:
  - path: "<repo-relative path>"
    symbol: "<function/class/route>"
    lines: "<line range at pinned commit>"
call_path: []
reproduction:
  command: "<exact command/test>"
  expected: "<expected safe behavior>"
  actual: "<observed behavior>"
  exit_code: 0
impact: "<concrete impact>"
mitigation: "<bounded remediation proposal>"
regression_test_ids: []
reviewer: "<name/role>"
reviewed_at: "YYYY-MM-DD"
```

## Interpretation safeguards

- A `requirePermission()` call without visible ownership logic is a review signal, not proof of IDOR. Check controller, middleware, query scoping, database policy and service callers.
- A latest-version query is not necessarily defective if a publish snapshot pins immutable versions elsewhere. Trace complete lifecycle.
- Development compose defaults do not prove production exposure. Trace supported deployment paths and environment overrides.
- Upsert autosave does not prove stale-write loss if revision checks exist upstream or at DB level. Test ordering and transaction semantics.
