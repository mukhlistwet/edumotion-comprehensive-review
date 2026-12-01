# User Journeys and End-to-End Flows

Each journey must be translated into route/screen specs, API contracts, state transitions and executable tests. Names below are illustrative; map them to the current project routes after repository audit.

## J-01 — Set up institution and academic year

1. Platform admin creates institution/tenant and initial admin.
2. Institution admin configures academic year, terms, school calendar, campuses/classes, subjects and grading policies.
3. Admin imports students/teachers, validates duplicates and reviews import errors.
4. Admin assigns teachers and student enrollments to class/subject offerings.
5. System records import and administrative audit history.

**Failure paths:** duplicate identity, invalid class mapping, wrong tenant, inactive user, overlapping academic periods, partial import failure.

## J-02 — Configure curriculum and map outcomes

1. Curriculum manager creates/selects a framework.
2. Selects a version and effective date range.
3. Defines or imports nodes/outcomes.
4. Maps subjects, lessons, questions and assessments to outcomes.
5. Reviews mapping gaps and approves/publishes version.

**Rules:** published version is immutable; mapping changes create a new version/revision; crosswalks must retain source and target framework/version identifiers.

## J-03 — Teacher creates learning course

1. Teacher selects institution, academic year, subject offering and class/cohort.
2. Creates course outline, modules and lessons.
3. Adds learning content and activities; links outcomes.
4. Configures prerequisites and completion criteria.
5. Previews as learner, validates access, publishes course version.
6. Learner sees only published and assigned content.

## J-04 — Assignment and submission

1. Teacher creates assignment, rubric, dates, allowed files, late/resubmission policy.
2. Teacher reviews/publishes assignment.
3. Student submits work and receives durable receipt/status.
4. Student can replace/resubmit only if policy allows.
5. Teacher grades using rubric, provides feedback and optionally returns for revision.
6. Grade and feedback history remain auditable.

## J-05 — Manual question authoring

1. Teacher chooses question type and target curriculum/outcome.
2. Enters prompt/stimulus, options/answer key, explanation, scoring/rubric, difficulty and metadata.
3. Previews in student mode and print/export mode.
4. Saves draft, submits review, receives comments, revises and obtains approval.
5. Publishes a new immutable version.
6. Previous exam snapshots continue referencing the old version.

## J-06 — AI-assisted question generation

1. Teacher uploads approved source material or selects an authorized repository document.
2. System validates tenant ownership, file type, size and safety; parses pages/slides/sections.
3. Teacher chooses curriculum version/outcome, grade/learner level, language/script, question types, count, difficulty, Bloom/DOK, answer/explanation requirements.
4. System previews an explicit generation blueprint and asks for confirmation before spending resources.
5. Background job extracts, retrieves relevant evidence and generates structured drafts.
6. System validates schema, answer choices, citations/evidence, duplicates and constraints; records warnings.
7. Teacher reviews every question, edits, accepts/rejects; no auto-publish.
8. Approved questions enter the normal Question Bank workflow.

**Failure paths:** unsupported file, extraction loss, low evidence, malformed output, provider timeout, quota exhausted, cancellation, duplicate, incorrect answer, revoked source permission, cross-tenant access.

## J-07 — Create and publish UTS/UAS (configurable assessment)

1. Teacher selects academic period, course/subject offering and eligible cohort.
2. Creates assessment configuration: label/type, duration, window, attempts, availability, accommodations, result-release policy.
3. Defines blueprint: outcome weights, topic distribution, difficulty, question types and total score.
4. Selects approved question versions or generates a controlled draft pool.
5. System validates blueprint constraints, duplicate/exposure policy, score totals and access.
6. Reviewer approves; system publishes immutable assessment snapshot and participant assignments.
7. Students see the assessment only when permitted.

## J-08 — Student takes exam

1. Student opens assigned assessment; server checks identity, enrollment, schedule, attempt allowance and status.
2. Student confirms instructions and starts; server creates attempt and records authoritative start/expiry.
3. Exam loads pinned question and option order for that attempt.
4. Answers autosave with monotonically ordered/versioned writes and clear save status.
5. Student can navigate, flag for review and resume if policy permits.
6. On manual submit or expiry, server finalizes idempotently.
7. Student receives submission receipt; results remain hidden until release policy permits.

**Failure paths:** connection interruption, duplicate tabs/device, expired session, concurrent answer writes, timer drift, late submit, refresh, browser crash, repeated submit.

## J-09 — Grading, results and remedial

1. Objective items are graded deterministically according to pinned scoring rules.
2. Essay/manual items enter grading queue with blind/assigned grading policy where needed.
3. Moderator can resolve discrepancies and preserve previous marks/reasons.
4. Assessment is marked grading-complete; publication policy decides result visibility.
5. Results flow to gradebook under configured weighting/scale.
6. Analytics identify learning-outcome gaps with sample-size caveats.
7. Teacher assigns remedial/enrichment and learner progress is tracked.

## J-10 — Arabic and regional-language learning

1. User selects language/locale where available.
2. UI adapts directionality; content may contain mixed Arabic/Latin identifiers/numbers.
3. Author enters Arabic with harakat and/or Javanese, Sundanese or Balinese script.
4. User previews content in browser, mobile, print and PDF export.
5. Search, sort, copy/paste and screen readers preserve meaningful text.

**Acceptance:** validate on real target fonts and browsers; Unicode storage alone does not satisfy this journey.
