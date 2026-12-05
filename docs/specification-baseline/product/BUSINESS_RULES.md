# EduMotion Business Rules

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Rule Convention:** Every rule carries an immutable `BR-*` ID and explicit Evidence/Authority label (`OWNER_DECISION`, `CODE_OBSERVED`, `TEST_VERIFIED`, `PROPOSAL`, `OPEN_QUESTION`) so `REQUIREMENTS_TRACEABILITY.md` has zero orphaned requirements or silent assumptions.

---

## 1. Identity, tenant and access (`BR-SEC-*`)

- **`BR-SEC-01`** `[CODE_OBSERVED / TEST_VERIFIED + PROPOSAL VF-08/09]` Every tenant-owned record has an explicit `tenant_id` scope or documented derivation path (`tenantId: null` reserved strictly for B2C personal/family learners or global platform curriculum items).
- **`BR-SEC-02`** `[CODE_OBSERVED / TEST_VERIFIED + PROPOSAL VF-08/09]` Every read/write/action enforces RBAC (`14` roles, `32` permissions + `school_custom_roles`) and tenant/object scope server-side, including list, detail, export, download, cancel, retry, approve, publish, archive, and delete (`rbac-engine.js`, `authz-helpers.js`).
- **`BR-SEC-03`** `[OWNER_DECISION + CODE_OBSERVED]` Hiding buttons in UI (`RoleScopeGuard.jsx`) is UX guidance only, never authorization; production startup must fail closed for demo persona login and missing secrets (`VF-01`, `VF-02` audited in `DOC-MIG-06` [`SECURITY_FINDINGS_REGISTER.md`](../research/SECURITY_FINDINGS_REGISTER.md) / [`SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`](../implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md) `CFG-FAIL-01..05`).
- **`BR-SEC-04`** `[PROPOSAL / OPEN_QUESTION VF-08]` Background jobs (`ai-service.js`, `outbox-worker.js`) must re-check tenant/user ownership at execution time, not only at job creation.
- **`BR-SEC-05`** `[CODE_OBSERVED / TEST_VERIFIED]` Cross-tenant and cross-parent negative tests must exist (`adapter-parity-and-rbac.test.js`, `security-outbox-and-domain.test.js`; `SEC-NEG-01..12` for `ai-service.js` & `assessment-service.js` specified in `DOC-MIG-06`).

## 2. Content versioning and publication (`BR-VER-*`)

- **`BR-VER-01`** `[CODE_OBSERVED / TEST_VERIFIED]` Draft content (`draft`, `validation_failed`, `in_review`, `approved`) is never visible to students unless explicit author/reviewer preview permission exists (`ADR-007`).
- **`BR-VER-02`** `[CODE_OBSERVED + PROPOSAL VF-10]` Published content uses immutable versions (`question_versions`) or immutable publication snapshots (`journey_chapter_snapshots`, `assessment_sessions.snapshots_json`).
- **`BR-VER-03`** `[CODE_OBSERVED / TEST_VERIFIED QST-004]` Edits to `published` questions are blocked (`PUBLISHED_QUESTION_IMMUTABLE`) and must invoke `createNewVersion` (`version + 1`, `draft`); existing exams must continue referencing the version pinned at publish/start (`VF-10` audited as `RISK_PATH_CONFIRMED` in `DOC-MIG-06`; `ASM-SNAP-01..04` specified).
- **`BR-VER-04`** `[CODE_OBSERVED]` Archiving (`archived`) prevents new assignment/publication without erasing historical attempts or ledger records.
- **`BR-VER-05`** `[CODE_OBSERVED + PROPOSAL]` Publication/retraction and cross-tenant admin actions record actor, timestamp, and reason in `audit_logs` (`outbox_events` emitted for publish events).

## 3. Curriculum (`BR-CUR-*`)

- **`BR-CUR-01`** `[PROPOSAL ADR-PROD-001 / OPEN-002]` Framework, version, node type, and competency/outcome are data-driven; avoid one hard-coded global enum across all institutions (Phase 1–4 currently seeds `MERDEKA`, `CAMBRIDGE`, `IB_DP`).
- **`BR-CUR-02`** `[CODE_OBSERVED + PROPOSAL]` Historical course, learning-path, question, and assessment mappings retain the exact curriculum version (`curriculum_versions`) they used.
- **`BR-CUR-03`** `[PROPOSAL OPEN-002]` Cross-framework mapping (`curriculum_competency_mappings`) is many-to-many with provenance and editorial approval.
- **`BR-CUR-04`** `[PROPOSAL]` A curriculum framework version update must never silently mutate historical mastery scores or completed assessment interpretations.

## 4. Academic year and assessment naming (`BR-ACA-*`)

- **`BR-ACA-01`** `[PROPOSAL CONF-04 / OPEN-004]` Assessment labels such as UTS, PTS, PAS, UAS, and Tryout are institution-configurable display types rather than rigid hard-coded domain rules.
- **`BR-ACA-02`** `[PROPOSAL CONF-04 / OPEN-001]` Formal institutional assessments and courses bind to an academic period, subject offering, and eligible cohort (B2C self-paced learners continue using `Learning Path` without requiring school enrollment).
- **`BR-ACA-03`** `[CODE_OBSERVED + PROPOSAL]` Backend timestamps persist in UTC ISO-8601 (`started_at`, `expires_at`, `release_at`); display formats adapt to institution/user timezone rules.

## 5. Exam attempt and timer (`BR-ASM-*`)

- **`BR-ASM-01`** `[OWNER_DECISION ADR-009 + CODE_OBSERVED / TEST_VERIFIED ASM-002]` Only the server decides whether an exam attempt may start, continue, autosave, submit, or expire (`serverNowMs`); client clocks are display aids only.
- **`BR-ASM-02`** `[CODE_OBSERVED]` Persist `started_at`, `expires_at`, `submitted_at`, session `status`, and pinned `snapshots_json` on `assessment_sessions`.
- **`BR-ASM-03`** `[CODE_OBSERVED / TEST_VERIFIED]` Page refresh or reconnect must never reset remaining exam time or reorder pinned snapshot questions/options.
- **`BR-ASM-04`** `[CODE_OBSERVED / TEST_VERIFIED ASM-003 + PROPOSAL VF-11]` Answer autosaves are attempt-scoped and idempotent (`idempotency_records`); monotonic revision / multi-tab stale-write rules must prevent older requests overwriting newer saves (`DOC-MIG-06`).
- **`BR-ASM-05`** `[CODE_OBSERVED / TEST_VERIFIED ASM-004 + PROPOSAL VF-11]` Manual submit and timer expiry races must yield exactly one terminal state (`submitted`/`graded`/`expired`) without corrupting grading (`DOC-MIG-06`).
- **`BR-ASM-06`** `[OWNER_DECISION + TEST_VERIFIED ASM-007 / ASM-008]` Hearts are strictly forbidden (`heartsEnabled === false`) and XP never influences academic scores (`xpAffectsGrade === false`) on formal exams and tryouts.

## 6. Grading and result release (`BR-GRD-*`)

- **`BR-GRD-01`** `[OWNER_DECISION LEG-OPEN-02 + CODE_OBSERVED / TEST_VERIFIED ASM-006]` Grading completion and student result/explanation visibility are separate states governed by `release_policy` and `release_at`.
- **`BR-GRD-02`** `[CODE_OBSERVED]` Automatic objective scoring uses snapshot-pinned `authoringSnapshot` answer specs and deterministic domain graders (`gradeAssessmentSession`).
- **`BR-GRD-03`** `[CODE_OBSERVED + PROPOSAL]` `worked_solution` manual grading (`gradeWorkedSubmission`) stores rubric marks, grader identity, feedback, and immutable `audit_logs`; formal multi-grader moderation history is `PROPOSAL`.
- **`BR-GRD-04`** `[PROPOSAL OPEN-011]` Gradebook updates and weighted term aggregations are idempotent and auditable.
- **`BR-GRD-05`** `[PROPOSAL OPEN-011]` Appeals/regrades never overwrite or destroy previous grade history.

## 7. AI-generated question governance (`BR-AI-*`)

- **`BR-AI-01`** `[OWNER_DECISION ADR-PROD-002 + TEST_VERIFIED AIQ-007 / AIQ-010]` AI output begins strictly as `draft` (via `promoteGeneratedItemToDraft`) and never publishes directly to live question banks or exams.
- **`BR-AI-02`** `[CODE_OBSERVED + PROPOSAL OPEN-006]` Generated questions carry source provenance, model/provider/version, prompt/template version, run ID, and deterministic validation report (source file/page/paragraph citation required once file ingestion is added).
- **`BR-AI-03`** `[PROPOSAL]` System must distinguish factual evidence extracted from an authorized source document from model-generated explanation or inference.
- **`BR-AI-04`** `[CODE_OBSERVED / TEST_VERIFIED AIQ-002..005]` Fluent language never proves correctness; `verifyGeneratedItemDeterministic` blocks malformed JSON, wrong arithmetic, nonexistent competency IDs, and executable `<script>`/`eval()` payloads before human review.
- **`BR-AI-05`** `[OWNER_DECISION LEG-OPEN-03 + CODE_OBSERVED + PROPOSAL VF-04/08]` AI runs enforce `budgetCapUsd` (`$1.00` default), bounded retries (`MAX_RETRIES_EXCEEDED`), cancellation, audit trail, and strict tenant/owner isolation across all run/item endpoints (`VF-08` audit in `DOC-MIG-06`).

## 8. Localization and scripts (`BR-I18N-*` — `CONF-11`, `OPEN-008`)

- **`BR-I18N-01`** `[PROPOSAL ADR-PROD-004]` `language`, `script`, `locale`, and `text_direction` are separate metadata dimensions.
- **`BR-I18N-02`** `[PROPOSAL CONF-11 / VF-05]` Store raw Unicode text (`NFC`) without lossy folding; preserve required Arabic harakat/diacritics and regional-script code points (`raw_value` preserved).
- **`BR-I18N-03`** `[PROPOSAL CONF-11 / VF-07]` Apply RTL at component/container boundaries (`dir="rtl"`) and isolate mixed Arabic/Latin/numeric fragments using `<bdi>` / BiDi isolation.
- **`BR-I18N-04`** `[PROPOSAL EM-I18N-005 / CONF-14]` Self-hosted font coverage and verified open font license (`OFL` + `THIRD_PARTY_NOTICES`) are mandatory before claiming release readiness for Arabic or Javanese/Sundanese/Balinese scripts.
- **`BR-I18N-05`** `[PROPOSAL VF-05]` Search and profile-specific grading normalization (`strict_harakat` vs `ignore_harakat`) must be versioned, testable, and non-destructive to stored raw text.

## 9. Audit and privacy (`BR-AUD-*`)

- **`BR-AUD-01`** `[CODE_OBSERVED / TEST_VERIFIED]` `audit_logs` and `xp_ledger` are database-enforced append-only tables (`trg_audit_logs_immutable`, `trg_xp_ledger_immutable` in `002_indexes_and_guards.sql`); corrections append compensating entries rather than `UPDATE`/`DELETE`.
- **`BR-AUD-02`** `[CODE_OBSERVED / TEST_VERIFIED]` Application logs and audit payloads must redact passwords, access/refresh tokens, and raw secrets (`apps/api/src/security/logger.js`).
- **`BR-AUD-03`** `[PROPOSAL CONF-14 / OPEN-009]` Data retention and deletion policies must satisfy approved institutional policy and Indonesian PDP minor-consent regulations (`LEG-OPEN-04`).
- **`BR-AUD-04`** `[PROPOSAL OPEN-004]` If browser proctoring signals are introduced later, signals are reviewable evidence only and never trigger automatic disciplinary findings or grade invalidation alone.

## 10. Journey Experience Engine (`BR-JRN-*` — Preserved Phase 1–4 `ADR-001..005`)

- **`BR-JRN-01`** `[OWNER_DECISION ADR-001 + TEST_VERIFIED]` Progression uses one canonical hierarchy (`Curriculum -> Subject -> Learning Path -> Chapter -> Journey Node -> Activity -> Question`); Level `0–10` rank never acts as a parallel academic unlock engine.
- **`BR-JRN-02`** `[OWNER_DECISION ADR-002 + TEST_VERIFIED]` All `6` templates (`adventure`, `board`, `explore`, `skill`, `racing`, `galaxy`) render the same canonical `JourneyViewModel` (`contracts/journey-view-v1.schema.json`).
- **`BR-JRN-03`** `[OWNER_DECISION ADR-003 + TEST_VERIFIED JRN-001..005 / JRN-010]` Chapter template selection snapshots immutably (`UNIQUE (user_id, chapter_id)`) on chapter open; mid-chapter changes set `pendingTemplateId` and take effect only on `startNextChapter` (with `Adaptive` fallback notice if locked/disabled).
- **`BR-JRN-04`** `[OWNER_DECISION ADR-004 + TEST_VERIFIED JRN-006..008]` `Random` mode picks server-side once at chapter creation, excludes the immediate previous template when alternatives exist, and never rerolls on page refresh.
- **`BR-JRN-05`** `[OWNER_DECISION ADR-005 + TEST_VERIFIED JRN-009 / JRN-011 / ADR-005]` Special template unlocks via achievement or premium entitlement alter visual presentation only (forged locked requests return `TEMPLATE_LOCKED`), and node completion requires prerequisite fulfillment (`NODE_PREREQUISITE_NOT_MET`).

## 11. Mastery, Spaced Repetition & Gamification (`BR-PRG-*` — Preserved Phase 1–4 `ADR-008`, `ASM-DEC-03/05`)

- **`BR-PRG-01`** `[OWNER_DECISION ADR-008 + TEST_VERIFIED PRG-002]` Competency mastery (`0–100`) is computed purely from learning evidence (`computeCompetencyMasteryFromEvidence`), never from XP or player rank.
- **`BR-PRG-02`** `[OWNER_DECISION ASM-DEC-03 + TEST_VERIFIED PRG-006 / PRG-007]` Mastery enforces anti-farming decay (`0.25^repeatCount` per identical `questionId:questionVersion`) and spaced repetition base intervals `[1, 3, 7, 14, 30]` days; low mastery triggers remedial suggestions without punitive reset.
- **`BR-PRG-03`** `[OWNER_DECISION LEG-OPEN-01 + TEST_VERIFIED JRN-012 / PRG-004 / PRG-005]` First completion of an incomplete node awards XP via idempotent append-only `xp_ledger`; replaying a completed node yields `0 XP`, and reversals insert `debit_compensation` entries.
- **`BR-PRG-04`** `[OWNER_DECISION ASM-DEC-05 / LEG-OPEN-04 + TEST_VERIFIED]` `isMinor === true` accounts are masked on leaderboards (`Penjelajah #XXXX`) to all other viewers until `privacyOptInPublicName === true` with guardian consent.
- **`BR-PRG-05`** `[CODE_OBSERVED / TEST_VERIFIED]` Hearts apply exclusively to `practice` mode (`shouldUseHearts('practice')`), never to `tryout` or `formal_exam`.

## 12. 14 Question Types & Student Delivery (`BR-QST-*` — Preserved Phase 1–4 `ADR-006/007`, `ASM-DEC-06`)

- **`BR-QST-01`** `[OWNER_DECISION ADR-006 + TEST_VERIFIED QST-009]` All authoring/delivery pipelines support all `14` canonical `QUESTION_TYPES` (`enums.js`); legacy `essay` normalizes to `worked_solution` with `responseMode: 'rich_text'`.
- **`BR-QST-02`** `[OWNER_DECISION ADR-007 + TEST_VERIFIED QST-005 / QST-006]` Student delivery uses exclusively `toStudentDeliveryDto` (`question-student-delivery-v1.schema.json`), stripping `answerSpec`, `scoring`, `provenance`, `governance`, and unreleased explanations.
- **`BR-QST-03`** `[OWNER_DECISION ASM-DEC-06 / LEG-OPEN-05 + CODE_OBSERVED]` Mathematical and physics expression validation/grading uses recursive deterministic parsing (`evaluateMathExpression` / `areMathExpressionsEquivalent`), strictly prohibiting `eval()` or `new Function()`.

## 13. School Portal, Counseling BK, Parent Scope & Platform Admin (`BR-SCH-*` — Preserved Phase 1–4)

- **`BR-SCH-01`** `[CODE_OBSERVED / TEST_VERIFIED]` Parent accounts can read only students explicitly linked in `parent_student_links` (`canAccessLinkedStudent`, default max `4` children per `LEG-OPEN-03`); unlinked access returns `403 FORBIDDEN_STUDENT_LINK`.
- **`BR-SCH-02`** `[CODE_OBSERVED / TEST_VERIFIED]` Every read (`COUNSELING_SIGNALS_ACCESSED`) and write (`COUNSELING_NOTE_RECORDED`) on School Counseling (BK) data requires `school.counseling_access`, checks tenant/class scope, and writes an immutable `audit_logs` entry.
- **`BR-SCH-03`** `[CODE_OBSERVED / TEST_VERIFIED]` `platform_curriculum_admin` is strictly isolated from tenant, user, billing, and global audit-log management (`403`), while `platform_super_admin` cross-tenant mutations require `auditReason` (`>= 5` characters, else `422 AUDIT_REASON_REQUIRED`).
