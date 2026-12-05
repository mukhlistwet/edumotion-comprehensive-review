# Implementation Status — EduMotion v2.1

**Last updated:** 2026-12-05 (Product Owner Sign-Off recorded on `main` commit `2e14877`)
**Pinned Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)
**Migration Wave:** `DOC-MIG-09` + Product Owner Sign-Off Complete (`docs/edumotion-v2.1-migration`)
**Overall:** OWNER SIGNED OFF FOR BOUNDED SECURITY AUDITS (`EM-000b..e`) & CONDITIONAL P0 HARDENING (`NO-GO` for v2.1 feature expansion until P0 completes)
**Runtime implementation authorization:** **`NOT_AUTHORIZED`** for v2.1 feature expansion (`EM-000b..e` docs/repro audits **AUTHORIZED NOW**; P0 hardening queue **CONDITIONALLY AUTHORIZED** after `EM-000b..e` complete — `OWNER_DECISION` `2026-12-05` under [`CONF-03`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03))

---

## 1. Dual-Track Readiness Separation (`CONF-03`)

This document separates verified Phase 1–4 baseline facts from unverified/open v2.1 target hardening and scope expansion so historical `RELEASE READY` claims never override unresolved security, visual, or Product Owner gates.

### Track A — Implemented Phase 1–4 Baseline (`CODE_OBSERVED` / `TEST_VERIFIED` at `48394156`)

- **Monorepo Workspaces (`6`):**
  - `@edumotion/design-tokens`: canonical color palette, non-color semantic states, typography, `4px` spacing (`packages/design-tokens/`).
  - `@edumotion/domain`: `9` pure JS domain modules (`enums`, `rbac-engine`, `journey-engine`, `question-engine`, `mastery-engine`, `gamification-engine`, `assessment-engine`, `ai-pipeline`, `state-machines`) with zero DOM/storage coupling (`packages/domain/`).
  - `@edumotion/services`: `12` domain service facades (`SERVICE_NAMES`), versioned deterministic JSON v1 fixtures (`8` files, `17` personas across `14` roles), Mock Adapter, and portable HTTP Adapter with Bearer + single-flight refresh (`packages/services/`).
  - `@edumotion/web`: React 19 + Vite 8 + Tailwind CSS v4 + KaTeX with `57` explicit Web routes + `*` fallback (`AppRouter.jsx`), `React.lazy`, `6` Journey renderers, and `14` interactive Question renderers (`apps/web/`).
  - `@edumotion/mobile`: React Native + Expo with `8` screens (`MobileScreens.jsx`), `EXPO_PUBLIC_API_BASE_URL`, `SecureStore` abstraction, and `vite.mobile` preview (`apps/mobile/`).
  - `@edumotion/api`: LoopBack 4 (`@loopback/rest`) + Express alternative portability host (`express-alt-app.js`), `86` OpenAPI `3.0.3` paths (`contracts/openapi-v1.yaml`), `58` PostgreSQL tables (`001_canonical_schema.sql`) + `2` append-only PL/pgSQL triggers (`002_indexes_and_guards.sql`), `scrypt`, rotated refresh tokens, magic-bytes upload validation, and transactional outbox (`apps/api/`).
- **Verified Automated Evidence at `48394156` (`REV-03` Honest Caveats Intact):**
  - Live `npm test` (`vitest run`) executed `2026-12-01` during `DOC-MIG-04`: **`10/10` test files, `44/44` tests PASS, exit code `0`** ([`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md)). `4` of `50` legacy QA IDs (`JRN-014`, `QST-005`, `QST-006`, `QST-007`) are covered behaviorally across `canonical-schemas.test.js`, `adapter-parity-and-rbac.test.js`, `renderers-and-mobile.test.jsx`, and Phase 4 E2E rather than literal ID strings in `qa-acceptance-domain.test.js`.
  - Historical Phase 1–4 gate approvals (`2026-11-24`) and Playwright runs (`8/8` mock E2E, `2/2` real-backend E2E, `21` `react-native-web` PNG screenshots) are preserved for audit provenance in [`docs/migration/archive/phase-1-4/`](../../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) (Playwright E2E was not re-run in `DOC-MIG-01..09`; `63/74` routes/screens remain `NOT_VISUALLY_VERIFIED`).
- **Explicit Environment Caveats (`ASM-DEC-02`, `ASM-DEC-09` — Unsoftened):**
  - `ASM-DEC-02`: Mobile visual captures (`390x844`) ran on `vite.mobile` (`react-native-web`) preview; native Android `.apk` / iOS `.ipa` hardware/emulator builds are `NOT_VERIFIED` (queued `EM-021`).
  - `ASM-DEC-09`: Local Windows test runs executed on `@electric-sql/pglite` (WASM PostgreSQL) rather than an external PostgreSQL 16 server daemon (backup/restore drill queued `EM-021`).

### Track B — Security Audits (`AUTHORIZED`), P0 Hardening (`CONDITIONALLY AUTHORIZED`) & v2.1 Expansion (`NO-GO` / `NOT_AUTHORIZED`)

Per **`OWNER_DECISION` (`2026-12-05`)**:
1. **Bounded Security Reproduction Audits (`EM-000b`, `EM-000c`, `EM-000d`, `EM-000e`) — `AUTHORIZED NOW`:** Docs & isolated reproduction only (`1` task per fresh session via [`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`](../prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md)) for `VF-08..11` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED` in [`research/SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md)).
2. **P0 Hardening Queue (`CONF-07`, `CONF-08`, `CONF-12`) — `CONDITIONALLY AUTHORIZED` (after `EM-000b..e` complete):** `1` task per fresh session via [`03_ONE_TASK_IMPLEMENTATION_PROMPT.md`](../prompts/03_ONE_TASK_IMPLEMENTATION_PROMPT.md) in sequence `EM-002 -> EM-002b -> EM-004 -> EM-003 -> EM-005`, then `EM-001 -> EM-001b -> EM-011 -> EM-012 -> EM-014b` (plus early `EM-005b` prioritized per `CONF-11`).
3. **v2.1 Feature Expansion (`EM-006..009`, `EM-012b..e`, `EM-013..021`) — `NO-GO / NOT_AUTHORIZED`:** Remains blocked until `EM-000b..e` and P0 security hardening complete. Owner decisions [`CONF-03..06`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), and [`OPEN-001..012`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15) are recorded (`2026-12-05`): preserve all `18` capabilities, retain `14` roles for P0, select Option A PostgreSQL Outbox, set **Proprietary** license + pre-distribution notices, approve `21` baseline PNGs while queuing `EM-020` (`63` routes) & `EM-021` (native mobile + external PostgreSQL 16), and defer LMS/CBT/Phase 6 multiscript behind P0 hardening.

---

## 2. Status Definitions

- `NOT_STARTED`: no relevant work/evidence exists.
- `PARTIAL`: limited inspection or draft artifacts exist, but evidence/coverage is incomplete.
- `PRELIMINARY`: observations exist but are not independently reproduced or fully reviewed.
- `IN_REVIEW`: evidence is collected and awaiting owner/independent review.
- `APPROVED`: owner has explicitly accepted the specific artifact/decision.
- `BLOCKED`: unresolved dependency, missing evidence, or decision prevents progress.
- `VERIFIED`: reproducible evidence supports the stated claim and review conditions are met.

---

## 3. Current Status Matrix (`DOC-MIG-07` Reconciled)

| Area | Status | What This Actually Means | Next Evidence / Action |
|---|---|---|---|
| EduMotion current-code inventory | `VERIFIED` *(baseline docs)* / `PARTIAL` *(63 routes unverified)* | `18/18` current capabilities grounded at SHA `48394156` with `44/44` Vitest pass and `74` `SCR-*` rows (`57+1` Web, `8` Mobile, `8` Proposed). `21` PNGs approved (`OPEN-012`); `63` routes `NOT_VISUALLY_VERIFIED` + `ASM-DEC-02`/`09` caveats intact. | Execute `EM-020` (`63` routes) & `EM-021` (native mobile + Postgres 16) in P7 certification. |
| EduMotion security review | `PRELIMINARY` (`RISK_PATH_CONFIRMED`) | `VF-01..11` pinned to `48394156` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED`). Hardening specs `CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*`, `OPS-OUTBOX-*` written (`DOC-MIG-06`). | **`EM-000b..e` AUTHORIZED NOW (`2026-12-05`)** — start `EM-000b` via `05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`. |
| Public reference research | `APPROVED` *(clean-room only, `CONF-14`)* | `17` candidate repos normalized to `PUBLICLY_DOCUMENTED / NOT_INSPECTED`; zero unpinned "live-audited" overclaims remain. | Keep clean-room only; do not run `EM-000g` unless a specific repo is selected (`CONF-14` `2026-12-05`). |
| Reference source audit | `DEFERRED` *(clean-room only)* | Zero deep per-repo code audits run (`NOT_ADOPTED`). | Only run `EM-000g` if Owner later selects a repo for code/asset intake. |
| License / reuse audit | `APPROVED` *(`CONF-14` Proprietary)* | All `17` cataloged repos have visible license signals logged; Owner decided **Proprietary** repo license (`2026-12-05`). | Add root `LICENSE`, `SECURITY.md`, & `THIRD_PARTY_NOTICES` before distribution or font bundling. |
| Current product capability baseline | `APPROVED` (`48394156`, `CONF-04`) | All `18` capabilities (`0` `UNKNOWN`) grounded in `CODE_OBSERVED` / `TEST_VERIFIED` evidence in `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`. | Preserved intact (`CONF-04`/`05` signed off `2026-12-05`). |
| PRD / journeys / business rules | `APPROVED` *(baseline + P0 scope; expansion staged)* | `PRD.md`, `USER_JOURNEYS.md` (`J-01..14`), `BUSINESS_RULES.md` (`58` `BR-*`), and `DECISIONS_AND_OPEN_QUESTIONS.md` (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`) signed off `2026-12-05`. | Keep `8` LMS/CBT/RTL screens & Phase 6 multiscript gated behind P0 hardening. |
| Requirements traceability | `APPROVED` *(`DOC-MIG-09` + Owner Sign-Off)* | `50` `EM-*` rows, `0` blank cells, `58/58` `BR-*` (`53` non-I18N + `5` `BR-I18N-01..05`), `14/14` `J-*`, `37` `FEAT-*` + `50` QA IDs (`4` cross-suite behavioral caveat `REV-03`), `0` dangling task IDs (`CONF-17` `RESOLVED`). | Traceability gate closed (`2026-12-05`). |
| UX/UI and visual baseline | `PARTIAL` *(`21` PNGs approved `OPEN-012`; `63` `NOT_VISUALLY_VERIFIED`)* | `74` `SCR-*` rows, `10` anchored mini-specs, `21/21` `react-native-web` PNGs approved as baseline (`ASM-DEC-02`), `63` `NOT_VISUALLY_VERIFIED`, `0` RTL/OFL fonts (`VF-07`). | Queue `EM-020` (Playwright `63` routes) & `EM-021` (native mobile); defer RTL UI to Phase 6 (`CONF-11`). |
| Architecture / ERD / API / hardening | `APPROVED` *(Option A PG Outbox, `CONF-09`)* | `58` SQL tables + `2` triggers, `86` OpenAPI paths, `14` outbox events, state machines, `ADR-TECH-001` Option A approved (`2026-12-05`), `I18N-NORM-01..05` reconciled. | Execute P0 hardening after `EM-000b..e` (remove unused `redis:7-alpine`). |
| Task registry / protocol / prompts | `APPROVED` *(`DOC-MIG-09` + Owner Sign-Off)* | `43` single-session bounded tasks (`ROADMAP_AND_TASK_REGISTRY.md`), FE-first/portability `EXECUTION_PROTOCOL.md`, and stage-separated `prompts/00..08` + `ALL_AGENT_PROMPTS.md` (`9/9` synced). | Next session: `EM-000b` (`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`). |
| Runtime implementation | **`NOT_AUTHORIZED`** *(v2.1 expansion)* | Phase 1–4 runtime frozen at `48394156`. **`EM-000b..e` AUTHORIZED NOW**; P0 hardening **CONDITIONALLY AUTHORIZED** post-`EM-000b..e`; v2.1 feature expansion **`NO-GO / NOT_AUTHORIZED`**. | Complete `EM-000b -> EM-000c -> EM-000d -> EM-000e` (1 task/session), then execute P0 sequence. |

---

## 4. Finding Status Policy

Use [`research/SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md) as the sole status source for `VF-*` findings. Do not label a finding `CONFIRMED` solely because a code pattern was observed. Distinguish:

1. `CODE_OBSERVED` — the code pattern is present at a pinned commit.
2. `RISK_PATH_CONFIRMED` — a reachable call path or deployment configuration makes the pattern relevant.
3. `REPRODUCED` — an automated/manual test demonstrates the failure.
4. `EXPLOITABILITY_REVIEWED` — realistic attacker preconditions and impact are assessed.
5. `REMEDIATED` — fix plus regression test is merged/verified.
6. `ACCEPTED_RISK` — explicit owner/security approval records the remaining risk.

---

## 5. Update Rules

Every status update must include date, actor/agent, repository HEAD SHA, evidence link/path, exact test command and exit code where applicable, and owner decision where approval is required. Do not use percentages unless the denominator and counting method are explicit.
