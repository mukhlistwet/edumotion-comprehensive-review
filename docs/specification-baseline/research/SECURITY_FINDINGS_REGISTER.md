# EduMotion Security and Correctness Findings Register

**Audit Baseline Commit SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)
**Audited At (`DOC-MIG-06`):** `2026-12-05` on branch `docs/edumotion-v2.1-migration` (`0` diffs in `apps/`, `packages/`, `contracts/`, `tests/`, `docker-compose.yml`, `package.json` vs `48394156`)
**Status:** Source-path & configuration audit complete (`VF-01..11` pinned to `48394156`). **No live exploit or production-boot reproduction tests were executed during `DOC-MIG-06` (documentation-only wave)**, so findings are recorded strictly as `RISK_PATH_CONFIRMED` or `CODE_OBSERVED` (with partial `TEST_VERIFIED` baseline coverage noted where existing automated tests apply). None are marked `REPRODUCED` or `REMEDIATED`.

---

## 1. Status Vocabulary

- `REPORTED`: inherited from v2 review; not yet revalidated in current HEAD.
- `CODE_OBSERVED`: exact pattern confirmed at a pinned commit/path.
- `RISK_PATH_CONFIRMED`: reachable call path or deployment config makes the pattern relevant.
- `REPRODUCED`: automated/manual test demonstrates the failure *(not assigned without executed reproduction command & log)*.
- `REFUTED`: call-path analysis and tests show it does not apply under documented conditions.
- `PARTIAL`: applies only to certain routes/configurations/roles.
- `UNKNOWN`: insufficient evidence.
- `REMEDIATED`: fix merged and regression evidence passes.
- `ACCEPTED_RISK`: owner/security reviewer explicitly accepts documented residual risk.

---

## 2. Findings Summary (`VF-01`..`VF-11`)

| ID | Concern from v2 Review | Status (`48394156`) | Severity / Priority | Confidence | Primary Pinned Files & Lines | Linked Conflict & Hardening Spec |
|---|---|---|---|---|---|---|
| [`VF-01`](#vf-01--demo-persona-login-and-demo-seeding-opt-out-defaults) | Demo persona login & auto-seed default to enabled unless explicitly set to `'false'`. | `RISK_PATH_CONFIRMED` | `CRITICAL` (`P0`) | `HIGH` | `apps/api/src/services/auth-service.js:L8-13,34-43,82-100`; `app-container.js:L15`; `loopback-app.js:L26-27,33-35`; `server.js:L7-12`; `express-alt-app.js:L15-16`; `docker-compose.yml:L37,44-45` | [`CONF-07`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-07) · [`EM-002` / `CFG-FAIL-03..04`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#2-production-fail-closed-startup--configuration-hardening-vf-01-vf-02-conf-07) |
| [`VF-02`](#vf-02--jwt-signing-secret-hardcoded-fallback--cors-default-fallback) | `JWT_SECRET` falls back to a hardcoded public dev string (and `ALLOWED_ORIGINS` falls back to localhost origins). | `RISK_PATH_CONFIRMED` | `CRITICAL` (`P0`) | `HIGH` | `apps/api/src/security/tokens.js:L4,14-62`; `app-container.js:L14`; `loopback-app.js:L25,39`; `express-alt-app.js:L14,25`; `http/middlewares.js:L7-25`; `docker-compose.yml:L42` | [`CONF-07`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-07) · [`EM-002` / `CFG-FAIL-01..02,05`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#2-production-fail-closed-startup--configuration-hardening-vf-01-vf-02-conf-07) |
| [`VF-03`](#vf-03--missing-root-dockerfile-referenced-by-docker-composeyml) | `docker-compose.yml` references `build: context: .` for `api`, but no `Dockerfile` exists in repo. | `CODE_OBSERVED` | `HIGH` (`P1`) | `HIGH` | `docker-compose.yml:L30-35`; `README.md:L363`; `docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md:L33-38` | [`CONF-08`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-08) · [`EM-004`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#6-ai-pipeline-hardening-outboxworker-concurrency--non-functional-hardening-vf-04-vf-06) |
| [`VF-04`](#vf-04--ai-generation-mock-outputs-silent-truncation-missing-budget-rollup--fake-retry) | AI generation uses hardcoded mock items, silently caps `qty <= 4`, collapses `'mixed'`/`questionTypes`, never updates `tenants.ai_spent_usd`, and fakes `retryItem` pass. | `RISK_PATH_CONFIRMED` | `HIGH` (`P1`) | `HIGH` | `apps/api/src/services/ai-service.js:L107-204,296,352-366`; `packages/domain/src/ai-pipeline.js:L28`; `001_canonical_schema.sql:L12-13` | [`CONF-12`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12) · [`EM-014b` / `AI-HARD-01..03`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#6-ai-pipeline-hardening-outboxworker-concurrency--non-functional-hardening-vf-04-vf-06) |
| [`VF-05`](#vf-05--text-normalization-comma-replacement-and-missing-unicode-profiles) | `fill_blank`, `numeric`, `simulation`, `short_text`, and `worked_solution` lack NFC/script profiles and apply `.replace(',', '.')` to free text. | `CODE_OBSERVED` | `MEDIUM` (`P1` if Arabic/regional in scope) | `HIGH` | `packages/domain/src/question-engine.js:L657,666-686,738,745-755` *(positive math parser at `L15-223`)* | [`CONF-11`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11) · [`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`](../architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md) (`I18N-NORM-01..05`) |
| [`VF-06`](#vf-06--unused-redis-7-service-in-memory-rate-limiter--non-atomic-outbox-worker) | `redis:7-alpine` is unused in runtime (`0` imports/deps); `rate-limiter.js` is process-local `Map`; `outbox-worker.js` is non-atomic and silently acks unknown events. | `CODE_OBSERVED` | `MEDIUM` (`P1` multi-worker / `P2` Redis ADR) | `HIGH` | `docker-compose.yml:L19-28,41,51-52`; `apps/api/package.json:L12-20`; `security/rate-limiter.js:L10`; `services/outbox-worker.js:L29-31,48-68`; `server.js:L1-32` | [`CONF-09`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09) · [`ADR-TECH-001`](../architecture/TECHNICAL_DESIGN_BASELINE.md#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) & [`OPS-OUTBOX-01..03`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#6-ai-pipeline-hardening-outboxworker-concurrency--non-functional-hardening-vf-04-vf-06) |
| [`VF-07`](#vf-07--missing-rtl-bidi-self-hosted-ofl-fonts-and-regional-script-input-coverage) | UI has `0` `dir="rtl"`, `0` `<bdi>`, `0` bundled Arabic/regional OFL fonts, `0` virtual Arabic keyboard/transliterator, and `0` RTL screenshots. | `CODE_OBSERVED` | `HIGH` (`P1` if Arabic/regional in scope) | `HIGH` | `apps/web/index.html`; `apps/web/src/**`; `apps/mobile/src/**`; `tests/artifacts/**` (`DOC-MIG-05`) | [`CONF-11`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11) · [`UX_UI_SPECIFICATION.md §§6,7,9`](../design/UX_UI_SPECIFICATION.md#6-arabic-rtl-and-mixed-direction-requirements-proposal--open_question--conf-11-open-008-vf-07) |
| [`VF-08`](#vf-08--ai-runitem-operations-and-secondary-question-endpoints-lack-tenantobject-ownership-checks) | AI run/item endpoints check `AI_GENERATE` role permission only (no `tenant_id` or `requested_by` check); secondary gaps in `question-service.js`. | `RISK_PATH_CONFIRMED` | `CRITICAL` (`P0`) | `HIGH` | `apps/api/src/services/ai-service.js:L52-95,122,263-366`; `api-v1-router.js:L151-159`; `question-service.js:L93,284-345` | [`CONF-06`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-06), [`CONF-12`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12) · [`SEC-NEG-01..05,10`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#3-bola--idor-negative-authorization-test-specifications-vf-08-vf-09-qa-acceptance-test-planmd-f) |
| [`VF-09`](#vf-09--assessment-startlist-missing-tenant-enrollment-schedule-and-attempt-limit-guards) | `startSession` checks `STUDENT_ASSESSMENT` permission only; `listAssessments` exposes tenant exams to B2C (`null` tenant); secondary hint/gallery leak. | `RISK_PATH_CONFIRMED` | `CRITICAL` (`P0`) | `HIGH` | `apps/api/src/services/assessment-service.js:L44-109`; `api-v1-router.js:L162-168`; `learning-service.js:L126-140,306-323` | [`CONF-06`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-06), [`CONF-12`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12) · [`SEC-NEG-06..09`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#3-bola--idor-negative-authorization-test-specifications-vf-08-vf-09-qa-acceptance-test-planmd-f) |
| [`VF-10`](#vf-10--assessment-session-start-resolves-latest-question-version-including-drafts-instead-of-publish-time-snapshot) | `assessments` stores bare `question_ids` (no publish snapshot table) and `startSession` queries `ORDER BY version DESC LIMIT 1` without `governance_status = 'published'`. | `RISK_PATH_CONFIRMED` | `HIGH` (`P0`/`P1`) | `HIGH` | `001_canonical_schema.sql:L481-495`; `assessment-service.js:L85-93`; `question-service.js:L284-308` *(session freeze at `assessment-engine.js:L41-54`)* | [`CONF-12`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12) · [`ASM-SNAP-01..04`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#4-immutable-publish-time-assessment-snapshot-specification-vf-10-conf-12) |
| [`VF-11`](#vf-11--autosave-stale-write-expiry-rollback-and-submit-state-guard-gaps) | `autosaveResponse` lacks `revision` & `FOR UPDATE`; expiry update rolls back on throw; `submitSession` skips state machine & expiry checks; `getResult` freezes `resultsReleased`. | `RISK_PATH_CONFIRMED` | `HIGH` (`P0`/`P1`) | `HIGH` | `001_canonical_schema.sql:L512-519`; `assessment-service.js:L125-225`; `authz-helpers.js:L48-68`; `assessment-engine.js:L111-117` | [`CONF-12`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12) · [`ASM-RACE-01..06`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#5-monotonic-autosave-revision--atomic-submit-vs-expiry-race-specification-vf-11-conf-12) |

---

## 3. Detailed Pinned Evidence Records (`VF-01`..`VF-11`)

### `VF-01` — Demo Persona Login and Demo Seeding Opt-Out Defaults

```yaml
id: VF-01
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: CRITICAL
confidence: HIGH
preconditions:
  - "ALLOW_DEMO_PERSONA_LOGIN environment variable is omitted or set to any value other than exact string 'false'"
  - "AUTO_SEED_DEMO environment variable is omitted or set to any value other than exact string 'false' (on server.js / loopback-app.js / express-alt-app.js)"
  - "NODE_ENV=production does not abort startup or override opt-out defaults"
source_evidence:
  - path: "apps/api/src/services/auth-service.js"
    symbol: "createAuthService / listPersonas / loginAsPersona"
    lines: "L8-13, L34-43, L82-100"
  - path: "apps/api/src/services/app-container.js"
    symbol: "createAppContainer"
    lines: "L12-17"
  - path: "apps/api/src/loopback-app.js"
    symbol: "createLoopBackEduMotionApp"
    lines: "L20-35"
  - path: "apps/api/src/server.js"
    symbol: "entrypoint startup"
    lines: "L7-12"
  - path: "apps/api/src/express-alt-app.js"
    symbol: "createExpressAltApp"
    lines: "L9-25"
  - path: "apps/api/src/http/api-v1-router.js"
    symbol: "GET /auth/demo-personas, POST /auth/demo-login"
    lines: "L37, L40"
  - path: "apps/api/src/http/middlewares.js"
    symbol: "authParser publicAuthPaths"
    lines: "L82-85"
  - path: "docker-compose.yml"
    symbol: "services.api.environment"
    lines: "L37, L44-45"
call_path:
  - "apps/api/src/server.js:L7 -> createLoopBackEduMotionApp({ autoSeedDemo: process.env.AUTO_SEED_DEMO !== 'false' })"
  - "apps/api/src/loopback-app.js:L26 -> allowDemoPersonaLogin = process.env.ALLOW_DEMO_PERSONA_LOGIN !== 'false'"
  - "POST /api/v1/auth/demo-login (publicAuthPaths bypasses Bearer check) -> auth-service.js:L82 loginAsPersona({ userId: 'usr_platform_super' }) -> issues HS256 JWT + refresh token without password"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (partial TEST_VERIFIED only in tests/backend/security-outbox-and-domain.test.js:L15,36-42 where allowDemoPersonaLogin: false is explicitly injected; default NODE_ENV=production boot with omitted env vars has no startup test)"
  expected: "When NODE_ENV === 'production', startup aborts fail-closed unless ALLOW_DEMO_PERSONA_LOGIN === 'false' and AUTO_SEED_DEMO === 'false'; demo endpoints return 403 and demo accounts are never seeded."
  actual: "CODE_OBSERVED opt-out check (!== 'false') leaves demo persona listing, passwordless super-admin demo login, and demo seed enabled whenever env vars are unset or misconfigured."
  exit_code: null
impact: "Unauthenticated caller can enumerate all 17 seeded personas (including usr_platform_super) via GET /api/v1/auth/demo-personas and mint valid tokens via POST /api/v1/auth/demo-login if a production deployment omits ALLOW_DEMO_PERSONA_LOGIN=false."
mitigation: "Implement fail-closed startup configuration validation in app-container.js / server.js / loopback-app.js: require explicit ALLOW_DEMO_PERSONA_LOGIN=false and AUTO_SEED_DEMO=false when NODE_ENV=production, and default allowDemoPersonaLogin and autoSeedDemo to true ONLY when NODE_ENV === 'development' || NODE_ENV === 'test' and explicit opt-in is present."
regression_test_ids:
  - "CFG-FAIL-03"
  - "CFG-FAIL-04"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-02` — JWT Signing Secret Hardcoded Fallback & CORS Default Fallback

```yaml
id: VF-02
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: CRITICAL
confidence: HIGH
preconditions:
  - "JWT_SECRET env var is unset/empty, or retains dev placeholder from .env.example / docker-compose.yml"
  - "Secondary: ALLOWED_ORIGINS env var is unset/empty"
source_evidence:
  - path: "apps/api/src/security/tokens.js"
    symbol: "DEFAULT_SECRET / createAccessToken / verifyAccessToken"
    lines: "L4, L14-62"
  - path: "apps/api/src/services/app-container.js"
    symbol: "createAppContainer"
    lines: "L14"
  - path: "apps/api/src/loopback-app.js"
    symbol: "createLoopBackEduMotionApp"
    lines: "L25, L39"
  - path: "apps/api/src/express-alt-app.js"
    symbol: "createExpressAltApp"
    lines: "L14, L25"
  - path: "apps/api/src/http/middlewares.js"
    symbol: "resolveAllowedOrigins / DEFAULT_ALLOWED_ORIGINS"
    lines: "L7-25"
  - path: "docker-compose.yml"
    symbol: "services.api.environment.JWT_SECRET"
    lines: "L42"
  - path: ".env.example"
    symbol: "JWT_SECRET"
    lines: "L8"
call_path:
  - "apps/api/src/server.js:L7 -> createLoopBackEduMotionApp() -> jwtSecret = process.env.JWT_SECRET (undefined if unset)"
  - "apps/api/src/services/app-container.js:L14 -> falls back to 'edumotion-local-dev-signing-secret-replace-in-prod'"
  - "apps/api/src/security/tokens.js:L4,14-62 -> signs and verifies HS256 tokens using public repository string without startup abort or minimum entropy check"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (no automated production-boot secret validation test exists in tests/)"
  expected: "Production startup aborts fail-closed when JWT_SECRET is missing, < 32 bytes, or matches known development strings, and when ALLOWED_ORIGINS is missing, wildcard '*', or localhost-only."
  actual: "CODE_OBSERVED fallback assigns public string 'edumotion-local-dev-signing-secret-replace-in-prod' and localhost CORS list with zero startup validation."
  exit_code: null
impact: "Anyone with repository access can forge HS256 Bearer tokens for any role/tenant (including platform_super_admin) if JWT_SECRET is omitted or left at the default dev value in a deployed environment."
mitigation: "Add a shared validateProductionRuntimeConfig() startup gate rejecting missing/short (<32 chars)/default JWT_SECRET and insecure ALLOWED_ORIGINS when NODE_ENV === 'production'; remove hardcoded secret literals from tokens.js and app-container.js outside explicit test helpers."
regression_test_ids:
  - "CFG-FAIL-01"
  - "CFG-FAIL-02"
  - "CFG-FAIL-05"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-03` — Missing Root `Dockerfile` Referenced by `docker-compose.yml`

```yaml
id: VF-03
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: CODE_OBSERVED
severity: HIGH
confidence: HIGH
preconditions:
  - "Operator runs `docker compose up --build` or `docker compose build api` from repository root"
source_evidence:
  - path: "docker-compose.yml"
    symbol: "services.api.build"
    lines: "L30-35"
  - path: "README.md"
    symbol: "Mode 3 — Step 4 (parenthetical Dockerfile note)"
    lines: "L363"
  - path: "docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md"
    symbol: "Section 2.A"
    lines: "L33-38"
call_path:
  - "docker-compose.yml:L30-32 -> services.api.build.context: . (no dockerfile property, defaults to ./Dockerfile)"
  - "Repository file scan at 48394156 -> 0 *Dockerfile* files anywhere in repository"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (file absence verified via repository tree scan: dockerfiles: [] at 48394156)"
  expected: "Either a verified root Dockerfile (Node 20 non-root multi-stage build) exists for reproducible API container builds, or compose/runbook documents only supported deployment paths."
  actual: "CODE_OBSERVED: docker-compose.yml defines `build: context: .` for service `api` while zero Dockerfiles exist in the repository."
  exit_code: null
impact: "Full-stack `docker compose build` / `docker compose up` release path fails out of the box; only `docker compose up -d postgres` + host `npm run dev:api` is currently runnable."
mitigation: "Document the missing Dockerfile accurately in TECHNICAL_DESIGN_BASELINE.md, README.md, and DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md (done in DOC-MIG-06), then create a pinned Node 20 non-root Dockerfile + `.dockerignore` and container build/health check under task EM-004."
regression_test_ids:
  - "EM-004 container build verification"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-04` — AI Generation Mock Outputs, Silent Truncation, Missing Budget Rollup & Fake Retry

```yaml
id: VF-04
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: HIGH
confidence: HIGH
preconditions:
  - "Any user with PERMISSIONS.AI_GENERATE calls POST /api/v1/ai/question-generation-runs or POST /api/v1/ai/question-generation-items/:itemId/retry"
source_evidence:
  - path: "apps/api/src/services/ai-service.js"
    symbol: "createRun / retryItem / acceptItemToDraft"
    lines: "L107-204, L296, L342-366"
  - path: "packages/domain/src/ai-pipeline.js"
    symbol: "validateGenerationBrief / verifyGeneratedItemDeterministic"
    lines: "L27-30, L59-148"
  - path: "apps/api/migrations/001_canonical_schema.sql"
    symbol: "tenants.ai_monthly_budget_usd / tenants.ai_spent_usd"
    lines: "L12-13"
call_path:
  - "POST /api/v1/ai/question-generation-runs -> ai-service.js:L107 estimates cost from brief.quantity * 0.06"
  - "ai-service.js:L119-120 -> qty = Math.min(Number(brief.quantity || 2), 4) silently truncates requests up to 50 items down to 4; qType collapses array to brief.questionTypes[0] and maps 'mixed' -> 'single_choice'"
  - "ai-service.js:L125-170,195-200 -> generates hardcoded algebra template with fixed tokensUsed: 640, costUsd: 0.06, modelId: 'edu-math-reasoner-v1' (no external/live LLM adapter)"
  - "ai-service.js:L216-258 -> never increments tenants.ai_spent_usd or checks cumulative monthly tenant spend"
  - "POST /api/v1/ai/question-generation-items/:itemId/retry -> ai-service.js:L359-365 overwrites validation_report_json = { passed: true, qualityScore: 90, findings: [] } and status = 'needs_review' without re-running verifyGeneratedItemDeterministic()"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (baseline domain verifier tested in tests/unit/qa-acceptance-domain.test.js AIQ-002..010; service-level truncation, monthly rollup, and retry bypass are not covered)"
  expected: "Requested quantity/question types are honored or rejected explicitly; provider calls go through an audited adapter when configured; tenants.ai_spent_usd enforces monthly caps; retryItem re-runs generation + verifyGeneratedItemDeterministic()."
  actual: "CODE_OBSERVED: createRun silently returns <= 4 hardcoded single_choice items while billing estimate uses brief.quantity; retryItem fabricates a passing validation report (`passed: true`) on previously failed items (including malformed JSON / XSS / wrong math if status !== 'failed' or attemptCount < maxRetries)."
  exit_code: null
impact: "Product correctness defect (quietly ignores requested quantity > 4 and non-first/mixed question types, fabricates AI cost/model telemetry, fails to enforce monthly tenant AI budgets) and safety bypass on retryItem (promotes an unverified or null-payload item to `needs_review` with `passed: true`)."
mitigation: "Remove hardcoded mock generation from production provider path behind an explicit provider abstraction (`OPEN-007`), remove silent `Math.min(..., 4)` truncation, update/enforce `tenants.ai_spent_usd <= ai_monthly_budget_usd` inside transaction, and require `retryItem` to re-run `verifyGeneratedItemDeterministic()` before setting `needs_review`."
regression_test_ids:
  - "AI-HARD-01"
  - "AI-HARD-02"
  - "AI-HARD-03"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-05` — Text Normalization Comma Replacement and Missing Unicode Profiles

```yaml
id: VF-05
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: CODE_OBSERVED
severity: MEDIUM
confidence: HIGH
preconditions:
  - "Question type is fill_blank, short_text, numeric, simulation, or worked_solution"
  - "Escalates to HIGH if Arabic, regional scripts, or comma-containing text answers are placed in release scope (OPEN-008)"
source_evidence:
  - path: "packages/domain/src/question-engine.js"
    symbol: "gradeQuestionResponse"
    lines: "L652-687, L735-755"
  - path: "packages/domain/src/question-engine.js"
    symbol: "evaluateMathExpression / areMathExpressionsEquivalent (positive safe recursive parser)"
    lines: "L15-223"
call_path:
  - "learning-service.js:L159 / assessment-service.js:L69 -> gradeQuestionResponse(question, response)"
  - "question-engine.js:L679-682 (fill_blank) -> String(actualMap[b.id] ?? '').trim().replace(',', '.').toLowerCase() mutates arbitrary text commas into periods"
  - "question-engine.js:L657 (numeric) & L738 (simulation) -> single .replace(',', '.') without thousands-separator handling"
  - "question-engine.js:L667-670 (short_text) & L746-754 (worked_solution) -> no .normalize('NFC'), no raw_value preservation metadata, no arabicGradingMode ('strict_harakat' | 'ignore_harakat'), no script-aware tokenizer"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (no multiscript or comma-in-text grading corpus exists in tests/)"
  expected: "Raw student responses remain immutable; numeric parsing is isolated from free-text normalization; versioned NFC + script/harakat grading profiles (strict_harakat vs ignore_harakat) govern Arabic and regional-script matching."
  actual: "CODE_OBSERVED: fill_blank blindly replaces the first ',' with '.' on free-text answers and omits NFC/diacritic/script profile handling across all text question types. Positive baseline: evaluateMathExpression (L15-223) safely avoids eval()/new Function()."
  exit_code: null
impact: "Corrupts free-text `fill_blank` answers containing commas (e.g., lists, Arabic comma `،` / decimal formatting nuances, multi-digit separators) and cannot safely preserve or differentiate Arabic harakat (`strict_harakat` vs `ignore_harakat`) or Unicode NFC/NFD equivalents."
mitigation: "Separate numeric parsing from text normalization per MULTISCRIPT_TEXT_AND_GRADING_POLICY.md, introduce versioned normalization profiles + `raw_value` storage, and add `arabicGradingMode` and corpus tests (`I18N-NORM-01..05`) under `EM-005b` / `EM-016`."
regression_test_ids:
  - "I18N-NORM-01"
  - "I18N-NORM-02"
  - "I18N-NORM-03"
  - "I18N-NORM-04"
  - "I18N-NORM-05"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-06` — Unused Redis 7 Service, In-Memory Rate Limiter & Non-Atomic Outbox Worker

```yaml
id: VF-06
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: CODE_OBSERVED
severity: MEDIUM
confidence: HIGH
preconditions:
  - "Deployment relies on docker-compose.yml Redis service, or scales API/outbox workers beyond 1 process"
source_evidence:
  - path: "docker-compose.yml"
    symbol: "services.redis / services.api.environment.REDIS_URL / depends_on.redis"
    lines: "L19-28, L41, L51-52"
  - path: "apps/api/package.json"
    symbol: "dependencies"
    lines: "L12-20"
  - path: "apps/api/src/security/rate-limiter.js"
    symbol: "createRateLimiter (in-memory Map buckets)"
    lines: "L1-43"
  - path: "apps/api/src/services/outbox-worker.js"
    symbol: "processPendingOutboxEvents"
    lines: "L24-74"
  - path: "apps/api/src/server.js"
    symbol: "runtime startup (no outbox polling worker scheduled)"
    lines: "L1-32"
call_path:
  - "Scan of apps/** and packages/** at 48394156 -> 0 occurrences of 'redis' or 'bullmq'; apps/api/package.json lists zero Redis client packages"
  - "apps/api/src/security/rate-limiter.js:L10 -> const buckets = new Map() is per-process memory without TTL pruning"
  - "apps/api/src/services/outbox-worker.js:L29-31 -> SELECT * FROM outbox_events WHERE status IN ('pending', 'retry_scheduled') ORDER BY occurred_at ASC LIMIT 100 (no FOR UPDATE SKIP LOCKED or lease)"
  - "apps/api/src/services/outbox-worker.js:L48 -> const handler = handlers[evt.event_name] || (async () => {}) silently marks unknown events 'processed'"
  - "apps/api/src/server.js:L1-32 -> never starts a background outbox worker loop; outbox_events remain 'pending' unless processPendingOutboxEvents() is invoked explicitly"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (single-process rollback/DLQ tested in tests/backend/security-outbox-and-domain.test.js:L162-212; multi-worker race and unknown-handler behavior are not tested)"
  expected: "Either an accepted ADR selects PostgreSQL-only vs Redis/BullMQ; worker claims rows atomically (`FOR UPDATE SKIP LOCKED`), fails visibly on unknown event handlers, uses backoff (`next_retry_at`), and rate limiting documents single-node limits or uses shared backing store."
  actual: "CODE_OBSERVED: Redis container is provisioned and required healthy in docker-compose.yml despite zero runtime usage; outbox worker uses non-atomic SELECT, silently drops unknown event names as 'processed', has no retry delay, and is not scheduled in server.js."
  exit_code: null
impact: "Unnecessary Redis operational footprint/health-gate in Docker Compose; rate limits reset per process/instance and grow Map keys unbounded; concurrent outbox workers can double-execute handlers before `processed_events` insert; unknown event names silently vanish."
mitigation: "Resolve CONF-09 via ADR-TECH-001 (preferring PostgreSQL `FOR UPDATE SKIP LOCKED` + lease + backoff + explicit unknown-handler failure unless multi-instance workload requires Redis/BullMQ), schedule bounded worker loop outside HTTP request path, and document single-node `rate-limiter.js` limits or move to shared store."
regression_test_ids:
  - "OPS-OUTBOX-01"
  - "OPS-OUTBOX-02"
  - "OPS-OUTBOX-03"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-07` — Missing RTL, BiDi, Self-Hosted OFL Fonts and Regional Script Input Coverage

```yaml
id: VF-07
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: CODE_OBSERVED
severity: HIGH
confidence: HIGH
preconditions:
  - "Arabic RTL, mixed Arabic/Latin/math, or Nusantara regional scripts (Javanese, Sundanese, Balinese, Batak, Buginese) are included in target release scope (OPEN-008)"
source_evidence:
  - path: "apps/web/index.html"
    symbol: "document root & Google Fonts link (Nunito / Nunito Sans only)"
    lines: "DOC-MIG-05 UX_UI_SPECIFICATION.md §§6, 7, 9"
  - path: "docs/specification-baseline/design/UX_UI_SPECIFICATION.md"
    symbol: "Sections 6, 7, 9 (0 dir='rtl', 0 <bdi>, 0 OFL Arabic/regional fonts)"
    lines: "L122-165"
  - path: "docs/specification-baseline/design/SCREEN_COVERAGE_REGISTER.md"
    symbol: "SCR-STU-RTL-001 (PROPOSED / NOT_IMPLEMENTED) & 21 LTR PNGs"
    lines: "§1.7, §2"
call_path:
  - "DOC-MIG-05 code & artifact inspection at 48394156 -> 0 occurrences of dir=\"rtl\" or <bdi> across apps/web/src/** and apps/mobile/src/**; 0 self-hosted OFL Arabic or Nusantara fonts; 0 virtual Arabic keyboard or script transliterator; 0 RTL/multiscript PNGs or PDF export pipelines."
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (verified via DOC-MIG-05 static code & artifact inspection; no RTL/script Playwright tests exist)"
  expected: "Arabic RTL isolation (`dir`, `<bdi>`), self-hosted OFL fonts with verified license records, virtual Arabic/regional input fallbacks, and breakpoint + PDF export tests pass before enabling multiscript UI."
  actual: "CODE_OBSERVED: Entire UI at 48394156 is LTR Bahasa Indonesia (`Nunito` / `Nunito Sans`) with zero RTL/BiDi/regional-script rendering, input, or export support."
  exit_code: null
impact: "Arabic/mixed-direction stems, math formulas inside RTL context, and regional scripts cannot be rendered, typed, or exported reliably without tofu glyphs, mirrored math operators, or BiDi scrambling."
mitigation: "Keep `SCR-STU-RTL-001` and multiscript UI gated behind Owner decision (`CONF-11` / `OPEN-008`); implement OFL self-hosted font bundle + `THIRD_PARTY_NOTICES` (`CONF-14`), `<bdi>`/`dir` isolation, and corpus visual tests under `EM-016` / `EM-017` / `EM-020`."
regression_test_ids:
  - "SCR-STU-RTL-001 visual & BiDi suite (EM-016 / EM-020)"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-08` — AI Run/Item Operations and Secondary Question Endpoints Lack Tenant/Object Ownership Checks

```yaml
id: VF-08
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: CRITICAL
confidence: HIGH
preconditions:
  - "Authenticated user in Tenant B holds PERMISSIONS.AI_GENERATE (e.g. teacher, content_author) and knows or guesses a runId or itemId belonging to Tenant A"
  - "Secondary: user holds QUESTION_CREATE_DRAFT / QUESTION_ARCHIVE (question-service.js) or any authenticated user uploads media"
source_evidence:
  - path: "apps/api/src/services/ai-service.js"
    symbol: "listRuns / getRun / listRunItems / getItem / createRun / cancelRun / acceptItemToDraft / rejectItem / retryItem"
    lines: "L52-95, L122, L263-366"
  - path: "apps/api/src/http/api-v1-router.js"
    symbol: "AI Question Generator routes (/ai/question-generation-*)"
    lines: "L151-159"
  - path: "apps/api/src/services/question-service.js"
    symbol: "createDraft (tenant fallback) / createNewVersion / archiveQuestion / uploadQuestionMedia"
    lines: "L93, L284-345"
call_path:
  - "GET /api/v1/ai/question-generation-runs/:runId -> api-v1-router.js:L153 -> ai-service.js:L66 getRun() checks ONLY requirePermission(repos, ctx, PERMISSIONS.AI_GENERATE) with zero tenant_id or requested_by check"
  - "GET /api/v1/ai/question-generation-runs/:runId/items -> L73 calls this.getRun() (same missing check)"
  - "GET /api/v1/ai/question-generation-items/:itemId -> L78 queries ai_generation_items by id with zero join/check against ai_generation_runs.tenant_id or requested_by"
  - "POST .../runs/:runId/cancel (L263), .../items/:itemId/accept (L278), .../reject (L324), .../retry (L342) -> all check only requirePermission(..., AI_GENERATE), allowing cross-tenant read, cancel, reject, retry, and cross-tenant draft cloning (acceptItemToDraft copies Tenant A's AI item into Tenant B's Question Bank via L296)"
  - "ai-service.js:L56 (listRuns) -> `!r.tenant_id` leaks null-tenant runs to every tenant user; L122 & L296 fall back `user.tenantId || 'tenant_cendekia'` when a B2C/global actor has null tenantId"
  - "Secondary in question-service.js: createNewVersion (L284-308) and archiveQuestion (L310-323) omit canAccessTenantResource(); createDraft (L93) falls back to 'tenant_cendekia'; uploadQuestionMedia (L325-345) checks requireAuthenticatedUser() only (no author/teacher permission check)"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (tests/backend/security-outbox-and-domain.test.js:L133-137 tests cross-tenant GET /questions/:id only; zero negative tests exist for /ai/question-generation-*, createNewVersion, archiveQuestion, or uploadQuestionMedia)"
  expected: "Every AI run/item read and mutation enforces tenant isolation (`run.tenantId === user.tenantId` unless `platform_super_admin` with audited scope) and creator/reviewer policy, failing closed with 403 when tenant context is missing; question-service endpoints uniformly enforce tenant & role checks."
  actual: "RISK_PATH_CONFIRMED: HTTP router exposes direct ID routes to ai-service.js methods that perform zero tenant or owner filtering on single-resource reads or state-changing mutations; null tenantId silently defaults to `'tenant_cendekia'`."
  exit_code: null
impact: "Full cross-tenant BOLA/IDOR on AI generation runs and generated items: any teacher or content author in Tenant B can read Tenant A's prompts/draft items, cancel Tenant A's runs, reject/retry Tenant A's items, or accept them into Tenant B's bank. Secondary cross-tenant `createNewVersion` / `archiveQuestion` mutations and unprivileged `uploadQuestionMedia` calls are also reachable."
mitigation: "Extract shared `assertAiRunAccess(user, run, { requireOwnerOrAdmin })` helper validating `tenant_id` (fail closed if null unless global platform role) and `requested_by` ownership across all 7 single-run/item methods; remove `'tenant_cendekia'` fallback in ai-service.js and question-service.js; add `canAccessTenantResource()` to `createNewVersion` and `archiveQuestion` and `requirePermission(QUESTION_CREATE_DRAFT | QUESTION_EDIT_DRAFT)` to `uploadQuestionMedia`."
regression_test_ids:
  - "SEC-NEG-01"
  - "SEC-NEG-02"
  - "SEC-NEG-03"
  - "SEC-NEG-04"
  - "SEC-NEG-05"
  - "SEC-NEG-10"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-09` — Assessment Start/List Missing Tenant, Enrollment, Schedule and Attempt-Limit Guards

```yaml
id: VF-09
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: CRITICAL
confidence: HIGH
preconditions:
  - "Any authenticated student (including B2C student with tenantId = null or Student from Tenant B) calls GET /api/v1/assessments or POST /api/v1/assessments/:assessmentId/sessions"
source_evidence:
  - path: "apps/api/src/services/assessment-service.js"
    symbol: "listAssessments / startSession / getSession / autosaveResponse / submitSession / getResult"
    lines: "L44-109 (vulnerable), L113, L132, L164, L220 (session owner-scoped)"
  - path: "apps/api/src/http/api-v1-router.js"
    symbol: "GET /assessments, POST /assessments/:assessmentId/sessions"
    lines: "L162-168"
  - path: "apps/api/src/services/learning-service.js"
    symbol: "getQuestionHint / gradeGalleryPreview (secondary leakage path)"
    lines: "L126-140, L306-323"
  - path: "apps/api/src/http/api-v1-router.js"
    symbol: "GET /questions/:questionId/hints, POST /activities/gallery/:questionId/grade"
    lines: "L106, L119"
call_path:
  - "POST /api/v1/assessments/:assessmentId/sessions -> api-v1-router.js:L164 -> assessment-service.js:L66 startSession()"
  - "L67 checks ONLY requirePermission(repos, ctx, PERMISSIONS.STUDENT_ASSESSMENT)"
  - "L80 queries SELECT * FROM assessments WHERE id = $1 with ZERO check on asm.tenant_id vs user.tenantId, ZERO enrollment/class assignment check, ZERO schedule window check, ZERO publish status check, and ZERO max_attempts limit (L74 only checks status IN ('created', 'started'), so submitting/expiring lets the student start unlimited new attempts with a fresh Idempotency-Key)"
  - "GET /api/v1/assessments -> L48 filters `!a.tenant_id || !user.tenantId || a.tenant_id === user.tenantId`, leaking ALL tenant-private assessments to B2C students (`user.tenantId === null`)"
  - "Secondary: learning-service.js:L126 (getQuestionHint) & L306 (gradeGalleryPreview) query `question_versions` by `questionId` with zero tenant check, zero published-only check, and zero active-exam suppression"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (tests/unit/qa-acceptance-domain.test.js ASM-001..008 and tests/integration/fe-be-full-matrix.test.js only test happy-path same-tenant student start)"
  expected: "listAssessments and startSession enforce strict tenant matching (B2C users cannot read/start tenant exams), participant/class enrollment eligibility, schedule window, published state, and attempt count limits; getQuestionHint and gradeGalleryPreview reject unpublished/private-tenant/active-exam questions."
  actual: "RISK_PATH_CONFIRMED: Any student in any tenant (or B2C) can enumerate or start any tenant's assessment by ID, bypass attempt limits after submit/expiry, and query hints/gallery grading on arbitrary questionIds. Positive note: getSession, autosaveResponse, submitSession, and getResult DO filter `WHERE id = $1 AND user_id = $2`."
  exit_code: null
impact: "Cross-tenant assessment BOLA/IDOR, unauthorized exam access by non-enrolled/B2C users, unlimited exam retakes, and potential answer/hint leakage during active formal exams via `/questions/:id/hints` or `/activities/gallery/:id/grade`."
mitigation: "Enforce fail-closed tenant isolation (`asm.tenant_id === user.tenantId`, denying null-tenant B2C access to tenant exams), explicit participant/class eligibility, schedule start/end window, publish status, and `max_attempts` enforcement in `assessment-service.js`; restrict `getQuestionHint` and `gradeGalleryPreview` to published/accessible practice items outside active exam sessions."
regression_test_ids:
  - "SEC-NEG-06"
  - "SEC-NEG-07"
  - "SEC-NEG-08"
  - "SEC-NEG-09"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-10` — Assessment Session Start Resolves Latest Question Version (Including Drafts) Instead of Publish-Time Snapshot

```yaml
id: VF-10
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: HIGH
confidence: HIGH
preconditions:
  - "A question included in assessments.question_ids has a newer draft/in_review/validation_failed/archived version in question_versions created before a student calls startSession"
source_evidence:
  - path: "apps/api/migrations/001_canonical_schema.sql"
    symbol: "assessments table (no assessment_question_snapshots table or question_version_id column)"
    lines: "L481-495"
  - path: "apps/api/src/services/assessment-service.js"
    symbol: "startSession"
    lines: "L85-93"
  - path: "apps/api/src/services/question-service.js"
    symbol: "createNewVersion"
    lines: "L284-308"
  - path: "packages/domain/src/assessment-engine.js"
    symbol: "buildImmutableExamSnapshots (freezes snapshot ONLY at attempt start)"
    lines: "L41-54"
call_path:
  - "question-service.js:L284 createNewVersion() -> inserts v2 into question_versions with governance_status = 'draft'"
  - "assessment-service.js:L85-92 startSession() -> loops asm.question_ids and executes `SELECT payload_json FROM question_versions WHERE question_id = $1 ORDER BY version DESC LIMIT 1`"
  - "No WHERE governance_status = 'published' filter and no publish-time assessment_question_snapshots table exist (note: legacy docs/CANONICAL-DATA-MODEL.md and docs/ERD.md documented assessment_question_snapshots, which was never implemented in 001_canonical_schema.sql)"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (ASM-001 in tests/unit/qa-acceptance-domain.test.js only checks that an already-started session preserves its snapshots_json)"
  expected: "Publishing an assessment freezes immutable `assessment_question_snapshots` pinning approved/published `question_version_id`s; subsequent `v+1` draft edits never enter active or newly started attempts of that published assessment."
  actual: "RISK_PATH_CONFIRMED: Once an author creates a `v2` `draft` via POST /questions/:id/new-version, the next student calling startSession receives the unreviewed `v2` draft instead of the `v1` version seen by earlier students in the same exam cohort."
  exit_code: null
impact: "Breaks exam fairness across students in the same assessment, leaks unreviewed/draft question versions into formal exams, and prevents deterministic historical reproduction of exam definitions."
mitigation: "Add `assessment_question_snapshots` table (`003_...sql`) populated and frozen at assessment publish time referencing exact `question_version_id` (`governance_status = 'published'`), and update `startSession` to read exclusively from `assessment_question_snapshots`."
regression_test_ids:
  - "ASM-SNAP-01"
  - "ASM-SNAP-02"
  - "ASM-SNAP-03"
  - "ASM-SNAP-04"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

### `VF-11` — Autosave Stale-Write, Expiry Rollback and Submit State-Guard Gaps

```yaml
id: VF-11
repository: https://github.com/mukhlistwet/edumotion-comprehensive-review
branch: docs/edumotion-v2.1-migration
commit_sha: "48394156c20c6eee9fa0082a7247515541bf93ce"
checked_at: "2026-12-05"
status: RISK_PATH_CONFIRMED
severity: HIGH
confidence: HIGH
preconditions:
  - "Concurrent autosave/multi-tab requests, submit-vs-expiry race, out-of-order network delivery, or post-release_at result fetch"
source_evidence:
  - path: "apps/api/migrations/001_canonical_schema.sql"
    symbol: "assessment_responses (lacks revision/version column)"
    lines: "L512-519"
  - path: "apps/api/src/services/assessment-service.js"
    symbol: "autosaveResponse / submitSession / getResult"
    lines: "L125-225"
  - path: "apps/api/src/services/authz-helpers.js"
    symbol: "withTransactionIdempotency"
    lines: "L48-68"
  - path: "packages/domain/src/assessment-engine.js"
    symbol: "transitionAssessmentSession / gradeAssessmentSession"
    lines: "L56-117"
call_path:
  - "autosaveResponse (L125-155): executes inside withTransactionIdempotency() -> db.transaction() WITHOUT `SELECT ... FOR UPDATE`"
  - "L140-143: when expired, runs `UPDATE assessment_sessions SET status = 'expired'` and immediately throws HttpApiError('SESSION_EXPIRED'), causing db.transaction() to ROLLBACK the 'expired' update"
  - "L145-150: executes unconditional `ON CONFLICT (session_id, question_snapshot_id) DO UPDATE`, allowing older/out-of-order autosaves or stale browser tabs to silently overwrite newer answers; never validates that `questionSnapshotId` belongs to `session.snapshots_json`"
  - "submitSession (L157-216): uses no `FOR UPDATE` row lock, never checks `row.status` (except `if (row.result_json)`), never checks `isSessionExpired()`, and never calls `transitionAssessmentSession()` / `assertTransition()`, permitting submission of `expired`, `cancelled`, or `invalidated` sessions"
  - "withTransactionIdempotency (authz-helpers.js:L48-68): performs `SELECT` before `fn(tx)` and `INSERT ... ON CONFLICT DO NOTHING` without locking `(scope_key, idempotency_key)`, allowing parallel first-time requests to both execute `fn(tx)`"
  - "Secondary in getResult (assessment-service.js:L218-225): returns static `result_json` persisted at submit time, so `resultsReleased: false` never unlocks when `release_at` passes"
reproduction:
  command: "NOT_RUN_IN_DOC_MIG_06 (ASM-003/004/005 in tests/unit/qa-acceptance-domain.test.js test sequential idempotency and helper functions only; concurrent submit-vs-expiry, stale-revision overwrite, and expiry-rollback races have no tests)"
  expected: "Autosave enforces monotonic revision + row locking; expired sessions persist `expired` outside the rejected transaction; `submitSession` locks session row, validates legal state transitions, and atomically resolves submit-vs-expiry to one terminal state; `getResult` evaluates `release_at` dynamically."
  actual: "RISK_PATH_CONFIRMED across all four paths (stale-write overwrite, rolled-back expiry update, unguarded submit on expired/invalidated sessions, and static `result_json` freeze)."
  exit_code: null
impact: "Students can silently lose newer answers to out-of-order autosaves/multi-tab races, submit already-expired/invalidated sessions, race concurrent `submit` calls into duplicate outbox events, or stay permanently locked out of explanations after `release_at` passes."
mitigation: "Add `revision` + `server_received_at` columns on `assessment_responses`, acquire `SELECT ... FOR UPDATE` on `assessment_sessions` in autosave/submit, commit expiry in an independent transition, validate `questionSnapshotId` membership, enforce `assertTransition('assessmentSession', ...)` and conditional revision upsert (`WHERE revision < EXCLUDED.revision`), and compute `release_at` visibility at read time in `getResult`."
regression_test_ids:
  - "ASM-RACE-01"
  - "ASM-RACE-02"
  - "ASM-RACE-03"
  - "ASM-RACE-04"
  - "ASM-RACE-05"
  - "ASM-RACE-06"
reviewer: "DOC-MIG-06 Security Audit"
reviewed_at: "2026-12-05"
```

---

## 4. Interpretation Safeguards (Retained)

- A `requirePermission()` call without visible ownership logic is a review signal, not standalone proof; every `RISK_PATH_CONFIRMED` finding above includes the full HTTP router -> service -> SQL query call path verified at commit `48394156c20c6eee9fa0082a7247515541bf93ce`.
- None of `VF-01..11` are marked `REPRODUCED` or `REMEDIATED` in `DOC-MIG-06` because this migration wave is documentation-only; live negative/concurrency reproduction and fixes belong to implementation tasks `EM-000b..e`, `EM-001..005`, `EM-011..015` (see [`ROADMAP_AND_TASK_REGISTRY.md`](../implementation/ROADMAP_AND_TASK_REGISTRY.md) and [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md)).
