# Repository Catalog — EduMotion Reference Baseline

**Snapshot date:** 2026-12-01
**Evidence level:** public GitHub repository metadata and README/release information; not yet a complete source-code audit.

## 1. Primary LMS references

| ID | Repository | Publicly stated focus/features | License signal | EduMotion use | Audit status |
|---|---|---|---|---|---|
| REF-LMS-01 | [moodle/moodle](https://github.com/moodle/moodle) | Open-source LMS; personalized learning environment. The quiz module has a dedicated quiz attempt flow and access management. | GPL-3.0 at repository level | Course/activity structure, question bank, quiz/attempt lifecycle, gradebook, plugins, standards. | README/repository metadata reviewed; source audit pending. |
| REF-LMS-02 | [chamilo/chamilo-lms](https://github.com/chamilo/chamilo-lms) | LMS with learning paths, assignments, attendance, gradebook, analytics, quizzes, multilingual/RTL, integrations, and stated AI-assisted features. | GPL-3.0+ stated by project | Learning path, exam/question types, attendance, multilingual/RTL, operational patterns. | README/release/license pages reviewed; source audit pending. |
| REF-LMS-03 | [openedx/openedx-platform](https://github.com/openedx/openedx-platform) | LMS + Studio authoring; modular monolith plus independently deployable applications and React micro-frontends. | AGPL-3.0 at repository level, with possible file exceptions | Course authoring vs delivery separation, modular boundaries, content delivery, grading/assessment patterns. | README/license metadata reviewed; source audit pending. |
| REF-LMS-04 | [ILIAS-eLearning/ILIAS](https://github.com/ILIAS-eLearning/ILIAS) | Open-source LMS with release branches; extensible via plugins; release_11 branch visible. | GPL-3.0 at repository level | Learning modules, repository/object model, assessment, roles, plugin architecture. | Repository page/README reviewed; source audit pending. |
| REF-LMS-05 | [instructure/canvas-lms](https://github.com/instructure/canvas-lms) | Open-source Canvas LMS. README describes it as an open-source LMS. | AGPL-3.0 in LICENSE | Course structure, assignment/grade workflows, role-oriented UI and API patterns. | README/license pages reviewed; source audit pending. |

## 2. Assessment / CBT references

| ID | Repository | Publicly stated focus/features | License signal | EduMotion use | Audit status |
|---|---|---|---|---|---|
| REF-CBT-01 | [septianrahmadw/cbt-online](https://github.com/septianrahmadw/cbt-online) | Indonesian CBT: Laravel, Inertia, React, Tailwind, KaTeX, image questions, server timer, autosave, reconnect sync, proctoring signals, weighted scores and export. | Must inspect actual LICENSE file; do not infer permissive license from public visibility. | Local Indonesian school/madrasah/university workflows; CBT interaction and LaTeX requirements. | README-level claims only; source/license audit pending. |
| REF-CBT-02 | [MPC2080/student-online-exam-system](https://github.com/MPC2080/student-online-exam-system) | Django REST + React; timed exams, autosave, review flags, question map, backend scoring, analytics; README self-describes project maturity. | Must inspect actual LICENSE file. | Secondary UX behavior examples only; do not treat self-reported readiness as production evidence. | Candidate/watchlist; source/license audit pending. |

## 3. AI question-generation references

| ID | Repository | Publicly stated focus/features | License signal | EduMotion use | Audit status |
|---|---|---|---|---|---|
| REF-AI-01 | [dawidth17/ExamSense](https://github.com/dawidth17/ExamSense) | PDF/DOCX extraction, language detection, NLP/AI question generation, configurable difficulty/count, several question types, attempts, history, weak-concept detection and recommendations. | Inspect LICENSE and dependency notices before any reuse. | Source ingestion, language detection, generation pipeline, learner analytics ideas. | README-level claims only; source/license audit pending. |
| REF-AI-02 | [SAJADDIPURO/AI-soal](https://github.com/SAJADDIPURO/AI-soal) | TXT/PDF/DOCX input, MCQ/essay generation via Gemini, JSON validation/repair retries, server-side API key. | Inspect actual LICENSE and dependency notices. | Structured output validation, retry/repair strategy, secret handling. | README-level claims only; source/license audit pending. |
| REF-AI-03 | [Ailyt/Quiz](https://github.com/Ailyt/Quiz) | Repository description presents a local-first AI exam generator for PDF/Word/PPT/images/text, several question types, offline-capable client workflows and exam relay. | Inspect actual LICENSE, bundled assets, and dependency notices. | Local-first data handling, multimodal ingestion, model-provider compatibility, question review flow. | README-level claims only; source/license audit pending. |

## 4. Source-level paths that should be inspected first

The following are starting points, not proof that all relevant logic is located there:

- Moodle: `public/mod/quiz/`, `question/`, `grade/`, `course/`, `mod/assign/`.
- Chamilo: inspect quiz/exercise, learning paths, gradebook, course, language/RTL, and AI-related release changes.
- Open edX: inspect course authoring/content structures, LMS delivery, assessment/grading, APIs, and frontend MFEs.
- ILIAS: inspect assessment/test components, learning modules, repository/object model, RBAC, and plugin interfaces.
- Canvas: inspect courses, assignments, quizzes, submissions, gradebook, permissions, and API.
- CBT Online: inspect exam state/timer, answer autosave/recovery, question rendering, proctoring event handling, scoring, imports/exports.
- ExamSense / AI-soal / Ailyt Quiz: inspect file parsing, chunking, prompt construction, schema validation, retries, model calls, answer validation, privacy, and persistence.

Agent must replace these starting points with exact files, symbols, line ranges, and commit SHA from the actual checked-out code.

## 5. Preliminary feature comparison

| Capability | Moodle | Chamilo | Open edX | ILIAS | Canvas | CBT refs | AI refs |
|---|---|---|---|---|---|---|---|
| Course/learning content | Strong reference | Strong reference | Core focus | Core focus | Core focus | Usually limited | Limited |
| Learning path/activities | Inspect modules | README explicitly lists learning paths | Course authoring/delivery | Inspect learning modules | Modules/courses | Usually not full LMS | Limited |
| Question/quiz engine | Strong reference | README: 20+ question types | Assessment/grading focus | Assessment reference | Quiz/assignment reference | CBT-focused | Generated question workflow |
| Timed exam / attempts | Inspect quiz attempt code | README lists time limits/adaptive tests | Inspect assessment services | Inspect test services | Inspect quiz engine | README lists timers/autosave | Varies |
| Gradebook / analytics | Inspect grade APIs | README lists gradebook/analytics | Inspect grading/analytics | Inspect grade services | Strong reference | Results/analytics in README | Learner analytics in ExamSense |
| AI generation | Plugin/ecosystem research | README/release mentions AI quick-test generation; external provider caveat | Separate ecosystem/components to inspect | Plugin ecosystem | External ecosystem | Not core in CBT repo | Primary focus |
| RTL/multilingual | Inspect language packs and RTL behavior | README says 60+ languages and RTL | Inspect i18n/MFE behavior | Inspect language support | Inspect locale behavior | Must verify | ExamSense says Romanian/English |
| Regional Indonesian scripts | Must verify | Must verify | Must verify | Must verify | Must verify | Must verify | Must verify |

This table is a discovery guide, not a final scoring model. Do not claim a capability is fully supported until source and test evidence is recorded.

## 6. Repository selection policy

- **Primary architecture/behavior references:** Moodle, Chamilo, Open edX, ILIAS, Canvas.
- **Local CBT workflow references:** CBT Online; optionally the secondary exam-system candidate after quality and license checks.
- **AI generation pipeline references:** ExamSense, AI-soal, Ailyt/Quiz.
- Do not choose one upstream LMS to copy wholesale. EduMotion is a product with its own domain boundaries and target workflows.
- Rank references per capability, not by star count or marketing claims.
- Pin exact commit SHA before source audit. Branch names such as `main`, `master`, or `release_11` are not immutable references.

## 7. Source links

- Moodle repository and README: https://github.com/moodle/moodle
- Moodle quiz entry implementation example: https://github.com/moodle/moodle/blob/main/public/mod/quiz/view.php
- Chamilo repository: https://github.com/chamilo/chamilo-lms
- Chamilo documentation repository: https://github.com/chamilo/docs
- Open edX platform: https://github.com/openedx/openedx-platform
- Open edX license: https://github.com/openedx/openedx-platform/blob/master/LICENSE
- ILIAS repository: https://github.com/ILIAS-eLearning/ILIAS
- Canvas repository: https://github.com/instructure/canvas-lms
- Canvas license: https://github.com/instructure/canvas-lms/blob/master/LICENSE
- CBT Online: https://github.com/septianrahmadw/cbt-online
- ExamSense: https://github.com/dawidth17/ExamSense
- AI-soal: https://github.com/SAJADDIPURO/AI-soal
- Ailyt/Quiz: https://github.com/Ailyt/Quiz

**Access date for this catalog: 2026-12-01.** Repository content, branches, releases, licenses, and project maintenance can change. Re-verify before using these references for decisions.

---

## 8. Pembaruan v2.0 — Repositori Referensi Tambahan Terverifikasi (Live-Audited 1 Desember 2026)

Melengkapi katalog awal, tujuh repositori aktif berikut telah diverifikasi langsung pada halaman GitHub/dokumentasi resminya dengan lisensi dan pola arsitektur yang sangat relevan bagi EduMotion:

| ID | Repository | Fokus & Fitur Terverifikasi | Lisensi | Pola yang Diadopsi ke EduMotion |
| :--- | :--- | :--- | :--- | :--- |
| `REF-LMS-06` | [frappe/lms](https://github.com/frappe/lms) (3.5k ★, v16.5.0) | Python (Frappe) + TypeScript/Vue 3; hierarki Course–Chapter–Lesson, Batches, Live Zoom, Sertifikat PDF. | AGPL-3.0 | Pola UX modern yang ringan dan alur manajemen batch. |
| `REF-CBT-03` | [garudacbt/cbt](https://github.com/garudacbt/cbt) (164 ★, v1.6.0, [Docs](https://garudacbt.github.io/cbt/)) | CBT sekolah Indonesia + E-Learning + Rapor + Buku Induk; ruang/sesi/token/pengawas, mode LAN offline, deteksi tab baru, soal AKM + LaTeX + font Arabic, import Word/Excel, analisis butir soal. | **MIT** | Referensi utama SOP operasional UTS/PTS/UAS/PAS sekolah Indonesia dan format impor Word/Excel. |
| `REF-CBT-04` | [bobb34/QST](https://github.com/bobb34/QST) (26k+ dl SourceForge, v3.12.11) | Dedicated multi-tenant assessment engine; single-login lock, brute-force lockout, WYSIWYG Math/Chemistry (`mhchem`) auto-marking, IMS QTI 1.2–3.0 & Moodle XML. | GPL-2.0 | Keamanan single-login ujian & auto-grading persamaan kimia/matematika. |
| `REF-AI-04` | [Robyn-Collie/QuizWeaver](https://github.com/robyn-collie/quizweaver) (2.261 pytest passing) | Multi-Agent LLM (**Generator + Critic**), Bloom's Taxonomy & Webb's DOK deterministik, 10 tipe soal, 5 blueprint (incl. Midterm/Final), multi-LLM (Gemini/Claude/OpenAI/Ollama), tracking biaya token, export PDF/DOCX/GIFT/QTI. | **MIT** | Referensi utama arsitektur *Glass Box* AI Question Generator dan pengaman deterministik. |
| `REF-AI-05` | [mk-knight23/MK-QuizFlow](https://github.com/mk-knight23/MK-QuizFlow) | Next.js App Router + TypeScript + IndexedDB; dual-mode (*Quick Mode* deterministik offline + Vercel AI SDK), ekstraksi PDF 20MB di browser, flashcards SM-2. | **MIT** | Pola *offline-first* IndexedDB, ekstraksi PDF sisi klien, dan fallback deterministik. |
| `REF-AI-06` | [cgrevisse/moodle-qbank_genai](https://github.com/cgrevisse/moodle-qbank_genai) (v1.1.2) | Plugin AI Question Bank Moodle; Structured Output API, generate MCQ & Esai + rubrik grading langsung ke bank soal, dan Auto-Tagging. | GPL-3.0 | Pola integrasi Structured Output & auto-tagging bank soal. |
| `REF-INT-01` | [vosslab/qti_package_maker](https://github.com/vosslab/qti_package_maker) (383 commit) | Konverter Python untuk QTI 1.2 (Canvas), QTI 2.1 (Blackboard), Moodle Aiken/YAML, HTML self-grading, dan preservasi gambar/tabel (`--html-to-image`). | LGPL-3.0 | Pola interoperabilitas bank soal agar tidak terjadi *vendor lock-in*. |
