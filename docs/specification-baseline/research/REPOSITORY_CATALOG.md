# Repository Catalog — EduMotion Reference Baseline

**Snapshot date:** `2026-12-01` (reconciled in `DOC-MIG-04` for [`CONF-14`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14) & [`CONF-16`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-16))  
**Evidence level:** `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` — public GitHub repository metadata and README/release claims only across **all 17 repositories** (`§1`–`§3` and `§8`); **zero external repositories have been pinned to an immutable commit SHA or audited at source/test level yet.** Follow [`SOURCE_CODE_AUDIT_PROTOCOL.md`](SOURCE_CODE_AUDIT_PROTOCOL.md) before upgrading any entry to `CODE_VERIFIED` or `ADOPT`/`ADAPT`.

> [!NOTE]
> All external repository URLs below are unpinned discovery URLs (`CONF-14`). Do not treat any README claim, visible license badge, or candidate pattern as verified code behavior or approved requirement without pinned-commit source and license verification ([`LICENSE_AND_REUSE_GUARDRAILS.md`](LICENSE_AND_REUSE_GUARDRAILS.md)).

## 1. Primary LMS references (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

| ID | Repository (Unpinned Discovery URL) | Publicly stated focus/features (`PUBLICLY_DOCUMENTED`) | Visible license signal (Unverified) | EduMotion candidate area (NOT ADOPTED) | Audit status |
|---|---|---|---|---|---|
| `REF-LMS-01` | [moodle/moodle](https://github.com/moodle/moodle) | Open-source LMS; personalized learning environment; quiz module has quiz attempt flow and access management. | `GPL-3.0` at repository level | Course/activity structure, question bank, quiz/attempt lifecycle, gradebook, plugins, standards. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-LMS-02` | [chamilo/chamilo-lms](https://github.com/chamilo/chamilo-lms) | LMS with learning paths, assignments, attendance, gradebook, analytics, quizzes, multilingual/RTL, integrations, and stated AI-assisted features. | `GPL-3.0+` stated by project | Learning path, exam/question types, attendance, multilingual/RTL, operational patterns. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-LMS-03` | [openedx/openedx-platform](https://github.com/openedx/openedx-platform) | LMS + Studio authoring; modular monolith plus independently deployable applications and React micro-frontends. | `AGPL-3.0` at repository level, with possible file exceptions | Course authoring vs delivery separation, modular boundaries, content delivery, grading/assessment patterns. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-LMS-04` | [ILIAS-eLearning/ILIAS](https://github.com/ILIAS-eLearning/ILIAS) | Open-source LMS with release branches; extensible via plugins; `release_11` branch visible. | `GPL-3.0` at repository level | Learning modules, repository/object model, assessment, roles, plugin architecture. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-LMS-05` | [instructure/canvas-lms](https://github.com/instructure/canvas-lms) | Open-source Canvas LMS. README describes it as an open-source LMS. | `AGPL-3.0` in LICENSE | Course structure, assignment/grade workflows, role-oriented UI and API patterns. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |

## 2. Assessment / CBT references (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

| ID | Repository (Unpinned Discovery URL) | Publicly stated focus/features (`PUBLICLY_DOCUMENTED`) | Visible license signal (Unverified) | EduMotion candidate area (NOT ADOPTED) | Audit status |
|---|---|---|---|---|---|
| `REF-CBT-01` | [septianrahmadw/cbt-online](https://github.com/septianrahmadw/cbt-online) | Indonesian CBT: Laravel, Inertia, React, Tailwind, KaTeX, image questions, server timer, autosave, reconnect sync, proctoring signals, weighted scores and export. | Must inspect actual `LICENSE` file; do not infer permissive license from public visibility. | Local Indonesian school/madrasah/university workflows; CBT interaction and LaTeX requirements. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-CBT-02` | [MPC2080/student-online-exam-system](https://github.com/MPC2080/student-online-exam-system) | Django REST + React; timed exams, autosave, review flags, question map, backend scoring, analytics; README self-describes project maturity. | Must inspect actual `LICENSE` file. | Secondary UX behavior examples only; do not treat self-reported readiness as production evidence. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |

## 3. AI question-generation references (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

| ID | Repository (Unpinned Discovery URL) | Publicly stated focus/features (`PUBLICLY_DOCUMENTED`) | Visible license signal (Unverified) | EduMotion candidate area (NOT ADOPTED) | Audit status |
|---|---|---|---|---|---|
| `REF-AI-01` | [dawidth17/ExamSense](https://github.com/dawidth17/ExamSense) | PDF/DOCX extraction, language detection, NLP/AI question generation, configurable difficulty/count, several question types, attempts, history, weak-concept detection and recommendations. | Inspect `LICENSE` and dependency notices before any reuse. | Source ingestion, language detection, generation pipeline, learner analytics ideas. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-AI-02` | [SAJADDIPURO/AI-soal](https://github.com/SAJADDIPURO/AI-soal) | TXT/PDF/DOCX input, MCQ/essay generation via Gemini, JSON validation/repair retries, server-side API key. | Inspect actual `LICENSE` and dependency notices. | Structured output validation, retry/repair strategy, secret handling. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |
| `REF-AI-03` | [Ailyt/Quiz](https://github.com/Ailyt/Quiz) | Repository description presents a local-first AI exam generator for PDF/Word/PPT/images/text, several question types, offline-capable client workflows and exam relay. | Inspect actual `LICENSE`, bundled assets, and dependency notices. | Local-first data handling, multimodal ingestion, model-provider compatibility, question review flow. | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (unpinned URL; source & license audit pending) |

## 4. Source-level paths that should be inspected first

The following are starting points for future pinned-commit audits, not proof that all relevant logic is located there:

- Moodle: `public/mod/quiz/`, `question/`, `grade/`, `course/`, `mod/assign/`.
- Chamilo: inspect quiz/exercise, learning paths, gradebook, course, language/RTL, and AI-related release changes.
- Open edX: inspect course authoring/content structures, LMS delivery, assessment/grading, APIs, and frontend MFEs.
- ILIAS: inspect assessment/test components, learning modules, repository/object model, RBAC, and plugin interfaces.
- Canvas: inspect courses, assignments, quizzes, submissions, gradebook, permissions, and API.
- CBT Online: inspect exam state/timer, answer autosave/recovery, question rendering, proctoring event handling, scoring, imports/exports.
- ExamSense / AI-soal / Ailyt Quiz: inspect file parsing, chunking, prompt construction, schema validation, retries, model calls, answer validation, privacy, and persistence.
- Additional §8 candidate repos (`frappe/lms`, `garudacbt/cbt`, `bobb34/QST`, `robyn-collie/quizweaver`, `mk-knight23/MK-QuizFlow`, `cgrevisse/moodle-qbank_genai`, `vosslab/qti_package_maker`): inspect exact pinned commit SHA, `LICENSE`/notices, relevant workflows, and tests before drawing architectural conclusions.

Agents must replace these starting points with exact files, symbols, line ranges, and 40-character commit SHAs from actually checked-out code per [`SOURCE_CODE_AUDIT_PROTOCOL.md`](SOURCE_CODE_AUDIT_PROTOCOL.md).

## 5. Preliminary feature comparison (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

| Capability | Moodle | Chamilo | Open edX | ILIAS | Canvas | CBT refs | AI refs |
|---|---|---|---|---|---|---|---|
| Course/learning content | Candidate reference | Candidate reference | Candidate core focus | Candidate core focus | Candidate core focus | Usually limited | Limited |
| Learning path/activities | Inspect modules | README explicitly lists learning paths | Course authoring/delivery | Inspect learning modules | Modules/courses | Usually not full LMS | Limited |
| Question/quiz engine | Candidate reference | README: 20+ question types | Assessment/grading focus | Assessment reference | Quiz/assignment reference | CBT-focused | Generated question workflow |
| Timed exam / attempts | Inspect quiz attempt code | README lists time limits/adaptive tests | Inspect assessment services | Inspect test services | Inspect quiz engine | README lists timers/autosave | Varies |
| Gradebook / analytics | Inspect grade APIs | README lists gradebook/analytics | Inspect grading/analytics | Inspect grade services | Candidate reference | Results/analytics in README | Learner analytics in ExamSense |
| AI generation | Plugin/ecosystem research | README/release mentions AI quick-test generation; external provider caveat | Separate ecosystem/components to inspect | Plugin ecosystem | External ecosystem | Not core in CBT repo | Primary focus |
| RTL/multilingual | Inspect language packs and RTL behavior | README says 60+ languages and RTL | Inspect i18n/MFE behavior | Inspect language support | Inspect locale behavior | Must verify | ExamSense says Romanian/English |
| Regional Indonesian scripts | Must verify | Must verify | Must verify | Must verify | Must verify | Must verify | Must verify |

This table is a discovery guide, not a final scoring model or code audit. Do not claim any capability is verified or supported until pinned commit SHA, source inspection, and test evidence are recorded.

## 6. Repository selection policy

- **Primary architecture/behavior references (pending audit):** Moodle, Chamilo, Open edX, ILIAS, Canvas, plus §8 candidate `frappe/lms`.
- **Local CBT & assessment workflow references (pending audit):** CBT Online, plus §8 candidates `garudacbt/cbt` and `bobb34/QST`.
- **AI generation & QTI interoperability references (pending audit):** ExamSense, AI-soal, Ailyt/Quiz, plus §8 candidates `robyn-collie/quizweaver`, `mk-knight23/MK-QuizFlow`, `cgrevisse/moodle-qbank_genai`, and `vosslab/qti_package_maker`.
- Do not choose one upstream LMS to copy wholesale. EduMotion already has its own implemented domain boundaries (`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`) and target workflows.
- Rank references per capability only after pinned source audit, never by star counts, download counts, or marketing claims.
- Pin exact 40-character commit SHAs before source audit. Branch names such as `main`, `master`, or `release_11` are not immutable references.

## 7. Source links (Unpinned Discovery URLs — `CONF-14`)

- Moodle repository and README: https://github.com/moodle/moodle *(unpinned)*
- Moodle quiz entry implementation example: https://github.com/moodle/moodle/blob/main/public/mod/quiz/view.php *(unpinned `main`)*
- Chamilo repository: https://github.com/chamilo/chamilo-lms *(unpinned)*
- Chamilo documentation repository: https://github.com/chamilo/docs *(unpinned)*
- Open edX platform: https://github.com/openedx/openedx-platform *(unpinned)*
- Open edX license: https://github.com/openedx/openedx-platform/blob/master/LICENSE *(unpinned `master`)*
- ILIAS repository: https://github.com/ILIAS-eLearning/ILIAS *(unpinned)*
- Canvas repository: https://github.com/instructure/canvas-lms *(unpinned)*
- Canvas license: https://github.com/instructure/canvas-lms/blob/master/LICENSE *(unpinned `master`)*
- CBT Online: https://github.com/septianrahmadw/cbt-online *(unpinned)*
- Student Online Exam System: https://github.com/MPC2080/student-online-exam-system *(unpinned)*
- ExamSense: https://github.com/dawidth17/ExamSense *(unpinned)*
- AI-soal: https://github.com/SAJADDIPURO/AI-soal *(unpinned)*
- Ailyt/Quiz: https://github.com/Ailyt/Quiz *(unpinned)*
- Frappe LMS (`REF-LMS-06`): https://github.com/frappe/lms *(unpinned)*
- GarudaCBT (`REF-CBT-03`): https://github.com/garudacbt/cbt · https://garudacbt.github.io/cbt/ *(unpinned)*
- QST Assessment Platform (`REF-CBT-04`): https://github.com/bobb34/QST *(unpinned)*
- QuizWeaver (`REF-AI-04`): https://github.com/robyn-collie/quizweaver *(unpinned)*
- MK-QuizFlow (`REF-AI-05`): https://github.com/mk-knight23/MK-QuizFlow *(unpinned)*
- Moodle GenAI Question Bank (`REF-AI-06`): https://github.com/cgrevisse/moodle-qbank_genai *(unpinned)*
- QTI Package Maker (`REF-INT-01`): https://github.com/vosslab/qti_package_maker *(unpinned)*

See [`LICENSE_AND_REUSE_GUARDRAILS.md`](LICENSE_AND_REUSE_GUARDRAILS.md) for visible license signals and mandatory clean-room rules across all 17 repositories.  
**Discovery snapshot date:** `2026-12-01`. Repository content, branches, releases, licenses, and project maintenance can change. Pin exact commit SHAs before using these references for technical decisions.

---

## 8. Pembaruan v2.0 — Repositori Referensi Tambahan (Discovery Only — `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

> [!IMPORTANT]
> **`CONF-16` Reconciliation (`DOC-MIG-04`, `2026-12-01`):** Prior v2.0 wording labeled the seven repositories below `"Terverifikasi (Live-Audited 1 Desember 2026)"`, cited `"2.261 pytest passing"` without local test logs, and labeled patterns `"Pola yang Diadopsi ke EduMotion"`. Because no pinned 40-character commit SHAs, inspected source paths/line ranges, license file audits, or local test execution logs exist, all seven entries are explicitly downgraded to **`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` candidate references pending audit** in accordance with [`../SOURCES_AND_VERIFICATION.md`](../SOURCES_AND_VERIFICATION.md) and [`SOURCE_CODE_AUDIT_PROTOCOL.md`](SOURCE_CODE_AUDIT_PROTOCOL.md).

| ID | Repository (Unpinned Discovery URL) | Publicly Stated Focus & Claims (`PUBLICLY_DOCUMENTED`) | Visible License Signal (Unverified) | Candidate Patterns Pending Audit (NOT ADOPTED) | Audit Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REF-LMS-06` | [frappe/lms](https://github.com/frappe/lms) | README/repo claims Python (Frappe) + TypeScript/Vue 3; Course–Chapter–Lesson hierarchy, Batches, Live Zoom, PDF certificates. | `AGPL-3.0` (visible signal; file-level audit pending) | Candidate UX and batch-management patterns pending pinned-commit audit, license review, and clean-room comparison (`NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
| `REF-CBT-03` | [garudacbt/cbt](https://github.com/garudacbt/cbt) ([Docs](https://garudacbt.github.io/cbt/)) | README/docs describe Indonesian school CBT + E-Learning + Rapor + Buku Induk; room/session/token/proctor concepts, LAN offline mode, tab detection, AKM + LaTeX + Arabic fonts, Word/Excel import, item analysis. | `MIT` (visible signal; must verify `LICENSE` & bundled assets at pinned commit) | Candidate operational SOP concepts for Indonesian school UTS/PTS/UAS/PAS & import formats pending pinned-commit audit and Owner scope approval (`CONF-04`, `NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
| `REF-CBT-04` | [bobb34/QST](https://github.com/bobb34/QST) | README/repo describe multi-tenant assessment engine, single-login lock, brute-force lockout, Math/Chemistry (`mhchem`) auto-marking, IMS QTI 1.2–3.0 & Moodle XML. | `GPL-2.0` (visible signal; strong copyleft — code reuse prohibited without legal review) | Candidate behavioral concepts for single-session exam locking & STEM auto-marking pending pinned-commit audit (`NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
| `REF-AI-04` | [robyn-collie/quizweaver](https://github.com/robyn-collie/quizweaver) | README claims multi-agent LLM (Generator + Critic), Bloom/Webb DOK taxonomy, 10 question types, 5 blueprints, multi-LLM providers, token cost tracking, PDF/DOCX/GIFT/QTI export. *(Any pytest count is an unverified public discovery claim with zero pinned SHA or local test log.)* | `MIT` (visible signal; verify `LICENSE` & Python dependencies at pinned commit) | Candidate clean-room architecture ideas for *Glass Box* AI generation & deterministic guardrails pending pinned-commit audit (`NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit & test log pending) |
| `REF-AI-05` | [mk-knight23/MK-QuizFlow](https://github.com/mk-knight23/MK-QuizFlow) | README claims Next.js App Router + TypeScript + IndexedDB dual-mode offline/AI workflows, client-side PDF extraction, SM-2 flashcards. | `MIT` (visible signal; verify `LICENSE` & npm dependencies at pinned commit) | Candidate client-side PDF parsing and offline queue ideas pending pinned-commit security/conflict audit (`NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
| `REF-AI-06` | [cgrevisse/moodle-qbank_genai](https://github.com/cgrevisse/moodle-qbank_genai) | README describes Moodle AI Question Bank plugin using Structured Output API, MCQ/Essay + rubric generation into bank, and auto-tagging. | `GPL-3.0` (visible signal; strong copyleft — code reuse prohibited without legal review) | Candidate clean-room patterns for structured-output schema validation & auto-tagging pending pinned-commit audit (`NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
| `REF-INT-01` | [vosslab/qti_package_maker](https://github.com/vosslab/qti_package_maker) | README describes Python converter for QTI 1.2/2.1, Moodle Aiken/YAML, HTML self-grading, and image/table preservation. | `LGPL-3.0` (visible signal; check linking/redistribution terms at pinned commit) | Candidate question-bank QTI/interoperability format patterns pending pinned-commit audit (`EM-019`, `NOT ADOPTED`). | `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` (pinned SHA, file/license audit pending) |
