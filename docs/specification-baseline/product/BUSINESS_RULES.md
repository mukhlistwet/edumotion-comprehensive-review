# EduMotion Business Rules

These rules are a proposed baseline. Agent must validate against existing implementation and owner decisions. Where rules conflict, record an ADR or open decision; do not silently choose.

## 1. Identity, tenant and access

- Every tenant-owned record has an explicit tenant/institution scope or a documented derivation path.
- Every read/write/action enforces scope server-side, including list, detail, export, download, cancel, retry, approve, publish, archive and delete.
- Hiding buttons in UI is not authorization.
- Background jobs re-check ownership at execution time, not only at job creation.
- Cross-tenant tests must exist for positive and negative paths.

## 2. Content versioning and publication

- Draft content is not visible to students unless an explicit preview permission exists.
- Published content uses immutable versions or immutable publication snapshots.
- Edits to published questions create a new version; existing attempts/exams continue to reference the version they started with.
- Retire/archive prevents new use but does not erase historical records.
- All publication/retraction actions record actor, timestamp and reason where applicable.

## 3. Curriculum

- Framework, version, node type and competency/outcome are data-driven; avoid one fixed tree schema for all curricula.
- Historical course/question/assessment mappings retain the exact framework version they used.
- Cross-framework mapping is many-to-many and has provenance/approval.
- A framework version change must not silently mutate previous results or assessment meaning.

## 4. Academic year and assessment naming

- Labels such as UTS, PTS, PAS and UAS are configurable assessment labels/types, not universal hard-coded domain enums.
- Each assessment belongs to an academic period/course offering/cohort according to the institution policy.
- Date/time storage uses a consistent timezone strategy; display uses institution/user timezone rules.

## 5. Exam attempt and timer

- Only the server decides whether an attempt may start, continue, submit or expire.
- Persist `started_at`, `expires_at`, `submitted_at`, attempt status, and the assessment snapshot identifier.
- Refresh/reconnect must not reset time or reorder questions.
- Answer writes are attempt-scoped and idempotent; define conflict policy for multiple devices/tabs.
- Manual submit and expiry race must yield one terminal state.
- A finished attempt is immutable except for an audited correction workflow.

## 6. Grading and result release

- Grading completion and result visibility are separate states.
- Automatic score uses snapshot-pinned answer key and scoring rules.
- Essay/manual grading stores rubric criterion marks, grader, timestamp, comments and revision/moderation history.
- Gradebook updates are idempotent and auditable.
- Appeals/regrades never destroy previous grade history.

## 7. AI-generated question governance

- AI output begins as `DRAFT_AI` or equivalent and is never published automatically.
- Each generated question carries source provenance, source file version, page/slide/section if available, model/provider/version, prompt/template version, generation job ID and validation results.
- The system distinguishes evidence extracted from a source from model-generated explanation/inference.
- Answer correctness is not guaranteed by fluent language; use deterministic checks where possible and human approval.
- AI jobs have quota, cancellation, timeout, retries, ownership checks and audit.

## 8. Localization and scripts

- `language`, `script`, `locale`, and `text_direction` are separate concepts.
- Store Unicode text without lossy normalization; preserve required diacritics and code points.
- RTL must be applied at component/container boundaries and mixed-direction fragments isolated safely.
- Font coverage and license are release requirements for each supported script.
- Search normalization must not destroy original text.

## 9. Audit and privacy

- Audit events are append-only or tamper-evident per architecture decision.
- Audit payloads must not contain passwords, tokens, raw secrets or unnecessary sensitive content.
- Retention/deletion follows approved institutional policy and legal requirements.
- Proctoring signals are evidence for review, not an automatic finding of misconduct.
