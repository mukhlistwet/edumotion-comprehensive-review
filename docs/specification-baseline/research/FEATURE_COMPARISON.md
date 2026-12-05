# Feature Comparison and Adoption Matrix

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (against pinned codebase SHA `48394156c20c6eee9fa0082a7247515541bf93ce`, [`../../migration/archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md`](../../migration/archive/phase-1-4/FEATURE-WORKFLOW-SPECIFICATION.md) *(archived)*, and [`../../migration/archive/phase-1-4/feature-workflow-inventory.md`](../../migration/archive/phase-1-4/feature-workflow-inventory.md) *(archived)*)  
**Purpose:** capability-level comparison separating **(a) EduMotion's currently implemented Phase 1–4 capabilities (`CODE_OBSERVED` / `TEST_VERIFIED`)**, **(b) unimplemented v2.1 target proposals (`PROPOSAL` / `OPEN_QUESTION`)**, and **(c) external reference claims (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)**. Do not promote any `PUBLICLY_DOCUMENTED` reference feature or `PROPOSAL` row to implemented without source and test evidence.

## 1. EduMotion Implemented Differentiators (Preserve — `CODE_OBSERVED` / `TEST_VERIFIED`, `CONF-04`)

Generic LMS references in Section 2 do not cover EduMotion's core Phase 1–4 product differentiators, which are grounded in [`../product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`](../product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md):

| Differentiator Area | Implemented Phase 1–4 Behavior (`CODE_OBSERVED` / `TEST_VERIFIED`) | Legacy IDs | Preservation Stance (`CONF-04`) |
|---|---|---|---|
| **Journey Experience Engine** | Single canonical hierarchy (`Curriculum -> Subject -> Learning Path -> Chapter -> Journey Node -> Activity -> Question`) with `6` visual renderers (`adventure`, `board`, `explore`, `skill`, `racing`, `galaxy`) over `JourneyViewModel`, immutable chapter snapshot (`UNIQUE (user_id, chapter_id)`), `pendingTemplateId` boundary, deterministic 1x `random`, and non-pay-to-win hybrid unlock. | `FEAT-JRN-01..05` · `ADR-001..005` | **`PRESERVE`** (must not be erased by generic LMS course/path expansion). |
| **14 Math/Physics Interactive Types & DTO Isolation** | `14` canonical question types (`single_choice`..`worked_solution`, plus `essay` -> `worked_solution` alias), safe recursive math parser without `eval()`/`new Function()`, KaTeX rendering, `5`-tab Manual Builder, and strictly allowlisted `toStudentDeliveryDto`. | `FEAT-QST-01..04` · `FEAT-STU-01..02` · `ADR-006..007` | **`PRESERVE`** (extend additively if multiscript `CONF-11` is approved). |
| **Mastery vs Gamification Separation** | Mastery (`0–100`, anti-farming `distinctQuestionCount`, `1/3/7/14/30d` spaced repetition) is strictly separate from append-only `xp_ledger` (DB trigger `trg_xp_ledger_immutable`), streaks, quests, Level `0–10` player rank, practice-only hearts, and child-safe `Penjelajah #XXXX` leaderboard masking. | `FEAT-STD-03` · `FEAT-GAM-01..02` · `ADR-008` · `ASM-DEC-03/05` | **`PRESERVE`** (XP never determines mastery or formal exam score). |
| **B2C + B2B + Family/Parent + Counseling BK** | Dual B2C (`tenantId: null` SD/SMP/SMA/University) & multi-tenant B2B school portal (`14` roles, `32` permissions, custom school roles), `parent_student_links` portal, and audited Counseling BK risk signals & notes (`counseling_signals`, `counseling_notes`, `audit_logs`). | `FEAT-ACC-01..05` · `FEAT-SCH-01..04` · `FEAT-ADM-01..03` | **`PRESERVE`** (B2B/LMS/CBT additions require Owner `CONF-04` approval). |

---

## 2. LMS capability matrix

| Capability | Reference candidates (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`) | Current EduMotion Baseline (`48394156`) | What agent must audit/inspect next | EduMotion target direction (`PROPOSAL` / `OPEN_QUESTION`) |
|---|---|---|---|---|
| Multi-course and course catalog | Moodle, Chamilo, Open edX, ILIAS, Canvas, Frappe LMS (`REF-LMS-06`) | **`CODE_OBSERVED` (Partial — Journey/Subject Catalog):** `curricula`, `subjects`, `learning_paths`, `topics`, `competencies` (`curricula-taxonomy.json`). No institutional `course_offerings` catalog yet. | Course/course offering entities, lifecycle, ownership, catalog visibility | Preserve B2C/B2B Learning Paths; add flexible course offering tied to academic period only if Owner approves `CONF-04` / `OPEN-001..002`. |
| Course authoring vs learner delivery | Open edX Studio/LMS, Moodle, Chamilo | **`CODE_OBSERVED` (Question/Journey Split):** Content Studio + immutable `question_versions` + `toStudentDeliveryDto`; no dedicated rich-lesson Studio yet. | Authoring model, publish boundary, versioning, delivery APIs | Separate authoring workflow from student delivery; delivery reads published versions/snapshots (`ADR-007`). |
| Learning path and activities | Chamilo, Moodle, ILIAS, Canvas | **`CODE_OBSERVED` / `TEST_VERIFIED`:** Journey Experience Engine (`6` renderers, `learning_paths -> chapters -> nodes -> activities`, prerequisites, `user_node_progress`). | Sequence, prerequisites, completion, activity types | Preserve Journey Engine (`ADR-001..005`); optionally layer optional/required module/lesson activities (`EM-LRN-001`). |
| Assignment lifecycle | Canvas, Moodle, Chamilo | **`NOT_IMPLEMENTED` (`PROPOSAL`):** `worked_solution_submissions` exists for exam/activity rubric grading; no full homework assignment, due-date, late-policy, resubmission workflow yet. | Draft/publish, due dates, submission, late policy, resubmission, feedback | First-class assignment and submission lifecycle (`EM-LRN-002`, `J-04`) pending `CONF-04` Owner confirmation. |
| Academic administration | Moodle, ILIAS, Canvas, local CBT (`REF-CBT-01`, `garudacbt/cbt` `REF-CBT-03`) | **`CODE_OBSERVED` (School Roster/Classes/Calendar/BK):** `tenants`, `school_classes`, `school_students`, `school_calendar_events`, `counseling_signals`. No attendance, promotion, or graduation tables. | Class, enrollment, term, attendance, teacher assignment, report cards | Preserve School Portal & BK (`FEAT-SCH-01..03`); evaluate attendance/promotion/graduation (`EM-ACA-001..002`) under `CONF-04` / `OPEN-001`. |
| Gradebook/reporting | Moodle, Chamilo, Canvas, Open edX | **`CODE_OBSERVED` (Mastery & Assessment Results):** `competency_mastery_current`, `assessment_results`, `worked_solution_submissions`. No multi-weight term gradebook or appeals yet. | Aggregation, scales, weighting, overrides, history, exports | Explicit grading policy, weighted aggregation, and auditable grade changes (`OPEN-011`) pending Owner confirmation. |
| Question bank | Moodle, ILIAS, Chamilo, `garudacbt/cbt`, `bobb34/QST` (`REF-CBT-04`), `vosslab/qti_package_maker` (`REF-INT-01`) | **`CODE_OBSERVED` / `TEST_VERIFIED`:** `14` typed `questions`/`question_versions`, 5-tab Manual Builder, `draft -> in_review -> approved -> published -> archived`, `createNewVersion`. | Types, categories/tags, versions, reuse, publish lifecycle, ownership | Preserve `14` types (`ADR-006`) + versioned bank; verify multiscript/QTI extensions (`EM-QB-*`, `EM-019`). |
| Formal exam lifecycle | Moodle, ILIAS, Canvas, `REF-CBT-01`, `garudacbt/cbt`, `bobb34/QST` | **`CODE_OBSERVED` / `TEST_VERIFIED` (Tryout/UTS/Placement Baseline):** `assessment_sessions`, server timer, autosave, `release_at`, no hearts, `worked_solution` grading. No CBT room/token/proctoring. | Blueprint, schedule, snapshot pinning, attempt, timer, autosave, concurrency, grading | Snapshot pinning & autosave concurrency (`VF-08..11`) audited as `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; remediation (`ASM-SNAP-*`, `ASM-RACE-*`) queued; evaluate CBT rooms/proctoring under `OPEN-004` & `CONF-06`. |
| Item/question analytics | Chamilo, Canvas, CBT refs, ExamSense | **`NOT_IMPLEMENTED` (`PROPOSAL`):** Competency mastery & school reports exist; psychometric item difficulty/discrimination stats are not implemented. | Difficulty, discrimination, distractor stats, small-sample caveat | Analytics with cohort/sample-size transparency (`EM-ASM-008`) pending `CONF-04`. |
| Standards/interoperability | Moodle, Chamilo, Open edX, ILIAS, Canvas, `qti_package_maker` (`REF-INT-01`) | **`NOT_IMPLEMENTED` (`PROPOSAL`):** JSON v1 authoring/delivery schemas (`contracts/*.schema.json`) only; no QTI/SCORM/xAPI/Excel import yet. | QTI, LTI, SCORM, xAPI, Word/Excel import/export fidelity | Prioritize QTI/question portability after core domain stability and pinned license audit (`EM-019`). |
| Localization and RTL | Chamilo, Moodle, Open edX, ILIAS, Canvas, `garudacbt/cbt` | **`CODE_OBSERVED` (Indonesian Latin + KaTeX Only):** UI strings in Indonesian (`Nunito` fonts); zero RTL CSS, zero Arabic harakat rules, zero regional script fonts (`VF-05`, `VF-07`). | Language packs, message catalogs, RTL component behavior, multiscript search | Separate language/script/locale/direction (`ADR-PROD-004`, `CONF-11`) pending `OPEN-008` Owner priority. |

## 3. CBT behavior matrix

| Behavior | Required v2.1 system rule (`PROPOSAL` / `BR-ASM-*`) | Current EduMotion Status (`48394156`) | Evidence / Audit Action (`DOC-MIG-06` Complete -> Queued Tasks) |
|---|---|---|---|
| Scheduled exams | Student sees only exams assigned to them and currently eligible | **`PARTIAL` (`CODE_OBSERVED`):** `listAssessments` filters by `tenant_id`; enrollment/schedule/attempt-limit gaps confirmed (`VF-09` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`). | `SEC-NEG-06..09` specified in `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` (`EM-000c` -> `EM-001b`). |
| Server-authoritative timer | Client clock is display only; server decides remaining time/expiry | **`CODE_OBSERVED` / `TEST_VERIFIED` (`ASM-002`):** `computeRemainingExamSeconds` uses `serverNowMs`; clock skew test passes in `qa-acceptance-domain.test.js`. | Expiry-vs-submit race (`VF-11` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`); `ASM-RACE-02..03` queued (`EM-012`). |
| Autosave | Every answer write is scoped to one attempt and versioned/idempotent | **`CODE_OBSERVED` / `TEST_VERIFIED` (`ASM-003`):** `withTransactionIdempotency` + `assessment_responses` upsert; missing monotonic revision (`VF-11` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`). | `ASM-RACE-01` stale-revision conflict policy specified (`EM-012`). |
| Reconnect | Local pending answers reconcile under deterministic server policy | **`NOT_IMPLEMENTED` (`PROPOSAL`):** No IndexedDB offline queue (`EM-012e` conditional on `OPEN-004`). | Offline/reconnect tests if approved. |
| Submit | Submit is idempotent; expiry and manual submit cannot corrupt grading | **`CODE_OBSERVED` (`ASM-004`):** Idempotent submit tested in `qa-acceptance-domain.test.js`; submit-vs-expiry guard gap confirmed (`VF-11` in `DOC-MIG-06`). | Concurrent submit & timeout tests (`ASM-RACE-04..05`, `EM-000e` -> `EM-012`). |
| Randomization | Persist question/option order per attempt; never re-randomize on refresh | **`CODE_OBSERVED` (`ASM-001`):** `snapshots_json` stored on `assessment_sessions`; missing publish-time snapshot (`VF-10` `RISK_PATH_CONFIRMED` in `DOC-MIG-06`). | Publish-time `assessment_question_snapshots` & `ASM-SNAP-01..04` specified (`EM-000d` -> `EM-011`). |
| Proctoring events | Log signals, avoid asserting cheating from browser events alone | **`NOT_IMPLEMENTED` (`PROPOSAL`):** Deferred to `OPEN-004` & `CONF-06` Owner decision. | Privacy policy, event schema, and review workflow. |
| Essay/manual grade | Rubric, grader identity, comments, moderation, and history | **`CODE_OBSERVED` (Rubric Grading):** `gradeWorkedSubmission` records rubric grade + `audit_logs`; formal moderation/appeals workflow is `PROPOSAL`. | Grade API and audit log verification (`EM-013`). |
| Result release | Separate grading completion from result visibility | **`CODE_OBSERVED` / `TEST_VERIFIED` (`ASM-006`):** `releaseAt` hides answers/explanations until release timestamp (`LEG-OPEN-02`). | Release policy state tests across `assessment-service.js`. |

## 4. AI question generation matrix

| Pipeline stage | Required v2.1 design (`PROPOSAL` / `BR-AI-*`) | Current EduMotion Status (`48394156`) | Common failure to prevent / Audit next |
|---|---|---|---|
| Source ingestion | Validate file type/size, safe parsing, tenant-scoped storage | **`PARTIAL`:** `media-validator.js` checks question media magic bytes/size; AI PDF/DOCX file ingestion is **`NOT_IMPLEMENTED`** (`OPEN-006`). | Arbitrary file execution, parser crash, data leakage (`EM-014`). |
| Extraction | Preserve page/slide/paragraph coordinates and language | **`NOT_IMPLEMENTED` (`PROPOSAL`):** Current `ai-service.js` accepts brief topic/competency inputs without file parsing. | Questions with no source traceability. |
| Curriculum context | Bind to framework/version/outcome and target learner level | **`CODE_OBSERVED` / `TEST_VERIFIED` (`AIQ-004`):** `verifyGeneratedItemDeterministic` rejects unknown `competencyIds`. | Generic questions unrelated to requested syllabus. |
| Blueprint | Count, types, difficulty, cognitive level, language, constraints | **`CODE_OBSERVED` (`AIQ-001`):** 9-stage pipeline + brief validation (`difficulty` sum = 100%, `budgetCapUsd`); `VF-04` truncation bug (`qty <= 4`, `questionTypes[0]`) audited in `DOC-MIG-06`. | Prompt-only unstructured requests (`AI-HARD-01..03`, `EM-014b` queued). |
| Generation | Provider abstraction, typed structured schema, model/version log | **`CODE_OBSERVED` (Mock Only — `VF-04`):** `ai-service.js` produces hardcoded mock math drafts (`tokensUsed: 640`, `costUsd: 0.06`); live LLM adapter is **`NOT_IMPLEMENTED`** (`OPEN-007`). | Provider lock-in and malformed responses. |
| Validation | Schema, answer-key, options, ambiguity, evidence, duplication | **`CODE_OBSERVED` / `TEST_VERIFIED` (`AIQ-002..005`):** Rejects malformed JSON, wrong math calc, unknown competency, executable `<script>`/`eval()`. | Plausible but incorrect question/answer pairs. |
| Human review | Teacher edit/approve/reject, compare revisions | **`CODE_OBSERVED` / `TEST_VERIFIED` (`AIQ-007`, `AIQ-010`):** `AIQuestionGeneratorPage.jsx` + `acceptItemToDraft` strictly create `draft` only. | Publishing raw AI output automatically. |
| Publishing | Normal question bank workflow; version and provenance | **`CODE_OBSERVED`:** Drafts flow through standard Question Bank review/approve/publish lifecycle. | AI bypasses governance/approval. |
| Operations | Quota, rate limit, cancellation, retry, audit, retention | **`PARTIAL` (`VF-04`, `VF-08`):** Budget cap (`$1.00`), cancel, retry exist, but `getRun`/`getItem` ownership enforcement and simulated retry count require audit in `DOC-MIG-06`. | Runaway costs and cross-tenant run/item exposure (`EM-000b`). |

## 5. Adoption scoring rubric (For Future Pinned-Commit Audits Only)

Score each external repository capability from `0` to `5` **only after pinned-commit source audit** (`SOURCE_CODE_AUDIT_PROTOCOL.md`):

- `0` = absent/not applicable.
- `1` = rudimentary/demo-level.
- `2` = partial; major gaps.
- `3` = usable; some known limitations.
- `4` = mature implementation with tests and operational handling.
- `5` = strong, well-documented, and evidence-backed implementation.

Weights (starting proposal): correctness/security `30%`, domain fit `20%`, workflow completeness `15%`, testability `15%`, extensibility `10%`, UX/accessibility/i18n `10%`. Do not score based on stars, README claims, or screenshots alone.

## 6. Final comparison output required from future repository audits

- One row per feature with strongest reference and secondary reference.
- Source evidence with pinned 40-character commit SHA/path/line/test.
- What is adopted, adapted, rejected, deferred, and why (never overwriting preserved EduMotion capabilities without `OWNER_DECISION`).
- Consequences for EduMotion data model, API, UI, and tests.
- Confidence rating and unresolved questions.
