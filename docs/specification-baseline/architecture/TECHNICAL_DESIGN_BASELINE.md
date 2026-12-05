# Technical Design Baseline

**Pinned Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)
**Harmonized In (`DOC-MIG-06`):** `2026-12-05` on branch `docs/edumotion-v2.1-migration`
**Important:** This specification reconciles **implemented Phase 1–4 architecture (`CODE_OBSERVED`)** with **v2.1 target hardening & expansion proposals (`PROPOSAL` / `OPEN_QUESTION`)**. Unimplemented v2.1 extensions do not authorize runtime changes without explicit task authorization and Owner sign-off (`CONF-03`, `CONF-04`, `CONF-06`, `CONF-09`, `CONF-11`).

**Absorbed Phase 1–4 Architecture & Ops Docs:** [`CANONICAL-DATA-MODEL.md`](../../migration/archive/phase-1-4/CANONICAL-DATA-MODEL.md) · [`ERD.md`](../../migration/archive/phase-1-4/ERD.md) · [`DATABASE-IMPLEMENTATION-PLAN.md`](../../migration/archive/phase-1-4/DATABASE-IMPLEMENTATION-PLAN.md) · [`BACKEND-IMPLEMENTATION-PLAN.md`](../../migration/archive/phase-1-4/BACKEND-IMPLEMENTATION-PLAN.md) · [`API-AND-EVENT-CONTRACTS.md`](../../migration/archive/phase-1-4/API-AND-EVENT-CONTRACTS.md) · [`API-CONTRACT-PLAN.md`](../../migration/archive/phase-1-4/API-CONTRACT-PLAN.md) · [`API-MOBILE-COMPATIBILITY.md`](../../migration/archive/phase-1-4/API-MOBILE-COMPATIBILITY.md) · [`FRONTEND-ARCHITECTURE.md`](../../migration/archive/phase-1-4/FRONTEND-ARCHITECTURE.md) · [`ARCHITECTURE-DECISIONS.md`](../../migration/archive/phase-1-4/ARCHITECTURE-DECISIONS.md) (`ADR-001..010` technical impact) · [`MOCK-DATA-CATALOG.md`](../../migration/archive/phase-1-4/MOCK-DATA-CATALOG.md) (`8` JSON v1 fixtures, `17` personas) · [`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](../../DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md).

---

## 1. Architecture Decision Principles & Implemented Monorepo Stack

### 1.1 Architectural Principles (`ADR-001..010` & `ASM-DEC-01..10`)
- Preserve the working modular-monolith stack and portable adapter architecture unless measurable evidence justifies splitting services.
- Separate pure domain rules (`@edumotion/domain`) from HTTP/LoopBack transport (`@edumotion/api`) and React/React Native UI (`@edumotion/web`, `@edumotion/mobile`).
- Server is authoritative for RBAC/tenancy, assessment timers, scoring, immutable snapshots, XP ledger mutations, and publication (`ADR-009`).
- Use transactional outbox (`outbox_events` + `processed_events`) and idempotency keys (`idempotency_records`) for consequential writes and background events.

### 1.2 Verified Workspace Stack (`CODE_OBSERVED` at `48394156`)

| Layer / Workspace | Package (`type: "module"`) | Verified Dependencies & Implementation (`48394156`) | Architectural Boundary & Guard (`TEST_VERIFIED`) |
|---|---|---|---|
| **Root Monorepo** | `edumotion-monorepo` (`package.json`) | npm workspaces (`packages/*`, `apps/*`), Vitest `5.1.1`, Playwright `1.65.1`, ESLint `9.39.5`, Ajv `8.20.0` | `eslint.config.js` + `tests/unit/architecture-boundaries.test.js` enforce zero UI `fetch`/`/api/v1` and zero DOM in domain/services/mobile. |
| **Design Tokens** | `@edumotion/design-tokens` | Canonical color, semantic non-color status, typography, `4px` spacing tokens | Zero DOM/framework lock-in; shared by Web & Mobile. |
| **Domain Core** | `@edumotion/domain` (`10` JS files: `9` modules + `index.js`) | `enums`, `rbac-engine`, `state-machines`, `journey-engine`, `question-engine` (safe recursive math parser `ASM-DEC-06`, zero `eval`), `assessment-engine`, `mastery-engine`, `gamification-engine`, `ai-pipeline` | Zero browser (`window`/`document`/`localStorage`), React, or backend framework deps; shared identically by FE Mock Adapter & BE services. |
| **Service Facades** | `@edumotion/services` (`10` JS files + `8` JSON v1 fixtures) | `service-provider.js` (`12` `SERVICE_NAMES`), `http-client.js` (single-flight refresh, `8000ms` timeout, safe retry), `token-manager.js`, HTTP & Mock adapters, `17` personas / `14` roles (`MOCK-DATA-CATALOG.md`) | Single env switch (`VITE_ADAPTER_MODE` / `EXPO_PUBLIC_ADAPTER_MODE`: `mock` vs `http`); zero browser cookies or DOM globals. |
| **Web Frontend** | `@edumotion/web` (`apps/web/`) | React `19.3.1`, Vite `8.3.8`, React Router `7.18.6`, Tailwind CSS `v4.3.5` (`ADR-010`), KaTeX `0.19.1`, Lucide `1.79.0` | `AppRouter.jsx` (`57` explicit routes + `*`), `React.lazy` code splitting (`AuthPages`/`StudentPages` eager), `useServices()` only. |
| **Mobile Client** | `@edumotion/mobile` (`apps/mobile/`) | Expo `58.0.26`, React Native `0.88.1`, `expo-secure-store` `58.0.3`, `react-native-web` `0.21.4` preview (`ASM-DEC-02`) | `8` screens, `createSecureTokenStorage` (Keychain/Keystore + test `Map` fallback), zero `window`/`localStorage` (`API-MOBILE-COMPATIBILITY.md`). |
| **Backend API** | `@edumotion/api` (`apps/api/`) | **Default:** LoopBack 4 (`@loopback/core` `7.0.0`, `@loopback/rest` `16.0.1`, `loopback-app.js`); **Alt:** plain Express (`4.22.3`, `express-alt-app.js`, `ASM-DEC-08`); `yaml` `2.9.1` | Both hosts mount the exact same `createApiV1Router` (`86` paths from `contracts/openapi-v1.yaml`); domain logic lives in `@edumotion/domain` & `services/*`. |
| **Database Driver** | `@edumotion/api` (`db/pool.js`) | Dual-mode PostgreSQL (`ASM-DEC-09`): `pg` `8.23.1` (`pg.Pool` when `DATABASE_URL` set, e.g. PostgreSQL 16 Docker) or `@electric-sql/pglite` `0.6.0` (WASM for local/test) | `58` domain tables (`001_canonical_schema.sql`) + `schema_migrations` (`migrate.js`) + `002_indexes_and_guards.sql` (`10` indexes + `2` append-only triggers). |
| **Cache / Queue** | PostgreSQL Outbox + In-Memory Limiter | `outbox_events`, `processed_events`, `outbox-worker.js`, `rate-limiter.js` (`Map`). **Note:** `redis:7-alpine` in `docker-compose.yml` has **`0` runtime imports/deps** (`CONF-09` / `VF-06`). | Pending [`ADR-TECH-001`](#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) (`CONF-09`) before adopting Redis/BullMQ. |

---

## 2. Bounded Contexts & Backend Module Mapping

Maps the `10` target v2.1 bounded contexts to the actual `apps/api/src/` modules at `48394156` and identifies unimplemented v2.1 expansions (`PROPOSAL / OPEN_QUESTION` under [`CONF-04`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-04)):

| # | v2.1 Bounded Context | Implemented Backend Modules (`CODE_OBSERVED` at `48394156`) | Implemented Scope vs Target v2.1 Gaps (`PROPOSAL`) |
|---|---|---|---|
| 1 | **Identity & Access** | `auth-service.js`, `authz-helpers.js`, `security/tokens.js`, `security/password.js`, `packages/domain/src/rbac-engine.js` | `14` roles, `32` permissions, `school_custom_roles`, `scrypt` + HS256 JWT (15m) + rotating SHA-256 refresh tokens (`auth_refresh_tokens`), `parent_student_links`. **Gaps:** `VF-01`/`02` fail-closed prod startup; `OPEN-003` proposed roles (`Proctor`, tenant `Curriculum Manager`). |
| 2 | **Institution & Academic** | `school-admin-service.js` (`tenants`, `school_classes`, `school_students`, `school_calendar_events`, `counseling_signals`/`notes`) | School roster, classes, calendar, BK counseling (`EM-SCH-001`), parent portal (`EM-SCH-002`). **Gaps (`PROPOSAL`):** AcademicYear/Term lifecycles, SubjectOffering, Attendance, Promotion/Graduation (`EM-ACA-001`/`002`, `OPEN-011`). |
| 3 | **Curriculum** | `sql-repositories.js` (`listTaxonomy`), `learning-service.js` (`curricula`, `curriculum_versions`, `subjects`, `grade_levels`, `topics`, `competencies`, `curriculum_competency_mappings`) | `3` seeded frameworks (`MERDEKA`, `CAMBRIDGE`, `IB_DP`) + `5` grade levels (`SD..UNIVERSITY`) read-only. **Gaps (`PROPOSAL`):** Dynamic curriculum authoring, extensible node hierarchy, crosswalk mappings (`EM-CUR-001`/`002`, `OPEN-002`). |
| 4 | **Learning** | `journey-service.js`, `learning-service.js`, `packages/domain/src/journey-engine.js`, `mastery-engine.js`, `gamification-engine.js` | `learning_paths -> journey_chapters -> journey_nodes -> activities`, `6` visual Journey templates with immutable `journey_chapter_snapshots` (`ADR-001..005`), mastery & spaced repetition `[1,3,7,14,30]`, append-only `xp_ledger`, child-safe leaderboard (`ASM-DEC-05`). **Gaps (`PROPOSAL`):** Course/Module/Lesson authoring & Assignments/Submissions (`EM-LRN-001`/`002`). |
| 5 | **Question Bank** | `question-service.js`, `security/media-validator.js`, `packages/domain/src/question-engine.js` | `14` canonical types (`essay` -> `worked_solution` `ADR-006`), `5`-tab builder, `questions`/`question_versions`/`question_reviews`/`question_media`, allowlisted Student DTO (`ADR-007`), magic-bytes/pixel-bomb guard. **Gaps:** `question-service.js` secondary tenant/role checks (`VF-08`). |
| 6 | **Assessment** | `assessment-service.js`, `school-admin-service.js` (`worked_solution_submissions`), `packages/domain/src/assessment-engine.js` | Tryout/UTS/Placement sessions, server timer (`ASM-002`), `release_at` policy, no hearts (`ASM-008`), manual rubric grading. **Gaps (`CONF-12`):** `VF-09` eligibility/tenant/attempt-cap, `VF-10` publish-time snapshot table, `VF-11` monotonic revision/submit-expiry race, `PROPOSAL` CBT/Proctor (`SCR-PRO-CBT-001`, `OPEN-004`). |
| 7 | **AI Authoring** | `ai-service.js`, `packages/domain/src/ai-pipeline.js` | 9-stage pipeline, brief validation, deterministic math/XSS/taxonomy verifier, draft-only accept (`AIQ-010`). **Gaps:** `VF-04` hardcoded mock generator/truncation/fake retry/`ai_spent_usd` rollup, `VF-08` cross-tenant BOLA, `PROPOSAL` PDF/DOCX/PPTX ingestion (`EM-AI-002`, `OPEN-006`/`007`). |
| 8 | **Localization** | None in `apps/api` or `packages/domain` (`id-ID` LTR only) | **Gap (`PROPOSAL / OPEN_QUESTION` — `CONF-11`, `VF-05`, `VF-07`):** `raw_value`, `language_tag`/`script_code`/`text_direction`, `arabicGradingMode`, OFL fonts, regional tokenizers (`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`). |
| 9 | **Analytics & Reporting** | `school-admin-service.js` (`getSchoolDashboard`, `getPlatformOverview`) | School mastery aggregates + platform overview metrics. **Gap (`PROPOSAL`):** Weighted gradebook, report cards, psychometric item/distractor analysis (`EM-ASM-008`, `SCR-SCH-GRD-001`). |
| 10 | **Platform Operations** | `outbox-worker.js`, `security/logger.js`, `security/rate-limiter.js`, `db/migrate.js`, `db/seed.js`, `db/backup-restore.js`, `http/middlewares.js` | `outbox_events`/`processed_events`, `idempotency_records`, `audit_logs`, `/health`/`/ready`/`/metrics`, strict CORS, log redaction. **Gaps:** `VF-03` missing `Dockerfile`, `VF-06` non-atomic outbox/unknown-handler ack/single-process limiter. |

---

## 3. Canonical Data Model, `58`-Table Schema & ERD (`CODE_OBSERVED` vs `PROPOSAL`)

### 3.1 Implemented PostgreSQL Schema (`apps/api/migrations/001_canonical_schema.sql` & `002_indexes_and_guards.sql`)
- **`001_canonical_schema.sql` (`647` lines):** Defines **`58` tables** (plus `schema_migrations(filename, checksum, applied_at)` created by `apps/api/src/db/migrate.js:L11-17`). Canonical FK initialization order is enforced in [`apps/api/src/db/backup-restore.js:L3-62`](../../../apps/api/src/db/backup-restore.js) (`TABLES_IN_FK_ORDER`, `58` entries):
  1. **Identity, Tenancy & School (`11`):** `tenants`, `users`, `auth_refresh_tokens`, `parent_student_links`, `school_classes`, `school_custom_roles`, `school_students`, `school_calendar_events`, `worked_solution_submissions`, `counseling_signals`, `counseling_notes`.
  2. **Curriculum & Learning Hierarchy (`11`):** `curricula`, `curriculum_versions`, `subjects`, `grade_levels`, `topics`, `competencies`, `curriculum_competency_mappings`, `learning_paths`, `learning_path_competencies`, `journey_chapters`, `activities`, `journey_nodes`, `node_activity_mappings` *(13 total across taxonomy + learning hierarchy; `11` + `2` cross-links)*.
  3. **Question Bank & AI Authoring (`7`):** `questions`, `question_versions`, `activity_question_mappings`, `question_reviews`, `question_media`, `ai_generation_runs`, `ai_generation_items`.
  4. **Journey Experience & Learner Progress (`11`):** `journey_template_catalog`, `user_journey_preferences`, `journey_chapter_snapshots` (`UNIQUE (user_id, chapter_id)`), `journey_template_unlocks` (`UNIQUE (user_id, template_id)`), `user_node_progress`, `user_chapter_progress`, `activity_attempts`, `competency_mastery_evidence`, `competency_mastery_current`, `spaced_repetition_schedules`, `activity_history`.
  5. **Gamification & Billing (`7`):** `xp_ledger` (`UNIQUE (user_id, idempotency_key)`), `user_gamification_meta`, `achievements`, `user_achievements`, `quests`, `user_quest_claims`, `subscription_plans`.
  6. **Assessments (`4`):** `assessments`, `assessment_sessions`, `assessment_responses` (`PRIMARY KEY (session_id, question_snapshot_id)`), `assessment_results` (`session_id PK`).
  7. **Platform Operations (`5`):** `notifications`, `audit_logs`, `idempotency_records` (`PRIMARY KEY (scope_key, idempotency_key)`), `outbox_events`, `processed_events` (`PRIMARY KEY (consumer_name, event_id)`).
  *(Count verification: `11 + 13 + 7 + 11 + 7 + 4 + 5 = 58` tables in `001_canonical_schema.sql`, matching `backup-restore.js` `58/58`.)*

> [!WARNING]
> **Reconciled Legacy Documentation vs SQL Drift (`CODE_OBSERVED` at `48394156`):**
> Legacy [`docs/CANONICAL-DATA-MODEL.md`](../../migration/archive/phase-1-4/CANONICAL-DATA-MODEL.md) and [`docs/ERD.md`](../../migration/archive/phase-1-4/ERD.md) documented `assessment_blueprints`, `assessment_question_snapshots`, `progression_unlock_events`, and `user_streaks`. **None of those `4` tables exist in `001_canonical_schema.sql`** (`streak_days`/`best_streak` live on `user_gamification_meta`; assessments store bare `question_ids JSONB` and freeze `snapshots_json` only on `assessment_sessions`, which directly causes [`VF-10`](../research/SECURITY_FINDINGS_REGISTER.md#vf-10--assessment-session-start-resolves-latest-question-version-including-drafts-instead-of-publish-time-snapshot)).

- **`002_indexes_and_guards.sql` (`32` lines):** Creates `10` B-tree indexes (`idx_users_tenant_role`, `idx_refresh_tokens_user`, `idx_question_versions_status_tenant`, `idx_node_progress_user_status`, `idx_journey_nodes_chapter_seq`, `idx_competency_evidence_user_comp`, `idx_xp_ledger_user_created`, `idx_assessment_sessions_user`, `idx_audit_logs_occurred`, `idx_outbox_events_status`) and PL/pgSQL trigger function `prevent_append_only_mutation()` attached to **`trg_xp_ledger_immutable`** (`xp_ledger`) and **`trg_audit_logs_immutable`** (`audit_logs`) raising `APPEND_ONLY_VIOLATION` (`check_violation`) on `BEFORE UPDATE OR DELETE`.

### 3.2 Implemented Entity-Relationship Diagram (`CODE_OBSERVED` Core at `48394156`)

```mermaid
erDiagram
    TENANTS ||--o{ USERS : enrolls_or_employs
    TENANTS ||--o{ SCHOOL_CLASSES : owns
    TENANTS ||--o{ QUESTIONS : scopes
    TENANTS ||--o{ AI_GENERATION_RUNS : budgets
    TENANTS ||--o{ ASSESSMENTS : hosts
    USERS ||--o{ AUTH_REFRESH_TOKENS : holds
    USERS ||--o{ PARENT_STUDENT_LINKS : links_parent_student
    USERS ||--o{ USER_JOURNEY_PREFERENCES : sets
    USERS ||--o{ JOURNEY_CHAPTER_SNAPSHOTS : freezes_per_chapter
    USERS ||--o{ JOURNEY_TEMPLATE_UNLOCKS : unlocks
    USERS ||--o{ USER_NODE_PROGRESS : completes
    USERS ||--o{ XP_LEDGER : appends_immutable
    USERS ||--|| USER_GAMIFICATION_META : tracks_hearts_streak
    USERS ||--o{ COMPETENCY_MASTERY_CURRENT : summarizes
    USERS ||--o{ COMPETENCY_MASTERY_EVIDENCE : logs
    USERS ||--o{ ASSESSMENT_SESSIONS : attempts
    USERS ||--o{ AUDIT_LOGS : triggers_immutable

    CURRICULA ||--o{ CURRICULUM_VERSIONS : versions
    CURRICULUM_VERSIONS ||--o{ LEARNING_PATHS : grounds
    SUBJECTS ||--o{ TOPICS : contains
    TOPICS ||--o{ COMPETENCIES : defines
    GRADE_LEVELS ||--o{ LEARNING_PATHS : levels

    LEARNING_PATHS ||--o{ JOURNEY_CHAPTERS : orders
    JOURNEY_CHAPTERS ||--o{ JOURNEY_NODES : orders
    JOURNEY_CHAPTERS ||--o{ JOURNEY_CHAPTER_SNAPSHOTS : snapshotted_for
    JOURNEY_TEMPLATE_CATALOG ||--o{ JOURNEY_CHAPTER_SNAPSHOTS : renders
    JOURNEY_NODES ||--o{ NODE_ACTIVITY_MAPPINGS : maps
    ACTIVITIES ||--o{ NODE_ACTIVITY_MAPPINGS : linked_to
    ACTIVITIES ||--o{ ACTIVITY_QUESTION_MAPPINGS : delivers
    QUESTIONS ||--o{ QUESTION_VERSIONS : versions
    QUESTION_VERSIONS ||--o{ QUESTION_REVIEWS : audited_by

    AI_GENERATION_RUNS ||--o{ AI_GENERATION_ITEMS : produces
    AI_GENERATION_ITEMS }o--o| QUESTIONS : accepts_as_draft_only

    ASSESSMENTS ||--o{ ASSESSMENT_SESSIONS : spawns
    ASSESSMENT_SESSIONS ||--o{ ASSESSMENT_RESPONSES : saves
    ASSESSMENT_SESSIONS ||--|| ASSESSMENT_RESULTS : grades

    OUTBOX_EVENTS ||--o{ PROCESSED_EVENTS : deduplicated_by
```

### 3.3 ACID Transactions, Deletion / Retention Rules & Proposed v2.1 Schema Additions
- **ACID Boundaries (`DATABASE-IMPLEMENTATION-PLAN.md §2`):** `completeNode`, `startNextChapter`, `publishQuestion`, `acceptItemToDraft`, `submitPracticeAttempt`, `submitSession`, `upgradeEntitlement`, `updateInstitutionStatus`, and `addCounselingNote` run inside `db.transaction(async (tx) => ...)` alongside `idempotency_records` and `outbox_events`.
- **Deletion / Retention Rules:**
  - `xp_ledger` & `audit_logs`: **immutable append-only** (`BEFORE UPDATE OR DELETE` DB trigger); financial/XP reversals use `direction = 'debit_compensation'`.
  - `questions` / `question_versions`: `archived` soft-retirement (`RESTRICT` / never hard-delete versions referenced by historical `activity_attempts` or `assessment_question_snapshots` in `003_...sql`).
  - `users` / `tenants`: child progress tables cascade on test cleanup (`ON DELETE CASCADE`), while historical `questions`/`assessments`/`ai_generation_runs` preserve provenance (`ON DELETE SET NULL`).
  - Timestamps: stored as `TIMESTAMPTZ` (UTC ISO-8601 on the wire); UI converts to user/institution timezone (`Asia/Jakarta` / local browser).
- **Proposed Additive v2.1 Schema Families (`PROPOSAL / OPEN_QUESTION` — requires `003_...sql` after Owner sign-off):**
  1. **Security & Assessment Hardening (`CONF-12`, `VF-09..11`):** `assessment_question_snapshots` (`question_version_id`, `content_sha256`, `published_at`), `assessment_participants` / eligibility + schedule columns (`start_at`, `end_at`, `max_attempts`, `status`, `version`), `assessment_responses.revision` + `server_received_at`, `outbox_events.lease_expires_at` + `next_retry_at`. *(Specified in [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §§4–6`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#4-immutable-publish-time-assessment-snapshot-specification-vf-10-conf-12).)*
  2. **Curriculum & Academic (`CONF-04`, `OPEN-001`, `OPEN-002`, `OPEN-011`):** `curriculum_nodes` (arbitrary tree depth), `curriculum_crosswalks`, `academic_years`, `academic_terms`, `subject_offerings`, `teacher_assignments`, `attendance_records`, `gradebook_entries` / `grade_appeals`.
  3. **Courses & Assignments (`CONF-04`):** `courses`, `course_modules`, `lessons`, `assignments`, `assignment_submissions`, `rubrics`.
  4. **AI Source Grounding (`OPEN-006`):** `ai_source_documents` (`checksum_sha256`, `tenant_id`, `retention_status`), `ai_source_chunks`, citation pointers on `ai_generation_items`.
  5. **Multiscript & Primary Religious Corpus (`CONF-11`, `OPEN-001`, `OPEN-008`):** `raw_value`, `language_tag`, `script_code`, `text_direction`, `normalization_profile_id`, `arabic_grading_mode`, `religious_corpus_sources` (`edition`, `translator`, `citation_ref`, `rights`).

---

## 4. State Machines (`CODE_OBSERVED` vs `PROPOSAL`)

### 4.1 Implemented State Machines ([`packages/domain/src/state-machines.js:L1-78`](../../../packages/domain/src/state-machines.js))

| Machine | States (`CODE_OBSERVED`) | Implemented Transition Rules & Guards | Observed Gap / `PROPOSAL` Target |
|---|---|---|---|
| `chapter` | `planned`, `available`, `in_progress`, `completed`, `archived` | `planned -> available \| archived`; `available -> in_progress \| archived`; `in_progress -> completed \| archived`; `completed -> archived`. | Enforced via `assertTransition` (`INVALID_STATE_TRANSITION`). |
| `journeyNode` | `locked`, `available`, `in_progress`, `completed` | Server computes `locked` vs `available` from `prerequisite_node_ids`; `completeNode` rejects `locked` (`409 NODE_PREREQUISITE_NOT_MET`). | `TEST_VERIFIED` (`JRN-011`, `JRN-012`). |
| `question` | `draft`, `validation_failed`, `in_review`, `approved`, `published`, `archived` | `submitForReview` runs `validateQuestionAuthoring` (`422 VALIDATION_BLOCKING_ERRORS`); `publishQuestion` requires `approved` (idempotent if already `published`); `published` edits blocked `409 PUBLISHED_QUESTION_IMMUTABLE`; new edit via `createNewVersion` (`v+1` `draft`). | Secondary `question-service.js` tenant checks flagged under `VF-08`. |
| `aiGenerationItem` | `queued`, `generating`, `validating`, `needs_review`, `accepted`, `rejected`, `failed` | `acceptItemToDraft` calls `promoteGeneratedItemToDraft` -> forces `governance.status = 'draft'` (zero auto-publish `AIQ-010`). | `VF-04` (`retryItem` bypasses `verifyGeneratedItemDeterministic`); `PROPOSAL` async job states `VALIDATING_SOURCE -> EXTRACTING -> GENERATING -> VALIDATING_OUTPUT -> REVIEW_REQUIRED -> COMPLETED \| PARTIAL \| CANCELLED`. |
| `assessmentSession` | `created`, `started`, `submitted`, `grading`, `graded`, `expired`, `cancelled`, `invalidated` | Terminal states (`expired`, `cancelled`, `invalidated`) have `[]` outgoing transitions in `state-machines.js:L41-43`. | **`VF-11` Defect:** `assessment-service.js` never invokes `transitionAssessmentSession()`, allowing `submitSession` on `expired` sessions and rolling back `expired` updates on throw. |

### 4.2 Mermaid State Diagrams

#### Question Governance (`CODE_OBSERVED`)
```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> validation_failed : validate fails
    draft --> in_review : submitForReview (author)
    draft --> archived : archive
    validation_failed --> draft : editDraft
    validation_failed --> in_review : submitForReview
    validation_failed --> archived : archive
    in_review --> draft : request_changes (reviewer)
    in_review --> validation_failed : re-validate fails
    in_review --> approved : approve (reviewer)
    in_review --> archived : archive
    approved --> published : publishQuestion (publisher, idempotent)
    approved --> draft : revert to draft
    approved --> archived : archive
    published --> archived : archive (edits create v+1 draft)
    archived --> [*]
```

#### Assessment Session Lifecycle (`CODE_OBSERVED` + `VF-11` Hardening Guard)
```mermaid
stateDiagram-v2
    [*] --> created
    created --> started : startSession (server clock)
    created --> cancelled : cancel
    created --> expired : window elapsed
    started --> submitted : submitSession (atomic FOR UPDATE)
    started --> expired : serverNow > expires_at (committed)
    started --> cancelled : admin/proctor cancel
    started --> invalidated : proctor/policy invalidate
    submitted --> grading : worked_solution pending manual rubric
    submitted --> graded : auto-graded complete
    submitted --> invalidated : post-submit invalidation (audited)
    grading --> graded : manual rubric complete
    grading --> invalidated : audited override
    graded --> invalidated : audited override
    expired --> [*]
    cancelled --> [*]
    invalidated --> [*]
```

*`PROPOSAL` Assessment Blueprint Lifecycle (`OPEN-004` / `CONF-04`):* `DRAFT -> IN_REVIEW -> APPROVED -> SCHEDULED -> PUBLISHED -> OPEN -> CLOSED -> GRADING -> GRADED -> RESULTS_RELEASED -> ARCHIVED` (each transition requires actor, reason, audit entry, and immutable publish snapshot per `§12.2`).

---

## 5. REST API Contract (`/api/v1`), Mobile Portability & Outbox Events

### 5.1 OpenAPI `3.0.3` Contract & Middleware Semantics (`API-CONTRACT-PLAN.md`, `API-AND-EVENT-CONTRACTS.md`)
- **Canonical Spec:** [`contracts/openapi-v1.yaml`](../../../contracts/openapi-v1.yaml) (**`86` paths**, version `1.0.0`) + `4` companion JSON files (`contracts/journey-view-v1.schema.json`, `journey-template-catalog.json`, `question-authoring-v1.schema.json`, `question-student-delivery-v1.schema.json`) kept in place (`CONF-02` / `TEST_VERIFIED` via `openapi-and-portability.test.js` & `canonical-schemas.test.js`).
- **Host Parity (`ASM-DEC-08`):** Both `apps/api/src/loopback-app.js` (LoopBack 4 `@loopback/rest`) and `apps/api/src/express-alt-app.js` (plain Express) mount `createApiV1Router` (`apps/api/src/http/api-v1-router.js`) and expose `/openapi.json`.
- **Standard Error Envelope (`middlewares.js:L100-136`):**
  `{ "error": { "code": "STRING_ENUM_CODE", "message": "Safe user message", "details": {}, "fieldErrors": {}, "correlationId": "uuid" } }`
  with `X-Correlation-ID` echoed on every response, strict origin allowlist CORS (`403 CORS_ORIGIN_FORBIDDEN`, wildcard `*` stripped), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store`, and `2mb` JSON body cap.
- **Idempotency (`Idempotency-Key`):** Supported on `POST /journeys/{id}/nodes/{nodeId}/complete`, `POST /journeys/{id}/chapters/next`, `POST /activities/{id}/attempts`, `POST /questions/{id}/publish`, `POST /assessments/{id}/sessions`, `PUT /assessment-sessions/{id}/responses/{snapshotId}`, `POST /assessment-sessions/{id}/submit`, and `POST /me/quests/{id}/claim` via `idempotency_records(scope_key, idempotency_key)` *(concurrency lock hardening required under `VF-11`)*.
- **Versioning Policy:** Additive optional fields remain compatible within `/api/v1`; breaking schema/status changes require `/api/v2`.

### 5.2 Cross-Platform Mobile & Web Portability (`API-MOBILE-COMPATIBILITY.md`, `FRONTEND-ARCHITECTURE.md`)
- **Stateless Bearer Auth:** `Authorization: Bearer <15m HS256 JWT>` + JSON `POST /api/v1/auth/refresh` (`refreshToken` in JSON body, SHA-256 hashed & rotated in `auth_refresh_tokens`; reuse of any revoked token revokes the entire user token family at `auth-service.js:L117-125`). Zero `Set-Cookie`, HTML redirects, or browser CSRF tokens.
- **Mobile Secure Storage (`apps/mobile/src/config/mobile-env.js`):** `createSecureTokenStorage(secureStoreModule)` wraps `expo-secure-store` (`getItemAsync`, `setItemAsync`, `deleteItemAsync` — iOS Keychain / Android Keystore) with deterministic `Map` fallback for headless tests. Zero `JWT_SECRET`, DB credentials, or AI provider keys are bundled in client apps.
- **Resilient HTTP Client (`packages/services/src/api/http-client.js`):** `8000 ms` `AbortController` timeout, single-flight refresh lock on `401`, automatic retry **only** for `GET` or mutations carrying an explicit `Idempotency-Key`.

### 5.3 Canonical Transactional Outbox Events (`14` Event Names — `API-AND-EVENT-CONTRACTS.md`)
Standard envelope (`eventVersion: 1`, `correlationId`, `tenantId`, `userId`, `aggregateType`, `aggregateId`, `payload` — zero answer keys, passwords, or tokens):

| Canonical Event Name | Current Producer Status at `48394156` (`CODE_OBSERVED`) |
|---|---|
| `QUESTION_VERSION_PUBLISHED` | Emitted in `question-service.js:L269` (`publishQuestion`) |
| `AI_GENERATION_RUN_COMPLETED` | Emitted in `ai-service.js:L249` (`createRun`) |
| `ACTIVITY_ATTEMPT_RECORDED` | Emitted in `learning-service.js:L261` (`submitPracticeAttempt`) |
| `JOURNEY_NODE_COMPLETED` | Emitted in `journey-service.js:L333` (`completeNode`) |
| `JOURNEY_CHAPTER_STARTED` | Emitted in `journey-service.js:L417` (`startNextChapter`) |
| `XP_AWARDED` | Emitted in `gamification-service.js:L153` (`claimQuestReward`) |
| `ASSESSMENT_SUBMITTED` | Emitted in `assessment-service.js:L194` (`submitSession`) |
| `ASSESSMENT_GRADED` | Emitted in `assessment-service.js:L203` (`submitSession`) |
| `SUBSCRIPTION_ENTITLEMENT_CHANGED` | Emitted in `auth-service.js:L267` (`upgradeEntitlement`) |
| `ACTIVITY_COMPLETED`, `COMPETENCY_MASTERY_UPDATED`, `JOURNEY_CHAPTER_COMPLETED`, `JOURNEY_TEMPLATE_UNLOCKED`, `ACHIEVEMENT_EARNED` | **Defined in canonical contract (`API-AND-EVENT-CONTRACTS.md`), not yet emitted** by `apps/api/src/services/*` at `48394156` (queued with outbox hardening under `EM-003`). |

---

## 6. File & AI Processing

- **Implemented Media Upload Validator (`apps/api/src/security/media-validator.js:L1-123`):** Allowlists `image/png`, `image/jpeg`, `image/svg+xml`, `audio/mpeg`, `video/mp4` with matching extensions; blocks executable extensions (`.exe`, `.bat`, `.sh`, `.js`, `.html`, `.php`, `.svgz`, etc.); rejects PE (`4D5A`), ELF (`7F454C46`), and shebang (`2321`) magic bytes (`415 UNSAFE_OR_UNSUPPORTED_MEDIA`); enforces `<= 10 MB` (`413 FILE_TOO_LARGE`) and `<= 4096x4096` pixel-bomb guard (`422 IMAGE_DIMENSIONS_EXCEEDED`); scans SVG text for `<script`/`onload=`/`onerror=`/`javascript:`; assigns randomized `storageKey` (`media/YYYY/<uuid>.<ext>`) and SHA-256 checksum. *(See `VF-08` secondary note: `uploadQuestionMedia` currently lacks `QUESTION_CREATE_DRAFT`/`EDIT_DRAFT` permission check.)*
- **AI Authoring Pipeline (`ai-service.js`, `ai-pipeline.js`) & `PROPOSAL` Source Ingestion (`EM-AI-002`):**
  - Implemented: brief validation (`difficultyDistribution === 100%`), `$1.00` cap check, deterministic math/XSS/taxonomy checks, and draft-only promotion (`AIQ-010`).
  - Open defects (`VF-04`, `VF-08`): mock generator, silent `qty <= 4` truncation, fake `retryItem` pass, missing monthly `tenants.ai_spent_usd` update, and cross-tenant BOLA.
  - `PROPOSAL` (`OPEN-006`, `OPEN-007`): PDF/DOCX/PPTX parsing in isolated worker with resource/time limits, tenant-scoped source checksums & citation provenance, prompt-injection isolation, and explicit tenant consent before external LLM calls.

---

## 7. Reliability and Worker Model (`VF-06`)

- **Current Implementation (`apps/api/src/services/outbox-worker.js:L1-74`):**
  - `enqueueOutboxEvent(tx, ...)` writes inside the business transaction (rollback parity verified in `security-outbox-and-domain.test.js:L180-193`).
  - `processPendingOutboxEvents` deduplicates via `processed_events(consumer_name, event_id)` and moves failed jobs to `'dead_letter'` after `maxAttempts` (`L62-71`).
- **Observed Gaps (`CODE_OBSERVED` at `48394156` — `VF-06`):**
  1. Non-atomic claim (`SELECT * FROM outbox_events WHERE status IN ('pending', 'retry_scheduled') ORDER BY occurred_at ASC LIMIT 100` at `L29-31` without `FOR UPDATE SKIP LOCKED` or lease expiry).
  2. Silent ack on unknown handlers (`handlers[evt.event_name] || (async () => {})` at `L48`).
  3. No exponential retry backoff (`next_retry_at`).
  4. No background worker loop started in `apps/api/src/server.js`.
- **Target Requirements:** Atomic `FOR UPDATE SKIP LOCKED` lease claiming, explicit failure/DLQ for unknown handlers, exponential backoff, correlation ID + tenant scope + actor propagation, and consumer-side tenant/revocation re-checks.

---

## 8. Security Baseline (`VF-01`..`VF-11` Summary)

- **Authentication & Passwords:** `crypto.scryptSync` with 16-byte random salt + `crypto.timingSafeEqual` (`password.js`), 15m HS256 JWT + rotating SHA-256 refresh tokens (`tokens.js`, `auth-service.js`).
- **Log Redaction (`logger.js:L1-31`):** `redactSensitive()` recursively masks `password`, `newPassword`, `passwordHash`, `password_hash`, `accessToken`, `refreshToken`, `authorization`, `Authorization`, `answerSpec`, `correctOptionIds`, `acceptedValues`, `acceptedExpressions`, `tokenHash`.
- **Rate Limiter (`rate-limiter.js:L1-43`):** Sliding-window per IP across `auth` (`40`/min), `ai` (`20`/min), `media` (`30`/min), `general` (`300`/min) returning `429 RATE_LIMIT_EXCEEDED` + `Retry-After` — **single-process in-memory `Map` limitation** until [`CONF-09`](#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) is resolved.
- **Open Critical/High Security & Correctness Findings:** Tracked in [`SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md) (`VF-01..11`) with binding negative/race/config test specs in [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) (`CFG-FAIL-01..05`, `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`).

---

## 9. Data and Migration Rules

- **Versioned Additive Migrations (`apps/api/src/db/migrate.js`):** Executes ordered `*.sql` files inside `db.transaction`, recording SHA-256 checksums in `schema_migrations`; refuses startup if an already-applied migration file checksum changes (`L30-32`). Never edit applied `001`/`002` scripts — add `003_...sql`.
- **Backup & Restore (`apps/api/src/db/backup-restore.js`):** Deterministic 58-table FK-ordered JSON export (`exportDatabaseBackup`) and transactional restore (`restoreDatabaseBackup`) with SHA-256 integrity verification (`BACKUP_CHECKSUM_MISMATCH` on tamper).
- **Historical Meaning Preservation:** Never overwrite published `question_versions`, `journey_chapter_snapshots`, `assessment_question_snapshots` (proposed `003`), `xp_ledger`, or `audit_logs`.

---

## 10. Production Readiness Evidence & Container Build Gap (`CONF-08`)

- **Observability Endpoints (`api-v1-router.js:L20-34`):**
  - `GET /api/v1/health` -> `{ ok: true, service: '@edumotion/api', timestamp }`
  - `GET /api/v1/ready` -> verifies `SELECT 1` and returns `{ ready: true, dialect, pendingOutbox }` (`503` if DB unreachable)
  - `GET /api/v1/metrics` -> `{ startedAt, totalRequests, totalErrors, statusCounts }`
- **Missing Root `Dockerfile` Gap (`CONF-08` / `VF-03` — `CODE_OBSERVED`):** `docker-compose.yml:L30-35` defines `services.api.build.context: .`, but **zero `Dockerfile` files exist anywhere in the repository at `48394156`**. Currently, only host Node 20 (`npm run dev:api`) backed by `docker compose up -d postgres` or local PGlite works; reproducible container image builds require creating a pinned Node 20 non-root `Dockerfile` under `EM-004`.
- **Go-Live Evidence Required (`CONF-03`):** Green Vitest (`44/44`) + Playwright + migration/backup drill + `CFG-FAIL-*`/`SEC-NEG-*`/`ASM-SNAP-*`/`ASM-RACE-*` pass logs + reproducible container build + measured API load/DLQ tests + security/license audit (`CONF-14`).

---

## 11. Grounded Stack Verification, Multiscript Alignment & Redis ADR (`CONF-09`, `CONF-11`)

### 11.1 Verified Baseline Stack vs `PROPOSAL` Scope (`48394156`)
- **Verified Implemented:** npm workspaces (`type: "module"`), `@edumotion/domain`, `@edumotion/services`, `@edumotion/web` (React `19.3`, Vite `8.3`, Tailwind `v4.3`, KaTeX `0.19`), `@edumotion/mobile` (Expo `58`, RN `0.88`, `expo-secure-store`, `react-native-web`), `@edumotion/api` (LoopBack 4 + Express alt, `58`-table PostgreSQL 16 / PGlite schema, `86`-path OpenAPI contract).
- **Unimplemented (`PROPOSAL`):** Docker API image (`CONF-08`), Redis runtime wiring (`CONF-09`), multiscript/Arabic/regional grading & RTL UI (`CONF-11`), and v2.1 LMS/CBT/Curriculum crosswalk extensions (`CONF-04`).

### 11.2 Technical Grading & AI Specification for Arabic, Regional Scripts & Religious Corpus (`PROPOSAL / OPEN_QUESTION` — `CONF-11`, `VF-05`, `VF-07`)
Normative specification lives in [`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) and [`UX_UI_SPECIFICATION.md §§6, 7, 9`](../design/UX_UI_SPECIFICATION.md#6-arabic-rtl-and-mixed-direction-requirements-proposal--open_question--conf-11-open-008-vf-07):
1. **Raw Preservation & Profiled NFC (`VF-05`):** Preserve exact student/author text in `raw_value`; store normalization profile ID/version separately; separate numeric decimal parsing from text normalization (fix `question-engine.js:L679-682` `fill_blank` `.replace(',', '.')`).
2. **Dual-Mode Arabic Grading:** Per-question `arabicGradingMode: 'strict_harakat' | 'ignore_harakat'`; never globally collapse `أ/إ/آ -> ا`, `ى -> ي`, or `ة -> ه`; validate BiDi controls without stripping legitimate layout isolates/ZWJ/ZWNJ.
3. **Regional Scripts & Anti-Halusinasi AI:** Distinct tokenizers/OFL fonts for Javanese, Sundanese, Balinese, Batak, and Buginese (never assume space-delimited word boundaries); ambiguous AI transliterations route to `in_review`; multi-religion primary quotes must reference institution-approved corpora with `edition`, `language`, `translator`, `citation_ref`, and `rights` metadata, cleanly separating primary text, translation, tafsir/commentary, and teacher notes (`OPEN-001`, `OPEN-008`).

### 11.3 `ADR-TECH-001`: PostgreSQL Transactional Outbox vs Redis / BullMQ (`PROPOSAL / OPEN_QUESTION` — `CONF-09`, `VF-06`)

**Context (`CODE_OBSERVED` at `48394156`):** `docker-compose.yml:L19-28,41,51-52` starts `redis:7-alpine`, injects `REDIS_URL`, and gates `api` startup on Redis health, yet `apps/` and `packages/` contain **`0` Redis dependencies or imports**. Queueing uses PostgreSQL (`outbox_events`, `processed_events`), and rate limiting uses an in-memory `Map` (`rate-limiter.js`).

| Evaluation Dimension | Option A: PostgreSQL Outbox (`FOR UPDATE SKIP LOCKED`) + Postgres/Edge Rate Limit *(Recommended Baseline)* | Option B: Redis 7 + BullMQ + Redis Rate Limiter *(Deferred Until Measured Scale Trigger)* |
|---|---|---|
| **Atomicity & Durability** | **Strongest:** Outbox write commits in the exact same ACID transaction as business state (`completeNode`, `submitSession`, `publishQuestion`) with zero dual-write split. | **Dual-write risk** unless paired with PostgreSQL outbox relay (adds a relay hop; Redis `AOF` still weaker than PostgreSQL WAL for financial/audit state). |
| **Failure Modes & Recovery** | Single backup/restore boundary (`pg_dump` / `backup-restore.js`); lease expiry + `dead_letter` rows survive restarts automatically; no split-brain between DB and queue. | Requires Redis persistence tuning, reconnect backoff, dead-job inspection UI, and outbox-to-BullMQ reconciliation after Redis failover. |
| **Observability** | `/api/v1/ready` already queries `outbox_events`; SQL queries inspect pending/retry/DLQ counts directly alongside `correlation_id`. | Requires separate Redis metrics, BullMQ queue dashboards, and memory-eviction alerting. |
| **Operational Complexity & Cost** | **Zero new runtime infra**; simplifies `docker-compose.yml` (removes unused `redis` service & `depends_on` gate). | Adds Redis HA/Sentinel/cluster ops, memory sizing, and TLS/auth management in staging/production. |
| **Concurrency & Rate-Limit Scaling** | `FOR UPDATE SKIP LOCKED` safely scales multiple API/worker replicas for moderate outbox throughput (`<= ~1k jobs/s`); multi-instance rate limiting can use reverse-proxy/edge limits (Nginx/Cloudflare) or a lightweight unlogged Postgres bucket table. | Superior for high-frequency ephemeral jobs (`> 10k jobs/s`), sub-millisecond distributed rate limiting across many API pods, or real-time WebSocket pub/sub (e.g., live CBT proctor broadcast `OPEN-004`). |

- **Approved Decision (`OWNER_DECISION`, `2026-12-05`, [`CONF-09`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09) `RESOLVED`):** **Option A (PostgreSQL Outbox)** is approved. Use PostgreSQL Outbox (`FOR UPDATE SKIP LOCKED`, lease expiry, backoff, and explicit unknown-handler failure) + Postgres/Edge rate limiting, and remove the unused `redis:7-alpine` service footprint (`VF-06`) during P0 hardening. Revisit **Option B** only if measured outbox throughput, multi-pod in-app rate limiting, or real-time CBT proctoring (`OPEN-004`) later demonstrates PostgreSQL contention.

---

## 12. Security, Assessment & Infrastructure Hardening Rules (v2.1 Overlay)

### 12.1 Authorization Is Object-Scoped, Not Role-Only (`VF-08`, `VF-09`)
Every tenant-scoped or user-owned endpoint (`get`, `list`, `create`, `cancel`, `retry`, `accept`, `reject`, `submit`, `grade`, `export`) must verify tenant context and object ownership/delegation — **never** silently fall back to `'tenant_cendekia'` when `tenantId` is null (`ai-service.js:L122,296`; `question-service.js:L93`).

### 12.2 Assessment Publication Creates Immutable Question References (`VF-10`)
Publish freezes `assessment_question_snapshots` pinning exact `question_version_id` (`governance_status = 'published'`) and SHA-256 content hashes; `startSession` must never query `question_versions ORDER BY version DESC` (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §4`).

### 12.3 Attempt Lifecycle & Answer Persistence (`VF-11`)
Enforce `SELECT ... FOR UPDATE`, committed expiry transitions, `transitionAssessmentSession()` state validation, monotonic `revision` autosave checks (`409 STALE_AUTOSAVE_REVISION`), atomic submit-vs-expiry resolution, and dynamic `release_at` evaluation (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §5`).

### 12.4 Redis Is a Decision, Not an Assumption (`CONF-09` / `VF-06`)
Resolved via `OWNER_DECISION` (`2026-12-05`, [`CONF-09`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09) `RESOLVED`) selecting **Option A (PostgreSQL Outbox)** in [`ADR-TECH-001`](#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) above; unused `redis:7-alpine` removal is queued during P0 hardening.

### 12.5 Production Security Configuration (`CONF-07` / `VF-01`, `VF-02`)
Production boot (`NODE_ENV=production`) must fail closed on missing/weak/default `JWT_SECRET`, enabled `ALLOW_DEMO_PERSONA_LOGIN` or `AUTO_SEED_DEMO`, wildcard/missing `ALLOWED_ORIGINS`, or missing `DATABASE_URL` (`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §2`).
