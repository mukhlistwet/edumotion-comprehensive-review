# EduMotion Documentation Conflict & Open-Decision Register (`DOC-MIG-01`)

**Pinned Baseline Commit:** `48394156c20c6eee9fa0082a7247515541bf93ce` (branch `docs/edumotion-v2.1-migration`, revalidated `2026-12-01`)  
**Captured At:** 2026-12-01 (updated after ZIP revalidation)  
**Authority & Precedence Rules Applied:**
1. Explicit latest Product Owner decisions / clearly approved ADRs
2. Current repository source code & tests at pinned commit SHA (implementation truth only)
3. Current approved contracts (`contracts/openapi-v1.yaml`, `contracts/*.schema.json`)
4. `EduMotion_Specification_Baseline_Pack_v2.1.zip` / `docs v2/` specification baseline pack (`2.1.0-hardening-overlay`)
5. Legacy `docs/` and `source-artifacts/`
6. Unapproved drafts, old prompts, notes, assumptions

---

## Summary Table

| Conflict ID | Category | Priority | Status | Owner Decision Needed? | Target Resolution Task |
|---|---|---|---|---|---|
| [`CONF-01`](#conf-01) | v2.1 ZIP archive availability, CRC & equivalence with `docs v2/` | P0 | **`RESOLVED`** | **NO** | `DOC-MIG-01` (Revalidation) |
| [`CONF-02`](#conf-02) | Canonical documentation root layout | P1 | **`RESOLVED`** | **NO** | `DOC-MIG-03` (Phase B Complete) |
| [`CONF-03`](#conf-03) | `RELEASE READY` vs `SPECIFICATION HARDENING / NO-GO` | P0 | **`OPEN`** *(dual-track separated in `DOC-MIG-04` & `IMPLEMENTATION_STATUS.md` `DOC-MIG-07`; awaiting Owner sign-off)* | **YES** | `DOC-MIG-04/07` -> `DOC-MIG-09` (Owner sign-off) |
| [`CONF-04`](#conf-04) | Product scope identity (Journey/Math-Physics/Gamification vs generic/multi-curriculum LMS/CBT/Proctor) | P0 | **`OPEN`** *(18 capabilities & 58+8 screens grounded in `DOC-MIG-04/05`; 8 proposed target screens `NOT_IMPLEMENTED`)* | **YES** | `DOC-MIG-04/05` -> `DOC-MIG-09` (Owner decision) |
| [`CONF-05`](#conf-05) | Legacy owner approvals (`ADR-001..010`, `ASM-DEC-01..10`, `OPEN-01..05`) vs v2.1 `OPEN-001..012` | P1 | **`OPEN`** *(absorbed in `DECISIONS_AND_OPEN_QUESTIONS.md` `DOC-MIG-04` & `EXECUTION_PROTOCOL.md`/`prompts/*` `DOC-MIG-07`; awaiting Owner re-confirm)* | **YES** | `DOC-MIG-04/07` -> `DOC-MIG-09` (Owner confirmation) |
| [`CONF-06`](#conf-06) | RBAC & role model mismatch (14 concrete roles / 32 perms vs v2.1 roles & object-level ownership) | P0 | **`OPEN`** *(14 roles/`32` perms matrix + `VF-08/09` `RISK_PATH_CONFIRMED` & `SEC-NEG-01..12` specs completed in `DOC-MIG-06`; `OPEN-003` awaits Owner)* | **YES** | `DOC-MIG-04..06` -> Owner & code remediation |
| [`CONF-07`](#conf-07) | Auth demo-login opt-out & hardcoded `JWT_SECRET` fallback (`VF-01`, `VF-02`) | P0 | **`OPEN`** *(`RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `CFG-FAIL-01..05` & runbook warnings added; runtime fix queued `EM-002`)* | NO (code/config audit complete; runtime fix queued) | `DOC-MIG-06` (audit done) -> `EM-002` |
| [`CONF-08`](#conf-08) | `docker-compose.yml` references missing root `Dockerfile` (`VF-03`) | P1 | **`OPEN`** *(`CODE_OBSERVED` in `DOC-MIG-06`; runbook & `README.md` corrected; `Dockerfile` queued `EM-004`)* | NO (gap documented; `Dockerfile` queued) | `DOC-MIG-06` (docs done) -> `EM-004` |
| [`CONF-09`](#conf-09) | Unused `Redis 7` claim in `README.md` & `docker-compose.yml` vs v2.1 ADR rule (`VF-06`) | P2 | **`OPEN`** *(`CODE_OBSERVED` `0` runtime Redis; `ADR-TECH-001` written in `DOC-MIG-06`; awaiting Owner ADR sign-off)* | **YES** (`ADR-TECH-001` in `DOC-MIG-06`) | `DOC-MIG-06` -> Owner ADR sign-off |
| [`CONF-10`](#conf-10) | Stale `13` persona/user count in legacy docs vs `17` across `14` roles in commit `48394156` | P2 | **`RESOLVED`** | **NO** | `DOC-MIG-03` |
| [`CONF-11`](#conf-11) | Arabic RTL/Harakat, regional scripts, and multi-religion primary corpus governance (`VF-05`, `VF-07`) | P1 | **`OPEN`** *(`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` & `VF-05`/`07` `CODE_OBSERVED` harmonized in `DOC-MIG-06`; awaits Owner `OPEN-001`/`008`)* | **YES** | `DOC-MIG-04` / `DOC-MIG-05` / `DOC-MIG-06` -> Owner |
| [`CONF-12`](#conf-12) | Assessment immutability, autosave concurrency/race, & AI job ownership (`VF-04`, `VF-08..11`) | P0 | **`OPEN`** *(`RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*` specs added; runtime fixes queued)* | NO (audit & specs complete; runtime fixes queued) | `DOC-MIG-06` (audit done) -> `EM-000b..e`, `EM-011..015` |
| [`CONF-13`](#conf-13) | 47 hardcoded Windows `file:///d:/Experimen/edumotion-comprehensive-review/...` URIs across 11 `docs/` files | P2 | **`RESOLVED`** | **NO** | `DOC-MIG-02` / `DOC-MIG-03` |
| [`CONF-14`](#conf-14) | Missing repo governance/license files & unpinned external reference repo branch URLs | P1 | **`OPEN`** *(gap & unpinned URLs documented in `DOC-MIG-04`; awaiting repo `LICENSE`/notices)* | **YES** (license/governance) | `DOC-MIG-04` / `DOC-MIG-09` |
| [`CONF-15`](#conf-15) | Retention / disposal / Git-tracking policy for untracked v2.1 input artifacts (`.zip`, `docs v2/`, root prompt) | P1 | **`RESOLVED`** *(post-`DOC-MIG-04` Owner instruction, `2026-12-01`)* | **NO** | `DOC-MIG-03` Phase B -> Closed Post-`DOC-MIG-04` |
| [`CONF-16`](#conf-16) | v2.1 `REPOSITORY_CATALOG.md §8` "Live-Audited" claims lack commit SHAs/test logs & missing rows in `LICENSE_AND_REUSE_GUARDRAILS.md` | P1 | **`RESOLVED`** *(reconciled in `DOC-MIG-04`, `2026-12-01`)* | **NO** (downgrade labels & add license rows) | `DOC-MIG-04` (Complete) |
| [`CONF-17`](#conf-17) | ID namespace mismatch (`FEAT-*` / `JRN-*` / `QST-*` / `AIQ-*` / `ASM-*` / `PRG-*` vs `EM-*`) & v2.1 section numbering skips | P1 | **`RESOLVED`** *(`DOC-MIG-08`, `2026-12-05`)* | **NO** (RTM cross-map & editorial fix) | `DOC-MIG-04..08` (Complete) |

---

## Detailed Conflict Entries

### `CONF-01`
- **Category:** Source package integrity & substitution gate
- **Priority:** `P0`
- **Status:** **`RESOLVED`** *(revalidated `2026-12-01`)*
- **Owner Decision Needed:** **`NO`** *(re-evaluated: the official `.zip` archive was located and passed CRC-32, path-safety, manifest SHA-256, and 37/37 byte-for-byte comparison with `docs v2/`, eliminating the previous archive-substitution uncertainty)*
- **Target Resolution Task:** `DOC-MIG-01` (Revalidation Complete)
- **Previous Gap & Current Resolution:**
  - Initially, `EduMotion_Specification_Baseline_Pack_v2.1.zip` was absent and only pre-extracted `docs v2/` was present (`ZIP CRC NOT_RUN`).
  - Revalidation located `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` bytes, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`, Git status `??` untracked).
- **Evidence (`SOURCE_OBSERVED`):**
  - `zipfile.ZipFile.testzip()` CRC-32 check returned `None` (**`PASS`**, `37/37` entries).
  - Path-safety check confirmed `0` duplicate entries, `0` absolute paths, `0` `..` traversal segments, `0` backslashes, `0` symlinks, and single clean prefix `EduMotion_Specification_Baseline_Pack_v2.1/`.
  - Temporary extraction decoded `37/37` UTF-8 files cleanly, verified `36/36` Markdown balanced code fences, `0` broken relative links, `0` unexpected files, and `36/36` exact byte/SHA-256 matches against internal `MANIFEST.json`.
  - Comparison against `docs v2/` confirmed **`37/37` exact match** (relative paths, byte sizes, SHA-256 hashes, `0` missing, `0` extra, `0` differences; `MANIFEST.json` SHA-256 `e39b6f6ace21c560988da947c3b1d98f232b791ec2f34a5676db64e2c7cae8e5` identical in both).
- **Outcome:** `EduMotion_Specification_Baseline_Pack_v2.1.zip` and `docs v2/` are proven identical and verified; **no Owner decision is needed for `CONF-01`**. Handling of the untracked files (`CONF-15`) and canonical directory layout (`CONF-02`) remain tracked separately as `OPEN` Owner decisions.

### `CONF-02`
- **Category:** Canonical documentation directory structure
- **Priority:** `P1`
- **Status:** **`RESOLVED`** *(Owner approved in `DOC-MIG-03` Phase B on `2026-12-01`)*
- **Owner Decision Needed:** **NO** *(resolved by explicit Owner approval)*
- **Target Resolution Task:** `DOC-MIG-03` (Phase B Complete)
- **Conflicting Sources:**
  - Existing repository convention: flat `docs/` (`29` files) + `contracts/` (`5` files loaded by code/tests) + `source-artifacts/` (`24` pre-Phase-1 prototype files), with no `docs/README.md`.
  - v2.1 preferred baseline (§7 & `docs v2/README_FIRST.md`): structured `docs/specification-baseline/` (`research/`, `product/`, `design/`, `architecture/`, `implementation/`, `prompts/`) plus `docs/README.md` and `docs/migration/`.
- **Evidence:** `OWNER_DECISION` (`DOC-MIG-03` Phase B approval); `SOURCE_OBSERVED` in `docs/`, [`docs/specification-baseline/README_FIRST.md`](../../specification-baseline/README_FIRST.md) (`36/36` [`MANIFEST.json`](../../specification-baseline/MANIFEST.json) SHA-256 verified), and `tests/contracts/*.test.js` (`CODE_OBSERVED` direct imports from `contracts/`).
- **Outcome (`OWNER_DECISION`):** Product Owner explicitly approved adopting `docs/specification-baseline/` (exact working copy extracted from verified `EduMotion_Specification_Baseline_Pack_v2.1.zip`) and [`docs/README.md`](../../README.md) as the single canonical documentation entrypoint, keeping `contracts/` in place, `docs/migration/archive/` for retired docs, and `source-artifacts/` as historical visual references pending `DOC-MIG-05` review.

### `CONF-03`
- **Category:** Product readiness & implementation authorization status
- **Priority:** `P0`
- **Status:** **`OPEN`** *(fail-closed separation completed in `DOC-MIG-04`, `2026-12-01`; awaiting Owner sign-off)*
- **Owner Decision Needed:** **YES**
- **Target Resolution Task:** `DOC-MIG-04` -> `DOC-MIG-09` (Owner Sign-Off)
- **Conflicting Sources:**
  - `docs/implementation-status.md` (`RELEASE READY`, Phase 1–4 complete, `2026-11-24`), `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md` (`PASS / RELEASE READY`), `docs/feature-workflow-inventory.md` (`37/37 accepted`), `docs/phase-gates.md` (`APPROVED / PASS`).
  - `docs/specification-baseline/implementation/IMPLEMENTATION_STATUS.md` (`SPECIFICATION HARDENING IN PROGRESS`, `NOT_AUTHORIZED`), [`README_FIRST.md`](../../specification-baseline/README_FIRST.md), [`AUDIT_COMPARISON_AND_UPGRADE_NOTES.md §5`](../../specification-baseline/AUDIT_COMPARISON_AND_UPGRADE_NOTES.md#5-combined-readiness-position-conf-03).
- **Evidence:** `SOURCE_OBSERVED` across legacy Phase 1–4 docs vs v2.1 pack, plus `TEST_VERIFIED` live Vitest run (`44/44` PASS on `2026-12-01` at runtime SHA `48394156c20c6eee9fa0082a7247515541bf93ce`).
- **`DOC-MIG-04` & `DOC-MIG-07` Harmonization & Remaining Owner Action:** `README_FIRST.md`, `AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`, `PRD.md`, `DECISIONS_AND_OPEN_QUESTIONS.md §3`, and `IMPLEMENTATION_STATUS.md` (`DOC-MIG-07`) now cleanly separate **(a) Current Phase 1–4 baseline verification (`48394156`, `44/44` Vitest pass, open `CONF-07..12` tracked)** from **(b) v2.1 target hardening & expansion scope (`NOT_AUTHORIZED` until gates pass)**, and legacy conflicting status/milestone docs (`implementation-status.md`, `phase-gates.md`, `PHASE-4-INTEGRATION-COMPLETION-REPORT.md`) have been archived in `docs/migration/archive/phase-1-4/`. Owner sign-off on combined readiness is requested via `CONF-03`.

### `CONF-04`
- **Category:** Core product identity & feature scope
- **Priority:** `P0`
- **Status:** **`OPEN`** *(18 capabilities grounded in `DOC-MIG-04`; target LMS scope awaits Owner decision)*
- **Owner Decision Needed:** **YES**
- **Target Resolution Task:** `DOC-MIG-04` -> `DOC-MIG-09` (Owner Scope Decision)
- **Conflicting Sources:**
  - Current implemented product (`README.md`, `docs/FEATURE-WORKFLOW-SPECIFICATION.md`, `packages/domain/`): Adaptive Learning & **Journey Engine** (`6` visual templates with immutable chapter snapshots), **14 interactive Math/Physics question types** (`graph_plot`, `formula_input`, `diagram_label`, `simulation`, `worked_solution`, etc.), **B2C + B2B multi-tenant + Family/Parent**, separate **Mastery (spaced repetition)** vs **Gamification (XP, Hearts, Streaks, Quests)**, and **School Counseling (BK)**.
  - v2.1 target PRD & Journeys (`PRD.md`, `USER_JOURNEYS.md`, `OPEN-001..011`): broad multi-curriculum institutional LMS adding **Attendance, Promotion, Graduation, Assignment/Submission lifecycle, Gradebook weighting/appeals, Formal CBT scheduling/proctoring (`J-07..09`), Multiscript/Arabic/Regional Scripts, and Multi-Religion source governance**.
- **Evidence:** `CODE_OBSERVED` / `TEST_VERIFIED` across all `18` capabilities in [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../../specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md) (`0` `UNKNOWN` rows remaining), [`FEATURE_COMPARISON.md`](../../specification-baseline/research/FEATURE_COMPARISON.md), [`PRD.md`](../../specification-baseline/product/PRD.md), and [`USER_JOURNEYS.md`](../../specification-baseline/product/USER_JOURNEYS.md) (`J-11..14`).
- **`DOC-MIG-04` & `DOC-MIG-05` Harmonization & Remaining Owner Action:** All Phase 1–4 differentiators are classified `PRESERVE` and cross-mapped in RTM (`50` rows), while unimplemented LMS/CBT/multiscript items (`8` target screens including `SCR-TEA-CRS-001`, `SCR-TEA-ASN-001`, `SCR-STU-ASN-001`, `SCR-SCH-GRD-001`, `SCR-PRO-CBT-001`, `SCR-CUR-XWK-001`, `SCR-TEA-ASM-001`, `SCR-STU-RTL-001`) are cleanly labeled `PROPOSAL` / `PROPOSED / NOT_IMPLEMENTED` in `SCREEN_COVERAGE_REGISTER.md §1.7` pending explicit Owner priority & scope decision (`CONF-04`, `OPEN-001..011`).

### `CONF-05`
- **Category:** Previously approved ADRs, assumptions & colliding open-question IDs
- **Priority:** `P1`
- **Status:** **`OPEN`** *(legacy decisions imported & IDs disambiguated in `DOC-MIG-04`; awaiting Owner re-confirmation)*
- **Owner Decision Needed:** **YES**
- **Target Resolution Task:** `DOC-MIG-04` -> `DOC-MIG-09` (Owner Confirmation)
- **Conflicting Sources:**
  - Legacy `docs/ARCHITECTURE-DECISIONS.md` (`ADR-001`..`ADR-010`, `Accepted`), `docs/assumptions-and-open-decisions.md` (`ASM-DEC-01`..`10` + `OPEN-01`..`OPEN-05`), `docs/PHASE-2-APPROVAL-PACKAGE.md` (`"oke lanjut phase 2 sampai phase4 selesai"`), `docs/phase-gates.md`.
  - v2.1 [`DECISIONS_AND_OPEN_QUESTIONS.md`](../../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md) (`ADR-PROD-001`..`005` `PROPOSED`, `OPEN-001`..`012`).
- **Evidence:** `SOURCE_OBSERVED` and [`DECISIONS_AND_OPEN_QUESTIONS.md`](../../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md).
- **`DOC-MIG-04` & `DOC-MIG-07` Harmonization & Remaining Owner Action:** Imported all `ADR-001..010`, `ASM-DEC-01..10`, Phase 2–4 gate approvals, and legacy `OPEN-01..05` renamed cleanly to collision-free **`LEG-OPEN-01..05`** (`PROVISIONAL_APPLIED_PHASE_2_4`) alongside `ADR-PROD-001..005` and `OPEN-001..012`. In `DOC-MIG-07`, absorbed durable FE-first, service-facade portability, prototype non-authorship, and domain invariants from `IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`, `phase-gates.md`, and `edumotion-master-implementation-prompt.md` into `EXECUTION_PROTOCOL.md §9`, `00_MASTER_PLANNING_PROMPT.md`, `03_ONE_TASK_IMPLEMENTATION_PROMPT.md`, and `ALL_AGENT_PROMPTS.md` before safely archiving the legacy files. Owner is asked to re-confirm or override `ADR-001..010` / `LEG-OPEN-01..05` alongside `OPEN-001..012`.

### `CONF-06`
- **Category:** RBAC roles, permissions & object-level ownership
- **Priority:** `P0`
- **Status:** **`OPEN`** *(14 canonical roles preserved in `PRD.md §3` in `DOC-MIG-04`; `AppRouter` guard nuance documented in `DOC-MIG-05`; v2.1 deltas & `VF-08/09` pending)*
- **Owner Decision Needed:** **YES**
- **Target Resolution Task:** `DOC-MIG-04` / `DOC-MIG-05` / `DOC-MIG-06` -> Owner Decision
- **Conflicting Sources:**
  - Current repository (`docs/AUTH-RBAC-TENANCY-MATRIX.md`, `packages/domain/src/enums.js`): **`14` concrete roles** and **`32` permissions**, plus `school_custom_roles`.
  - v2.1 (`PRD.md §3.2`, `OPEN-003`, `VF-08`, `VF-09`): proposes `Curriculum Manager` (tenant-scoped vs global `platform_curriculum_admin`), `Examiner/Reviewer`, `Proctor/Invigilator`, `Principal/Academic Manager`, and flags unverified object-level ownership on AI runs/items and assessment start paths.
- **Evidence:** `CODE_OBSERVED` (`packages/domain/src/enums.js:L137-187`, `rbac-engine.js`, `apps/web/src/app/AppRouter.jsx:L231-242`) and `TEST_VERIFIED` (`migrations-and-backup.test.js`, `adapter-parity-and-rbac.test.js`).
- **`DOC-MIG-04`..`DOC-MIG-06` Harmonization & Remaining Owner Action:** `PRD.md §3` preserves all `14` implemented role IDs (`§3.1`) and separates v2.1 proposed aliases/`proctor`/tenant `curriculum_manager` into `§3.2` (`PROPOSAL` / `OPEN_QUESTION`). `DOC-MIG-05` recorded the exact `CODE_OBSERVED` `AppRouter.jsx` guard nuance in [`SCREEN_COVERAGE_REGISTER.md §1.4`](../../specification-baseline/design/SCREEN_COVERAGE_REGISTER.md#14-school--academy-portal-routes-web--12-explicit-rows). In `DOC-MIG-06`, [`SECURITY_FINDINGS_REGISTER.md`](../../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md) confirmed `VF-08` (`ai-service.js` & `question-service.js` secondary gaps) and `VF-09` (`assessment-service.js` & `learning-service.js` hint/gallery leakage) as `RISK_PATH_CONFIRMED`, and [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §1, §3`](../../specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#1-object-level-authorization-matrix-conf-06--14-canonical-roles--32-permissions) codified the full `14`-role/`32`-permission object-level matrix and `SEC-NEG-01..12` negative tests. Owner confirmation remains requested on `OPEN-003`.

### `CONF-07`
- **Category:** Security & production fail-closed defaults (`VF-01`, `VF-02`)
- **Priority:** `P0`
- **Status:** **`OPEN`** *(audited in `DOC-MIG-06`; awaiting runtime remediation task `EM-002`)*
- **Owner Decision Needed:** NO (requires runtime engineering implementation of `EM-002`)
- **Target Resolution Task:** `DOC-MIG-06` (audit & docs complete) -> `EM-002` (implementation)
- **Conflicting Sources:**
  - `README.md` & `docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` instruct operators to set `ALLOW_DEMO_PERSONA_LOGIN=false`, `AUTO_SEED_DEMO=false`, and a strong `JWT_SECRET` in production.
  - `CODE_OBSERVED` at `48394156c20c6eee9fa0082a7247515541bf93ce`:
    - `apps/api/src/services/auth-service.js:L12`: `allowDemoPersonaLogin = process.env.ALLOW_DEMO_PERSONA_LOGIN !== 'false'` (and `loopback-app.js:L27` / `server.js:L11`: `autoSeedDemo = process.env.AUTO_SEED_DEMO !== 'false'`).
    - `apps/api/src/security/tokens.js:L4` & `app-container.js:L14`: hardcoded `'edumotion-local-dev-signing-secret-replace-in-prod'` fallback; `middlewares.js:L7-25` defaults `ALLOWED_ORIGINS` to localhost.
- **Evidence:** `RISK_PATH_CONFIRMED` in [`SECURITY_FINDINGS_REGISTER.md`](../../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md#vf-01--demo-persona-login-and-demo-seeding-opt-out-defaults) (`VF-01`, `VF-02`); partial `TEST_VERIFIED` in `tests/backend/security-outbox-and-domain.test.js:L15,36-42` when flag is explicitly passed. **Not labeled `REPRODUCED` (no production-boot test executed).**
- **`DOC-MIG-06` Resolution:** Updated [`README.md`](../../../README.md) and [`DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](../../DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md) with explicit fail-closed operator warnings, documented `VF-01`/`VF-02` at pinned `48394156`, and specified `CFG-FAIL-01..05` startup gates in [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md §2`](../../specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md#2-production-fail-closed-startup--configuration-hardening-vf-01-vf-02-conf-07).

### `CONF-08`
- **Category:** Missing container build artifact (`VF-03`)
- **Priority:** `P1`
- **Status:** **`OPEN`** *(gap documented in `DOC-MIG-06`; `Dockerfile` creation queued in `EM-004`)*
- **Owner Decision Needed:** NO
- **Target Resolution Task:** `DOC-MIG-06` (docs complete) -> `EM-004` (implementation)
- **Conflicting Sources:**
  - `docker-compose.yml:L30-35` defines service `api` with `build: context: .`, while legacy `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md` declared `RELEASE READY`.
  - `CODE_OBSERVED`: zero `*Dockerfile*` files exist anywhere in repository at `48394156`.
- **Evidence:** `CODE_OBSERVED` (`docker-compose.yml:L30-35`, repository tree scan); [`SECURITY_FINDINGS_REGISTER.md` (`VF-03`)](../../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md#vf-03--missing-root-dockerfile-referenced-by-docker-composeyml).
- **`DOC-MIG-06` Resolution:** Documented `VF-03` accurately in `TECHNICAL_DESIGN_BASELINE.md §10`, `SECURITY_FINDINGS_REGISTER.md`, `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md §2.A`, and `README.md`, and queued pinned Node 20 non-root `Dockerfile` creation under `EM-004`.

### `CONF-09`
- **Category:** Unused Redis infrastructure claim vs ADR policy (`VF-06`)
- **Priority:** `P2`
- **Status:** **`OPEN`** *(`ADR-TECH-001` written in `DOC-MIG-06`; awaiting Owner ADR selection)*
- **Owner Decision Needed:** **YES** (sign-off on `ADR-TECH-001` Option A vs Option B)
- **Target Resolution Task:** `DOC-MIG-06` (`ADR-TECH-001` complete) -> Owner sign-off
- **Conflicting Sources:**
  - Legacy `README.md:76` & `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` implied `Redis 7` was active; `docker-compose.yml:L19-28,41,51-52` starts `redis:7-alpine`, injects `REDIS_URL`, and gates `api` on Redis health.
  - `CODE_OBSERVED`: zero occurrences of `redis` in `apps/**` or `packages/**`, and `apps/api/package.json` has no Redis dependency. Queueing uses PostgreSQL `outbox_events` + `outbox-worker.js` (non-atomic `SELECT`, silent unknown handler ack, no backoff), and rate limiting uses in-memory `rate-limiter.js` (`Map`).
- **Evidence:** `CODE_OBSERVED` across `apps/`, `packages/`, `apps/api/package.json`, `docker-compose.yml`, `outbox-worker.js`, `rate-limiter.js`.
- **`DOC-MIG-06` Resolution:** Corrected `README.md` & `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` so Redis is accurately described as unwired in runtime today, and added [`ADR-TECH-001`](../../specification-baseline/architecture/TECHNICAL_DESIGN_BASELINE.md#113-adr-tech-001-postgresql-transactional-outbox-vs-redis--bullmq-proposal--open_question--conf-09-vf-06) comparing PostgreSQL Outbox (`FOR UPDATE SKIP LOCKED`, recommended initially) vs Redis/BullMQ for Owner approval.

### `CONF-10`
- **Category:** Internal legacy documentation count drift (13 vs 17 personas)
- **Priority:** `P2`
- **Status:** **`RESOLVED`** *(reconciled in `DOC-MIG-03`, `2026-12-01`)*
- **Owner Decision Needed:** NO (reconciled against pinned commit `48394156`)
- **Target Resolution Task:** `DOC-MIG-03`
- **Conflicting Sources:**
  - `README.md:112,126-146`, `apps/api/src/db/seed.js`, and `packages/services/src/fixtures/v1/personas-users-tenants.json` (updated in commit `48394156` on `2026-11-25`) define **`17` persona accounts across `14` canonical roles**.
  - Legacy `docs/implementation-status.md:31`, `docs/MOCK-DATA-CATALOG.md`, `docs/PHASE-2-APPROVAL-PACKAGE.md:17`, `docs/phase-gates.md:13`, and archived `PHASE-3-BE-DB-COMPLETION-REPORT.md` previously stated **`13` personas/users**.
- **Evidence:** `CODE_OBSERVED` in `personas-users-tenants.json` (`17` entries in `personas`) and `git show 48394156 --stat`.
- **Resolution:** Updated `docs/MOCK-DATA-CATALOG.md` to list all `17` seeded personas across `14` canonical roles (`usr_homeroom_a`, `usr_academic_admin_a`, `usr_principal_a`, `usr_school_owner_a` appended), and annotated `docs/implementation-status.md:31`, `docs/PHASE-2-APPROVAL-PACKAGE.md:17`, and `docs/phase-gates.md:13` with historical `13` -> `17` (`48394156`) notes without erasing Phase 1–3 milestone context.

### `CONF-11`
- **Category:** Multilingual, Arabic RTL/Harakat, Regional Scripts & Multi-Religion corpus requirements (`VF-05`, `VF-07`)
- **Priority:** `P1`
- **Owner Decision Needed:** **YES**
- **Target Resolution Task:** `DOC-MIG-04` / `DOC-MIG-06`
- **Conflicting Sources:**
  - Legacy `docs/` and Phase 1–4 implementation target Bahasa Indonesia Math/Physics (`SD`, `SMP`, `SMA`, `UNIVERSITY`), with no multiscript font bundle, virtual Arabic keyboard, or regional-script rules documented in `docs/`.
  - v2.1 (`docs v2/architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`, `design/UX_UI_SPECIFICATION.md §6-9`, `OPEN-008`) requires raw-text preservation (`raw_value`), `strict_harakat` vs `ignore_harakat` Arabic grading modes, self-hosted OFL fonts for Arabic/Javanese/Sundanese/Balinese/Batak/Buginese, BiDi isolation, and institution-approved primary religious corpus metadata.
- **Evidence:** `SOURCE_OBSERVED` in `docs v2/` vs `docs/`.
- **Recommended & `DOC-MIG-05` / `DOC-MIG-06` Update:** Preserve non-destructive Unicode policy as the v2.1 technical standard (`MULTISCRIPT_TEXT_AND_GRADING_POLICY.md` harmonized in `DOC-MIG-06` with `question-engine.js:L15-223,652-755` `VF-05` defects, `I18N-NORM-01..05` tests, and primary religious corpus metadata), escalate exact release priority (`OPEN-008`, Madrasah `OPEN-001`, religious corpus scope) for Owner decision, and record the `CODE_OBSERVED` UI reality established in `DOC-MIG-05` ([`UX_UI_SPECIFICATION.md §§6, 7, 9`](../../specification-baseline/design/UX_UI_SPECIFICATION.md#6-arabic-rtl-and-mixed-direction-requirements-proposal--open_question--conf-11-open-008-vf-07) & `SCR-STU-RTL-001`): `apps/web/index.html` loads `Nunito` / `Nunito Sans` only (`0` `dir="rtl"`, `0` `<bdi>`, `0` bundled OFL Arabic/regional fonts, `0` virtual Arabic keyboard or regional transliterator).

### `CONF-12`
- **Category:** Assessment snapshot immutability, autosave concurrency & AI object ownership (`VF-04`, `VF-08..11`)
- **Priority:** `P0`
- **Status:** **`OPEN`** *(`RISK_PATH_CONFIRMED` across `VF-04`, `VF-08..11` in `DOC-MIG-06`; specs added; runtime fixes queued)*
- **Owner Decision Needed:** NO (audit & specs complete in `DOC-MIG-06`; engineering fixes queued)
- **Target Resolution Task:** `DOC-MIG-06` (complete) -> `EM-000b..e`, `EM-011..015`
- **Conflicting Sources:**
  - `docs/API-CONTRACT-PLAN.md`, `docs/PHASE-4-INTEGRATION-COMPLETION-REPORT.md`, and `docs/QA-ACCEPTANCE-TEST-PLAN.md` assert immutable exam snapshots, `Idempotency-Key` deduplication, server-authoritative timers, and deterministic AI verification.
  - `DOC-MIG-06` source-path audit at `48394156` confirmed **`RISK_PATH_CONFIRMED`** across `VF-04` (`ai-service.js` mock truncation, missing monthly spend rollup, fake `retryItem` pass), `VF-08` (`ai-service.js` single-run/item BOLA + `question-service.js` secondary gaps), `VF-09` (`assessment-service.js` missing tenant/enrollment/schedule/attempt-cap checks + B2C list leak + `learning-service.js` hint/gallery leak), `VF-10` (no `assessment_question_snapshots` table; `startSession` queries `ORDER BY version DESC LIMIT 1` including drafts), and `VF-11` (`autosaveResponse` missing `revision`/`FOR UPDATE` & rolled-back expiry; `submitSession` missing state-machine/expiry checks; `getResult` freezing `resultsReleased`).
- **Evidence:** `RISK_PATH_CONFIRMED` (call paths pinned in [`SECURITY_FINDINGS_REGISTER.md`](../../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md)); zero live exploit reproduction run in `DOC-MIG-06`.
- **`DOC-MIG-06` Resolution:** Updated `VF-04`, `VF-08..11` honestly as `RISK_PATH_CONFIRMED` and added `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`, and `AI-HARD-01..03` specs in [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](../../specification-baseline/implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md).

### `CONF-13`
- **Category:** Non-portable hardcoded Windows `file:///` links inside repository docs
- **Priority:** `P2`
- **Status:** **`RESOLVED`** *(`DOC-MIG-03`, `2026-12-01` — `47/47` converted, `0` remaining)*
- **Owner Decision Needed:** NO
- **Target Resolution Task:** `DOC-MIG-02` / `DOC-MIG-03`
- **Conflicting Sources:**
  - **47 hardcoded `file:///d:/Experimen/edumotion-comprehensive-review/...` URIs** originally existed across `11` files in `docs/`.
  - Migration safety rule #11 requires portable relative links within repository Markdown files.
- **Evidence:** `SOURCE_OBSERVED` via Python regex scan across `README.md` and `docs/**/*.md` (`0` remaining).
- **Resolution:** `12` URIs were converted in `DOC-MIG-02` (`3` in archived `PHASE-1-FE-COMPLETION-REPORT.md`, `8` in archived `PHASE-3-BE-DB-COMPLETION-REPORT.md`, `1` in `PHASE-2-APPROVAL-PACKAGE.md:13`), and all remaining `35` URIs across `9` active `docs/*.md` files (`API-CONTRACT-PLAN.md` [4], `API-MOBILE-COMPATIBILITY.md` [4], `AUTH-RBAC-TENANCY-MATRIX.md` [2], `DATABASE-IMPLEMENTATION-PLAN.md` [1], `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md` [3], `FRONTEND-ARCHITECTURE.md` [3], `PHASE-2-APPROVAL-PACKAGE.md` [14], `PHASE-4-INTEGRATION-COMPLETION-REPORT.md` [1], `implementation-status.md` [3]) were converted to verified relative links in `DOC-MIG-03`.

### `CONF-14`
- **Category:** Missing repository governance/license files & unpinned external reference repo URLs
- **Priority:** `P1`
- **Status:** **`OPEN`** *(`DOC-MIG-04` documented missing root `LICENSE`/`NOTICE` & labeled all 17 external URLs unpinned discovery refs; awaiting Owner license choice)*
- **Owner Decision Needed:** **YES** (repository license & third-party reuse policy)
- **Target Resolution Task:** `DOC-MIG-04` / `DOC-MIG-09`
- **Conflicting Sources:**
  - Root repository lacks `LICENSE`, `NOTICE`, `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `package.json` `"license"`, and agent instruction files (`AGENTS.md`/`CLAUDE.md`/`GEMINI.md`/`CODEX.md`) *(note: [`docs/README.md`](../../README.md) created in `DOC-MIG-03` Phase B)*.
  - [`SOURCES_AND_VERIFICATION.md`](../../specification-baseline/SOURCES_AND_VERIFICATION.md) and [`REPOSITORY_CATALOG.md`](../../specification-baseline/research/REPOSITORY_CATALOG.md) cite unpinned branch/repo URLs for external repos rather than immutable 40-char commit SHAs.
- **Evidence:** `CODE_OBSERVED` at `48394156` (root file list & `package.json`) and `SOURCE_OBSERVED` in [`LICENSE_AND_REUSE_GUARDRAILS.md §6`](../../specification-baseline/research/LICENSE_AND_REUSE_GUARDRAILS.md#6-edumotion-repository-governance--license-gap-conf-14-open_question).
- **`DOC-MIG-04` Progress & Remaining Owner Action:** All external repositories are now uniformly labeled `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL) across `SOURCES_AND_VERIFICATION.md`, `REPOSITORY_CATALOG.md`, and `LICENSE_AND_REUSE_GUARDRAILS.md`, and the missing root `LICENSE`/`THIRD_PARTY_NOTICES` gap is escalated for Owner/legal resolution by `DOC-MIG-09`.

### `CONF-15`
- **Category:** Retention, disposal & Git-tracking policy for untracked v2.1 input artifacts
- **Priority:** `P1`
- **Status:** **`RESOLVED`** *(`2026-12-01` — Owner approved removing redundant duplicates `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` while keeping `EduMotion_Specification_Baseline_Pack_v2.1.zip` locally untracked `??`)*
- **Owner Decision Needed:** **NO** *(resolved by explicit Owner instruction after `DOC-MIG-04`)*
- **Target Resolution Task:** `DOC-MIG-03` Phase B -> Closed Post-`DOC-MIG-04` (`2026-12-01`)
- **Conflicting / Unresolved Question:**
  - Three untracked v2.1 source inputs originally sat in `D:/Experimen/edumotion-comprehensive-review`:
    1. `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`93,340` B, SHA-256 `be05b487da2566581e3b8ca2b44369ba7eea32ab2c72f2437dc8c1284d100128`)
    2. `docs v2/` (`37` files, `37/37` identical to the ZIP and committed in `docs/specification-baseline/`)
    3. `EduMotion_v2_1_Focused_Agent_Prompts.md` (`17,076` B, SHA-256 `f90d7d30b3db48faeb309d35ed58c802e45be4a2a5a4bde5e181f4a4c54bf64d`, byte-identical to `docs/specification-baseline/prompts/ALL_AGENT_PROMPTS.md`)
- **Evidence (`SOURCE_OBSERVED`):** SHA-256 verification in [`DOC_MIG_01_V21_PACKAGE_VALIDATION.md`](DOC_MIG_01_V21_PACKAGE_VALIDATION.md), [`CLEANUP_CHANGELOG.md §5`](CLEANUP_CHANGELOG.md#5-post-doc-mig-04-safe-archival--conf-15-duplicate-cleanup-2026-12-01), and `git -C "D:/Experimen/edumotion-comprehensive-review" status --short`.
- **Outcome (`OWNER_DECISION`, `2026-12-01`):** Removed `docs v2/` and `EduMotion_v2_1_Focused_Agent_Prompts.md` from `D:/Experimen/edumotion-comprehensive-review`, and preserved `EduMotion_Specification_Baseline_Pack_v2.1.zip` untouched & unstaged (`??`) locally as backup.

### `CONF-16`
- **Category:** Reference repository overclaim & incomplete license coverage in v2.1 `research/`
- **Priority:** `P1`
- **Status:** **`RESOLVED`** *(`DOC-MIG-04`, `2026-12-01`)*
- **Owner Decision Needed:** NO (reconciled to honest evidence labels & complete license inventory)
- **Target Resolution Task:** `DOC-MIG-04` (Complete)
- **Conflicting Sources:**
  - Prior v2.1 `research/REPOSITORY_CATALOG.md §8` (`Pembaruan v2.0`) labeled 7 additional repos (`frappe/lms`, `garudacbt/cbt`, `bobb34/QST`, `robyn-collie/quizweaver`, `mk-knight23/MK-QuizFlow`, `cgrevisse/moodle-qbank_genai`, `vosslab/qti_package_maker`) `"Terverifikasi (Live-Audited 1 Desember 2026)"` / `"2.261 pytest passing"` / `"Pola yang Diadopsi ke EduMotion"` without pinned commit SHAs, inspected paths, or local test logs.
  - Prior v2.1 `research/LICENSE_AND_REUSE_GUARDRAILS.md §2` omitted all 7 §8 repositories (`frappe/lms`, `garudacbt/cbt`, `bobb34/QST`, `quizweaver`, `MK-QuizFlow`, `moodle-qbank_genai`, `qti_package_maker`) and `REF-CBT-02` (`MPC2080/student-online-exam-system`).
- **Evidence (`SOURCE_OBSERVED`):** Reconciled in [`REPOSITORY_CATALOG.md`](../../specification-baseline/research/REPOSITORY_CATALOG.md) (`§§1–8`), [`SOURCES_AND_VERIFICATION.md`](../../specification-baseline/SOURCES_AND_VERIFICATION.md), and [`LICENSE_AND_REUSE_GUARDRAILS.md §2`](../../specification-baseline/research/LICENSE_AND_REUSE_GUARDRAILS.md#2-current-repository-level-license-signals-17-cataloged-repositories).
- **Resolution:** Downgraded all 7 §8 entries and §1–§3 rows in `REPOSITORY_CATALOG.md` to `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` candidate references (`NOT ADOPTED`), stripped unverified `"Live-Audited"` and `"2.261 pytest passing"` claims, expanded `LICENSE_AND_REUSE_GUARDRAILS.md §2` to all `17` cataloged repos (including `AGPL-3.0`, `MIT`, `GPL-2.0`, `GPL-3.0`, `LGPL-3.0` visible unverified signals), and reconciled `SOURCES_AND_VERIFICATION.md`.

### `CONF-17`
- **Category:** Legacy-vs-v2.1 requirement/test ID namespace gap & v2.1 editorial section-numbering skips
- **Priority:** `P1`
- **Status:** **`RESOLVED`** *(`DOC-MIG-08`, `2026-12-05`)*
- **Owner Decision Needed:** NO (explicit cross-mapping & editorial fix)
- **Target Resolution Task:** `DOC-MIG-04`..`DOC-MIG-08` (Complete)
- **Conflicting Sources:**
  - Executable tests in `tests/unit/qa-acceptance-domain.test.js` and legacy specs use IDs `FEAT-*`, `JRN-001..015`, `QST-001..010`, `AIQ-001..010`, `ASM-001..008`, `PRG-001..007`.
  - v2.1 RTM and Task Registry introduce `EM-*` requirements and `EM-000..021` tasks, and originally skipped heading numbers in `PRD.md` (`## 9.` -> `## 12.`) and `REQUIREMENTS_TRACEABILITY.md` (`## 3.` -> `## 8.`).
- **Evidence (`SOURCE_OBSERVED`):** Reconciled in [`PRD.md`](../../specification-baseline/product/PRD.md) (`## 1.`..`## 11.`), [`REQUIREMENTS_TRACEABILITY.md`](../../specification-baseline/product/REQUIREMENTS_TRACEABILITY.md) (`## 1.`..`## 5.`, `§3.1` `37` `FEAT-*` + `§3.2` `50` QA IDs mapped to `50` `EM-*` rows, `58/58` `BR-*` [`53` non-I18N + `5` `BR-I18N-01..05`, verified in `DOC-MIG-09`], `14/14` `J-*`), [`RTM_SCHEMA_AND_COMPLETENESS_RULES.md §3`](../../specification-baseline/product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md#3-legacy-test-id-compatibility-rule-conf-17), [`ROADMAP_AND_TASK_REGISTRY.md`](../../specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md) (`43` bounded tasks, `0` DAG cycles, `38/38` hardening/multiscript IDs), and [`MIGRATION_SESSION_REPORT_DOC-MIG-08.md`](MIGRATION_SESSION_REPORT_DOC-MIG-08.md).
- **Resolution (`DOC-MIG-04`..`DOC-MIG-08`):** Legacy test IDs (`37` `FEAT-*` + `50` QA IDs) are preserved untouched in code/tests and bidirectionally cross-mapped in `product/REQUIREMENTS_TRACEABILITY.md`, heading numbering across all `docs/specification-baseline/**/*.md` files (`H2` & `H3`) has `0` skips, `DOC-MIG-05` resolved all `45` `PENDING_DOC_MIG_05` pointers against `74` `SCR-*` rows, `DOC-MIG-06` resolved all `26` `PENDING_DOC_MIG_06` / `REQUIRED_IN_DOC_MIG_06` pointers (`0` remaining), `DOC-MIG-07` reconciled all `43` bounded tasks (`0` dangling IDs, `38/38` hardening/multiscript IDs, `0` remaining `PENDING_DOC_MIG_07`), and `DOC-MIG-08` verified `0` broken relative links/anchors, `0` `file:///` links, `100%` `docs/README.md` navigation coverage, and `0` RTM<->Roadmap task-set mismatches across all `50` `EM-*` rows.
