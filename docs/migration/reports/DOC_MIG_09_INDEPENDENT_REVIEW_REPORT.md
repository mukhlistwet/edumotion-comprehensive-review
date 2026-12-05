# `DOC-MIG-09` — Independent Specification Gap & Final Release Review Report

- **Review Role:** Independent Reviewer & Release Gate (`08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md` — non-author adversarial audit)
- **Review Date:** `2026-12-05`
- **Migration Branch:** `docs/edumotion-v2.1-migration`
- **Pinned Runtime Codebase Baseline SHA:** `48394156c20c6eee9fa0082a7247515541bf93ce` (`2026-11-25`)
- **Original v2.1 Pack `MANIFEST.json`:** Preserved untouched (`36/36` entries; LF SHA-256 `e39b6f6ace21c560988da947c3b1d98f232b791ec2f34a5676db64e2c7cae8e5`)
- **Canonical Harmonized Docs Checksum Manifest:** [`DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json)

---

## 1. Release Gate Verdict

| Dimension | Verdict | Operational Meaning |
|---|---|---|
| **Documentation Baseline Status** | **`READY_FOR_OWNER_REVIEW`** | All `9` documentation migration waves (`DOC-MIG-01`..`DOC-MIG-09`) are complete, internally consistent, bidirectionally traced, and free of broken links, anchors, or competing `"RELEASE READY"` claims. |
| **Documentation Gate (`DOC-MIG-09`)** | **`CONDITIONAL GO`** | Approved for **Product Owner Decision Review** and **bounded docs-only audit sessions** (`EM-000b..e` security reproduction audits and `EM-000g` reference repo audits once authorized). |
| **v2.1 Runtime Feature Implementation** | **`NO-GO` / `NOT_AUTHORIZED`** | **NEVER self-promoted to `APPROVED_FOR_IMPLEMENTATION`.** Runtime feature expansion and unapproved target changes remain blocked behind unresolved Owner gates (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`) and P0 security/integrity remediation (`VF-01..11`, `CONF-07`, `CONF-08`, `CONF-12`). |

---

## 2. Independent Adversarial Audit Findings (`REV-01`..`REV-05`)

Every finding below was independently verified against repository files on disk and runtime code at commit `48394156c20c6eee9fa0082a7247515541bf93ce`:

| Finding ID | Severity | Status | Evidence & Observation | Consequence | Recommendation / Disposition | Owner Decision Needed? | Affected IDs | Blocks Implementation? |
|---|---|---|---|---|---|---|---|---|
| **`REV-01`** | `LOW` *(Editorial)* | **`FIXED` in `DOC-MIG-09`** | [`BUSINESS_RULES.md`](../../specification-baseline/product/BUSINESS_RULES.md) defines **`58`** unique `BR-*` rules (`53` non-I18N + `5` `BR-I18N-01..05`), and **`58/58`** are traced in [`REQUIREMENTS_TRACEABILITY.md`](../../specification-baseline/product/REQUIREMENTS_TRACEABILITY.md). `DOC-MIG-08`'s regex `BR-[A-Z]+-\d+` skipped `BR-I18N-*` because `I18N` contains digits `18`, under-reporting `53/53`. | Understated traced business-rule coverage by 5 rules (`BR-I18N-01..05`). | Fixed active baseline summaries in `REQUIREMENTS_TRACEABILITY.md`, `IMPLEMENTATION_STATUS.md`, `V2_1_CHANGELOG_AND_MERGE_GUIDE.md`, `DOC_MIG_01_CONFLICT_REGISTER.md`, `LEGACY_TO_V21_MAPPING.md`, and `docs/README.md` to report **`58/58` `BR-*` (`53` non-I18N + `5` `BR-I18N-01..05`)**. | **NO** | `BR-I18N-01..05`, `CONF-17` | **NO** |
| **`REV-02`** | `LOW` *(Editorial)* | **`FIXED` in `DOC-MIG-09`** | Active docs still held minor stale wave/path strings (`docs/README.md:12` awaiting `08..09`; `PRD.md:15,27` scheduled `DOC-MIG-06` & `docs/AUTH-RBAC...` display label; `CURRENT_PRODUCT_CAPABILITY_BASELINE.md:5` pending `DOC-MIG-05`; `SCREEN_COVERAGE_REGISTER.md:186` pending `DOC-MIG-06`; `README_FIRST.md`, `AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`, `ROADMAP_AND_TASK_REGISTRY.md`, `README.md`). | Could confuse readers about whether `DOC-MIG-05..09` finished or where archived files live. | Updated all stale wave/path mentions objectively without modifying any runtime evidence or Owner gate statuses (`EM-000`, `EM-000a`, `EM-000f` remain conservatively `PARTIAL`). | **NO** | `CONF-17`, `EM-000`, `EM-000a`, `EM-000f` | **NO** |
| **`REV-03`** | `MEDIUM` *(Verification Honesty Caveat)* | **`OPEN`** *(Residual Risk)* | 1) `4` of `50` legacy QA IDs (`JRN-014`, `QST-005`, `QST-006`, `QST-007`) are verified behaviorally via `canonical-schemas.test.js`, `adapter-parity-and-rbac.test.js`, `renderers-and-mobile.test.jsx`, and Phase 4 Playwright E2E rather than literal test-name strings in `qa-acceptance-domain.test.js`. 2) Playwright E2E (`test:e2e`, `test:e2e:integration`) was not re-run during `DOC-MIG-01..09`. 3) `63/74` routes/screens remain `NOT_VISUALLY_VERIFIED`. 4) `21/21` PNGs carry `ASM-DEC-02` (`react-native-web` `390x844`; native iOS/Android builds `NOT_VERIFIED`). 5) Local Vitest runs used `@electric-sql/pglite` (`ASM-DEC-09`; external PostgreSQL 16 server backup/restore drill pending `EM-021`). | Over-interpreting Phase 4 artifacts as full multi-device / production Postgres certification would misstate test coverage. | Caveats remain explicitly disclosed in `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`, `SCREEN_COVERAGE_REGISTER.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`, and `IMPLEMENTATION_STATUS.md`. Re-verify during `EM-020` and `EM-021`. | **YES** (`OPEN-012` visual sign-off) | `ASM-DEC-02`, `ASM-DEC-09`, `OPEN-012`, `EM-000f`, `EM-020`, `EM-021` | **Blocks P7 certification** (`EM-020`/`021`), **NOT** `READY_FOR_OWNER_REVIEW` |
| **`REV-04`** | `CRITICAL` *(Security & Integrity Blockers)* | **`OPEN`** *(Fail-Closed)* | Independent line-by-line spot-check at `48394156` confirmed exact code presence of all `11` findings in [`SECURITY_FINDINGS_REGISTER.md`](../../specification-baseline/research/SECURITY_FINDINGS_REGISTER.md) (`7` `RISK_PATH_CONFIRMED`: `VF-01, 02, 04, 08, 09, 10, 11`; `4` `CODE_OBSERVED`: `VF-03, 05, 06, 07`; `0` fabricated `REPRODUCED`). Hardening specs (`CFG-FAIL-01..05`, `SEC-NEG-01..12`, `ASM-SNAP-01..04`, `ASM-RACE-01..06`, `AI-HARD-01..03`, `OPS-OUTBOX-01..03`, `I18N-NORM-01..05`) are written and mapped to bounded tasks. | Production deployment or unhardened v2.1 expansion risks demo-auth bypass, hardcoded JWT secret, cross-tenant AI/assessment BOLA, draft question leakage, autosave/expiry races, missing `Dockerfile`, and silent AI/outbox failures. | Keep `VF-01..11` strictly non-`REPRODUCED` until isolated reproduction runs (`EM-000b..e`) execute; enforce P0 remediation (`EM-001`, `EM-001b`, `EM-002`, `EM-002b`, `EM-003`, `EM-004`, `EM-011`, `EM-012`, `EM-014b`) before any v2.1 feature expansion. | **YES** (authorize `EM-000b..e` + P0 queue; `CONF-09` for `VF-06`) | `VF-01..11`, `CONF-07`, `CONF-08`, `CONF-09`, `CONF-12` | **YES — Blocks v2.1 runtime expansion** |
| **`REV-05`** | `HIGH` *(Governance & Product Scope Gates)* | **`OPEN`** *(Fail-Closed)* | `7` Owner-decision conflicts (`CONF-03`, `CONF-04`, `CONF-05`, `CONF-06`, `CONF-09`, `CONF-11`, `CONF-14`) and `12` product questions (`OPEN-001..012`) remain explicitly `OPEN`. All `17` external reference repos remain `PUBLICLY_DOCUMENTED / NOT_INSPECTED` (unpinned discovery URLs, `0` `"Live-Audited"` overclaims). Root repo still has `0` `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES`, `SECURITY.md`, `CONTRIBUTING.md`, or `CHANGELOG.md`. | Starting v2.1 LMS/CBT/multiscript build without Owner answers risks silent scope drift, RBAC mismatch, copyleft contamination, or missing legal notices. | Hold runtime expansion fail-closed until Owner completes the Sign-Off Checklist in Section 6; execute `EM-000g` with 40-char commit SHAs before any external code/asset/font intake. | **YES** | `CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012` | **YES — Blocks v2.1 feature implementation** |

---

## 3. 10-Point `08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md` Compliance Scorecard

| # | Audit Dimension | Independent Verification Evidence | Result |
|---|---|---|---|
| 1 | **Evidence & Honesty** | Runtime pinned to `48394156c20c6eee9fa0082a7247515541bf93ce` (`0` non-doc diffs); `0` fabricated `REPRODUCED` tags; `17/17` external repos labeled `PUBLICLY_DOCUMENTED / NOT_INSPECTED` (`CONF-16` `RESOLVED`); `ASM-DEC-02` & `ASM-DEC-09` environment caveats explicitly preserved. | **`PASS`** |
| 2 | **Product Preservation** | `18/18` capabilities grounded `CODE_OBSERVED` / `TEST_VERIFIED` (`0` `UNKNOWN`) in [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../../specification-baseline/product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md); `ADR-001..010`, `ASM-DEC-01..10`, and `LEG-OPEN-01..05` preserved in [`DECISIONS_AND_OPEN_QUESTIONS.md`](../../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md). | **`PASS`** |
| 3 | **Requirements & Traceability** | `50/50` unique `EM-*` rows, `0` blank cells, `37/37` `FEAT-*` IDs, `50/50` QA IDs (`46` literal in `qa-acceptance-domain.test.js` + `4` cross-suite behavioral IDs noted in `REV-03`), `0` dangling task/screen/test IDs. | **`PASS`** |
| 4 | **Journeys & Business Rules** | `14/14` journeys (`J-01..14`) and **`58/58`** unique business rules (`53` non-I18N + `5` `BR-I18N-01..05`) traced in RTM with happy, error, permission, retry, and recovery paths. | **`PASS`** |
| 5 | **Design & Visual Coverage** | `74/74` unique `SCR-*` rows (`57` explicit Web + `*`, `8` Mobile, `8` Proposed), `21/21` on-disk PNGs indexed, `63` `NOT_VISUALLY_VERIFIED` disclosed, `AppRouter.jsx` `CONF-06` guard nuance documented, `0` RTL/OFL fonts (`VF-07`) disclosed. | **`PASS`** |
| 6 | **Architecture & Data Model** | Ground-truth verified at `48394156`: `58` SQL tables + `2` append-only triggers, `86` OpenAPI paths, `14` outbox events (`9` emitted in `apps/api/src/` + `5` contract-only), `ADR-TECH-001` (`CONF-09`), state machines, additive migration/rollback. | **`PASS`** |
| 7 | **Security & Assessment Integrity** | `VF-01..11` verified line-for-line against `apps/` & `packages/` source (`auth-service.js:L12`, `tokens.js:L4`, `docker-compose.yml:L30-35`, `ai-service.js:L66-120,355-366`, `question-engine.js:L679`, `outbox-worker.js:L29-48`, `assessment-service.js:L45-225`); `CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `OPS-OUTBOX-*` specified. | **`PASS`** |
| 8 | **AI Governance** | `VF-04` defects & `VF-08` ownership gaps documented honestly; `AI-HARD-01..03`, `OPEN-006`/`007` fail-closed, deterministic verifier, `$1.00` run cap, and `ADR-PROD-002` draft-only rule intact. | **`PASS`** |
| 9 | **Multiscript & Religious Corpus** | Raw-text preservation, versioned `NFC`/harakat profiles (`I18N-NORM-01..05`), regional scripts, religious corpus provenance (`OPEN-001`, `EM-016b`), and mandatory OFL + `THIRD_PARTY_NOTICES` license gates intact (`CONF-11` fail-closed). | **`PASS`** |
| 10 | **Execution Readiness & Hygiene** | `43/43` bounded acyclic tasks (`0` DAG cycles, `0` RTM<->Roadmap mismatches), `9/9` prompts verbatim-synced, `0` UTF-8/fence errors, `0` broken relative links/anchors, `0` `file:///` links, `100%` `docs/README.md` nav coverage (`0` unlinked files), 0 active competing `RELEASE READY` docs outside archive, `MANIFEST.json` untouched, `.zip` unstaged. | **`PASS`** |

---

## 4. Forward & Reverse Orphan Audit (`0` Orphans)

- **Forward Orphans (`0`):** Every capability (`18/18`), business rule (`58/58`), journey (`14/14`), requirement (`50/50`), legacy `FEAT-*` (`37/37`), QA scenario (`50/50`), screen (`74/74`), security finding (`11/11`), and hardening/multiscript test ID (`38/38`) maps forward into [`REQUIREMENTS_TRACEABILITY.md`](../../specification-baseline/product/REQUIREMENTS_TRACEABILITY.md) and [`ROADMAP_AND_TASK_REGISTRY.md`](../../specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md).
- **Reverse Orphans (`0`):** Every bounded task (`43/43`), on-disk screenshot (`21/21` PNGs under `tests/artifacts/`), and documentation file under `docs/` (`100%` linked from [`docs/README.md`](../../README.md)) traces back cleanly to its governing requirement, design row, or migration control artifact.

---

## 5. Residual Risks & Explicit Exit Criteria Before Runtime Implementation

1. **Residual Technical Risks (Queued, Not Yet Reproduced/Fixed):** `VF-01..11` (`CONF-07`, `CONF-08`, `CONF-12`), `ASM-DEC-02` (native iOS/Android device verification), `ASM-DEC-09` (external PostgreSQL 16 backup/restore drill), and `63/74` `NOT_VISUALLY_VERIFIED` routes.
2. **Residual Governance & Legal Risks (`OPEN`):** Unresolved Product Owner scope/policy choices (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`), unpinned external reference repos (`17/17` `NOT_INSPECTED`), and absent root `LICENSE` / `THIRD_PARTY_NOTICES`.
3. **Mandatory Exit Criteria to Transition Beyond `READY_FOR_OWNER_REVIEW`:**
   - **Step A (Owner Decisions):** Product Owner completes Section 6 below (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`).
   - **Step B (Bounded Security Reproduction Audits):** Execute `EM-000b..e` (`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`) to convert `VF-08..11` from `RISK_PATH_CONFIRMED` into isolated `REPRODUCED` / `REFUTED` test evidence.
   - **Step C (P0 Hardening Slice):** Authorize and complete `EM-001`, `EM-001b`, `EM-002`, `EM-002b`, `EM-003`, `EM-004`, `EM-005`, `EM-011`, `EM-012`, `EM-014b` before any new LMS/CBT/multiscript expansion (`EM-006..009`, `EM-012b..e`, `EM-016..019`).

---

## 6. Actionable Product Owner Decision & Sign-Off Checklist

The Product Owner is requested to record explicit decisions (`Approve` / `Option` / `Defer`) for each fail-closed gate below before authorizing v2.1 runtime execution:

### A. Conflict & Governance Gates (`CONF-*`)

| Gate ID | Priority | Decision Required | Recommended Option / Fail-Closed Default | Owner Decision (`[ ]`) |
|---|---|---|---|---|
| [`CONF-03`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-03) | `P0` | **Combined Readiness & Authorization Split:** Confirm Phase 1–4 baseline (`48394156`) preservation while keeping v2.1 target expansion `NOT_AUTHORIZED` until P0 security hardening (`CONF-07/08/12`) completes. | **Recommended:** Approve dual-track split; authorize **only** bounded audits `EM-000b..e` + P0 hardening first. | `[ ]` Approve dual-track / `[ ]` Other: ____ |
| [`CONF-04`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-04) | `P0` | **Core Product Identity & Scope Phasing:** Confirm preserving all `18` EduMotion capabilities (`6`-template Journey, `14` Math/Physics types, B2C+B2B+Family, Mastery vs XP, BK) and decide priority of the `8` unimplemented LMS/CBT/RTL target screens. | **Recommended:** Preserve all `18`; stage institutional LMS/CBT/RTL behind P0 hardening. | `[ ]` Preserve 18 + stage LMS / `[ ]` Defer LMS |
| [`CONF-05`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-05) | `P1` | **Legacy Decisions Re-Confirmation:** Re-confirm `ADR-001..010`, `ASM-DEC-01..10`, and provisional `LEG-OPEN-01..05` (`0 XP` replay, `release_at`, `$1.00` AI cap / 4-child limit, minor masking, KaTeX keypad) for v2.1. | **Recommended:** Re-confirm all `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05` as baseline invariants. | `[ ]` Re-confirm all / `[ ]` Override IDs: ____ |
| [`CONF-06`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-06) | `P0` | **RBAC Matrix (`14` Roles / `32` Perms) vs New Roles (`OPEN-003`):** Retain the `14` implemented roles (`enums.js`) + aliases, or add new `proctor` / tenant `curriculum_manager` / `examiner` roles; clarify `AppRouter.jsx` `/school/*` guard vs `homeroom_teacher`/`principal` grading (`SCREEN_COVERAGE_REGISTER.md §1.4`). | **Recommended:** Retain `14` roles for P0; add `proctor` only if CBT ops (`EM-012d`) are approved. | `[ ]` Retain 14 / `[ ]` Add roles: ____ |
| [`CONF-09`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-09) | `P2` | **Async Queue & Rate-Limiter Architecture (`ADR-TECH-001`):** Select **Option A** (PostgreSQL Outbox `FOR UPDATE SKIP LOCKED` + Postgres/Edge rate limit; remove unused `redis:7-alpine` from `docker-compose.yml`) vs **Option B** (adopt Redis + BullMQ in `apps/api`). | **Recommended:** **Option A** (PostgreSQL Outbox) initially to eliminate unused Redis footprint (`VF-06`). | `[ ]` Option A (PG) / `[ ]` Option B (Redis) |
| [`CONF-11`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-11) | `P1` | **Arabic RTL, Regional Scripts & Religious Corpus (`OPEN-001`, `OPEN-008`):** Decide whether Arabic (`strict_harakat` / `ignore_harakat`, RTL `<bdi>`, OFL fonts), Nusantara scripts, and Madrasah religious-corpus provenance are v2.1 release blockers or Phase 6 deferred scope. | **Recommended:** Defer UI/font rollout (`EM-016..017b`) to Phase 6; fix `VF-05` text comma bug (`EM-005b`) early. | `[ ]` Phase 6 / `[ ]` Release Blocker |
| [`CONF-14`](DOC_MIG_01_CONFLICT_REGISTER.md#conf-14) | `P1` | **Repository License, Governance & External Reference Policy:** Choose repo license (`PROPRIETARY` vs OSS `LICENSE` + `package.json`), authorize `THIRD_PARTY_NOTICES` inventory, and decide if any of the `17` external repos require `EM-000g` pinned-SHA audit. | **Recommended:** Add root `LICENSE` + `THIRD_PARTY_NOTICES` before any distribution/font bundling; keep `17` repos clean-room reference only. | `[ ]` Proprietary / `[ ]` OSS: ____ / `[ ]` Run `EM-000g` on: ____ |

### B. Product & Policy Open Questions (`OPEN-001`..`OPEN-012`)

| ID | Decision Topic | Concrete Choice Needed from Product Owner | Owner Decision (`[ ]`) |
|---|---|---|---|
| `OPEN-001` | Institution types in first release (`SD/SMP/SMA/Univ`, `B2C`, `Bimbel`, `Madrasah MI/MTs/MA`) | Confirm Phase 1–4 segments (`SD/SMP/SMA/Univ` + `B2C` + `Bimbel`) vs adding Madrasah + religious corpus (`EM-016b`). | `[ ]` Current / `[ ]` + Madrasah |
| `OPEN-002` | Mandatory curriculum frameworks & versions | Keep seeded `MERDEKA`, `CAMBRIDGE`, `IB_DP` (`Matematika`, `Fisika`) vs dynamic crosswalks/non-STEM (`EM-006`). | `[ ]` Seeded 3 / `[ ]` Dynamic `EM-006` |
| `OPEN-003` | MVP role/permission matrix delta | Ties directly to `CONF-06` above (`14` roles vs `proctor` / tenant `curriculum_manager`). | `[ ]` Same as `CONF-06` |
| `OPEN-004` | Exam attempt, device lock, CBT room/token & offline policies | Define `max_attempts`, resume grace, single-tab lock (`EM-012c`), CBT room/proctor (`EM-012b/d`), offline buffer (`EM-012e`). | `[ ]` Core P0 hardening only / `[ ]` + Full CBT |
| `OPEN-005` | Mandatory question types at launch | Confirm keeping all `14` implemented STEM/interactive types (`ADR-006`) + whether Arabic/regional payloads extend them. | `[ ]` Keep all 14 / `[ ]` + Multiscript |
| `OPEN-006` | AI source ingestion file formats & limits | Approve allowed upload types (`PDF`, `DOCX`, `PPTX`, images), max MB, and malware/OCR constraints (`EM-014`). | `[ ]` Defer / `[ ]` Formats & Max MB: ____ |
| `OPEN-007` | Live AI provider vs local/deterministic inference | Approve external LLM API policy + PII redaction vs local/self-hosted model vs mock-only (`EM-015`). | `[ ]` Mock / `[ ]` External API / `[ ]` Local LLM |
| `OPEN-008` | Arabic & Nusantara regional script rollout | Ties directly to `CONF-11` (`Latn` + `Arab` + `Java/Sund/Bali/Batk/Bugi` priority). | `[ ]` Same as `CONF-11` |
| `OPEN-009` | Parent/guardian portal & minor consent (`LEG-OPEN-04`) | Confirm retaining `ParentPortalPage` + 4-child cap + `isMinor` leaderboard consent gate (`OPEN-009`). | `[ ]` Retain & enforce consent |
| `OPEN-010` | Dual B2C + Multi-tenant B2B & user school mobility | Confirm keeping `tenantId: null` B2C + multi-tenant B2B and define school transfer policy. | `[ ]` Confirm dual B2C+B2B |
| `OPEN-011` | Grade scales, weighting, attendance & report cards | Defer weighted term gradebook/attendance/appeals (`EM-007/013`) vs include in next release. | `[ ]` Defer / `[ ]` Prioritize `EM-007/013` |
| `OPEN-012` | Visual UI & Branding Sign-Off (`SCREEN_COVERAGE_REGISTER.md`) | Review `21` existing PNGs (`tests/artifacts/`) and authorize Playwright capture for the `63` `NOT_VISUALLY_VERIFIED` routes (`EM-020`) + native mobile build check (`ASM-DEC-02`). | `[ ]` Approve `21` PNGs & queue `EM-020` |

### C. Immediate Bounded Next-Step Authorization (Recommended)

| Action Package | Mode | Scope | Owner Sign-Off (`[ ]`) |
|---|---|---|---|
| **Authorize `EM-000b`, `EM-000c`, `EM-000d`, `EM-000e`** | Docs & Isolated Reproduction **ONLY** (`05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`) | Produce verifiable reproduction test logs for `VF-08`, `VF-09`, `VF-10`, `VF-11` (`1` task per session, zero production code edits). | `[ ]` Authorized (`EM-000b..e`) |
| **Authorize P0 Hardening Queue (`CONF-07`, `CONF-08`, `CONF-12`)** | Single-Task Implementation (`03_ONE_TASK_IMPLEMENTATION_PROMPT.md`) | Sequence `EM-002 -> EM-002b -> EM-004 -> EM-003 -> EM-005` and (after `EM-000b..e`) `EM-001 -> EM-001b -> EM-011 -> EM-012 -> EM-014b`. | `[ ]` Authorized after `EM-000b..e` / `[ ]` Hold |

---

## 7. Automated Verification Evidence (`DOC-MIG-09`)

*Executed after final `DOC-MIG-09` edits prior to commit:*

| Check | Exit Code | Verified Output Summary |
|---|---|---|
| Independent full-repository validation (`validate_doc_mig_09.py`) | `0` | `PASS: branch=docs/edumotion-v2.1-migration \| runtime_diff_empty=True \| manifest_untouched=True \| zip_unstaged=True \| md_checked=85 \| rel_links=1451 \| broken_links=0 \| broken_anchors=0 \| file_uri_links=0 \| fence_errors=0 \| heading_skips=0 \| docs_unlinked=0 \| competing_claims=0 \| capabilities=18 \| br=58/58 \| uj=14/14 \| rtm_rows=50 \| rtm_blanks=0 \| feat=37 \| qa_ids=50 \| scr=74 \| pngs=21/21 \| vf=11 \| hardening_tests=38/38 \| reg_tasks=43 \| dag_cycles=0 \| rtm_roadmap_mismatches=0 \| prompts_synced=9/9 \| canonical_manifest=40/40` |
