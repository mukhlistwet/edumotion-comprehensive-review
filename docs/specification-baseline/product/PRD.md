# EduMotion — Product Requirements Document (PRD)

**Document status:** Harmonized v2.1 Working Baseline (`DOC-MIG-04`, `2026-12-01`) — **NOT_AUTHORIZED for new v2.1 target feature implementation** ([`CONF-03`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03)). Preserves Phase 1–4 implemented capabilities grounded at pinned commit `48394156c20c6eee9fa0082a7247515541bf93ce` (`44/44` Vitest `TEST_VERIFIED`) while separating unapproved v2.1 target expansions (`PROPOSAL` / `OPEN_QUESTION`) fail-closed pending Product Owner sign-off (`CONF-03..06`, `CONF-11`, `OPEN-001..012`).  
**Product type:** Adaptive Journey & Math/Physics Learning Platform (B2C + B2B + Family/Parent + Counseling BK) with Governed Question Bank, Formal Assessment, and AI-Assisted Authoring — plus proposed multi-curriculum institutional LMS, CBT, and multiscript target extensions.  
**Canonical Evidence Labels Used:** `OWNER_DECISION` · `CODE_OBSERVED` · `TEST_VERIFIED` · `SOURCE_OBSERVED` · `PROPOSAL` · `PUBLICLY_DOCUMENTED` · `OPEN_QUESTION`

## 1. Product vision

EduMotion menyediakan satu platform pendidikan yang menggabungkan pengalaman belajar adaptif berbasis **Journey Experience Engine** (`6` renderer visual di atas satu view model kanonis, `OWNER_DECISION` `ADR-001`–`ADR-002`), pembelajaran interaktif **Matematika & Fisika** (`14` tipe soal kanonis), pemisahan tegas antara **Mastery akademik** dan **Gamifikasi XP/Rank** (`ADR-008`), model penggunaan **B2C + B2B Multi-Tenant + Portal Orang Tua/Keluarga + Konseling Sekolah (BK)**, serta bank soal berversi, asesmen formal, dan authoring soal berbantuan AI. Target v2.1 (`PROPOSAL`, `CONF-04`) mengusulkan perluasan menuju manajemen kurikulum versi-ganda, operasi akademik institusional, gradebook lengkap, operasional CBT, dan dukungan multibahasa/aksara Nusantara yang menunggu persetujuan Pemilik Produk (`OPEN-001`–`OPEN-012`).

## 2. Product principles

1. **Outcome-aligned (`CODE_OBSERVED` & `OWNER_DECISION`):** materi, aktivitas, pertanyaan, dan assessment dipetakan ke kompetensi/learning outcomes (`competencies` / `curricula-taxonomy.json`).
2. **Governed content (`CODE_OBSERVED` / `TEST_VERIFIED`):** soal memiliki lifecycle (`draft -> validation_failed | in_review -> approved -> published -> archived`), versioning, dan immutability versi `published` (`QST-004`).
3. **Assessment integrity (`CODE_OBSERVED` & `BR-ASM-*`):** timer dan eligibility ditentukan server; snapshot dan attempt konsisten (audit jalur kode `VF-08`–`VF-11` selesai di `DOC-MIG-06` sebagai `RISK_PATH_CONFIRMED` pada [`SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md); reproduksi/remediasi diantrekan di `EM-000b..e`, `EM-001..012`).
4. **AI assists, humans decide (`OWNER_DECISION` `ADR-PROD-002`, `TEST_VERIFIED`):** AI hanya menghasilkan `draft` (`AIQ-007`, `AIQ-010`); guru/author bertanggung jawab atas review, approval, dan publication.
5. **Multilingual by design (`PROPOSAL` `CONF-11` / `ADR-PROD-004`):** bahasa, script, locale, dan direction dipisahkan agar siap untuk Arab RTL/harakat dan aksara daerah apabila disetujui (`OPEN-008`).
6. **Auditable (`CODE_OBSERVED` / `TEST_VERIFIED`):** perubahan sensitif (konseling BK, mutasi lintas-tenant Super Admin, grading rubrik, ledger XP) dicatat pada tabel `audit_logs` & `xp_ledger` yang dijaga trigger PostgreSQL append-only (`002_indexes_and_guards.sql`).
7. **Configurable, not hard-coded (`PROPOSAL` / `OPEN_QUESTION`):** label UTS/UAS, kalender akademik, grade policy, dan node kurikulum dikonfigurasi institusi (saat ini `3` kurikulum & `5` jenjang awal ter-seed di `001_canonical_schema.sql`).
8. **Accessible and responsive (`CODE_OBSERVED` & `TEST_VERIFIED` / `PROPOSAL` RTL):** alur utama Web & Mobile (`320px`–`1920px`, `390x844`) mendukung keyboard navigation, `reducedMotion`, `highContrast`, `textScale`; cakupan RTL dan teks campuran (`CONF-11`) tetap `PROPOSAL`.
9. **Non-pay-to-win (`OWNER_DECISION` `ADR-005`):** paket berbayar hanya membuka template pengalaman/kuota kolaborasi — tidak pernah memengaruhi skor jawaban, mastery, nilai asesmen, atau syarat lulus node.

## 3. Personas and roles (`CONF-06`)

### 3.1 Implemented Canonical Roles (`14` Roles, `32` Permissions — `CODE_OBSERVED` / `TEST_VERIFIED`)

Sumber kebenaran kode: [`packages/domain/src/enums.js`](../../../packages/domain/src/enums.js) (`ROLES:L137-152`, `PERMISSIONS:L154-187`), [`rbac-engine.js`](../../../packages/domain/src/rbac-engine.js), [`AUTH-RBAC-TENANCY-MATRIX.md`](../../migration/archive/phase-1-4/AUTH-RBAC-TENANCY-MATRIX.md) *(archived)*, dan `17` persona uji pada `personas-users-tenants.json` (seluruh `14` role terverifikasi di `migrations-and-backup.test.js`). **Seluruh `14` role di bawah wajib dipertahankan (`PRESERVE`) hingga ada keputusan eksplisit `CONF-06` / `OPEN-003`:**

| Implemented Role ID (`enums.js`) | Tenant Scope (`CODE_OBSERVED`) | Implemented Responsibility Summary |
|---|---|---|
| `student` | `self` (+ optional `tenantId`; `null` for B2C) | Learning paths, `6`-template Journey Engine, `14`-type practice/gallery, formal exams, mastery, XP/quests/leaderboard (`isMinor` masked). |
| `parent` | `linkedStudentIds` (`parent_student_links`, max 4 default) | Linked-child progress, recent history, and schedule overview (`/school/parent`, `MobileParentScreen`). |
| `teacher` | `tenantId` + `assignedClassIds` + subjects | Question drafts (`create_draft`/`edit_draft`), AI draft studio, school dashboard, subject assignment, rubric grading (`worked_solution`), class reports. |
| `homeroom_teacher` | `tenantId` + `assignedClassIds` | Class management, class academic reports, audited student counseling (BK) access. |
| `counselor` | `tenantId` + `counseling_risk_scope` | Student learning-risk signals & audited BK follow-up notes (`/school/counseling`). |
| `content_author` | `tenantId` (or platform context) | Authoring Manual Question Builder drafts & AI Question Generator runs (`question.create_draft`, `question.edit_draft`, `ai.generate`). |
| `reviewer` | `tenantId` + subject scope | Subject-matter review queue (`question.review`); cannot directly edit published items or final-publish. |
| `publisher` | `tenantId` / global | Idempotent question publishing & archiving (`question.publish`, `question.archive`). |
| `school_academic_admin` | Full `tenantId` | Student/staff roster, classes, subjects, academic calendar, reports, custom school role definitions (`school.manage_roles`). |
| `vice_principal` | Full `tenantId` | Classes, subjects, academic calendar, formal grading, reports. |
| `principal` | Full `tenantId` | School oversight dashboard, reports, audited BK access, school settings (`school.manage_settings`). |
| `school_owner` | Full `tenantId` | Full school governance including `school.manage_roles` & `school.manage_settings`. |
| `platform_curriculum_admin` | `global_curriculum` (**not superuser**) | Global curricula, global question bank (through publish), AI studio, Journey template catalog. Strictly blocked (`403`) from tenants/billing/users/audit logs. |
| `platform_super_admin` | Global platform | All `32` permissions; cross-tenant mutations require `auditReason` (`>= 5` chars). |

*Catatan `CODE_OBSERVED`:* Institusi juga mendukung `school_custom_roles` (peran kustom berbasis `PERMISSIONS` pada `/school/roles`).

### 3.2 v2.1 Proposed Role Aliases & New Role Candidates (`PROPOSAL` / `OPEN_QUESTION` `CONF-06`, `OPEN-003`)

Role names and permissions are enforced server-side (`rbac-engine.js`), never by UI navigation hiding alone. Pemilik Produk harus mengonfirmasi (`CONF-06` / `OPEN-003`) pemetaan berikut sebelum perubahan RBAC dilakukan:

| v2.1 Proposed Persona | Relationship to `14` Implemented Roles | Status (`CONF-06`) |
|---|---|---|
| **Institution Admin** | Maps to implemented `school_academic_admin` (+ `school_owner` / `vice_principal` split). | `PROPOSAL` (alias mapping vs consolidation — `OPEN_QUESTION`) |
| **Principal / Academic Manager** | Maps to implemented `principal` + `vice_principal`. | `PROPOSAL` (keep concrete Indonesian school split vs alias — `OPEN_QUESTION`) |
| **Curriculum Manager** | Global `platform_curriculum_admin` is implemented; **tenant-scoped** `curriculum_manager` does not exist yet. | `OPEN_QUESTION` (`OPEN-003`) |
| **Examiner / Reviewer** | Question `reviewer` is implemented; dedicated exam moderation/examiner role does not exist separately from `teacher`/`vice_principal`/`reviewer`. | `OPEN_QUESTION` (`OPEN-003`) |
| **Proctor / Invigilator** | Not implemented in Phase 1–4 (`enums.js` has no `proctor` role; exam supervision events are unimplemented). | `PROPOSAL` / `OPEN_QUESTION` (`EM-012d`, `OPEN-003`, `OPEN-004`) |

## 4. Product modules (`CONF-04`, `CONF-11`)

### M1 — Institution and academic operations & Counseling BK
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):** Multi-tenant `tenants` (school & bimbel) + B2C personal learners (`tenant_id: NULL`), `school_classes`, `school_students`, staff assignments, `school_calendar_events`, `school_custom_roles`, `parent_student_links` (Portal Orang Tua), dan **Konseling Sekolah (BK)** (`counseling_signals`, `counseling_notes` teraudit).
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `CONF-04`, `OPEN-001`):** Campus hierarchy, academic year/term lifecycle, attendance tracking, promotion, graduation workflows, dan kategori resmi Madrasah (`MI/MTs/MA`).

### M2 — Curriculum engine
- **Implemented Phase 1–4 (`CODE_OBSERVED`):** `curricula`, `curriculum_versions`, `subjects` (`Matematika`, `Fisika`), `grade_levels` (`SD`, `SMP`, `SMA`, `UNIVERSITY`), `topics`, `competencies`, `curriculum_competency_mappings` dengan `3` framework awal (`MERDEKA`, `CAMBRIDGE`, `IB_DP`).
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `OPEN-002`):** Extensible curriculum node types beyond fixed tree, crosswalk mappings many-to-many berprovenans, bulk curriculum imports, approval workflows, dan historical version freezing.

### M3 — Learning management, Journey Engine & Gamification
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):**
  - **Journey Experience Engine (`ADR-001..005`):** `learning_paths -> journey_chapters -> journey_nodes -> activities -> questions`, `6` visual renderers (`adventure`, `board`, `explore`, `skill`, `racing`, `galaxy`), snapshot chapter immutable, `pendingTemplateId`, mode Adaptive/Personal/Random, hybrid non-pay-to-win unlocks.
  - **Mastery & Spaced Repetition (`ADR-008`, `ASM-DEC-03`):** Skor mastery `0–100` dengan anti-farming `distinctQuestionCount` & jadwal interval `[1, 3, 7, 14, 30]` hari.
  - **Gamification & Child Privacy (`ADR-008`, `ASM-DEC-05`):** Append-only `xp_ledger` (DB trigger), streak, gems, quests, achievements, Level `0–10` player rank, practice-only hearts, dan penyamaran `Penjelajah #XXXX` untuk `isMinor`.
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `CONF-04`):** Generic Course/Module/Lesson catalog (`course_offerings`), rich media lessons (audio/video/SCORM/xAPI), serta **Assignment, rubric, due-date, late policy, & submission lifecycle (`J-04`)**.

### M4 — Question bank & 14 interactive Math/Physics types
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):** `14` tipe soal kanonis (`single_choice`, `multiple_select`, `true_false`, `numeric`, `short_text`, `fill_blank`, `matching`, `ordering`, `drag_drop`, `graph_plot`, `formula_input`, `diagram_label`, `simulation`, `worked_solution` dengan alias `essay` -> `worked_solution` per `ADR-006`), `5`-tab Manual Question Builder (`ManualQuestionBuilderPage.jsx`), KaTeX (`FormulaBlock`), parser aljabar rekursif bebas `eval()` (`ASM-DEC-06`), validasi media magic-bytes, allowlisted Student Delivery DTO (`ADR-007`), serta state machine `draft -> validation_failed | in_review -> approved -> published -> archived` dengan immutability versi `published`.
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION`):** Cross-curriculum tags, reuse analytics, import/export QTI/Word/Excel (`EM-019`), serta metadata & validator multiscript/harakat (`CONF-11`, `VF-05`).

### M5 — Assessment and examination
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):** Mode `practice`, `challenge`, `tryout`, dan `formal_exam` (`assessments`, `assessment_sessions`, `assessment_responses`, `assessment_results`, `worked_solution_submissions`), timer otoritatif server, `heartsEnabled: false`, `xpAffectsGrade: false`, autosave idempotent, dan kontrol rilis `release_at` (`LEG-OPEN-02`).
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `CONF-04`, `CONF-12`):** Configurable assessment types (`PTS/UTS/PAS/UAS`), exam blueprints & constraints, publish-time immutable question version verification (`VF-10`), eligibility/attempt-limit hardening (`VF-09`), monotonic autosave & submit-expiry concurrency (`VF-11`), proctoring review logs (`EM-012d`), weighted gradebook, moderation, appeals, and remedial workflows.

### M6 — AI-assisted authoring
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):** `9`-tahap UI pipeline (`AI_PIPELINE_STAGES`), validasi brief (distribusi difficulty `= 100%`, `budgetCapUsd` default `$1.00`), deterministic safety verifier (`MALFORMED_JSON`, `DETERMINISTIC_CALCULATION_MISMATCH`, `UNKNOWN_TAXONOMY_REFERENCE`, `EXECUTABLE_CODE_FORBIDDEN`), dan `promoteGeneratedItemToDraft` (draft-only; tidak pernah auto-publish). *Catatan `CODE_OBSERVED`:* backend `ai-service.js` saat ini masih generator mock deterministik (`VF-04`) dan audit ownership `getRun`/`getItem` (`VF-08`) dijadwalkan di `DOC-MIG-06`.
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `OPEN-006`, `OPEN-007`):** Secure PDF/DOCX/PPTX ingestion & OCR with page/paragraph provenance citations, multi-LLM/local provider abstraction, duplicate detection, and retry/cost observability.

### M7 — Localization and multiscript (`CONF-11`)
- **Implemented Phase 1–4 (`CODE_OBSERVED`):** UI Bahasa Indonesia (`Nunito` fonts) + KaTeX Math/Physics rendering (`ASM-DEC-06`). Belum ada RTL CSS, font self-hosted Arab/Nusantara, maupun metadata `script`/`text_direction` (`VF-05`, `VF-07`).
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `OPEN-008`, `ADR-PROD-004`):** Pemisahan `language`/`script`/`locale`/`text_direction`, pelestarian Unicode mentah + profil normalisasi harakat (`strict_harakat` / `ignore_harakat`), font OFL self-hosted untuk Arab, Jawa, Sunda, Bali, Batak, Bugis, BiDi `<bdi>`/`dir="rtl"`, tata kelola korpus keagamaan (`EM-016b`), dan uji export PDF/clipboard.

### M8 — Analytics and reporting
- **Implemented Phase 1–4 (`CODE_OBSERVED`):** Student competency mastery dashboard, activity history, School Dashboard & Class/Counseling risk signals (`SchoolPages.jsx`).
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `CONF-04`, `OPEN-011`):** Attendance & submission reports, weighted gradebook exports, psychometric item/distractor quality analytics dengan transparansi ukuran sampel (`denominator`), serta cohort remedial analytics.

### M9 — Platform governance
- **Implemented Phase 1–4 (`CODE_OBSERVED` / `TEST_VERIFIED`):** Pemisahan tegas `platform_curriculum_admin` vs `platform_super_admin`, `32` permissions, wajib `auditReason` (`>= 5` karakter) pada mutasi institusi lintas-tenant, `audit_logs` append-only trigger, `outbox_events`, rate limiter, magic-bytes media check, dan `/health`/`/ready`/`/metrics`.
- **v2.1 Target Expansion (`PROPOSAL` / `OPEN_QUESTION` `CONF-07..09`, `CONF-14`):** Fail-closed production startup config (`VF-01`, `VF-02`), container build artifact (`VF-03`), Redis vs PostgreSQL ADR (`CONF-09`), data retention/PDP policy, serta `LICENSE`/`THIRD_PARTY_NOTICES`.

## 5. Scope priorities

### P0 — Correctness and platform trust (`DOC-MIG-06` verification & remediation gate)
- Authentication/authorization and tenant/object isolation (`VF-01`, `VF-02`, `VF-08`, `VF-09`).
- Published-content boundary and question/assessment version pinning (`VF-10`).
- Server-authoritative exam timing and attempt lifecycle (`VF-11`).
- Reliable autosave, reconnect, idempotent submit, and grade consistency.
- Secure upload and AI job ownership isolation.
- Append-only audit trail for high-impact actions.

### P1 — Education domain & preserved-product foundation (`CONF-04` Owner scope dependent)
- Preserve implemented Journey Engine, `14` Math/Physics question types, Mastery vs XP, B2C/B2B/Family, and Counseling BK (`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`).
- Institution/academic structure, curriculum framework/version/outcome model, course/learning activity, question bank lifecycle, formal assessment lifecycle, and gradebook (`PROPOSAL` pending `OPEN-001..011`).

### P2 — Differentiation (`OPEN_QUESTION`)
- Live LLM & source-document AI question generation (`OPEN-006`, `OPEN-007`).
- Arabic/RTL and regional Indonesian scripts (`OPEN-008`, `CONF-11`).
- Advanced psychometric item analytics, QTI/LMS integrations, and content standards (`EM-018`, `EM-019`).

Priorities must be finalized only after `DOC-MIG-06` security call-path evidence and Product Owner scope decisions (`CONF-03..06`, `CONF-11`).

## 6. Non-functional requirements

- **Security:** deny by default, server-side authorization, tenant-scoped queries, fail-closed production env guards (`VF-01`/`02` remediation target), safe file processing (`magic-bytes`), secrets management, rate limiting, append-only audit trail.
- **Reliability:** retries idempotent (`idempotency_records`, `outbox_events`); background jobs observable; failures recoverable; zero silent data loss.
- **Performance:** establish baseline and measurable SLOs after workload discovery; no unsupported capacity claims (Phase 4 health/ready benchmark notes exist in historical `PHASE-4-INTEGRATION-COMPLETION-REPORT.md`).
- **Scalability:** initial user/concurrency assumptions must be written separately. Never equate total registered users with concurrent exam users.
- **Accessibility:** keyboard navigation, focus management, contrast, ARIA labels, `reducedMotion`/`highContrast`/`textScale`, accessible validation (`UX-AND-RESPONSIVE-AUDIT.md`).
- **Internationalization:** Unicode-safe end-to-end (`NFC` raw preservation); RTL and bidirectional test coverage if `OPEN-008` is approved.
- **Maintainability:** modular monorepo boundaries (`@edumotion/domain`, `@edumotion/services`, `@edumotion/design-tokens` enforced by ESLint & `architecture-boundaries.test.js`), documented OpenAPI/JSON contracts, versioned SQL migrations, automated tests, `LICENSE`/`THIRD_PARTY_NOTICES` inventory (`CONF-14`).
- **Portability:** deterministic setup, documented env vars, LoopBack 4 / Express host portability (`ASM-DEC-08`), PostgreSQL / PGlite dual driver (`ASM-DEC-09`), container `Dockerfile` gap closed (`CONF-08`), backup/restore runbook.

## 7. Explicit exclusions until approved

- Automatic high-stakes grade assignment solely by an LLM.
- Automatic disciplinary decision based solely on browser anti-cheat/proctoring signals.
- Unreviewed import of proprietary/paid curriculum or religious-corpus content.
- Code copying from copyleft (`GPL`/`AGPL`/`LGPL`) reference repositories without explicit legal approval (`LICENSE_AND_REUSE_GUARDRAILS.md`).
- Premature microservices split without measured need and ADR.
- Claims of high-concurrency or v2.1 target production readiness without `DOC-MIG-06` security reproduction closure, load/security/restore evidence, and Owner sign-off (`CONF-03`).

## 8. Product success measures

Define baseline and target numeric values only after Product Owner review and instrumentation design. Candidate measures (`PROPOSAL`):

- Journey chapter & learning-outcome mastery coverage (distinct-question verified, separate from XP).
- Assignment submission and feedback turnaround (if `J-04` is approved).
- Assessment completion, autosave recovery, and submission integrity rates.
- Teacher time to create/review/publish an exam.
- AI-generated question acceptance/rejection/correction rate by question type and curriculum.
- Content provenance coverage and question version traceability.
- RTL/multiscript rendering and search regression pass rate (if `OPEN-008` is approved).
- Severity-weighted security (`VF-01..11`) and reliability defect counts.

Do not invent numeric targets before baseline measurement.

## 9. Product decisions that require owner approval

See [`DECISIONS_AND_OPEN_QUESTIONS.md`](DECISIONS_AND_OPEN_QUESTIONS.md) (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, `ADR-PROD-001..005`, `ADR-TECH-001`, `OPEN-001..012`). Anything not explicitly confirmed there must remain marked `OPEN_QUESTION` or `PROPOSAL`, never silently assumed by an agent.

## 10. Current-product preservation requirement (v2.1)

EduMotion is **not** a greenfield, generic LMS. [`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](CURRENT_PRODUCT_CAPABILITY_BASELINE.md) has now been grounded (`DOC-MIG-04`) across all `18` current capabilities against pinned commit `48394156c20c6eee9fa0082a7247515541bf93ce` (`44/44` Vitest `TEST_VERIFIED`, `0` `UNKNOWN` rows remaining).

Every discovered capability is classified using:

- `PRESERVE`: behavior and compatibility must remain intact.
- `IMPROVE`: preserve the user outcome while correcting security/implementation/UX defects.
- `EXTEND`: retain the existing capability and add approved functionality compatibly.
- `REPLACE`: owner-approved replacement with migration and compatibility plan.
- `DEPRECATE`: owner-approved removal with impact and migration plan.
- `UNKNOWN`: insufficient evidence; do not remove or redesign (`0` remaining).

**Compatibility rule:** No existing Web route (`57` explicit + `*`), Mobile screen (`8`), OpenAPI contract (`86` paths), JSON schema (`contracts/*.schema.json`), `14`-role RBAC enum (`enums.js`), `14` question types, Journey template (`6` templates), Counseling BK workflow, or domain facade may be removed or materially broken by any future task unless the task explicitly references an approved `REPLACE`/`DEPRECATE` `OWNER_DECISION`, migration, regression tests, and rollback plan.

## 11. Product boundary decisions that must be explicit

Before target v2.1 runtime implementation begins, resolve explicitly in [`DECISIONS_AND_OPEN_QUESTIONS.md`](DECISIONS_AND_OPEN_QUESTIONS.md):

1. Which user journeys belong to B2C learner/family (`tenantId: null`) versus institution-managed B2B (`OPEN-001`, `OPEN-010`, `CONF-04`)?
2. Whether one identity can participate simultaneously in multiple institutions and personal learning spaces (`OPEN-010`).
3. How proposed generic courses/modules/lessons (`M3`) coexist with or wrap the implemented `Learning Path -> Chapter -> Journey Node -> Activity` hierarchy (`ADR-001`, `CONF-04`).
4. Whether parent/guardian access (`ParentPortalPage`, `MobileParentScreen`, `parent_student_links`) remains read-only or adds explicit minor consent & institutional toggle (`OPEN-009`, `LEG-OPEN-04`).
5. Confirmation that academic mastery/gradebook remains strictly isolated from XP, streaks, badges, gems, and Level `0–10` player rank (`ADR-008`, `OPEN-011`).
6. Which existing Math/Physics authoring/rendering interactions (`QuestionRenderer.jsx`, `MathInput`, `simulate`) remain strictly backward-compatible (`OPEN-005`).
7. Confirmation of all `14` implemented question types (`ADR-006`) and priority/schema compatibility for Arabic/regional multiscript fields (`CONF-11`, `OPEN-005`, `OPEN-008`).
8. How Web (`57` explicit routes) and Mobile (`8` Expo RN screens) capabilities differ and which v2.1 flows require feature parity vs Web-first authoring (`ASM-DEC-02`, `OPEN-012`).
9. Confirmation of the `14` implemented RBAC roles vs proposed aliases/`proctor`/tenant `curriculum_manager` additions (`CONF-06`, `OPEN-003`).
