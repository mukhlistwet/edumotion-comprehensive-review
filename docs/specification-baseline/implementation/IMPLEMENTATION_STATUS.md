# Implementation Status — EduMotion v2.1

**Last updated:** 2026-12-05
**Pinned Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)
**Migration Wave:** `DOC-MIG-09` Complete (`docs/edumotion-v2.1-migration` — Documentation Baseline: `READY_FOR_OWNER_REVIEW`)
**Overall:** DOCUMENTATION BASELINE `READY_FOR_OWNER_REVIEW` (`NO-GO` for unapproved v2.1 runtime expansion)
**Runtime implementation authorization:** **`NOT_AUTHORIZED`** *(fail-closed under [`CONF-03`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03))*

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
- **Verified Automated Evidence at `48394156`:**
  - Live `npm test` (`vitest run`) executed `2026-12-01` during `DOC-MIG-04`: **`10/10` test files, `44/44` tests PASS, exit code `0`** ([`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md)).
  - Historical Phase 1–4 gate approvals (`2026-11-24`) and Playwright runs (`8/8` mock E2E, `2/2` real-backend E2E, `21` PNG screenshots) are preserved for audit provenance in [`docs/migration/archive/phase-1-4/`](../../migration/archive/phase-1-4/PHASE-4-INTEGRATION-COMPLETION-REPORT.md) (`phase-gates.md`, `implementation-status.md`, `PHASE-4-INTEGRATION-COMPLETION-REPORT.md`).
- **Explicit Environment Caveats (`ASM-DEC-02`, `ASM-DEC-09`):**
  - `ASM-DEC-02`: Mobile visual captures (`390x844`) ran on `vite.mobile` (`react-native-web`) preview; native Android `.apk` / iOS `.ipa` hardware/emulator builds are `NOT_VERIFIED`.
  - `ASM-DEC-09`: Local Windows test runs executed on `@electric-sql/pglite` (WASM PostgreSQL) rather than an external PostgreSQL 16 server daemon.

### Track B — v2.1 Hardening & Target Expansion (`NO-GO` / `NOT_AUTHORIZED`)

Runtime implementation of v2.1 hardening or LMS/CBT/multiscript expansion remains **`NOT_AUTHORIZED`** until:
1. **Security & Assessment Hardening (`VF-01..11`):** Source-path audit in [`research/SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md) confirmed **`7` `RISK_PATH_CONFIRMED`** (`VF-01, VF-02, VF-04, VF-08, VF-09, VF-10, VF-11`), **`4` `CODE_OBSERVED`** (`VF-03, VF-05, VF-06, VF-07`), and `0` live-reproduced exploits (`REPRODUCED`). Bounded audit/remediation tasks `EM-000b..e`, `EM-001`, `EM-001b`, `EM-002`, `EM-002b`, `EM-003`, `EM-004`, `EM-005b`, `EM-011`, `EM-012`, `EM-014b` must execute under explicit task authorization.
2. **Unresolved Product Owner Decisions (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`):** Combined readiness sign-off (`CONF-03`), target LMS/CBT scope (`CONF-04`), legacy ADR/assumption re-confirmation (`CONF-05`), proposed role additions (`CONF-06` / `OPEN-003`), PostgreSQL Outbox vs Redis/BullMQ (`CONF-09` / `ADR-TECH-001`), multiscript & religious-corpus governance (`CONF-11` / `OPEN-001` / `OPEN-008`), repository `LICENSE`/`NOTICE` (`CONF-14`), and visual screen approval (`OPEN-012` across `21` existing PNGs and `63` `NOT_VISUALLY_VERIFIED` routes) remain `OPEN`.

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
| EduMotion current-code inventory | `VERIFIED` *(baseline docs)* / `PARTIAL` *(v2.1 `EM-000a`)* | `18/18` current capabilities grounded at SHA `48394156` with `44/44` Vitest pass and `74` `SCR-*` rows (`57+1` Web, `8` Mobile, `8` Proposed). | Independent review complete (`DOC-MIG-09` -> [`READY_FOR_OWNER_REVIEW`](../../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md)); visual sign-off (`OPEN-012`) pending Owner. |
| EduMotion security review | `PRELIMINARY` (`RISK_PATH_CONFIRMED`) | `VF-01..11` pinned to `48394156` (`7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED`). Hardening specs `CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*`, `OPS-OUTBOX-*` written (`DOC-MIG-06`). | Run bounded reproduction audits `EM-000b..e` (`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`) once authorized. |
| Public reference research | `PARTIAL` (`CONF-16` `RESOLVED`) | `17` candidate repos normalized to `PUBLICLY_DOCUMENTED / NOT_INSPECTED`; zero unpinned "live-audited" overclaims remain. | Execute `EM-000g` (`01_REFERENCE_REPOSITORY_AUDIT_PROMPT.md`) with 40-char commit SHAs if external reuse is needed. |
| Reference source audit | `NOT_STARTED` | Zero deep per-repo code audits run yet (`NOT_ADOPTED`). | One report per selected repo/capability if Owner approves external reference intake. |
| License / reuse audit | `PARTIAL` | All `17` cataloged repos have visible license signals logged; root repo still lacks `LICENSE`, `NOTICE`, `SECURITY.md`, `THIRD_PARTY_NOTICES` (`CONF-14`). | Owner decision on repo `LICENSE` (`CONF-14`) & file-level font/dependency notices before multiscript build. |
| Current product capability baseline | `VERIFIED` (`48394156`) | All `18` capabilities (`0` `UNKNOWN`) grounded in `CODE_OBSERVED` / `TEST_VERIFIED` evidence in `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`. | Owner confirmation of `PRESERVE` scope (`CONF-04`, `CONF-05`). |
| PRD / journeys / business rules | `IN_REVIEW` | `PRD.md`, `USER_JOURNEYS.md` (`J-01..14`), `BUSINESS_RULES.md`, and `DECISIONS_AND_OPEN_QUESTIONS.md` (`ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, `OPEN-001..012`) harmonized. | Owner decisions on `CONF-04..06`, `CONF-11`, `OPEN-001..012`. |
| Requirements traceability | `IN_REVIEW` | `50` `EM-*` rows, `0` blank cells, `58/58` `BR-*` (`53` non-I18N + `5` `BR-I18N-01..05`), `14/14` `J-*`, `37` `FEAT-*` + `50` QA IDs cross-mapped, `0` remaining `PENDING_DOC_MIG_*` markers, `0` dangling task IDs (`CONF-17` `RESOLVED` in `DOC-MIG-08`, corrected & verified in `DOC-MIG-09`). | Independent review complete ([`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](../../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md)); awaiting Owner sign-off (`CONF-03..06`, `OPEN-001..012`). |
| UX/UI and visual baseline | `IN_REVIEW` | `74` `SCR-*` rows, `10` anchored mini-specs, `21/21` existing PNGs mapped (`ASM-DEC-02` caveat), `63` `NOT_VISUALLY_VERIFIED`, `0` RTL/OFL fonts (`VF-07`). | Owner visual sign-off (`OPEN-012`) & RTL/font scope decision (`OPEN-008`). |
| Architecture / ERD / API / hardening | `IN_REVIEW` | `58` SQL tables + `2` triggers, `86` OpenAPI paths, `14` outbox events, state machines, `ADR-TECH-001`, and `I18N-NORM-01..05` reconciled (`DOC-MIG-06`). | Owner ADR sign-off on `CONF-09` (`ADR-TECH-001`) & `CONF-11`. |
| Task registry / protocol / prompts | `IN_REVIEW` | `43` single-session bounded tasks (`ROADMAP_AND_TASK_REGISTRY.md`), FE-first/portability `EXECUTION_PROTOCOL.md`, and stage-separated `prompts/00..08` + `ALL_AGENT_PROMPTS.md` (`9/9` synced); `EM-000h` `COMPLETE` (`DOC-MIG-08`). | Independent review complete ([`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](../../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md)); awaiting Owner sign-off (`CONF-03`). |
| Runtime implementation | **`NOT_AUTHORIZED`** | Phase 1–4 runtime frozen at `48394156`; v2.1 hardening/expansion blocked pending explicit Owner sign-off (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`). | Complete Owner Decision Review & bounded docs-only security audits `EM-000b..e` once authorized. |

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
