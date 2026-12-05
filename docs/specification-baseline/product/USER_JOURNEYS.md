# User Journeys and End-to-End Flows

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Scope & Evidence Policy:** Each journey explicitly distinguishes implemented Phase 1–4 coverage (`CODE_OBSERVED` / `TEST_VERIFIED` — legacy `FEAT-*` & QA IDs preserved) from unimplemented v2.1 target proposals (`PROPOSAL` / `OPEN_QUESTION`). Route-by-route screen specifications (`SCR-*`) will be completed in `DOC-MIG-05` ([`../design/SCREEN_COVERAGE_REGISTER.md`](../design/SCREEN_COVERAGE_REGISTER.md)).

---

## J-01 — Set up institution and academic year
- **Status & Evidence:** `PARTIAL` (`CODE_OBSERVED` / `TEST_VERIFIED` for school dashboard, roster, classes, subjects, calendar, custom roles, cross-tenant institution status via `/school/*` & `/admin/institutions`; **`PROPOSAL` / `NOT_IMPLEMENTED`** for bulk student/teacher CSV import error reports and formal academic-year promotion lifecycle).
- **Mapped Legacy IDs:** `FEAT-SCH-01`, `FEAT-SCH-04`, `FEAT-ADM-01` (`SchoolPages.jsx`, `AdminPages.jsx`, `school-admin-service.js`).

1. Platform admin creates/manages institution/tenant and initial admin (cross-tenant actions require `auditReason >= 5` chars).
2. Institution admin (`school_academic_admin` / `school_owner`) configures academic year, terms, school calendar, classes, subjects, custom roles, and grading policies (`PROPOSAL` for full weighting/promotion).
3. *(PROPOSAL `OPEN-001`)* Admin imports students/teachers, validates duplicates, and reviews import errors.
4. Admin assigns teachers and student enrollments to class/subject offerings.
5. System records import and administrative audit history (`audit_logs` append-only).

**Failure paths:** duplicate identity, invalid class mapping, wrong tenant (`403 FORBIDDEN_TENANT_ACCESS`), missing `auditReason` (`422 AUDIT_REASON_REQUIRED`), inactive user, overlapping academic periods, partial import failure.

## J-02 — Configure curriculum and map outcomes
- **Status & Evidence:** `PARTIAL` (`CODE_OBSERVED` for seeded `curricula`, `curriculum_versions`, `subjects`, `topics`, `competencies`, `curriculum_competency_mappings` and `/admin/curricula`; **`PROPOSAL` / `NOT_IMPLEMENTED`** for extensible non-STEM node builder, crosswalk editor, and publish-version approval workflow).
- **Mapped Legacy IDs:** `FEAT-STD-02`, `FEAT-ADM-02` (`AdminPages.jsx`, `curricula-taxonomy.json`, `001_canonical_schema.sql`).

1. Curriculum manager (`platform_curriculum_admin`, or proposed tenant role per `CONF-06`) creates/selects a framework.
2. Selects a version and effective date range.
3. Defines or imports nodes/outcomes (`competencies`).
4. Maps subjects, lessons/learning paths, questions, and assessments to outcomes.
5. Reviews mapping gaps and approves/publishes immutable version.

**Rules (`BR-CUR-01..04`):** published version is immutable; mapping changes create a new version/revision; crosswalks must retain source and target framework/version identifiers.

## J-03 — Teacher creates learning course
- **Status & Evidence:** **`PROPOSAL` / `OPEN_QUESTION` (`NOT_IMPLEMENTED`)** — Phase 1–4 delivers `Learning Path -> Chapter -> Journey Node -> Activity` (`J-11`); generic teacher-authored Course/Module/Lesson publishing and enrollment gating are target LMS additions pending `CONF-04`.
- **Mapped Legacy IDs:** Target expansion (`EM-LRN-001`, `EM-LRN-003`).

1. Teacher selects institution, academic year, subject offering, and class/cohort.
2. Creates course outline, modules, and lessons.
3. Adds learning content and activities; links outcomes.
4. Configures prerequisites and completion criteria.
5. Previews as learner, validates access, publishes course version.
6. Learner sees only published and assigned content.

## J-04 — Assignment and submission
- **Status & Evidence:** **`PROPOSAL` / `OPEN_QUESTION` (`NOT_IMPLEMENTED`)** — Phase 1–4 implements `worked_solution` rubric grading in `SchoolAssessmentsGradingPage` (`/school/assessments`), not full homework Assignment/Submission/Late/Resubmission workflows (`CONF-04`).
- **Mapped Legacy IDs:** Target expansion (`EM-LRN-002`).

1. Teacher creates assignment, rubric, dates, allowed files, late/resubmission policy.
2. Teacher reviews/publishes assignment.
3. Student submits work and receives durable receipt/status.
4. Student can replace/resubmit only if policy allows.
5. Teacher grades using rubric, provides feedback, and optionally returns for revision.
6. Grade and feedback history remain auditable.

## J-05 — Manual question authoring
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED`** (`ManualQuestionBuilderPage.jsx` 5-tab builder, `StudioPages.jsx`, `question-engine.js`, `question-service.js`, `media-validator.js`, `contracts/question-authoring-v1.schema.json`, `/studio/questions*`; `QST-001..010` — print/export mode is `PROPOSAL`).
- **Mapped Legacy IDs:** `FEAT-STU-01..04`, `QST-001..010`, `ADR-006`, `ADR-007`.

1. Author/teacher chooses one of `14` canonical question types (legacy `essay` mapped to `worked_solution`) and target curriculum/competency.
2. Enters prompt/stimulus, media (checked for magic bytes, size, dimensions, altText), options/answer key, explanation, scoring/rubric, difficulty, and metadata.
3. Previews in sanitized student delivery mode (`toStudentDeliveryDto`, zero answer-key leakage; `PROPOSAL` for print/export mode).
4. Saves `draft`, submits to `in_review`, receives reviewer comments, revises (`approved`), and obtains `publisher` approval (`published`).
5. Editing a `published` question (`createNewVersion`) creates a new `version + 1` `draft`; `published` versions remain immutable.
6. Existing exam snapshots continue referencing the pinned version (`VF-10` audited as `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `ASM-SNAP-01..04` queued in `EM-011`).

## J-06 — AI-assisted question generation
- **Status & Evidence:** **`PARTIAL` (`CODE_OBSERVED` / `TEST_VERIFIED` Mock Pipeline; `PROPOSAL` Live Provider & Document Ingestion)** — `AIQuestionGeneratorPage.jsx`, `ai-pipeline.js` 9-stage deterministic verifier (`AIQ-001..010`), `$1.00` `budgetCapUsd`, and strict `draft`-only acceptance (`promoteGeneratedItemToDraft`) are `CODE_OBSERVED` / `TEST_VERIFIED`. Backend `ai-service.js` currently uses mock deterministic math output (`VF-04`), file upload PDF/DOCX/OCR ingestion is `NOT_IMPLEMENTED` (`OPEN-006`/`007`), and `VF-04` / `VF-08` run/item object ownership call paths were source-path audited in `DOC-MIG-06` (`RISK_PATH_CONFIRMED` in `SECURITY_FINDINGS_REGISTER.md`; remediation queued in `EM-001` / `EM-014b`).
- **Mapped Legacy IDs:** `FEAT-AIQ-01..03`, `AIQ-001..010`, `LEG-OPEN-03`.

1. *(PROPOSAL `OPEN-006`)* Teacher uploads approved source material or selects an authorized repository document; Phase 1–4 uses curriculum/topic/competency brief directly (`/studio/ai-generator`).
2. *(PROPOSAL)* System validates tenant ownership, file type, size, and safety; parses pages/slides/sections.
3. Teacher chooses competency/curriculum context, learner level, question types, quantity, difficulty distribution (`= 100%`), Bloom level, and `budgetCapUsd` (`<= $1.00` default).
4. System previews prompt/blueprint and enforces cost-cap & confirmation before execution (`AI_COST_CAP_EXCEEDED`).
5. Background pipeline/job generates candidate items (`ai-service.js`).
6. Deterministic verifier checks schema JSON, math calculations, competency taxonomy existence, and zero executable `<script>`/`eval()` (`AIQ-002..005`); bounded retries (`MAX_RETRIES_EXCEEDED`).
7. Teacher reviews every item, edits/retries/rejects, or accepts into Question Bank strictly as `draft` (never auto-published, `AIQ-007`, `AIQ-010`).
8. Approved drafts enter the standard `J-05` Question Bank review/publish workflow.

**Failure paths:** unsupported file, extraction loss, low evidence, malformed output, wrong math calculation, unknown taxonomy, executable code injection, provider timeout, quota/cost-cap exhausted, cancellation, retry limit exceeded, cross-tenant access (`VF-08`).

## J-07 — Create and publish UTS/UAS (configurable assessment)
- **Status & Evidence:** **`PARTIAL`** (`CODE_OBSERVED` seeded `assessments` & `validateAssessmentConfig` enforcing `heartsEnabled: false` & `xpAffectsGrade: false`, `ASM-008`; **`PROPOSAL`** for UI/API formal blueprint builder, configurable institution labels, participant assignment engine, and reviewer publish-snapshot workflow).
- **Mapped Legacy IDs:** `FEAT-ASM-01`, `FEAT-ASM-03`, `ASM-001`, `ASM-008`.

1. Teacher selects academic period, course/subject offering, and eligible cohort.
2. Creates assessment configuration: label/type, duration, window, attempts, availability, accommodations, and `releaseAt` result-release policy (`LEG-OPEN-02`).
3. Defines blueprint: outcome weights, topic distribution, difficulty, question types, and total score (`hearts` prohibited).
4. Selects approved question versions or controlled draft pool (`J-05`).
5. System validates blueprint constraints, duplicate/exposure policy, score totals, and access.
6. Reviewer approves; system publishes immutable assessment snapshot and participant assignments (`VF-10` audited as `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `ASM-SNAP-01..04` queued).
7. Students see the assessment only when permitted.

## J-08 — Student takes exam
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED` (Tryout/UTS Baseline; `VF-09..11` Audited in `DOC-MIG-06`)** — `AssessmentPages.jsx` (`/student/assessments*`), `assessment-engine.js`, `assessment-service.js`, `ASM-001..008` verify server-authoritative timer (`serverNowMs` skew tolerance), no hearts, idempotent autosave & submit (`withTransactionIdempotency`), and zero XP effect on score. Enrollment eligibility (`VF-09`), publish-version snapshot (`VF-10`), and monotonic revision / submit-expiry race (`VF-11`) were source-path audited (`RISK_PATH_CONFIRMED`) in `DOC-MIG-06` (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`), while offline IndexedDB buffer remains `PROPOSAL`.
- **Mapped Legacy IDs:** `FEAT-ASM-01..03`, `ASM-001..007`.

1. Student opens assigned assessment (`/student/assessments`); server checks identity, tenant, enrollment, schedule, attempt allowance, and status (`VF-09` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `SEC-NEG-06..09` queued).
2. Student confirms instructions and starts; server creates attempt (`assessment_sessions`) and records authoritative `started_at` / `expires_at`.
3. Exam loads pinned `snapshots_json` (allowlisted student DTO, no `authoringSnapshot`).
4. Answers and bookmarks autosave (`PUT /responses/{snapshotId}`) with idempotent writes and clear save status (`VF-11` monotonic revision `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `ASM-RACE-01` queued).
5. Student can navigate, flag for review, and resume active session (`created`/`started`).
6. On manual submit or expiry, server grades objective items deterministically and finalizes idempotently (`ASM-004`).
7. Student receives submission receipt (`/result/:sessionId`); answer keys and explanations remain hidden while `releaseAt > serverNow` (`ASM-006`, `LEG-OPEN-02`).

**Failure paths:** connection interruption, duplicate tabs/device, expired session, concurrent answer writes, client clock skew (`ASM-002`), late submit, refresh, browser crash, repeated submit.

## J-09 — Grading, results and remedial
- **Status & Evidence:** **`PARTIAL`** (`CODE_OBSERVED` / `TEST_VERIFIED` for objective auto-grading, `releaseAt` hold, teacher `worked_solution` rubric grading with `audit_logs` in `/school/assessments`, and Mastery-based remedial recommendations `PRG-007`; **`PROPOSAL`** for blind/assigned moderation queues, weighted gradebook aggregation, appeals, and sample-size item analysis `EM-ASM-008`).
- **Mapped Legacy IDs:** `FEAT-ASM-03`, `FEAT-SCH-02`, `FEAT-STD-03`, `ASM-006..007`, `PRG-007`.

1. Objective items are graded deterministically against pinned scoring rules (`gradeAssessmentSession`).
2. `worked_solution` / manual items enter grading queue (`/school/assessments`, `gradeWorkedSubmission`) with rubric criterion scores & `audit_logs`.
3. *(PROPOSAL)* Moderator resolves grading discrepancies while preserving previous marks/reasons.
4. Assessment is marked grading-complete; `release_at` policy controls student result/explanation visibility.
5. Results flow to competency mastery (`Mastery` never conflated with `XP`) and *(PROPOSAL)* weighted gradebook (`OPEN-011`).
6. Analytics identify learning-outcome gaps (`weak`/`developing` mastery bands) with explicit sample-size caveats (`PROPOSAL` for full item stats).
7. Teacher/system recommends remedial path without punitive mastery/rank reset (`PRG-007`).

## J-10 — Arabic and regional-language learning
- **Status & Evidence:** **`PROPOSAL` / `OPEN_QUESTION` (`NOT_IMPLEMENTED`, `CONF-11`, `OPEN-008`, `VF-05`, `VF-07`)** — Phase 1–4 implements Indonesian Latin UI (`Nunito` fonts) + KaTeX Math/Physics only; `0` RTL layouts, `0` self-hosted Arabic/Nusantara fonts, and `0` harakat/regional-script tokenizers exist today.
- **Mapped Legacy IDs:** None in Phase 1–4 (`EM-I18N-001..005`, `EM-016`, `EM-017`).

1. User selects language/locale where available (`language`, `script`, `locale`, `text_direction` distinct).
2. UI adapts directionality (`dir="rtl"`); mixed Arabic/Latin identifiers/numbers are isolated via `<bdi>`.
3. Author enters Arabic with harakat and/or Javanese, Sundanese, Balinese, Batak, or Buginese script with raw Unicode preservation (`NFC`, no lossy folding).
4. User previews content in browser, mobile, print, and PDF export using verified self-hosted OFL fonts.
5. Search, sort, profile-specific grading (`strict_harakat`/`ignore_harakat`), copy/paste, and screen readers preserve meaningful text.

**Acceptance:** validate on real target fonts and browsers; Unicode storage alone does not satisfy this journey.

---

## J-11 — Student Adaptive Journey Engine, Mastery & Gamification *(Preserved Phase 1–4 Differentiator — `CONF-04`)*
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED`** (`/student/dashboard`, `/student/subjects`, `/student/paths`, `/student/journeys/:journeyId/chapters/:chapterId`, `/student/mastery`, `/student/leaderboard`, `/student/quests`, `/student/achievements`, plus Mobile `Home`/`Journey`/`Mastery`/`Leaderboard` tabs; `JRN-001..015`, `PRG-001..007`).
- **Mapped Legacy IDs:** `FEAT-STD-01..04`, `FEAT-GAM-01..02`, `FEAT-JRN-01..05`, `ADR-001..005`, `ADR-008`, `ASM-DEC-03`, `ASM-DEC-04`, `ASM-DEC-05`, `LEG-OPEN-01`.

1. Student views dashboard summary (daily XP goal, streak, mastered competencies, active learning path, exam agenda).
2. Student enters active chapter; server creates/loads immutable `journey_chapter_snapshots` entry (`Adventure`, `Board`, `Explore`, `Skill`, `Racing`, or `Galaxy`) using `Adaptive`, `Personal`, or `Random` (1x per chapter, no refresh reroll).
3. Selecting another template mid-chapter stores `pendingTemplateId` without altering the active chapter; change activates on `startNextChapter` (or falls back to `Adaptive` with explanation if locked/disabled, `JRN-005`).
4. Completing prerequisite nodes unlocks sequential/branching checkpoints (`JRN-011`) and records idempotent XP (`xp_ledger`, `0 XP` on completed node replay `LEG-OPEN-01`, `JRN-012`), distinct from competency mastery (`0–100` anti-farming `distinctQuestionCount`, `1/3/7/14/30d` spaced repetition).
5. Student tracks leaderboard with child-safe `Penjelajah #XXXX` masking when `isMinor === true` and no guardian opt-in (`LEG-OPEN-04`).

## J-12 — Interactive 14-Type Math/Physics Practice & Activity Player *(Preserved Phase 1–4 Differentiator — `CONF-04`)*
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED`** (`/student/activities/:activityId`, `/student/practice`, `/student/challenges`, `/student/gallery`, `MobilePracticeExamScreen`; `QuestionRenderer.jsx`, `MobileQuestionCard.jsx`, `canonical-schemas.test.js`, `renderers-and-mobile.test.jsx`).
- **Mapped Legacy IDs:** `FEAT-QST-01..04`, `ADR-006`, `ADR-007`, `ASM-DEC-06`, `LEG-OPEN-05`.

1. Student launches an activity, practice drill, challenge, or 14-type interactive gallery (`single_choice` through `worked_solution` + physics 2D `simulation`).
2. Server delivers strictly allowlisted `toStudentDeliveryDto` (`answerSpec`, `scoring`, `provenance`, and hidden explanations stripped).
3. Student answers using keyboard-accessible controls, light mobile math keypad (`MathInput`), or interactive SVG/graph/drag-drop/simulation controls.
4. Practice mode applies hearts (`shouldUseHearts('practice') === true`), optional tiered hints (affecting mastery `hintPenalty = 0.82`), safe recursive math equivalence checking (`evaluateMathExpression`), and immediate/post-submit KaTeX step feedback.

## J-13 — Parent/Guardian Linked-Child Monitoring & School Counseling (BK) *(Preserved Phase 1–4 Differentiator — `CONF-04`)*
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED`** (`/school/parent`, `MobileParentScreen`, `/school/counseling`, `school-admin-service.js`, `rbac-engine.js`; `adapter-parity-and-rbac.test.js`, `security-outbox-and-domain.test.js`).
- **Mapped Legacy IDs:** `FEAT-SCH-03`, `LEG-OPEN-03`, `LEG-OPEN-04`.

1. **Parent/Guardian flow:** Parent logs in (Web `/school/parent` or Mobile `Anak` tab); server strictly filters children via `parent_student_links` (`linkedStudentIds`, max 4 default) and rejects any unauthorized `studentId` with `403 FORBIDDEN_STUDENT_LINK`.
2. Parent inspects child's XP balance, streak, daily XP progress, and recent activity history without gaining teacher/author privileges.
3. **School Counseling (BK) flow:** `counselor`, `homeroom_teacher`, or `principal` opens `/school/counseling` scoped by `tenantId` & `assignedClassIds`; system immediately records `COUNSELING_SIGNALS_ACCESSED` in immutable `audit_logs`.
4. Counselor/homeroom teacher logs follow-up guidance note (`addCounselingNote`); system updates signal status to `followed_up` and records `COUNSELING_NOTE_RECORDED` in `audit_logs`.

## J-14 — B2C Self-Registration, Entitlement & Non-Pay-to-Win Upgrade *(Preserved Phase 1–4 Differentiator — `CONF-04`)*
- **Status & Evidence:** **`CODE_OBSERVED` / `TEST_VERIFIED`** (`/`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/session-expired`, `/access-denied`, `/upgrade`, `/student/subscription`, `MobileAuthScreen`; `auth-service.js`, `security-outbox-and-domain.test.js`, `fe-be-full-matrix.test.js`).
- **Mapped Legacy IDs:** `FEAT-ACC-01..05`, `ADR-005`, `ADR-010`.

1. Individual B2C learner (`SD`, `SMP`, `SMA`, `UNIVERSITY`, `tenantId: null`) registers or logs in via email/password (`scrypt`, email format & password `>= 6` chars) with single-flight Bearer + rotating refresh tokens (`SecureStore` on mobile).
2. Learner configures initial education level, curriculum preference, and accessibility settings (`reducedMotion`, `highContrast`, `textScale`) under `/student/profile` or `/student/settings`.
3. Learner upgrades entitlement (`freemium` -> `premium` / `family`) via `/upgrade`; paid tiers unlock visual Journey templates (`racing`, `galaxy`) or family child links **without ever altering mastery scores, XP fairness, or exam grades (`ADR-005`)**.
4. Unauthorized routes redirect cleanly to `/access-denied` (`403`) or `/session-expired` (`401`) without silent leakage.
