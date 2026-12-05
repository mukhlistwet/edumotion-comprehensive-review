# Security and Assessment Hardening Plan

**Status:** Specification & verification baseline (`DOC-MIG-06`, pinned to runtime commit `48394156c20c6eee9fa0082a7247515541bf93ce`) — **NOT authorization to modify runtime code**.
**Absorbed Phase 1–4 Sources:** [`AUTH-RBAC-TENANCY-MATRIX.md`](../../migration/archive/phase-1-4/AUTH-RBAC-TENANCY-MATRIX.md) (`14` roles, `32` permissions, non-pay-to-win rule), [`API-CONTRACT-PLAN.md`](../../migration/archive/phase-1-4/API-CONTRACT-PLAN.md) (`ErrorEnvelope`, `Idempotency-Key`, upload/timer codes), and [`QA-ACCEPTANCE-TEST-PLAN.md`](../../migration/archive/phase-1-4/QA-ACCEPTANCE-TEST-PLAN.md) (`§§F–G`).
**Linked Findings:** [`SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md) (`VF-01..11`).

---

## 1. Object-Level Authorization Matrix (`CONF-06` — `14` Canonical Roles / `32` Permissions)

**Source of Truth (`CODE_OBSERVED` at `48394156`):** [`packages/domain/src/enums.js:L137-187`](../../../packages/domain/src/enums.js) (`ROLES`, `PERMISSIONS`), [`packages/domain/src/rbac-engine.js:L3-149`](../../../packages/domain/src/rbac-engine.js) (`DEFAULT_ROLE_PERMISSION_MAP`, `getUserPermissions`, `hasPermission`, `canAccessTenantResource`, `canAccessClassResource`, `canAccessLinkedStudent`), and `apps/api/src/services/authz-helpers.js`.

> [!NOTE]
> **Proposed v2.1 Role Deltas (`PROPOSAL / OPEN_QUESTION` — [`CONF-06`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-06) / [`OPEN-003`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)):**
> All `14` implemented role IDs and `32` permission keys below are preserved unchanged. Proposed v2.1 additions — tenant-scoped `Curriculum Manager` (distinct from global `platform_curriculum_admin`), dedicated `Examiner` alias, and `Proctor / Invigilator` (`SCR-PRO-CBT-001`) — remain `PROPOSAL / OPEN_QUESTION` awaiting Owner sign-off (`OPEN-003`) before any role enum or permission string is added.

### 1.1 Canonical Role-to-Permission & Scope Matrix (`14` Roles)

| Role ID (`ROLES`) | Exact Assigned `PERMISSIONS` (`rbac-engine.js:L3-95`) | Mandatory Resource Scope | Hard Deny (`403` / `422`) |
|---|---|---|---|
| `student` | `student.learn`, `student.assessment` | `self` (`user.id`) + optional `user.tenantId` (`null` for B2C) | All `/studio/*`, `/school/*`, `/admin/*`, `/question-media/presign`, other students' data, tenant exams when `user.tenantId !== asm.tenant_id` (`VF-09`) |
| `parent` | `parent.view_linked_child` | `linkedStudentIds` via `parent_student_links` (`LEG-OPEN-03` max 4 default) | Unlinked `studentId` (`403 FORBIDDEN_STUDENT_LINK`), all student/studio/school/admin endpoints |
| `teacher` | `question.read`, `question.create_draft`, `question.edit_draft`, `ai.generate`, `school.view_dashboard`, `school.manage_subjects`, `school.grade_assessment`, `school.view_reports` | `user.tenantId` + `assignedClassIds` + subject scope | Cross-tenant questions/AI runs/students (`403 FORBIDDEN_TENANT_ACCESS`), `question.review`/`publish`/`archive`, platform ops |
| `homeroom_teacher` | `school.view_dashboard`, `school.manage_classes`, `school.view_reports`, `school.counseling_access` | `user.tenantId` + `assignedClassIds` | Classes outside `assignedClassIds`, custom roles/billing, platform ops |
| `counselor` | `school.view_dashboard`, `school.counseling_access` | `user.tenantId` + `assignedClassIds` (every read/write writes `audit_logs`) | Grade mutation, cross-tenant counseling signals/notes |
| `content_author` | `question.read`, `question.create_draft`, `question.edit_draft`, `ai.generate` | `user.tenantId` (or platform global if platform staff) | `question.review`/`publish`/`archive`, direct edit on `published` (`409 PUBLISHED_QUESTION_IMMUTABLE`), cross-tenant AI runs (`VF-08`) |
| `reviewer` | `question.read`, `question.review` | `user.tenantId` + subject scope | `question.publish`, editing `published` directly, cross-tenant review |
| `publisher` | `question.read`, `question.publish`, `question.archive` | `user.tenantId` (or global bank) | Direct draft content authoring, cross-tenant publish/archive (`VF-08` secondary) |
| `school_academic_admin` | `school.view_dashboard`, `school.manage_students`, `school.manage_staff`, `school.manage_classes`, `school.manage_subjects`, `school.manage_calendar`, `school.view_reports`, `school.manage_roles` | Full `user.tenantId` | Cross-tenant school data, platform billing/audit logs |
| `vice_principal` | `school.view_dashboard`, `school.manage_classes`, `school.manage_subjects`, `school.manage_calendar`, `school.grade_assessment`, `school.view_reports` | Full `user.tenantId` | Cross-tenant school data, custom role creation (`school.manage_roles`), platform ops |
| `principal` | `school.view_dashboard`, `school.view_reports`, `school.counseling_access`, `school.manage_settings` | Full `user.tenantId` | Cross-tenant school data, platform ops |
| `school_owner` | `school.view_dashboard`, `school.manage_students`, `school.manage_staff`, `school.manage_classes`, `school.manage_subjects`, `school.manage_calendar`, `school.grade_assessment`, `school.view_reports`, `school.manage_roles`, `school.manage_settings` | Full `user.tenantId` | Cross-tenant school data, platform console |
| `platform_curriculum_admin` | `question.read`, `question.create_draft`, `question.edit_draft`, `question.review`, `question.publish`, `ai.generate`, `platform.view_overview`, `platform.manage_curricula`, `platform.manage_global_questions`, `platform.manage_journey_templates` | `global_curriculum` (**not** a platform superuser) | `platform.manage_institutions` (`403`), `platform.manage_billing` (`403`), `platform.manage_users` (`403`), `platform.view_audit_logs` (`403`) |
| `platform_super_admin` | All `32` keys in `PERMISSIONS` (`Object.values(PERMISSIONS)`) | Platform global (`allowPlatformCrossTenant: true` where audited) | Cross-tenant status/admin mutation without `auditReason >= 5` chars (`422 AUDIT_REASON_REQUIRED`) |

**Custom School Roles & Entitlement Rule (`AUTH-RBAC-TENANCY-MATRIX.md §2`):**
- `school_custom_roles` (`getUserPermissions` in `rbac-engine.js:L97-106`) only apply when `r.tenantId === user.tenantId` and **must never** grant `platform.*` permissions.
- **Non-Pay-to-Win Entitlement Invariant (`ADR-005`):** Paid tiers (`premium`, `family`, `institution_basic`, `institution_pro`) unlock cosmetic Journey templates (`explore`, `racing`, `galaxy`) or institutional collaboration quotas only — never academic score bonuses, mastery weight adjustments, or exam eligibility overrides.

### 1.2 Resource-Level Policy & Current-vs-Required Guard Matrix (`VF-08`, `VF-09`)

| Resource / Entity | Operations Covered | Current Guard at `48394156` (`CODE_OBSERVED`) | Required Hardened Object-Level Policy (Target Guard) |
|---|---|---|---|
| `ai_generation_runs` | `create`, `list`, `get`, `cancel` | `listRuns` leaks `!r.tenant_id`; `createRun` defaults null tenant to `'tenant_cendekia'`; `getRun` & `cancelRun` check `AI_GENERATE` **only** (`VF-08`). | Fail closed with `403 TENANT_CONTEXT_REQUIRED` if `user.tenantId == null` (unless `platform_curriculum_admin` / `platform_super_admin` global mode). `listRuns` filters strictly `tenant_id = user.tenantId` (plus `requested_by = user.id` unless tenant/platform admin). `getRun`/`cancelRun` verify tenant match + creator or delegated admin (`403 FORBIDDEN_TENANT_ACCESS`). |
| `ai_generation_items` | `list`, `get`, `retry`, `accept`, `reject` | `getItem`, `retryItem`, `acceptItemToDraft`, `rejectItem` check `AI_GENERATE` **only** — zero join/check on parent run's `tenant_id` or `requested_by` (`VF-08`). | Join `ai_generation_runs` on every item verb (`get`, `list`, `retry`, `accept`, `reject`); enforce `run.tenant_id === user.tenantId` (no `'tenant_cendekia'` fallback) and creator/reviewer policy; reject revoked/cross-tenant actors with `403`. |
| `questions` & `question_versions` | `list`, `get`, `createDraft`, `updateDraft`, `submitForReview`, `reviewQuestion`, `publishQuestion`, `createNewVersion`, `archiveQuestion` | `getById`, `updateDraft`, `submitForReview`, `reviewQuestion`, `publishQuestion` call `canAccessTenantResource`; **gap:** `createDraft` (`L93`) falls back to `'tenant_cendekia'`; `createNewVersion` (`L284`) & `archiveQuestion` (`L310`) omit `canAccessTenantResource`. | Remove `'tenant_cendekia'` fallback (global bank creation restricted to `platform_curriculum_admin` / `platform_super_admin`). Enforce `canAccessTenantResource` on `createNewVersion` & `archiveQuestion`. Students never access unpublished `question_versions` via `/questions/:id/hints` or `/activities/gallery/:id/grade` (`VF-09` secondary). |
| `question_media` | `presign` / upload | `uploadQuestionMedia` (`question-service.js:L325`) checks `requireAuthenticatedUser` only (any student can upload). | Require `QUESTION_CREATE_DRAFT` or `QUESTION_EDIT_DRAFT` (or `PLATFORM_MANAGE_GLOBAL_QUESTIONS`), store `tenant_id` on `question_media`, and restrict read/delete to owning tenant or global published question references. |
| `assessments` | `list`, `get`, `publish` *(proposed)* | `listAssessments` (`assessment-service.js:L48`) allows `!user.tenantId` (B2C) to read ALL tenant assessments; no `assessments.status` / schedule / enrollment filter. | Strict tenant scope (`user.tenantId === asm.tenant_id` unless explicit public global assessment); require `status = 'published'`, active schedule window, and participant/class assignment (`assessment_participants` / `school_classes`). |
| `assessment_sessions` & `assessment_responses` | `startSession`, `getSession`, `autosaveResponse`, `submitSession` | `startSession` (`L66-109`) checks `STUDENT_ASSESSMENT` only (zero tenant, enrollment, schedule, or `max_attempts` check — `VF-09`). `getSession`/`autosave`/`submit` filter `user_id = $2`. | `startSession` must verify `asm.tenant_id === user.tenantId` (fail closed on mismatch/null), enrollment/assignment, schedule window, published state, and `attempt_count < max_attempts`. `autosave`/`submit` verify `user_id = user.id` and `tenant_id` consistency. |
| `assessment_results` & `worked_solution_submissions` | `getResult`, `listWorked`, `gradeWorked`, `export` | `getResult` checks `user_id = $2` (`L220`); `school-admin-service.js:L98-145` checks `SCHOOL_GRADE_ASSESSMENT`, `tenant_id`, and `canAccessClassResource`. | Student reads own `assessment_results` only (with `release_at` evaluated dynamically at read time — `VF-11`). Teacher/Vice Principal/School Owner read/grade only within `tenant_id` + `assignedClassIds` (or school-wide admin role). |
| `counseling_signals` & `counseling_notes` | `list`, `addNote` | `school-admin-service.js:L147-224` enforces `SCHOOL_COUNSELING_ACCESS`, `tenant_id`, `canAccessClassResource`, and appends `audit_logs` on read & write. | Preserve existing tenant + class + mandatory `audit_logs` guard; ensure `addNote` also checks `canAccessClassResource(user, sig.class_id)` (currently checks tenant only at `L193`). |
| `parent_student_links` | `getParentLinkedChildren` | `school-admin-service.js:L226-266` checks `PARENT_VIEW_LINKED` and `canAccessLinkedStudent` (`403 FORBIDDEN_STUDENT_LINK`). | Preserve existing verified `parent_student_links` guard (`LEG-OPEN-03` max 4 children default); check link validity on every read/export. |
| `tenants` & `audit_logs` | `updateInstitutionStatus`, `listAuditLogs` | `school-admin-service.js:L333-361,406-420` enforces `PLATFORM_MANAGE_INSTITUTIONS` + `auditReason >= 5` and `PLATFORM_VIEW_AUDIT_LOGS` + DB `BEFORE UPDATE OR DELETE` trigger (`002`). | Preserve `auditReason` & DB append-only trigger; ensure all cross-tenant admin/export/override endpoints emit `audit_logs` with `correlationId`. |
| `outbox_events` | internal enqueue / worker | Enqueued inside `db.transaction` (`outbox-worker.js:L3-22`); worker carries `tenant_id` & `user_id` fields without runtime HTTP exposure. | Background consumer handlers re-validate tenant/user state before executing side effects (e.g., if user/tenant was suspended or revoked after enqueue). |

---

## 2. Production Fail-Closed Startup & Configuration Hardening (`VF-01`, `VF-02`, `CONF-07`)

Target startup validator (`validateProductionRuntimeConfig(env)` executed before HTTP bind in `server.js`, `loopback-app.js`, `express-alt-app.js`, and `createAppContainer`):

| Config Key | Safe Dev Default (`NODE_ENV=development` / `test`) | Required Production Policy (`NODE_ENV=production`) | Startup Gate Failure Condition |
|---|---|---|---|
| `NODE_ENV` | `'development'` / `'test'` | `'production'` | Any unknown/unset `NODE_ENV` in deployed prod container must treat prod guards as active (`fail-closed`). |
| `JWT_SECRET` | Explicit local dev secret in `.env.example` ONLY (remove silent literal fallback from `tokens.js:L4` & `app-container.js:L14` in production mode) | Random secret `>= 32` UTF-8 bytes from Secret Manager | **Abort startup** if missing, `< 32` chars, or matches `'edumotion-local-dev-signing-secret-replace-in-prod'` or `'change-me-in-production-min-32-chars-secret'`. |
| `ALLOW_DEMO_PERSONA_LOGIN` | `true` only when `NODE_ENV !== 'production'` and explicitly `'true'` | Must be `'false'` (or omitted -> resolved `false`, **never** `!== 'false'`) | **Abort startup** if `'true'` when `NODE_ENV === 'production'`; `/auth/demo-personas` & `/auth/demo-login` return `403 DEMO_MODE_DISABLED`. |
| `AUTO_SEED_DEMO` | `true` in local dev/test | Must be `'false'` | **Abort startup** if `'true'` when `NODE_ENV === 'production'`. |
| `ALLOWED_ORIGINS` | Explicit localhost dev origins | Non-empty HTTPS origin allowlist (no `*`, no `localhost`/`127.0.0.1` unless explicit staging override flag) | **Abort startup** if missing, empty, or contains wildcard `*` when `NODE_ENV === 'production'`. |
| `DATABASE_URL` | Optional (falls back to PGlite `./apps/api/data/pglite` or `memory://`) | Explicit `postgres://` / `postgresql://` connection string | **Abort startup** in production if `DATABASE_URL` is missing (prevent accidental ephemeral PGlite in production). |

### Fail-Closed Startup Verification Cases (`CFG-FAIL-01`..`05`)
- **`CFG-FAIL-01`:** Boot `createLoopBackEduMotionApp()` with `NODE_ENV='production'` and `JWT_SECRET=''` -> startup rejects/exits non-zero before listening (`VF-02`).
- **`CFG-FAIL-02`:** Boot with `NODE_ENV='production'` and `JWT_SECRET='edumotion-local-dev-signing-secret-replace-in-prod'` or `'short'` (`< 32` chars) -> startup aborts (`VF-02`).
- **`CFG-FAIL-03`:** Boot with `NODE_ENV='production'` and `ALLOW_DEMO_PERSONA_LOGIN` omitted OR `'true'` -> startup aborts if `'true'`, and if omitted demo endpoints strictly return `403 DEMO_MODE_DISABLED` (`VF-01`).
- **`CFG-FAIL-04`:** Boot with `NODE_ENV='production'` and `AUTO_SEED_DEMO` omitted OR `'true'` -> demo accounts (`edumotion-demo`) are never seeded; `'true'` aborts startup (`VF-01`).
- **`CFG-FAIL-05`:** Boot with `NODE_ENV='production'` and `ALLOWED_ORIGINS='*'` or omitted -> startup aborts fail-closed (`VF-02` secondary).

---

## 3. BOLA / IDOR Negative Authorization Test Specifications (`VF-08`, `VF-09`, [`QA-ACCEPTANCE-TEST-PLAN.md §F`](../../migration/archive/phase-1-4/QA-ACCEPTANCE-TEST-PLAN.md#f-rbac-tenancy-privacy))

Every test below must assert HTTP status, `ErrorEnvelope.error.code`, absence of sensitive fields in body/logs, and **unchanged DB state** after rejection:

| Test ID | Finding / Rule | Actor & Tenant Precondition | Target Endpoint & Request | Expected Status & Error Code | Required DB / Log Assertion |
|---|---|---|---|---|---|
| `SEC-NEG-01` | `VF-08` (`EM-AI-007`) | `usr_teacher_b` (`tenant_pintar`) | `GET /api/v1/ai/question-generation-runs/:runId` & `.../items` (run owned by `usr_author_a` in `tenant_cendekia`) | `403 FORBIDDEN_TENANT_ACCESS` | Zero item prompts/questions returned; request logged with `correlationId`. |
| `SEC-NEG-02` | `VF-08` (`EM-AI-007`) | `usr_teacher_b` (`tenant_pintar`) | `GET /api/v1/ai/question-generation-items/:itemId` (item from `tenant_cendekia` run) | `403 FORBIDDEN_TENANT_ACCESS` | Zero `question_json` leaked. |
| `SEC-NEG-03` | `VF-08` (`EM-AI-007`) | `usr_teacher_b` (`tenant_pintar`) | `POST /api/v1/ai/question-generation-runs/:runId/cancel` & `.../items/:itemId/{accept,reject,retry}` | `403 FORBIDDEN_TENANT_ACCESS` | `ai_generation_runs.status`, `ai_generation_items.status`, and `questions` row counts unchanged. |
| `SEC-NEG-04` | `VF-08` (`EM-AI-007`) | Second `content_author` in same `tenant_cendekia` (not `requested_by`, no delegated reviewer role) | `POST /api/v1/ai/question-generation-runs/:runId/cancel` (run owned by `usr_author_a`) | `403 FORBIDDEN_OBJECT_OWNER` | Same-tenant cross-user mutation blocked unless explicit delegation/admin policy applies. |
| `SEC-NEG-05` | `VF-08` (`EM-SEC-001`) | Synthetic user with `role: 'content_author'` and `tenantId: null` | `POST /api/v1/ai/question-generation-runs` or `POST /api/v1/questions` | `403 TENANT_CONTEXT_REQUIRED` | Never defaults to `'tenant_cendekia'`; 0 rows inserted. |
| `SEC-NEG-06` | `VF-09` (`EM-ASM-003`) | Student in `tenant_pintar` | `POST /api/v1/assessments/:assessmentId/sessions` (exam owned by `tenant_cendekia`) | `403 FORBIDDEN_TENANT_ACCESS` | Zero `assessment_sessions` row inserted. |
| `SEC-NEG-07` | `VF-09` (`EM-ASM-003`) | `usr_student_sd_family` (B2C, `tenantId: null`) | `GET /api/v1/assessments` & `POST /api/v1/assessments/:tenantExamId/sessions` | Tenant exams omitted from list; `POST` -> `403 FORBIDDEN_TENANT_ACCESS` | B2C learner cannot enumerate or launch school-private exams. |
| `SEC-NEG-08` | `VF-09` (`EM-ASM-003`) | Same-tenant student NOT enrolled in target class, OR outside `[startAt, endAt]`, OR `attemptCount >= maxAttempts` | `POST /api/v1/assessments/:assessmentId/sessions` (with fresh `Idempotency-Key`) | `403 FORBIDDEN_ASSESSMENT_ELIGIBILITY` / `409 ASSESSMENT_ATTEMPT_LIMIT_REACHED` / `409 ASSESSMENT_NOT_OPEN` | Zero additional `assessment_sessions` created. |
| `SEC-NEG-09` | `VF-09` (`EM-QB-001`) | Student in active `formal_exam` session | `GET /api/v1/questions/:qId/hints` & `POST /api/v1/activities/gallery/:qId/grade` (for question in active exam or private tenant draft) | `403 FORBIDDEN_ACTIVE_EXAM_HINT` / `403 FORBIDDEN_TENANT_ACCESS` | Zero hints or correctness feedback leaked while exam session is `started`. |
| `SEC-NEG-10` | `VF-08` sec. (`EM-SEC-001`) | `usr_teacher_b` (`tenant_pintar`) or `usr_student_smp_free` (`student`) | `POST /questions/:tenantAId/new-version`, `POST /questions/:tenantAId/archive`, or student calling `POST /question-media/presign` | `403 FORBIDDEN_TENANT_ACCESS` / `403 FORBIDDEN` | `question_versions` and `question_media` unchanged. |
| `SEC-NEG-11` | `CONF-06` (`EM-SEC-001`) | User whose `tenant_id` or `status` is revoked/suspended after JWT issuance (or using revoked refresh token) | `GET /api/v1/school/dashboard` or `POST /api/v1/auth/refresh` | `401 TOKEN_REVOKED_OR_EXPIRED` / `403 TENANT_SUSPENDED` | Revoked refresh chain invalidates active tokens; suspended tenant blocked immediately. |
| `SEC-NEG-12` | `CONF-06` (`EM-SEC-002`) | `usr_platform_curriculum` (`platform_curriculum_admin`) / `usr_platform_super` without `auditReason` | `GET /admin/audit-logs`, `PATCH /admin/institutions/:id/status` (no reason), `POST /school/counseling-signals/:id/notes` (cross-class) | `403 FORBIDDEN` / `422 AUDIT_REASON_REQUIRED` / `403 FORBIDDEN_CLASS_SCOPE` | `tenants.status` and `counseling_notes` unchanged. |

---

## 4. Immutable Publish-Time Assessment Snapshot Specification (`VF-10`, `CONF-12`)

**Required Additive Schema (`003_...sql` — `PROPOSAL`):**
1. Add `assessments.version INTEGER NOT NULL DEFAULT 1`, `assessments.status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft','in_review','approved','scheduled','published','open','closed','grading','graded','results_released','archived'))`, `assessments.start_at TIMESTAMPTZ`, `assessments.end_at TIMESTAMPTZ`, `assessments.max_attempts INTEGER NOT NULL DEFAULT 1`.
2. Create `assessment_question_snapshots`:
   - Columns: `id TEXT PRIMARY KEY`, `assessment_id TEXT NOT NULL REFERENCES assessments(id) ON DELETE CASCADE`, `assessment_version INTEGER NOT NULL`, `sequence INTEGER NOT NULL`, `question_id TEXT NOT NULL REFERENCES questions(id)`, `question_version_id TEXT NOT NULL REFERENCES question_versions(id)`, `question_version INTEGER NOT NULL`, `content_sha256 TEXT NOT NULL`, `points NUMERIC(6,2) NOT NULL`, `scoring_policy_json JSONB NOT NULL`, `delivery_dto_json JSONB NOT NULL`, `authoring_snapshot_json JSONB NOT NULL`, `published_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`, `published_by TEXT NOT NULL REFERENCES users(id)`.
   - Constraints: `UNIQUE (assessment_id, assessment_version, sequence)` and `UNIQUE (assessment_id, assessment_version, question_id)`.
3. **Publish Invariant:** On `POST /assessments/:id/publish`, server verifies every referenced question has an explicit approved/published `question_version_id` (`governance_status = 'published'`, tenant/global readable), computes `content_sha256`, and writes immutable `assessment_question_snapshots` inside one `db.transaction`.
4. **Attempt Start Invariant:** `startSession` reads **exclusively** from `assessment_question_snapshots` for `(assessment_id, published_version)` — **never** `SELECT ... FROM question_versions ORDER BY version DESC LIMIT 1`.
5. **Re-publish / Edit Policy:** Modifying a published assessment's questions requires creating `assessment_version + 1` as `draft`; historical snapshots and existing `assessment_sessions` remain reproducible forever.

### Snapshot Verification Cases (`ASM-SNAP-01`..`04`)
- **`ASM-SNAP-01` (Post-Publish Draft Isolation):** Publish assessment referencing `Q1 v1` (`published`); create `Q1 v2` (`draft`) via `POST /questions/:id/new-version`; student calls `startSession` -> session delivers `Q1 v1` matching `assessment_question_snapshots`, **never** `v2`.
- **`ASM-SNAP-02` (Cohort Consistency):** Student A starts exam, then author creates/publishes `Q1 v2`, then Student B starts same published assessment version -> Student A and Student B both receive identical `Q1 v1` snapshots and scoring rules.
- **`ASM-SNAP-03` (Unapproved Question Publish Block):** Attempt to publish an assessment referencing a `draft`, `in_review`, or `archived` question version -> rejected `422 UNPUBLISHED_QUESTION_FORBIDDEN`.
- **`ASM-SNAP-04` (Snapshot Immutability):** Attempt to mutate `assessment_question_snapshots` of an already-published assessment version -> rejected `409 ASSESSMENT_SNAPSHOT_IMMUTABLE` (or DB guard).

---

## 5. Monotonic Autosave Revision & Atomic Submit-vs-Expiry Race Specification (`VF-11`, `CONF-12`)

**Required Additive Schema & Server Controls (`003_...sql` — `PROPOSAL`):**
1. Extend `assessment_responses`: add `revision INTEGER NOT NULL DEFAULT 1`, `client_tab_id TEXT`, `server_received_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
2. Extend `assessment_sessions`: add `active_tab_token TEXT`, `conflict_count INTEGER NOT NULL DEFAULT 0` (for multi-tab detection/audit).
3. **Row-Locking & Expiry Persistence:** Both `autosaveResponse` and `submitSession` acquire `SELECT * FROM assessment_sessions WHERE id = $1 AND user_id = $2 FOR UPDATE`. If `row.status === 'started'` and `isSessionExpired(...)` is true, commit the transition `started -> expired` via `transitionAssessmentSession()` in an independent committed transaction (or commit-before-error) so the `expired` state is **never** rolled back.
4. **Snapshot Membership Validation:** `autosaveResponse` verifies `questionSnapshotId` exists inside `session.snapshots_json` (`422 INVALID_SNAPSHOT_ID` if forged).
5. **Monotonic Revision Upsert:** Autosave requires `clientRevision` (integer `>= 1`). Execute:
   ```sql
   INSERT INTO assessment_responses (session_id, question_snapshot_id, response_json, bookmarked, revision, client_tab_id, saved_at, server_received_at)
   VALUES ($1, $2, $3::jsonb, $4, $5, $6, NOW(), NOW())
   ON CONFLICT (session_id, question_snapshot_id) DO UPDATE
   SET response_json = EXCLUDED.response_json,
       bookmarked = EXCLUDED.bookmarked,
       revision = EXCLUDED.revision,
       client_tab_id = EXCLUDED.client_tab_id,
       saved_at = NOW(),
       server_received_at = NOW()
   WHERE assessment_responses.revision < EXCLUDED.revision
   RETURNING revision, saved_at;
   ```
   If `0` rows return when `revision <= existing.revision`, return `409 STALE_AUTOSAVE_REVISION` with `{ currentRevision, serverSavedAt }`; **never** silently overwrite a newer answer. (Offline replay queues sequentially in ascending `clientRevision` and flags `409` conflicts for explicit learner/proctor resolution without data loss.)
6. **Atomic Submit & State Machine Enforcement:** `submitSession` checks `row.status`:
   - If already `submitted`/`grading`/`graded` -> idempotent replay returns canonical result (no duplicate outbox events).
   - If `expired` / `cancelled` / `invalidated` -> reject `409 SESSION_NOT_SUBMITTABLE` (or apply explicit grace-window policy ONLY if Owner approves one under `OPEN-004`).
   - Otherwise validate `assertTransition('assessmentSession', row.status, 'submitted')`, grade against immutable `snapshots_json`, persist `assessment_results`, and enqueue `ASSESSMENT_SUBMITTED` / `ASSESSMENT_GRADED` once.
7. **Dynamic Result Release (`VF-11` secondary):** `getResult` must compute `isReleased = !release_at || Date.now() >= new Date(release_at).getTime()` dynamically on read (projecting `items` & `explanation` cleanly), rather than returning permanently suppressed `result_json` frozen at submit time.
8. **Idempotency Serialization:** `withTransactionIdempotency` acquires `pg_advisory_xact_lock(hashtext(scopeKey || ':' || idempotencyKey))` (or `INSERT ... ON CONFLICT DO NOTHING RETURNING` placeholder lock) before running `fn(tx)`.

### Concurrency & Race Verification Cases (`ASM-RACE-01`..`06`)
- **`ASM-RACE-01` (Stale Autosave Rejection):** Persist `revision: 3` (`"B"`), then send out-of-order `revision: 2` (`"A"`) -> returns `409 STALE_AUTOSAVE_REVISION`; DB retains `"B"` at `revision: 3`.
- **`ASM-RACE-02` (Submit-vs-Expiry Race):** Send concurrent `POST /submit` and timer-expiry `PUT /responses/...` at `expires_at` boundary -> resolves atomically to **one** terminal state (`graded`/`grading` OR `expired`), never both; `expired` state persists in DB after `409 SESSION_EXPIRED`.
- **`ASM-RACE-03` (Terminal State Guard):** Call `POST /submit` on an `expired`, `cancelled`, or `invalidated` session -> rejected `409 SESSION_NOT_SUBMITTABLE`; `assessment_results` has `0` rows.
- **`ASM-RACE-04` (Parallel Duplicate Submit):** Fire two simultaneous `POST /submit` requests with identical `Idempotency-Key` -> both return identical canonical result; DB writes `1` `assessment_results` row and `1` `ASSESSMENT_SUBMITTED` outbox event.
- **`ASM-RACE-05` (Forged Snapshot ID):** Call `PUT /responses/snap_nonexistent` -> rejected `422 INVALID_SNAPSHOT_ID`; `0` rows written to `assessment_responses`.
- **`ASM-RACE-06` (Delayed `release_at` Unlock):** Submit before `release_at` (`resultsReleased: false`, `explanation` stripped); advance clock past `release_at` and call `GET /result` -> returns `resultsReleased: true` with explanations unlocked.

---

## 6. AI Pipeline Hardening, Outbox/Worker Concurrency & Non-Functional Hardening (`VF-04`, `VF-06`)

### 6.1 AI Pipeline Hardening (`AI-HARD-01`..`03` — `VF-04`)
- **`AI-HARD-01` (Authentic Retry Verification):** `retryItem` re-runs generation + `verifyGeneratedItemDeterministic()` and fails if item still violates schema/math/XSS/taxonomy (`passed: true` cannot be hardcoded).
- **`AI-HARD-02` (Brief Fidelity & Provider Abstraction):** Remove silent `Math.min(quantity, 4)` truncation and `questionTypes[0]` collapse; wire explicit provider interface (`OPEN-007`) cleanly separated from deterministic test mocks.
- **`AI-HARD-03` (Tenant Monthly Budget Rollup):** Atomically verify and increment `tenants.ai_spent_usd` against `tenants.ai_monthly_budget_usd` (`402 AI_COST_CAP_EXCEEDED` on overflow).

### 6.2 Outbox Worker & Rate Limiter Hardening (`OPS-OUTBOX-01`..`03` — `VF-06`)
- **`OPS-OUTBOX-01` (Atomic Multi-Worker Claim):** Claim batch inside transaction with `FOR UPDATE SKIP LOCKED`, set `status = 'processing'` + `lease_expires_at`, and prevent concurrent double delivery across two worker loops.
- **`OPS-OUTBOX-02` (Fail Visibly on Unknown Event Handler):** Remove `|| (async () => {})` silent ack in `outbox-worker.js:L48`; missing handler increments `attempts`, logs structured error, and transitions to `retry_scheduled` -> `dead_letter` with `last_error = 'UNKNOWN_EVENT_HANDLER'`.
- **`OPS-OUTBOX-03` (Exponential Backoff & Shared Limiter Gate):** Persist `next_retry_at` on `outbox_events` and resolve [`ADR-TECH-001`](../architecture/TECHNICAL_DESIGN_BASELINE.md#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) (`CONF-09`) before horizontal scaling of `rate-limiter.js`.

### 6.3 Non-Functional & Release Gates ([`QA-ACCEPTANCE-TEST-PLAN.md §G`](../../migration/archive/phase-1-4/QA-ACCEPTANCE-TEST-PLAN.md#g-non-functional-tests))
- **Load & Backpressure (`EM-003`, `EM-012f`):** API load benchmarks for activity delivery, autosave burst (`PUT /responses/:snapshotId`), and leaderboard reads; outbox queue backpressure, worker crash mid-lease recovery, and DLQ inspection tests.
- **Reproducible Build & Backup/Restore (`EM-004`):** Add pinned Node 20 non-root `Dockerfile` (`VF-03`), verify `docker compose build` + `/health` + `/ready`, and execute PostgreSQL `pg_dump` / `backup-restore.js` checksum restore drill.
- **Security Scanning & Accessibility:** `npm audit` / dependency license scan (`CONF-14`), secret scanning, media upload binary checks, KaTeX/simulation browser/device checks, and `320px–1920px` + `390x844` accessibility audits (`EM-020`).

---

## 7. Verification Evidence Format

For every hardening test (`CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*`, `OPS-OUTBOX-*`, `I18N-NORM-*`), implementation and security-audit sessions must record:

```yaml
test_id: "SEC-NEG-01"
finding_id: "VF-08"
commit_sha: "<40-char SHA>"
preconditions: []
actor_and_tenant: "<userId / role / tenantId (redacted token)>"
request_or_command: "<exact HTTP request or Vitest/Playwright command>"
expected_state: "<HTTP status + error.code + DB invariant>"
actual_state: "<observed output>"
db_assertions: []
log_excerpt_redacted: "<correlationId + redacted log line>"
exit_code: 0
```
