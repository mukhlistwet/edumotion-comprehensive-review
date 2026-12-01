# Roadmap and Task Registry

**Status:** candidate plan. Task IDs are stable once adopted, but ordering must be confirmed by dependency analysis and the current EduMotion source audit.

## 1. Phases

| Phase | Goal | Exit gate |
|---|---|---|
| P0 — Baseline & trust | Audit repo, security/reliability fixes, build reproducibility | Current-code findings proven/refuted; P0 risks closed or accepted |
| P1 — Domain foundation | Identity/tenancy, academic model, curriculum versioning | Domain model, migrations, RBAC, APIs and tests approved |
| P2 — Learning workflows | Courses, lessons, activities, assignments, progress | Teacher/student journeys pass E2E |
| P3 — Question bank | Manual authoring, lifecycle, versioning, media/rubrics | Draft-review-publish and historical references pass |
| P4 — Assessment engine | Blueprint, snapshot, participants, attempt, timer, grading, results | End-to-end exam flow and failure tests pass |
| P5 — AI question studio | Secure ingestion, generation, validation, review and publish | AI questions have provenance and human approval; security tests pass |
| P6 — Multilingual/multiscript | RTL, Arabic harakat, Javanese/Sundanese/Balinese test coverage | Visual, search, input, export and accessibility tests pass |
| P7 — Production certification | Analytics, integration, load/security, backup/restore | Evidence-based release approval |

Phase order may change only with a dependency/evidence rationale. Security blockers can precede all functional work.

## 2. Candidate tasks

| Task ID | Task | Priority | Depends on | Notes/status |
|---|---|---|---|---|
| EM-000 | Planning-only repository and reference audit | P0 | — | First task; docs only, no runtime changes |
| EM-001 | Confirm/refute security findings: tenant isolation, BOLA/IDOR, draft leakage | P0 | EM-000 | Build reproducible tests for each finding |
| EM-002 | Production fail-closed config and demo persona safeguards | P0 | EM-000 | Only implement confirmed issues |
| EM-003 | Outbox/worker lifecycle, atomic claim, retry and idempotency | P0 | EM-000 | Confirm current worker design first |
| EM-004 | Build/deployment reproducibility and Docker context audit | P0 | EM-000 | Confirm actual build path |
| EM-005 | Logging, redaction, secrets and rate-limit audit/fixes | P0/P1 | EM-000 | No speculative rewrite |
| EM-006 | Curriculum framework/version/domain design and migration plan | P1 | EM-000 | Architecture review gate |
| EM-007 | Academic year, terms, class, enrollment and subject offering | P1 | EM-006 | Depends on existing domain |
| EM-008 | Learning course/module/lesson/activity lifecycle | P1 | EM-006, EM-007 | Include student delivery permissions |
| EM-009 | Assignment/submission/feedback workflow | P1 | EM-008 | E2E teacher/student journey |
| EM-010 | Question bank schema, manual authoring and version lifecycle | P1 | EM-006 | Include media, math, rubric and source metadata |
| EM-011 | Assessment blueprint, snapshot and publication lifecycle | P0/P1 | EM-010, EM-007 | Immutable snapshot semantics |
| EM-012 | Exam attempt, timer, autosave, reconnect and idempotent submission | P0 | EM-011 | Race-condition and fault tests |
| EM-013 | Grading, moderation, gradebook and result release | P1 | EM-011, EM-012 | Result release distinct from grading completion |
| EM-014 | AI source ingestion and secure extraction pipeline | P1 | EM-010, EM-006 | File safety and provenance |
| EM-015 | AI generation schema, validation, evidence and human review | P1 | EM-014, EM-010 | No auto-publish |
| EM-016 | Arabic RTL, mixed direction and harakat support | P1 | EM-000 | Design and text model review first |
| EM-017 | Javanese/Sundanese/Balinese script support | P2 | EM-016 | Validate fonts/input/search/export |
| EM-018 | Learning and assessment analytics | P2 | EM-008, EM-013 | Include denominator and sample size |
| EM-019 | Import/export interoperability and standards | P2 | EM-010, EM-011 | Prioritize use cases before standards |
| EM-020 | Accessibility, visual regression and responsive hardening | P1 | UX baseline | Screenshot evidence required |
| EM-021 | Backup/restore, observability and production certification | P0/P1 | Core modules | Release gate |

## 3. Task status vocabulary

- `PROPOSED`: candidate not yet dependency-validated.
- `READY`: scope, prerequisites, acceptance criteria and test plan approved.
- `IN_PROGRESS`: active in current session.
- `PARTIAL`: some acceptance criteria incomplete.
- `BLOCKED`: external dependency or unresolved decision.
- `COMPLETE`: every acceptance criterion and required test is evidenced.
- `CANCELLED`: owner-approved removal.

## 4. One task per session

Do not bundle adjacent tasks because they touch similar files. A blocker may be handled only if it is a minimal prerequisite and documented. Otherwise create a separate task and stop the active task at a safe checkpoint.

## 5. Per-task deliverables

- `plans/EM-XXX_PLAN.md`
- `reports/EM-XXX_REPORT.md`
- test logs or reproducible commands in `test-evidence/`
- updates to this registry, implementation status, decisions and handoff
- one commit for the completed task where practical; push to the intended remote branch if authorized and available

## 6. Candidate observations inherited from preliminary audit

These are **preliminary observations/risk hypotheses**. For each, agent must pin the exact EduMotion commit, inspect the full call path/configuration, reproduce with a test where feasible, and assign status in `research/SECURITY_FINDINGS_REGISTER.md`. Do not infer exploitability or production severity from a code fragment or development compose file alone.

---

## 7. v2 preparation — Reported source observations (`VF-01`–`VF-07`) and task candidates

### 7.1 Reported source observations from v2 preparation (not independently reproduced in this package)

| ID | Initial priority/status | File & Simbol (reported) | Observation from v2; requires revalidation |
| :--- | :--- | :--- | :--- |
| **VF-01** | **PENDING SEVERITY REVIEW** | `apps/api/src/services/auth-service.js` (baris 12) & `docker-compose.yml` | `allowDemoPersonaLogin = process.env.ALLOW_DEMO_PERSONA_LOGIN !== 'false'` (opt-out aktif default) + `docker-compose.yml` menyetel `ALLOW_DEMO_PERSONA_LOGIN=true` & `AUTO_SEED_DEMO=true`. |
| **VF-02** | **PENDING DEPLOYMENT REVIEW** | `apps/api/src/security/tokens.js` | Hardcoded public fallback `DEFAULT_SECRET = process.env.JWT_SECRET \|\| 'edumotion-local-dev-signing-secret-replace-in-prod'`. Wajib fail-fast jika kosong di production. |
| **VF-03** | **PENDING REPRODUCTION** | Root directory vs `docker-compose.yml` | Tidak ada `Dockerfile` di root repo padahal service `api` di `docker-compose.yml` melakukan build dari konteks root. |
| **VF-04** | **PENDING PROVIDER/TEST REVIEW** | `apps/api/src/services/ai-service.js` & `AIQuestionGeneratorPage.jsx` | 100% mock matematika hardcoded (`opt_b` selalu benar, `tokensUsed: 640`, `costUsd: 0.06`). Bug konkret: (1) `estimatedCost` cek `brief.quantity` asli sementara loop dipotong `Math.min(qty, 4)`; (2) hanya membaca `questionTypes[0]`; (3) `attemptCount` palsu tanpa loop retry nyata; (4) `simulateFailureMode` terekspos di UI. |
| **VF-05** | **PENDING DOMAIN TEST REVIEW** | `packages/domain/src/question-engine.js` (baris 666–755) | `fill_blank` memakai `.trim().replace(',', '.').toLowerCase()` (merusak koma kalimat & gagal merapikan spasi ganda); `short_text`/`fill_blank`/`worked_solution` belum memakai `.normalize('NFC')`, tanpa normalisasi harakat/tatweel/Alif/Ta Marbuta/BiDi Arab, dan tanpa toleransi *scriptio continua* Aksara Jawa/Bali. |
| **VF-06** | **SCOPE/ADR REQUIRED** | `apps/api/src/services/assessment-service.js` & `docker-compose.yml` | `redis:7-alpine` terpasang di Docker tetapi 0% digunakan di `apps/api`. Belum ada operasional CBT sekolah Indonesia (ruang, sesi, token dinamis, pengawas, cetak kartu/berita acara, tab-switch/SEB, offline IndexedDB buffer). |
| **VF-07** | **VISUAL/FEATURE AUDIT REQUIRED** | `apps/web/index.html`, `QuestionRenderer.jsx`, `ManualQuestionBuilderPage.jsx` | Hanya memuat Google Fonts `Nunito` & `Nunito Sans`; 0% font self-hosted Noto Arabic/Aksara Nusantara, 0% `dir="rtl"`/`<bdi>`, 0% virtual keyboard/transliterator. *(Editor manual 922 baris sudah solid untuk teks Latin/KaTeX — cukup diperluas, jangan rewrite.)* |

### 7.2 Additional task candidates — validate scope and dependencies before READY

| Task ID | Task Tambahan | Prioritas | Depends on | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| `EM-002b` | Fail-fast `JWT_SECRET` guard & hapus `DEFAULT_SECRET` di `tokens.js` | P0 | `EM-002` | Menutup VF-02 secara terisolasi + tes startup production |
| `EM-005b` | Audit/fix text comparison with versioned, profile-aware normalization | P1 | `EM-000` | Reproduce punctuation/whitespace/Unicode defects; preserve raw input; do not apply universal folding. |
| `EM-012b` | CBT room/session/participant operations (only if owner-approved) | P1 | `EM-011` | Keep separate from infrastructure choice; define school exam operations and permissions. |
| `EM-012c` | Dynamic access tokens and single-session policy | P1 | `EM-012b`, security design | Token lifecycle, revocation, clock skew and concurrency tests. |
| `EM-012d` | Proctor workflow and audit events | P1 | `EM-012b` | Proctor assignment, allowed actions, audit log and privacy review. |
| `EM-012e` | Offline answer buffer and reconnect reconciliation | P1 | `EM-012` | IndexedDB only after conflict/version policy and threat model. |
| `EM-012f` | Redis adoption decision (ADR only) | P1 | workload evidence | Compare PostgreSQL/outbox/current locking first; no automatic Redis/BullMQ adoption. |
| `EM-014b` | Perbaiki 4 bug `ai-service.js` & sembunyikan `simulateFailureMode` dari build prod | P0/P1 | `EM-001` | Menutup VF-04 sebelum integrasi LLM live (`EM-015`) |
| `EM-016b` | Religious-content corpus governance and provenance design | P1 | `EM-000`, owner subject-scope decision | Separate primary source/translation/interpretation/teacher notes, rights, approved corpus and human review. Does not depend on RTL implementation. |
| `EM-017b` | Language/script-specific transliterator feasibility and test corpus | P1 | `EM-017` | Not a universal deterministic transliterator; prototype and validate per script before approval. |

### 7.3 Perintah Verifikasi Aktual Repositori (`package.json`)

Agent wajib menggunakan skrip aktual berikut (bukan perintah tebakan):
`npm run lint` · `npm run build` · `npm test` · `npm run test:backend` · `npm run test:integration` · `npm run test:e2e` · `npm run db:migrate`


## 8. v2.1 — Additional security and assessment task candidates

These are separate audit/verification tasks. They do not assert that the issue is exploitable. Keep planning and runtime implementation separate.

| Task ID | Task | Priority | Depends on | Output / stop condition |
|---|---|---|---|---|
| EM-000a | Current product capability and route inventory | P0 | EM-000 | Existing capability matrix with evidence and preserve/change decision candidates. |
| EM-000b | Focused security reproduction: AI run/item ownership | P0 | EM-000 | Positive/negative test matrix for get/list/cancel/retry/accept/reject and tenant/user scope. |
| EM-000c | Focused security reproduction: assessment participant/tenant authorization | P0 | EM-000 | Tests for tenant, enrollment, assignment, schedule, role and attempt-limit enforcement. |
| EM-000d | Assessment question version/snapshot audit | P0 | EM-000 | Prove whether published assessment uses immutable approved question versions. |
| EM-000e | Attempt/autosave race and expiry audit | P0 | EM-000 | State transition and stale-write tests; reproduction report. |
| EM-000f | Current UX route/screen capture inventory | P0 | EM-000a | Route-to-screen-role matrix and screenshot evidence, or explicit non-runnable status. |
| EM-000g | Reference audit batching and source pinning | P1 | EM-000 | One repository report per focused capability, pinned SHA and license evidence. |
| EM-000h | RTM and screen coverage reconciliation | P1 | EM-000a, EM-000f | Orphan report and complete traceability for critical flows. |

### 8.1 Suggested decomposition for broad tasks

- `EM-001` security work must be split by resource family (AI job ownership, assessment enrollment/tenant access, content publication/draft visibility) if each needs separate call paths and test suites.
- `EM-005` should not mix logging, secrets and rate limiting into a single implementation task. First audit; then create separate tasks per confirmed defect.
- `EM-012` is a parent capability. Split attempt lifecycle, autosave concurrency, timer/expiry, offline reconciliation and CBT room/proctor operations.
- `EM-016` language support requires separate display/input/search/export/grading behavior; do not declare “Arabic supported” from adding fonts and `dir=rtl` alone.

### 8.2 Priority discipline

A P0 label must mean an immediate release/security blocker with a demonstrated path and impact, or a documented risk accepted by the owner/security reviewer. Otherwise use `P1`/`P2`/`UNKNOWN` until evidence exists. Separate severity (impact) from confidence (evidence strength).
