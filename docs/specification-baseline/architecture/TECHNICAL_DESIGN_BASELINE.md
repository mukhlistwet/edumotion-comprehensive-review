# Technical Design Baseline

**Important:** this is a domain/constraint baseline, not an instruction to rewrite the current stack. Agent must audit EduMotion's current architecture first and propose deltas with ADRs.

## 1. Architecture decision principles

- Preserve working project stack and deployment path unless there is measurable need to change.
- Prefer a modular monolith initially when boundaries are clear and operational capacity does not justify distributed services.
- Define module ownership and contracts before splitting services.
- Separate domain rules from transport/UI.
- Server is source of truth for permission, scheduling, timer, scoring and publication.
- Use idempotent background processing for AI jobs, imports, notifications and other asynchronous work.

## 2. Candidate bounded contexts

1. Identity & Access: users, roles, permissions, tenant scope, sessions.
2. Institution & Academic: institution, academic year, term, class, enrollment, subject offering, calendar, attendance.
3. Curriculum: framework, version, node, outcome, mapping/crosswalk.
4. Learning: course, module, lesson, activity, assignment, submission, completion.
5. Question Bank: question, version, category/tag, media/stimulus, rubric, review and publication.
6. Assessment: blueprint, assessment, snapshot, participant, attempt, answer, grading, result release.
7. AI Authoring: source file, extraction, chunk, generation job, model run, draft question, validation, review.
8. Localization: locale, translation, script/direction metadata, font assets.
9. Analytics & Reporting: grade aggregation, outcome progress, item analysis, report generation.
10. Platform Operations: outbox/jobs, audit, notifications, files, settings, observability.

Boundaries may be merged to match current architecture, but ownership and data access rules must remain explicit.

## 3. Conceptual domain model

Candidate entity families (not final table names):

- Tenant/Institution/Campus/User/Role/Permission/Enrollment.
- AcademicYear/Term/ClassGroup/Subject/SubjectOffering/TeacherAssignment/CalendarEvent/Attendance.
- CurriculumFramework/CurriculumVersion/CurriculumNode/LearningOutcome/CurriculumMapping/Crosswalk.
- Course/CourseVersion/Module/Lesson/LearningActivity/Material/CompletionRecord.
- Assignment/AssignmentVersion/Submission/Feedback/Rubric/RubricCriterion.
- Question/QuestionVersion/QuestionType/QuestionTag/QuestionMedia/QuestionSource/QuestionReview.
- Assessment/AssessmentBlueprint/AssessmentVersion/AssessmentSnapshot/Participant/Attempt/AttemptQuestion/Answer/Grade/ResultRelease.
- AI source assets/ExtractionJob/Chunk/GenerationJob/ModelRun/GeneratedDraft/ValidationFinding.
- AuditEvent/OutboxEvent/BackgroundJob/Notification.

Agent must produce an ERD with ownership, cardinality, unique constraints, indexes, deletion/retention rules and migration plan before schema changes.

## 4. State machines required

### Question

`DRAFT -> IN_REVIEW -> APPROVED -> PUBLISHED -> RETIRED/ARCHIVED`

Allow `REJECTED` and revision cycles. Published versions are immutable; edits create a new version. Names are illustrative; final states require review.

### Assessment

`DRAFT -> IN_REVIEW -> APPROVED -> SCHEDULED -> PUBLISHED -> OPEN -> CLOSED -> GRADING -> GRADED -> RESULTS_RELEASED -> ARCHIVED`

Define cancellation, suspension, reschedule and emergency override with actor/reason/audit. Some states may be skipped by policy, but transitions must be explicit.

### Attempt

`NOT_STARTED -> IN_PROGRESS -> SUBMITTED | EXPIRED | ABANDONED | INVALIDATED`

Terminal-state transitions must be idempotent. Corrections require an audited adjustment record, not silent mutation.

### AI generation job

`QUEUED -> VALIDATING_SOURCE -> EXTRACTING -> GENERATING -> VALIDATING_OUTPUT -> REVIEW_REQUIRED -> COMPLETED`

Failure/cancel states: `FAILED`, `CANCELLED`, `PARTIAL`. Retry creates an auditable attempt or generation revision; it must not silently overwrite reviewed drafts.

## 5. API contract requirements

For each endpoint define method/path, authn/authz, tenant scope, request schema, response schema, validation, pagination/filter/sort, errors, idempotency, concurrency semantics, audit events and tests.

Never expose draft/unpublished question versions to student delivery. Never accept client-side score or timer as authoritative. For create/submit/publish/grade operations, define idempotency and duplicate-request behavior.

## 6. File and AI processing

- Use allowlisted MIME/extension/size validation and inspect actual file signatures.
- Parse files in isolated workers with resource/time limits.
- Store tenant owner, checksum, source version and retention status.
- Keep source citation metadata per generated question when possible.
- Prevent prompt injection in uploaded documents from changing system rules or tool permissions.
- Enforce ownership on job status, cancellation, retry, result retrieval and accept actions.
- Do not send documents to external providers unless provider policy and tenant consent allow it.

## 7. Reliability and worker model

- Outbox/event publication should be transactionally consistent with business writes where required.
- Worker claim must be atomic and concurrency-safe.
- Define retry/backoff, terminal failure/DLQ, idempotency key, lease expiry and poison-message handling.
- Unknown handlers should fail visibly and be observable; no silent ack/drop.
- Every job has correlation ID, tenant scope, actor, lifecycle timestamps, attempt count and safe error summary.

## 8. Security baseline

- Server-side tenant and object-level authorization.
- Parameterized database operations and schema validation.
- CSRF/session/token strategy consistent with existing stack.
- Rate limiting that remains effective across application instances, or explicit limitation.
- Secure headers, secret rotation, environment validation and production fail-closed mode.
- Log allowlists; never log secrets, tokens, full source content or unnecessary PII.
- Security tests for IDOR/BOLA, privilege escalation, draft leakage, file access, background-job ownership and race conditions.

## 9. Data and migration rules

- Do not overwrite historical curriculum, question, assessment or grading meaning.
- Use additive migration strategy where practical; define backfill, compatibility, rollback and data integrity checks.
- Define cascade/restrict behavior per entity; avoid deleting records referenced by attempts/results/audit.
- Store timestamps consistently (UTC recommended) and explicitly convert/display in institution/user time zones.

## 10. Production readiness evidence

Must include automated test outputs, reproducible build, migration test, secure configuration, backup and restore test, monitoring/alerts, error handling, dependency/license audit, load test with stated workload assumptions and operational runbooks. A successful local build alone is not production readiness.

---

## 11. Pembaruan v2.0 — Grounding Arsitektur Aktual EduMotion & Spesifikasi Multi-Aksara

### 11.1 Stack yang dilaporkan pada inspeksi v2 (wajib verifikasi ulang terhadap HEAD)
- **Monorepo (reported in v2):** npm workspaces (`packages/*`, `apps/*`), `type: "module"`. Konfirmasi ulang dari `package.json` dan workspace config pada full HEAD SHA yang diaudit.
- **Shared Core:** `@edumotion/domain` (9 modul bisnis termasuk `question-engine.js` evaluator matematika aman tanpa `eval`, `assessment-engine.js`, `ai-pipeline.js` 9 tahap) & `@edumotion/services` (dual adapter Mock/HTTP).
- **Web & Mobile:** `@edumotion/web` (React 19, Vite 8, Tailwind CSS v4, KaTeX) & `@edumotion/mobile` (Expo 58, React Native 0.88, `expo-secure-store`).
- **Backend & Storage:** `@edumotion/api` (LoopBack 4 + Express), PostgreSQL 16 (`001_canonical_schema.sql` 647 baris) + PGlite untuk tes, `redis:7-alpine` (tercantum di compose; kebutuhan dan pemakaiannya belum boleh diasumsikan. Evaluasi melalui ADR berbasis workload, durability, dan failure-mode sebelum mengadopsi Redis/BullMQ).

### 11.2 Spesifikasi Teknis Grading & AI untuk Bahasa Arab & Aksara Daerah
1. **Canonical normalization policy:** NFC dapat menjadi default untuk comparison profile jika test corpus membuktikan aman untuk script yang didukung. Jangan menyebutnya transformasi universal untuk semua domain; raw value harus tetap utuh, profile/version dicatat, dan numeric parsing dipisahkan dari perbandingan teks (termasuk perbaikan `.replace(',', '.')` pada teks bebas).
2. **Dual-Mode Arabic Grading:** Tambahkan flag per soal `arabicGradingMode: 'strict_harakat' | 'ignore_harakat'`:
   - `strict_harakat`: dapat dipilih untuk soal yang memang menilai ketepatan harakat (misalnya konteks Nahwu, Shorof, Tajwid atau dikte), tetapi harus ditentukan oleh subject owner/rubric dan diuji dengan korpus yang disetujui.
   - `ignore_harakat`: boleh mengabaikan harakat hanya jika konfigurasi mata pelajaran/soal dan kebijakan penilaian menyatakan demikian. Jangan melakukan folding Alif/Ya/Ta Marbuta secara global. Jangan menghapus BiDi controls secara membabi buta; validasi dan sanitasi harus mempertahankan kontrol arah yang sah untuk rendering sambil mencegah spoofing/control abuse.
3. **Aksara Daerah & word-boundary policy:** Jangan menganggap seluruh teks Aksara Jawa/Bali/Sunda menggunakan satu aturan spasi. Pertahankan raw input; gunakan language/script-specific tokenizer dan grading profile yang diuji terhadap korpus nyata. Jangan menghapus ZWJ/ZWNJ tanpa memahami shaping dan orthographic purpose.
4. **Anti-Halusinasi AI untuk Aksara Daerah & Agama:**
   - **Aksara Daerah:** transliterasi hanya digunakan jika ada ruleset khusus per bahasa/aksara, test corpus dan behavior ambigu yang terdokumentasi. Hasil yang tidak pasti wajib `in_review`; jangan mengklaim universal deterministic transliteration.
   - **Pendidikan Agama (multi-agama):** kutipan sumber primer harus berasal dari korpus yang disetujui institusi, dengan metadata edisi, bahasa, penerjemah, lokasi kutipan dan hak penggunaan. Pisahkan sumber primer, terjemahan, tafsir/interpretasi dan catatan guru; AI tidak boleh mengarang kutipan.


## 12. v2.1 — Security, assessment and infrastructure corrections

### 12.1 Authorization is object-scoped, not role-only

A role/permission check is necessary but insufficient. For every tenant-scoped or user-owned object, each read and mutation must enforce tenant scope and object-level policy. Apply this to get/list/export/download/cancel/retry/accept/reject/submit/grade and background-job callbacks. Define whether access is owner-only, assigned reviewer/proctor, institution admin, or explicitly delegated.

Do not use a default tenant fallback when tenant context is missing. Tenant-scoped operations must fail closed. Tests must cover cross-tenant IDs, cross-user IDs within one tenant, delegated access, revoked access, and missing tenant context.

### 12.2 Assessment publication creates immutable question references

At publish/approval time, create an immutable assessment blueprint/snapshot that references exact approved `question_version_id` values (or immutable content hashes). An attempt must use the published snapshot, never query `latest version` at attempt start. Snapshot records must capture scoring rules, options/order policy, media references, accommodations and relevant exam settings. Historical attempts/results must remain reproducible after later question edits.

### 12.3 Attempt lifecycle and answer persistence

Define explicit attempt states and legal transitions. At minimum address `created/scheduled -> started -> submitted | expired | invalidated`, with grading/result-release states modeled separately. Enforce state transitions atomically on the server.

Autosave must prevent stale requests from overwriting newer answers. Choose and document a concurrency control strategy (monotonic client/server revision, optimistic version, compare-and-swap, or equivalent). Define multi-tab behavior, reconnect conflict resolution, late requests, offline buffer reconciliation, and manual-submit-vs-expiry races. Use idempotency keys in addition to, not instead of, version/conflict control.

### 12.4 Redis is a decision, not an assumption

The presence of Redis in Docker does not prove it is required or correctly used. Do not introduce BullMQ, Redis locks, caches, or mandatory Redis operations until an ADR compares the current PostgreSQL/outbox/worker design with the proposed need. The ADR must cover durability, atomicity, failure modes, recovery, observability, operational complexity, concurrency evidence, and deployment constraints. Prefer the simplest mechanism that meets measured requirements.

### 12.5 Production security configuration

Production startup must fail closed for missing/weak signing secrets, demo persona login, demo seeding, debug routes, unsafe CORS, and development-only provider settings. A config key should have a documented safe default, allowed values, environment scope, and startup validation test. Do not infer production exposure solely from a development compose file; trace actual deployment entrypoints and environment overrides.
