# Requirements Traceability Matrix (RTM)

Every requirement has a stable ID. Agent must preserve IDs when requirements change. A requirement is not complete until evidence connects it to design, implementation and tests.

## 1. Requirement record format

For each requirement record:

- ID, title, priority, persona and rationale.
- Reference repository + exact commit SHA + file/line/test evidence (or `OWNER_DECISION`).
- Functional rule and negative cases.
- UX screen/flow IDs.
- Domain entity/API/event IDs.
- Security/privacy implications.
- Acceptance criteria in Given/When/Then form.
- Test level: unit, integration, API, E2E, accessibility, load/security where applicable.
- Implementation task ID, owner, status, test evidence and release.

## 2. Initial requirement catalog

### Identity, tenancy and administration

| ID | Requirement | Priority |
|---|---|---|
| EM-SEC-001 | Every protected object access enforces tenant/institution and role policy on the server. | P0 |
| EM-SEC-002 | Privileged operations are deny-by-default and audited. | P0 |
| EM-SEC-003 | Production configuration fails closed for demo accounts, seeded credentials, debug mode and missing secrets. | P0 |
| EM-SEC-004 | Upload and background job operations validate ownership consistently for read/list/cancel/retry/accept/delete. | P0 |
| EM-SEC-005 | Sensitive data and credentials are redacted from logs and telemetry. | P0 |

### Curriculum and academic operations

| ID | Requirement | Priority |
|---|---|---|
| EM-CUR-001 | Institution can define multiple curriculum frameworks and version them without overwriting history. | P1 |
| EM-CUR-002 | Curriculum hierarchy/node types are extensible; no narrow global enum for all frameworks. | P1 |
| EM-CUR-003 | Outcomes/competencies can map to courses, lessons, questions and assessments. | P1 |
| EM-ACA-001 | Academic year, term, class, enrollment, subject offering and teacher assignment have explicit lifecycles. | P1 |
| EM-ACA-002 | Attendance, gradebook, report card and promotion workflows are auditable. | P1 |

### Learning

| ID | Requirement | Priority |
|---|---|---|
| EM-LRN-001 | Course content supports modules, lessons, learning activities and completion criteria. | P1 |
| EM-LRN-002 | Assignment submission supports due date, late policy, resubmission, feedback and status history. | P1 |
| EM-LRN-003 | Learner progress can be traced to activity and learning outcome. | P1 |

### Question bank and assessment

| ID | Requirement | Priority |
|---|---|---|
| EM-QB-001 | Question schema is typed and versioned; question history is immutable/auditable. | P1 |
| EM-QB-002 | Question lifecycle includes draft, review, approval, publish, retire/archive. | P1 |
| EM-QB-003 | Questions support appropriate media/stimulus, formulas, rubric and multiple scoring strategies. | P1 |
| EM-ASM-001 | Assessment supports configurable types and exam blueprint constraints. | P1 |
| EM-ASM-002 | Published assessments use immutable question/option/scoring snapshots. | P0 |
| EM-ASM-003 | Participant eligibility and attempt ownership are server-enforced. | P0 |
| EM-ASM-004 | Timer is server-authoritative; client timer is a display aid. | P0 |
| EM-ASM-005 | Autosave/reconnect and final submit are versioned/idempotent. | P0 |
| EM-ASM-006 | Result visibility is controlled independently from grading completion. | P1 |
| EM-ASM-007 | Manual grading uses rubric, grader identity, moderation/history and audit. | P1 |
| EM-ASM-008 | Item analysis exposes sample size and statistical limitations. | P2 |

### AI question generation

| ID | Requirement | Priority |
|---|---|---|
| EM-AI-001 | AI generation is a persisted, cancellable, observable job with explicit lifecycle. | P1 |
| EM-AI-002 | Source files are securely validated, parsed and traced to source pages/sections. | P1 |
| EM-AI-003 | Generation is conditioned on curriculum version, outcome, learner level and blueprint. | P1 |
| EM-AI-004 | Output is schema-validated, answer-checked where possible, deduplicated and evidence-linked. | P1 |
| EM-AI-005 | AI output remains draft until a teacher/editor approves it. | P0 |
| EM-AI-006 | Provider/model/version, quota, latency, failure, retry and usage are audited. | P1 |
| EM-AI-007 | Tenant ownership and source access are enforced across every job operation. | P0 |

### Internationalization / multiscript

| ID | Requirement | Priority |
|---|---|---|
| EM-I18N-001 | Language, script, locale and direction are represented distinctly. | P1 |
| EM-I18N-002 | Arabic RTL and mixed Arabic/Latin/numbers render correctly in forms, exams, tables and exports. | P1 |
| EM-I18N-003 | Arabic harakat/diacritics are preserved in storage, search, display and export. | P1 |
| EM-I18N-004 | Javanese, Sundanese and Balinese script support is proven by font/input/search/export tests, not merely Unicode storage. | P2 |
| EM-I18N-005 | Font and text-rendering dependencies have license records. | P1 |

### Operations and quality

| ID | Requirement | Priority |
|---|---|---|
| EM-OPS-001 | Background jobs use atomic claiming, retry/backoff, terminal failure/DLQ and idempotency. | P0 |
| EM-OPS-002 | Rate limiting works across instances or the limitation is explicitly accepted. | P1 |
| EM-OPS-003 | Build, migration, backup/restore and deployment are reproducible. | P0 |
| EM-QA-001 | Critical flows have integration and E2E coverage, including negative authorization cases. | P0 |
| EM-QA-002 | Critical UI screens have approved visual reference and screenshot review at required breakpoints. | P1 |

## 3. Completion definition

A requirement is COMPLETE only when: approved spec exists; code implements the approved behavior; authorization and negative paths are tested; UI matches approved screens; test/build results are recorded; and code review finds no unresolved P0/P1 issue. A PR merge or green build alone is not proof of functional completion.


## 8. v2.1 — Required fields for a complete traceability row

The current requirement register is not considered a complete RTM until every approved requirement has the fields below. An empty field must contain an explicit reason/status such as `NOT_APPLICABLE: ...`, `TBD: owner decision ...`, or `BLOCKED: ...`; blank cells are not acceptable.

| Field | Purpose |
|---|---|
| Requirement ID | Stable ID; never silently renumber. |
| Requirement statement | One testable behavior/outcome, not a bundle. |
| Requirement class | Functional, security, performance, accessibility, data, operational, compatibility. |
| Priority | Must/Should/Could or approved priority convention. |
| Persona/tenant context | Who performs it and in which scope. |
| Source evidence | EduMotion or reference repo URL + commit SHA + path/symbol/line; mark inference separately. |
| Product decision / business rule | BR-ID and approved decision ID. |
| Journey ID | User journey and step. |
| Screen ID | Screen(s), or explicit `N/A`. |
| Domain/API/ADR | Entity/service/API/event/state machine/ADR IDs. |
| Data/privacy/security | Data classification, tenant/owner policy, retention and audit requirement. |
| Acceptance criteria | Positive and negative, deterministic and observable. |
| Test IDs | Unit/integration/API/E2E/accessibility/security/performance as relevant. |
| Implementation task | Exactly one primary task ID; shared work is mapped explicitly. |
| Evidence/status | Test output, screenshot, report, commit SHA, status. |
| Owner approval | Approver/date/decision record for material product behavior. |

### 8.1 Orphan checks (must be automated or reviewed)

- Requirement without journey/business rule/acceptance/test.
- Screen without requirement, persona, permission or states.
- API without authz policy, validation, error contract or test.
- Domain entity without owner/tenant scope, lifecycle and deletion/retention rule.
- State transition without actor, guard, side effect and test.
- Task without requirement IDs, bounded scope, dependencies, acceptance criteria, tests and rollback.
- Reused reference without pinned version and license decision.
- UI screenshot without screen ID, viewport, fixture/data state and approval status.

### 8.2 Requirement granularity

One requirement should describe one externally observable behavior or quality constraint. Split statements containing multiple independent actors, lifecycle transitions or acceptance outcomes. A single task may satisfy several small requirements only when the task remains independently reviewable and one-session sized.
