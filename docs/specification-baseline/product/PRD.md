# EduMotion — Product Requirements Document (PRD)

**Document status:** Draft baseline; must be reconciled with actual EduMotion repository and approved by product owner.
**Product type:** Multi-curriculum learning, academic management, assessment and AI-assisted question-authoring platform.

## 1. Product vision

EduMotion menyediakan satu platform pendidikan yang memungkinkan institusi mengelola kurikulum, kegiatan belajar, bank soal, ujian, penilaian, remedial, dan analitik secara terintegrasi. Sistem harus mendukung model institusi dan kurikulum yang beragam, bukan hanya satu struktur sekolah atau satu jenis ujian.

## 2. Product principles

1. **Outcome-aligned:** materi, aktivitas, pertanyaan dan assessment dapat dipetakan ke learning outcomes/competencies.
2. **Governed content:** soal/materi memiliki lifecycle, versioning, approval dan provenance.
3. **Assessment integrity:** timer dan eligibility ditentukan server; attempt dan snapshot konsisten.
4. **AI assists, humans decide:** AI menghasilkan draft; guru/author bertanggung jawab atas approval dan publication.
5. **Multilingual by design:** bahasa, script, locale dan direction bukan asumsi tunggal.
6. **Auditable:** perubahan penting memiliki actor, timestamp, before/after dan reason bila perlu.
7. **Configurable, not hard-coded:** label UTS/UAS, kalender, grade policy dan curriculum nodes dapat dikonfigurasi.
8. **Accessible and responsive:** alur utama usable untuk keyboard, screen readers, mobile, RTL dan mixed-direction text.

## 3. Personas and roles

- Platform Super Admin: konfigurasi platform, tenant provisioning, security, operational controls.
- Institution Admin: struktur akademik, periode, kelas, pengguna, role, kalender dan kebijakan.
- Curriculum Manager: framework, version, learning outcomes, mappings dan approval.
- Principal/Academic Manager: monitoring akademik, assessment calendar, grade and performance overview.
- Teacher/Instructor: course content, learning activities, attendance, assignments, question bank, exam, grading, feedback and remedial.
- Student/Learner: learning path, materials, submissions, exams, feedback, progress and results.
- Parent/Guardian (optional capability): permitted progress/report visibility; no access by default to teacher-only content.
- Examiner/Reviewer: review question/exam content and approve according to delegated policy.
- Proctor/Invigilator: monitor exam sessions and record reviewable events; permissions are limited.

Role names and permissions must be configurable through RBAC; do not grant privileges based only on UI navigation hiding.

## 4. Product modules

### M1 — Institution and academic operations

Institution/tenant, campus/school, academic year, term/semester, calendar, class/group, enrollment, teacher assignment, subject/course offering, attendance, promotion and graduation support.

### M2 — Curriculum engine

Multiple curriculum frameworks and versions; extensible node types; subjects, strands, competencies, learning outcomes, mappings/crosswalks, effective dates, imports, approvals and historical traceability. Example frameworks are Kurikulum Merdeka, Cambridge, IB and institution-defined curricula. These are examples, not a fixed enum.

### M3 — Learning management

Course, module, lesson, content/material, learning path, activities, prerequisites, completion rules, assignment, submission, feedback, progress and mastery evidence. Support content types based on actual repository and business need: text, document, image, audio, video, interactive activity and SCORM/xAPI/QTI integrations where justified.

### M4 — Question bank

Manual authoring, question types, category/tags, curriculum mapping, difficulty/cognitive level, stimulus and media, answer key, scoring/rubric, version lifecycle, review, approval, publication, archival, reuse and import/export.

### M5 — Assessment and examination

Assessment types, blueprint, schedule, participant assignment, publication, exam snapshot, randomization, attempt, server timer, autosave/recovery, submission, objective/manual/rubric grading, moderation, result release, appeals, item analysis and remedial.

Assessment labels are configurable. Examples: diagnostic, formative, quiz, practice, assignment, PTS/UTS, PAS/UAS, remedial, enrichment and institution-defined assessment.

### M6 — AI-assisted authoring

Source ingestion, extraction/OCR, curriculum context, assessment blueprint, structured question generation, validation, duplicate checks, evidence/provenance, teacher review, correction, approval and publication. AI output must never bypass Question Bank governance.

### M7 — Localization and multiscript

Language/locale selection, translation resources, direction-aware layout, Arabic RTL and harakat, mixed-direction content, Javanese/Sundanese/Balinese scripts, fonts and input, search/indexing, exports/PDF, accessibility and test fixtures.

### M8 — Analytics and reporting

Learning progress, outcome mastery, attendance, submission, gradebook, assessment/item analysis, cohort comparison, question quality and remedial recommendations. Display denominator/sample size and avoid overclaiming statistical significance.

### M9 — Platform governance

RBAC, tenant isolation, audit log, security settings, privacy/data retention, notifications, integrations, imports/exports, backups, observability and administration.

## 5. Scope priorities

### P0 — correctness and platform trust

- Authentication/authorization and tenant isolation.
- Published-content boundary and question/assessment version correctness.
- Server-authoritative exam timing and attempt lifecycle.
- Reliable autosave, reconnect, idempotent submit and grade consistency.
- Secure upload and AI job isolation.
- Audit trail for high-impact actions.

### P1 — education domain foundation

- Institution/academic structure.
- Curriculum framework/version/outcome model.
- Course/learning activity and progress.
- Question bank lifecycle.
- Formal assessment lifecycle and gradebook.

### P2 — differentiation

- AI-assisted question generation.
- Arabic/RTL and regional scripts.
- Advanced analytics, integrations and content standards.

Priorities must be re-evaluated after codebase audit and dependency analysis.

## 6. Non-functional requirements

- Security: deny by default, server-side authorization, tenant-scoped queries, safe file processing, secrets management, rate limiting, audit trail.
- Reliability: retries must be idempotent; background jobs observable; failures recoverable; no silent data loss.
- Performance: establish baseline and measurable SLOs after workload discovery; no unsupported capacity claims.
- Scalability: initial user/concurrency assumptions must be written separately. Do not equate total registered users with concurrent users.
- Accessibility: keyboard navigation, focus management, contrast, labels, screen reader semantics, accessible validation.
- Internationalization: Unicode-safe end-to-end; RTL and bidirectional test coverage.
- Maintainability: modular boundaries, documented contracts, migrations, automated tests, dependency/license inventory.
- Portability: deterministic setup, documented environment variables, backup/restore runbook.

## 7. Explicit exclusions until approved

- Automatic high-stakes grade assignment solely by an LLM.
- Automatic disciplinary decision based solely on browser anti-cheat signals.
- Unreviewed import of proprietary/paid curriculum content.
- Code copying from copyleft reference LMS repositories without legal approval.
- Premature microservices split without measured need and ADR.
- Claims of high-concurrency or production readiness without load/security/restore evidence.

## 8. Product success measures

Define baseline and target values only after product-owner review and instrumentation design. Candidate measures:

- Course/lesson completion and learning-outcome coverage.
- Assignment submission and feedback turnaround.
- Assessment completion, autosave recovery and submission integrity rates.
- Teacher time to create/review/publish an exam.
- AI-generated question acceptance/rejection/correction rate by question type and curriculum.
- Content provenance coverage and question version traceability.
- RTL/multiscript rendering and search regression pass rate.
- Severity-weighted security and reliability defect counts.

Do not invent numeric targets before baseline measurement.

## 9. Product decisions that require owner approval

See `DECISIONS_AND_OPEN_QUESTIONS.md`. Anything not decided there must be marked OPEN, not silently assumed by the agent.


## 12. Current-product preservation requirement (v2.1)

EduMotion is not assumed to be a greenfield, generic LMS. Before approving target scope, complete `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md` against current routes, domain modules, database schema, APIs, tests, and owner intent.

Every discovered capability must be classified as:

- `PRESERVE`: behavior and compatibility must remain intact.
- `IMPROVE`: preserve the user outcome while correcting implementation or UX.
- `EXTEND`: retain the existing capability and add approved functionality.
- `REPLACE`: owner-approved replacement with migration and compatibility plan.
- `DEPRECATE`: owner-approved removal with impact and migration plan.
- `UNKNOWN`: insufficient evidence; do not remove or redesign.

Potential capability areas to verify include adaptive learning/Journey Engine, B2C and B2B usage, family/parent experiences, separate academic mastery and gamification XP, Math/Physics interactive learning, existing question types, persona/role system, current OpenAPI contracts, native mobile screens and existing domain service facades. These are candidate inventory items, not claims that every item is complete or production-ready.

**Compatibility rule:** no existing route, API contract, domain behavior, data field, role, or screen may be removed or materially changed by an implementation task unless the task explicitly references an approved `REPLACE`/`DEPRECATE` decision, migration, tests, and rollback plan.

## 13. Product boundary decisions that must be explicit

Before feature implementation, resolve:

1. Which user journeys belong to B2C learner/family versus institution-managed B2B?
2. Whether one identity can participate in multiple institutions and personal learning spaces.
3. Whether curriculum, course, class, learning path, and assessment are separate domain concepts and how they relate.
4. Whether parent/guardian access is read-only, delegated, consent-based, or configurable by age/institution.
5. How academic mastery/grades relate to XP, streaks, badges, points, and rewards; they must not be conflated.
6. Which existing Math/Physics authoring/rendering interactions must remain backward-compatible.
7. Which existing question types are stable contracts and which may be extended.
8. How web/mobile capabilities differ and which flows must be feature-equivalent.

Record each decision in `DECISIONS_AND_OPEN_QUESTIONS.md`, with options, impact, recommendation and owner approval.
