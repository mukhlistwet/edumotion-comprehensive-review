# Feature Comparison and Adoption Matrix

**Purpose:** capability-level comparison. Current entries are preliminary discovery findings and must be upgraded with source-level evidence before design freeze.

## 1. LMS capability matrix

| Capability | Reference candidates | What agent must inspect | EduMotion target decision |
|---|---|---|---|
| Multi-course and course catalog | Moodle, Chamilo, Open edX, ILIAS, Canvas | Course/course offering entities, lifecycle, ownership, catalog visibility | Flexible course offering tied to academic period, subject, class, and curriculum outcomes. |
| Course authoring vs learner delivery | Open edX Studio/LMS, Moodle, Chamilo | Authoring model, publish boundary, versioning, delivery APIs | Separate authoring workflow from student delivery; delivery reads published versions/snapshots. |
| Learning path and activities | Chamilo, Moodle, ILIAS, Canvas | Sequence, prerequisites, completion, activity types | Learning path supports optional/required activities and progress evidence. |
| Assignment lifecycle | Canvas, Moodle, Chamilo | Draft/publish, due dates, submission, late policy, resubmission, feedback | First-class assignment and submission lifecycle, not merely file upload. |
| Academic administration | Moodle, ILIAS, Canvas, local CBT | Class, enrollment, term, attendance, teacher assignment, report cards | Institution-configurable academic structure, no hard-coded single curriculum hierarchy. |
| Gradebook/reporting | Moodle, Chamilo, Canvas, Open edX | Aggregation, scales, weighting, overrides, history, exports | Explicit grading policy and auditable grade changes. |
| Question bank | Moodle, ILIAS, Chamilo, CBT refs | Types, categories/tags, versions, reuse, publish lifecycle, ownership | Central question bank with immutable versions and outcome mapping. |
| Formal exam lifecycle | Moodle, ILIAS, Canvas, CBT refs | Blueprint, schedule, snapshot, attempt, timer, autosave, grading | Formal assessment engine independent from informal learning activities. |
| Item/question analytics | Chamilo, Canvas, CBT refs, ExamSense | Difficulty, discrimination, distractor stats, small-sample caveat | Analytics with cohort/sample-size transparency and actionable remediation. |
| Standards/interoperability | Moodle, Chamilo, Open edX, ILIAS, Canvas | QTI, LTI, SCORM, xAPI, import/export fidelity | Prioritize QTI/question portability and useful learning-content formats after core domain stability. |
| Localization and RTL | Chamilo, Moodle, Open edX, ILIAS, Canvas | Language packs, message catalogs, RTL component behavior, search | Language/script/direction separated; test every critical screen in RTL. |

## 2. CBT behavior matrix

| Behavior | Required system rule | Evidence to collect |
|---|---|---|
| Scheduled exams | Student sees only exams assigned to them and currently eligible | Enrollment/participant policy and schedule tests |
| Server-authoritative timer | Client clock is display only; server decides remaining time/expiry | API/service tests, race and clock-skew tests |
| Autosave | Every answer write is scoped to one attempt and versioned/idempotent | Save API, retry test, conflict policy |
| Reconnect | Local pending answers reconcile under deterministic server policy | Offline/reconnect tests |
| Submit | Submit is idempotent; expiry and manual submit cannot corrupt grading | Concurrent submit and timeout tests |
| Randomization | Persist question/option order per attempt; never re-randomize on refresh | Attempt snapshot schema and reload tests |
| Proctoring events | Log signals, but avoid asserting cheating from a browser event alone | Privacy policy, event schema and review workflow |
| Essay/manual grade | Rubric, grader identity, comments, moderation and history | Grade API and audit log |
| Result release | Separate grading completion from result visibility | Release policy state tests |

## 3. AI question generation matrix

| Pipeline stage | Required design | Common failure to prevent |
|---|---|---|
| Source ingestion | Validate file type/size, safe parsing, tenant-scoped storage | Arbitrary file execution, parser crash, data leakage |
| Extraction | Preserve page/slide/paragraph coordinates and language | Questions with no source traceability |
| Curriculum context | Bind to framework/version/outcome and target learner level | Generic questions unrelated to requested syllabus |
| Blueprint | Count, types, difficulty, cognitive level, language, constraints | Prompt-only unstructured requests |
| Generation | Provider abstraction, typed structured schema, model/version log | Provider lock-in and malformed responses |
| Validation | Schema, answer-key, options, ambiguity, evidence, duplication | Plausible but incorrect question/answer pairs |
| Human review | Teacher edit/approve/reject, compare revisions | Publishing raw AI output automatically |
| Publishing | Normal question bank workflow; version and provenance | AI bypasses governance/approval |
| Operations | Quota, rate limit, cancellation, retry, audit, retention | Runaway costs and orphaned jobs |

## 4. Adoption scoring rubric

Score each repository capability from 0 to 5 only after source audit:

- 0 = absent/not applicable.
- 1 = rudimentary/demo-level.
- 2 = partial; major gaps.
- 3 = usable; some known limitations.
- 4 = mature implementation with tests and operational handling.
- 5 = strong, well-documented and evidence-backed implementation.

Weights (starting proposal): correctness/security 30%, domain fit 20%, workflow completeness 15%, testability 15%, extensibility 10%, UX/accessibility/i18n 10%. Do not score based on stars, README claims, or screenshots alone.

## 5. Final comparison output required from agent

- One row per feature with strongest reference and secondary reference.
- Source evidence with commit SHA/path/line/test.
- What is adopted, adapted, rejected, deferred, and why.
- Consequences for EduMotion data model, API, UI and tests.
- Confidence rating and unresolved questions.
