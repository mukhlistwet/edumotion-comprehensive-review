# Implementation Status — EduMotion v2.1

**Last updated:** 2026-12-01  
**Overall:** SPECIFICATION HARDENING IN PROGRESS  
**Runtime implementation authorization:** NOT GRANTED by this package.

## Status definitions

- `NOT_STARTED`: no relevant work/evidence exists.
- `PARTIAL`: limited inspection or draft artifacts exist, but evidence/coverage is incomplete.
- `PRELIMINARY`: observations exist but are not independently reproduced or fully reviewed.
- `IN_REVIEW`: evidence is collected and awaiting owner/independent review.
- `APPROVED`: owner has explicitly accepted the specific artifact/decision.
- `BLOCKED`: unresolved dependency, missing evidence, or decision prevents progress.
- `VERIFIED`: reproducible evidence supports the stated claim and review conditions are met.

## Current status matrix

| Area | Status | What this actually means | Next evidence/action |
|---|---|---|---|
| EduMotion current-code inventory | PARTIAL | v2 includes source observations and stack notes; full route/model/API/test inventory is not demonstrated by this pack. | Complete bounded inventory report with exact HEAD SHA. |
| EduMotion security review | PRELIMINARY | VF-01–VF-11 are observations/risk hypotheses; not all are proven vulnerabilities. | Reproduce/refute each finding and record test output. |
| Public reference research | PARTIAL | Public repo metadata/README information is collected. | Pin commit SHAs and inspect relevant code/tests. |
| Reference source audit | NOT_STARTED / PARTIAL | No complete per-repository code audit package is included. | One report per selected reference and capability. |
| License/reuse audit | PARTIAL | Some top-level license signals exist. | File-level, asset, dependency, and notice review for anything proposed for reuse. |
| Current product capability baseline | DRAFT | Candidate capabilities are listed; must be checked against routes, modules, tests and owner intent. | Complete `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`. |
| PRD / journeys / business rules | DRAFT | Proposed target capabilities, not owner-approved final product scope. | Reconcile against current product and resolve open decisions. |
| Requirements traceability | DRAFT | A mapping framework exists; complete requirement-to-test evidence is not yet shown. | Populate required fields and eliminate orphans. |
| UX/UI and visual baseline | DRAFT | Design constraints and critical screen list exist; not all approved screen-by-screen references exist. | Complete screen coverage register and approve visual references. |
| Architecture / ERD / API / state machines | DRAFT | Baseline constraints exist; detailed current-vs-target artifacts remain. | Reconcile with current schema/services/routes and produce diagrams/contracts. |
| Task registry/dependencies | PROPOSED | Candidate tasks exist; some are too broad or conditional. | Split, dependency-check, define acceptance/test/rollback. |
| Runtime implementation | NOT_AUTHORIZED | No feature implementation should begin solely from this pack. | Wait for all approval gates. |

## Finding status policy

Use `research/SECURITY_FINDINGS_REGISTER.md` as the sole status source for VF findings. Do not label a finding `CONFIRMED` solely because a code pattern was observed. Distinguish:

1. `CODE_OBSERVED` — the code pattern is present at a pinned commit.
2. `RISK_PATH_CONFIRMED` — a reachable call path or deployment configuration makes the pattern relevant.
3. `REPRODUCED` — an automated/manual test demonstrates the failure.
4. `EXPLOITABILITY_REVIEWED` — realistic attacker preconditions and impact are assessed.
5. `REMEDIATED` — fix plus regression test is merged/verified.
6. `ACCEPTED_RISK` — explicit owner/security approval records the remaining risk.

## Update rules

Every status update must include date, actor/agent, repository HEAD SHA, evidence link/path, exact test command and exit code where applicable, and owner decision where approval is required. Do not use percentages unless the denominator and counting method are explicit.
