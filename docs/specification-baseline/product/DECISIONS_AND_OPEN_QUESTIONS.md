# Product Decisions and Open Questions

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Rule:** Keep all historical Owner decisions intact and never hide unresolved product decisions in silent code defaults. Unanswered v2.1 scope/policy questions remain fail-closed as `OPEN_QUESTION` / `PROPOSAL`.

---

## 1. Preserved Legacy Approved Architecture Decisions (`ADR-001`..`ADR-010`)

Imported verbatim in meaning from [`../../migration/archive/phase-1-4/ARCHITECTURE-DECISIONS.md`](../../migration/archive/phase-1-4/ARCHITECTURE-DECISIONS.md) *(archived)* (`OWNER_DECISION`, accepted during Phase 1–4; Owner re-confirmation for v2.1 target expansion tracked under [`CONF-05`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-05)):

| ID | Decision Summary | Evidence / Code Grounding (`48394156`) | Status (`CONF-05`) |
|---|---|---|---|
| `ADR-001` | **One canonical learning progression model:** `Learning Path -> Chapter -> Journey Node -> Activity`. Retire separate Achievement Path & Adventure Map progression engines; Level `0–10` is presentation rank only. | [`journey-engine.js`](../../../packages/domain/src/journey-engine.js), [`001_canonical_schema.sql`](../../../apps/api/migrations/001_canonical_schema.sql) | `OWNER_DECISION` (`Accepted` Phase 1–4; re-confirm for v2.1 under `CONF-04`/`05`) |
| `ADR-002` | **Journey templates are presentation adapters:** `adventure`, `board`, `explore`, `skill`, `racing`, and `galaxy` render one canonical `JourneyViewModel`. | [`JourneyRenderers.jsx`](../../../apps/web/src/features/journey/renderers/JourneyRenderers.jsx), [`contracts/journey-view-v1.schema.json`](../../../contracts/journey-view-v1.schema.json) | `OWNER_DECISION` (`Accepted` Phase 1–4) |
| `ADR-003` | **Chapter template snapshot is immutable:** `templateId`, `templateVersion`, `selectionMode`, `selectionReason`, and `layoutConfig` snapshot at chapter start; mid-chapter selection sets `pendingTemplateId` for next chapter. | [`journey-service.js:L78-100`](../../../apps/api/src/services/journey-service.js#L78-L100), `JRN-001..005`, `JRN-010` | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-004` | **Random selection occurs once at chapter creation:** Server-side, compatibility-filtered, excludes prior template when alternatives exist; refresh never rerolls. | [`journey-engine.js:L204`](../../../packages/domain/src/journey-engine.js#L204), `JRN-006..008` | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-005` | **Hybrid template unlock is not pay-to-win:** Base templates unlocked by default; special templates via achievement or premium entitlement affecting presentation only — never grades, mastery, XP fairness, or exam eligibility. | [`journey-engine.js:L124`](../../../packages/domain/src/journey-engine.js#L124), [`AUTH-RBAC-TENANCY-MATRIX.md §2`](../../migration/archive/phase-1-4/AUTH-RBAC-TENANCY-MATRIX.md#2-kebijakan-entitlement-non-pay-to-win) | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-006` | **One canonical Question Authoring Schema:** Manual Builder and AI Generator emit `edumotion-question-v1`; `essay` is normalized as legacy alias to `worked_solution` (`responseMode: 'rich_text'`). | [`contracts/question-authoring-v1.schema.json`](../../../contracts/question-authoring-v1.schema.json), [`question-engine.js:L225-237`](../../../packages/domain/src/question-engine.js#L225-L237) | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-007` | **Student delivery DTO is an allowlisted projection:** Never expose `answerSpec`, `scoring`, `provenance`, `governance`, reviewer notes, prompts, or unreleased explanations to students. | [`contracts/question-student-delivery-v1.schema.json`](../../../contracts/question-student-delivery-v1.schema.json), [`question-engine.js:L495`](../../../packages/domain/src/question-engine.js#L495) | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-008` | **Mastery, journey progress, XP, and player rank are separate:** Mastery is competency evidence; journey progress is chapter/node state; XP is append-only ledger; player rank is gamification. None substitutes for another. | [`mastery-engine.js`](../../../packages/domain/src/mastery-engine.js), [`gamification-engine.js`](../../../packages/domain/src/gamification-engine.js), `PRG-002..005` | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |
| `ADR-009` | **Server is authoritative for all consequential state:** Backend validates assessment, timer, mastery, unlock, XP, entitlement, chapter creation, and node completion. | [`apps/api/src/services/`](../../../apps/api/src/services/app-container.js) | `OWNER_DECISION` (`Accepted` Phase 1–4; formal exam race checks tracked in `CONF-12`) |
| `ADR-010` | **Production web frontend styling uses Tailwind CSS:** React + Vite + JavaScript/JSX + Tailwind + `@edumotion/design-tokens`; custom CSS restricted to nontrivial SVG/effects. *(FE-first & backend-agnostic adapter rule also enforced.)* | [`architecture-boundaries.test.js`](../../../tests/unit/architecture-boundaries.test.js) | `OWNER_DECISION` (`Accepted` Phase 1–4; `TEST_VERIFIED`) |

---

## 2. Preserved Legacy Active Technical Assumptions (`ASM-DEC-01`..`ASM-DEC-10`)

Imported from [`../../migration/archive/phase-1-4/assumptions-and-open-decisions.md`](../../migration/archive/phase-1-4/assumptions-and-open-decisions.md) *(archived)* (`OWNER_DECISION` / Phase 1–4 active assumptions):

| ID | Topic | Decision / Assumption | Operational & Verification Caveat (`DOC-MIG-04`) | Status |
|---|---|---|---|---|
| `ASM-DEC-01` | Workspace Package Manager | **npm workspaces** (`npm` instead of `pnpm`) due to Windows host tooling; layer boundaries remain identical and portable. | `CODE_OBSERVED` in [`package.json`](../../../package.json) | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-02` | Mobile Verification Target | `apps/mobile` uses React Native + Expo (`StyleSheet`, `SafeAreaView`, `SecureStore` abstraction); local test/preview runs via `react-native-web` + Vitest (`390x844`). | **Caveat:** Native `.apk`/`.ipa` hardware builds on physical Android/iOS devices remain `NOT_VERIFIED`. | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-03` | Mastery & Spaced Repetition Formula | Mastery (`0–100`) weights correctness, difficulty, hint penalty (`0.82`), anti-farming (`distinctQuestionCount`), and recency; intervals `[1, 3, 7, 14, 30]` days. | `TEST_VERIFIED` in [`mastery-engine.js`](../../../packages/domain/src/mastery-engine.js) & `PRG-002..007` | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-04` | Adaptive Journey Scoring Weights | Suitability score weights `recommendedLevels` (+40), `subjects` (+20), activity context (+15), accessibility (+10) + `priorityWeight`; fallback `adventure`. | `CODE_OBSERVED` in [`journey-engine.js:L173`](../../../packages/domain/src/journey-engine.js#L173) | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-05` | Child-Safe Leaderboard Masking | Accounts with `isMinor === true` mask display names as `Penjelajah #XXXX` on leaderboard except for self. | `TEST_VERIFIED` in [`gamification-engine.js:L97`](../../../packages/domain/src/gamification-engine.js#L97) | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-06` | Safe Formula Parser & 2D Simulator | Recursive algebraic expression parser with zero `eval()`/`new Function()` in `@edumotion/domain` + deterministic 2D physics simulator. | `TEST_VERIFIED` in [`question-engine.js:L15-223`](../../../packages/domain/src/question-engine.js#L15-L223) | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-07` | Deterministic Mock Store | In-memory mock store with Reset Demo control and zero `localStorage` reliance in production adapters. | `TEST_VERIFIED` in `architecture-boundaries.test.js` | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-08` | Backend Host Portability | Default LoopBack 4 (`@loopback/rest`, `@loopback/core`) in ESM mounting `/api/v1`, paired with plain Express alternative (`express-alt-app.js`) proving zero FE coupling. | `TEST_VERIFIED` in `openapi-and-portability.test.js` | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-09` | Dual-Driver PostgreSQL Persistence | `pool.js` supports `pg` (`DATABASE_URL`) for PostgreSQL 16 and `@electric-sql/pglite` (WASM PostgreSQL) for local Windows DDL/triggers/CI tests. | **Caveat:** Local Windows Vitest runs use PGlite; staging/production `pg` server migration & backup drill still required. | `OWNER_DECISION` (`Active`) |
| `ASM-DEC-10` | Conservative Phase 2–4 Defaults | Applied conservative defaults for legacy `OPEN-01..05` (`LEG-OPEN-01..05` below) to freeze Phase 2–4 schemas cleanly. | Re-confirmation requested under `CONF-05` | `OWNER_DECISION` (`Applied Phase 2–4`) |

---

## 3. Historical Phase 1–4 Owner Gate Approvals & Readiness Reconciliation (`CONF-03` `OPEN_QUESTION`)

- **Preserved Historical Approvals (`OWNER_DECISION`, `SOURCE_OBSERVED`):**
  - On `2026-11-24`, the Product Owner explicitly approved continuing Phase 2 through Phase 4 (`"oke lanjut phase 2 sampai phase4 selesai"`, [`../../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md`](../../migration/archive/phase-1-4/PHASE-2-APPROVAL-PACKAGE.md) *(archived)*) with Phase 1–4 Gate sign-offs recorded in [`../../migration/archive/phase-1-4/phase-gates.md`](../../migration/archive/phase-1-4/phase-gates.md) *(archived)* and [`../../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`](../../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) *(archived)*.
- **v2.1 Readiness Conflict (`CONF-03` — `OPEN_QUESTION` Requiring Owner Confirmation):**
  - Historical Phase 1–4 docs marked the existing codebase `RELEASE READY`, while v2.1 flags target specification expansion and unresolved security/hardening items (`VF-01..11`, `CONF-07..12`) as `NOT_AUTHORIZED` / `NO-GO`.
  - **Fail-Closed Harmonized Position (`DOC-MIG-04`–`DOC-MIG-09`):** Historical Phase 1–4 approvals are preserved for the Phase 1–4 baseline (`48394156c20c6eee9fa0082a7247515541bf93ce`, `44/44` Vitest passing `2026-12-01`), while **v2.1 target feature implementation remains `NOT_AUTHORIZED`** (`READY_FOR_OWNER_REVIEW`, `DOC-MIG-09` independent review complete; awaiting explicit Owner sign-off on `CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, and `OPEN-001..012`, with technical remediation of `CONF-07`, `CONF-08`, and `CONF-12` queued).

---

## 4. Legacy Provisional Decisions — Collision-Free IDs (`LEG-OPEN-01`..`LEG-OPEN-05`, `CONF-05`)

Legacy `OPEN-01`..`OPEN-05` from [`../../migration/archive/phase-1-4/assumptions-and-open-decisions.md §2`](../../migration/archive/phase-1-4/assumptions-and-open-decisions.md#2-resolusi-keputusan-terbuka-open-01-sd-open-05) *(archived)* are renamed **`LEG-OPEN-01`..`LEG-OPEN-05`** to eliminate ID collision with v2.1 `OPEN-001`..`OPEN-012` and retain status **`PROVISIONAL_APPLIED_PHASE_2_4`** pending explicit Owner confirmation or override (`CONF-05`):

| ID (Legacy Alias) | Decision Summary (Applied in Phase 2–4 Code) | Current Code Evidence (`48394156`) | Owner Confirmation Needed (`CONF-05`) |
|---|---|---|---|
| `LEG-OPEN-01` *(was `OPEN-01`)* | **Replay XP Policy:** First completion of an incomplete node awards 100% `rewardPreview.xp`; replaying a `completed` node awards `0 XP` (idempotent anti-farming). Server-configurable cooldown percentage reserved. | [`journey-service.js`](../../../apps/api/src/services/journey-service.js), `JRN-012` | Confirm `0 XP` replay permanent rule vs configurable cooldown percentage. |
| `LEG-OPEN-02` *(was `OPEN-02`)* | **Exam Result & Explanation Release Policy:** Assessments follow `release_at` (`immediate` if `release_at <= NOW()`, otherwise withheld `resultsReleased: false` until `release_at`, e.g., UTS Physics). | [`assessment-service.js`](../../../apps/api/src/services/assessment-service.js), `ASM-006` | Confirm alignment with v2.1 `EM-ASM-006` manual-grading & release-hold workflow. |
| `LEG-OPEN-03` *(was `OPEN-03`)* | **AI Cost Cap & Family Plan Limit:** Default AI run `budgetCapUsd = $1.00` enforced in `aiGeneratorService`; `family` plan capped at max `4` linked children via `parent_student_links`. | [`ai-service.js:L108`](../../../apps/api/src/services/ai-service.js#L108), [`tenants`](../../../apps/api/migrations/001_canonical_schema.sql) | Confirm `$1.00` run cap, monthly tenant AI budgets, and 4-child family cap. |
| `LEG-OPEN-04` *(was `OPEN-04`)* | **Child Privacy & Guardian Consent:** `is_minor = true` (SD/SMP or age < 18) masks public leaderboard names (`Penjelajah #XXXX`) until `privacy_opt_in_public_name = true` & guardian consent. | [`gamification-engine.js:L97-111`](../../../packages/domain/src/gamification-engine.js#L97-L111) | Confirm guardian consent workflow (`OPEN-009`) and Indonesian PDP retention rules. |
| `LEG-OPEN-05` *(was `OPEN-05`)* | **Mobile Math Formula Keypad:** Maintain lightweight symbol keypad + KaTeX rendering + safe deterministic domain algebraic parser for low-end Android devices. | [`MathInput.jsx`](../../../apps/web/src/shared/ui/MathInput.jsx), [`question-engine.js`](../../../packages/domain/src/question-engine.js) | Confirm whether Arabic/regional virtual keyboards (`OPEN-008`, `CONF-11`) extend this keypad in mobile & web. |

---

## 5. v2.1 Proposed Product Decisions (`ADR-PROD-001`..`ADR-PROD-005`)

Inherited from v2.1 baseline (`PROPOSAL` — none approved by Owner yet; preserved verbatim alongside `ADR-001..010`):

| ID | Decision | Status | Owner | Date | Rationale / Alignment (`DOC-MIG-04`) |
|---|---|---|---|---|---|
| `ADR-PROD-001` | Use multi-curriculum, versioned, extensible curriculum model. | `PROPOSED` (`PROPOSAL`) | Product owner | — | Avoid hard-coded single curriculum tree; compatible extension over seeded `curricula` & `curriculum_versions`. |
| `ADR-PROD-002` | AI-generated questions remain draft until human approval. | `PROPOSED` (aligns with implemented Phase 1–4 `AIQ-007`/`AIQ-010`) | Product owner | — | Assessment quality and accountability; matches `promoteGeneratedItemToDraft` in `ai-pipeline.js`. |
| `ADR-PROD-003` | Published exam/question versions are immutable for active/historical attempts. | `PROPOSED` (aligns with `ADR-003` / `QST-004` / `ASM-001`; `VF-10` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`) | Product owner | — | Exam integrity and reproducibility. |
| `ADR-PROD-004` | Language, script, locale, and direction are distinct dimensions. | `PROPOSED` (`CONF-11` `OPEN_QUESTION`) | Product owner | — | Arabic and Indonesian regional scripts (`OPEN-008`). |
| `ADR-PROD-005` | Reference repositories are research-only by default; no code reuse without license review. | `PROPOSED` (`CONF-14`, `CONF-16`) | Product owner/legal | — | Copyleft and provenance control (`LICENSE_AND_REUSE_GUARDRAILS.md`). |

---

## 6. v2.1 Open Product & Migration Decisions (`OPEN-001`..`OPEN-012` + `CONF-03..06`, `CONF-11`, `CONF-14`, `CONF-15`)

All items below are **`OPEN_QUESTION`** — agents must **NOT** silently assume answers in code or specs until the Product Owner explicitly decides:

| ID | Question | Why it matters | Grounded Current Code Fact (`CODE_OBSERVED` at `48394156`) | Required Output / Owner Decision |
|---|---|---|---|---|
| `OPEN-001` | Which institution types are in first release (school, madrasah, university, B2C, training provider/bimbel, or all)? | Academic model, religious corpus (`EM-016b`), and UX scope (`CONF-04`, `CONF-11`). | `grade_levels` includes `SD`, `SMP`, `SMA`, `UNIVERSITY`; `tenants` seed `Sekolah` & `Bimbingan belajar`; B2C uses `tenantId: null`. Madrasah (`MI/MTs/MA`) & religious corpus not yet implemented. | Scope decision & priority order (`Phase 1–4` vs Madrasah/LMS). |
| `OPEN-002` | Which curriculum frameworks and exact versions are launch requirements? | Import/mapping, crosswalks, and data model (`CONF-04`). | `curricula-taxonomy.json` seeds 3 frameworks (`MERDEKA`, `CAMBRIDGE`, `IB_DP`) with `2026` versions & `2` subjects (`Matematika`, `Fisika`). Dynamic crosswalk/import workflows not implemented. | Launch framework/version inventory & whether non-STEM subjects enter v1. |
| `OPEN-003` | What is the MVP user role/permission matrix (`CONF-06`)? | RBAC, screen access, and object ownership (`VF-08`/`09`). | `packages/domain/src/enums.js` implements **`14` concrete roles** & **`32` permissions** + `school_custom_roles`. v2.1 `Proctor` & tenant `Curriculum Manager` are not implemented (`CONF-06`). | Confirm retaining `14` roles + alias mapping vs adding `proctor` / tenant `curriculum_manager`. |
| `OPEN-004` | What are preferred exam policies: attempts, resume, device locks, accommodations, CBT rooms/proctoring? | Exam integrity, privacy, and CBT scope (`CONF-04`, `CONF-12`). | Server timer, immutable session snapshots, no hearts, `release_at`, and idempotent submit exist (`assessment-service.js`). Attempt-limit rules (`VF-09`), offline buffer (`EM-012e`), room/token, and proctoring (`EM-012b..d`) do not exist. | Policy options, privacy tradeoffs & approval for CBT expansion. |
| `OPEN-005` | Which question types are mandatory at launch? | Schema, renderer, and grader scope (`ADR-006`). | All **`14` canonical types** (`single_choice`..`worked_solution`, plus `essay` alias) are already implemented & `TEST_VERIFIED` (`canonical-schemas.test.js`, `renderers-and-mobile.test.jsx`). | Confirm all `14` types stay mandatory and whether Arabic/regional question payloads extend them (`CONF-11`). |
| `OPEN-006` | Which file types and maximum sizes are required for AI ingestion? | Parser/OCR security and storage (`VF-04`). | `media-validator.js` checks question images (magic bytes, pixel bomb, 10MB); AI PDF/DOCX/PPTX ingestion is `NOT_IMPLEMENTED`. | Format/size matrix & upload malware/parser constraints. |
| `OPEN-007` | Is AI allowed to use external APIs, or must local inference be supported/required? | Privacy, cost, provider abstraction (`VF-04`). | `ai-service.js` runs deterministic mock generation only; no live LLM adapter exists. Default `$1.00` run cap (`LEG-OPEN-03`). | Provider policy, student-data privacy rule & cost constraints. |
| `OPEN-008` | Which Arabic and regional scripts are release blockers vs later phases (`CONF-11`)? | Self-hosted OFL fonts, RTL layout, virtual keyboards, grading (`VF-05`, `VF-07`). | Indonesian Latin UI (`Nunito` fonts) + KaTeX Math/Physics only; `0` RTL CSS or regional-script fonts currently in codebase. | Script/language rollout matrix & grading normalization priority. |
| `OPEN-009` | Is parent/guardian portal in MVP, and with what read/consent permissions? | Identity, minor consent, and privacy (`LEG-OPEN-03`/`04`). | `ParentPortalPage` (`/school/parent`), `MobileParentScreen`, `parent_student_links` (4-child cap), and `canAccessLinkedStudent` already exist in code. | Confirm MVP retention, consent gate (`isMinor`), and allowed child actions. |
| `OPEN-010` | Is multi-tenant SaaS required alongside B2C personal learners? | Tenant isolation and deployment (`CONF-04`). | Dual mode already implemented: multi-tenant `tenants` table (`ai_monthly_budget_usd`) + B2C users with `tenant_id = NULL`. | Confirm dual B2C + multi-tenant B2B model & school-to-school user mobility rule. |
| `OPEN-011` | Which grade scales, weighting, attendance, and reporting formats are mandatory? | Gradebook, promotion, graduation, and report cards (`CONF-04`). | Competency mastery (`0–100`) and `assessment_results` exist; weighted term gradebook, appeals, attendance, and promotion are `NOT_IMPLEMENTED`. | Grade policy & institutional LMS priority decision. |
| `OPEN-012` | Which UI visual direction and branding are approved? | Prevent visual drift (`DOC-MIG-05`). | `@edumotion/design-tokens`, Tailwind v4, `6` Journey renderers, and `21` Phase 4 PNGs exist (`tests/artifacts/`). Remaining `63` screens `NOT_VISUALLY_VERIFIED`. | Mapped in `DOC-MIG-05` (`SCREEN_COVERAGE_REGISTER.md`); Owner visual approval pending. |
| `CONF-03` | How should combined readiness be governed (Phase 1–4 implemented baseline vs v2.1 `NOT_AUTHORIZED` hardening)? | Prevents premature runtime edits or discarding verified Phase 1–4 work. | `44/44` Vitest passing on `48394156`; `CONF-07..12` audited in `DOC-MIG-06` with runtime fixes queued. | Confirm combined readiness split & sign-off criteria (`DOC-MIG-09`). |
| `CONF-04` | Are all Phase 1–4 differentiators (Journey `6` templates, `14` Math/Physics types, B2C/Family, Mastery vs XP, Counseling BK) preserved alongside target LMS expansion? | Prevents generic LMS rewrite from deleting core EduMotion value. | All `18` capabilities grounded in [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](CURRENT_PRODUCT_CAPABILITY_BASELINE.md). | Confirm preservation mandate & target LMS expansion phasing. |
| `CONF-05` | Are `ADR-001..010`, `ASM-DEC-01..10`, and `LEG-OPEN-01..05` re-confirmed without change for v2.1? | Prevents silent conflict between Phase 1–4 contracts and v2.1 proposals. | Recorded in `§§1–4` above. | Confirm or specify explicit overrides. |
| `CONF-09` | Should async outbox & distributed rate limiting standardize on PostgreSQL Outbox (`FOR UPDATE SKIP LOCKED`, Option A) or adopt Redis + BullMQ (Option B) (`ADR-TECH-001`)? | Aligns `docker-compose.yml` (`redis:7-alpine` currently unused in `apps/api`) with `VF-06` and scaling topology. | Zero `redis` imports in `apps/`/`packages/` at `48394156`; [`ADR-TECH-001`](../architecture/TECHNICAL_DESIGN_BASELINE.md#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) authored in `DOC-MIG-06`. | Owner selection of `ADR-TECH-001` Option A vs Option B (`EM-012f`). |
| `CONF-14` | What license (`LICENSE`, `NOTICE`) and governance files (`SECURITY.md`, `CONTRIBUTING.md`) govern EduMotion? | Legal clearance & third-party asset/dependency compliance. | Root lacks `LICENSE`/`NOTICE`; external reference repos remain unpinned discovery URLs (`CONF-14`). | Owner/legal license choice & notice inventory (`DOC-MIG-09`). |
| `CONF-15` | Disposal/retention policy for untracked root inputs (`EduMotion_Specification_Baseline_Pack_v2.1.zip`, `docs v2/`, `EduMotion_v2_1_Focused_Agent_Prompts.md`)? | Working-tree cleanliness in primary repo. | **`RESOLVED` (`2026-12-01`):** `docs v2/` & `EduMotion_v2_1_Focused_Agent_Prompts.md` removed; `EduMotion_Specification_Baseline_Pack_v2.1.zip` retained locally untracked (`??`). | Closed (`OWNER_DECISION` recorded post-`DOC-MIG-04`). |

---

## 7. Question Handling Rules

- Product owner can answer in a later session; agents must not repeat a question already recorded in `§§1–4` above as if no prior baseline existed, nor silently override `ADR-001..010` / `ASM-DEC-01..10` / `LEG-OPEN-01..05`.
- For non-blocking technical choices, present assumptions explicitly and mark them `PROVISIONAL` (never `APPROVED`).
- For unresolved critical scope/policy items (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`), keep specifications fail-closed (`OPEN_QUESTION`) and block target feature implementation until resolved.
- Never turn an external reference example or unapproved v2.1 `PROPOSAL` into an approved requirement without explicit `OWNER_DECISION`.
