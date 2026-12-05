# Sources and Verification Notes

**Research snapshot date:** `2026-12-01` (reconciled in `DOC-MIG-04`, `2026-12-01`)  
**Canonical Evidence Labels:** `OWNER_DECISION` · `CODE_OBSERVED` · `TEST_VERIFIED` · `SOURCE_OBSERVED` · `PROPOSAL` · `PUBLICLY_DOCUMENTED` · `NOT_INSPECTED` · `INFERENCE` · `OPEN_QUESTION` · `NOT_VERIFIED`

These external sources support repository identity, project purpose, public feature claims, and visible license signals. **Unpinned GitHub repository URLs do not substitute for pinned-commit source-code review (`CONF-14`, `CONF-16`).**

## 1. Initial External LMS, CBT & AI Discovery References (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)

1. Moodle repository/README: https://github.com/moodle/moodle *(unpinned discovery URL)*
2. Moodle quiz view implementation example: https://github.com/moodle/moodle/blob/main/public/mod/quiz/view.php *(mutable `main` branch URL — unpinned)*
3. Chamilo LMS repository/README: https://github.com/chamilo/chamilo-lms *(unpinned discovery URL)*
4. Chamilo releases: https://github.com/chamilo/chamilo-lms/releases *(unpinned discovery URL)*
5. Chamilo documentation repo: https://github.com/chamilo/docs *(unpinned discovery URL)*
6. Open edX platform repository/README/license: https://github.com/openedx/openedx-platform *(unpinned discovery URL)*
7. Open edX license file: https://github.com/openedx/openedx-platform/blob/master/LICENSE *(mutable `master` branch URL — unpinned)*
8. ILIAS official repository: https://github.com/ILIAS-eLearning/ILIAS *(unpinned discovery URL)*
9. Canvas LMS repository: https://github.com/instructure/canvas-lms *(unpinned discovery URL)*
10. Canvas license file: https://github.com/instructure/canvas-lms/blob/master/LICENSE *(mutable `master` branch URL — unpinned)*
11. Indonesian CBT Online repository: https://github.com/septianrahmadw/cbt-online *(unpinned discovery URL)*
12. Student Online Exam System candidate: https://github.com/MPC2080/student-online-exam-system *(unpinned discovery URL)*
13. ExamSense: https://github.com/dawidth17/ExamSense *(unpinned discovery URL)*
14. AI-soal: https://github.com/SAJADDIPURO/AI-soal *(unpinned discovery URL)*
15. Ailyt/Quiz: https://github.com/Ailyt/Quiz *(unpinned discovery URL)*

### Publicly Documented Claims Reflected as Discovery Input (`PUBLICLY_DOCUMENTED`)

- Moodle README describes Moodle as an open-source learning platform and states GPL v3; its quiz module has a public code path under `public/mod/quiz/`.
- Chamilo README lists learning paths, assignments, attendance, gradebook, analytics, multilingual/RTL, and quiz capabilities; its README says AI features may require configured external services/subscriptions. Project materials refer to GPLv3+.
- Open edX README describes the LMS and Studio, a modular monolith plus independently deployable applications and React micro-frontends; repository metadata/readme state AGPL v3 unless otherwise noted.
- ILIAS repository describes an open-source LMS and displays GPL-3.0.
- Canvas README states open-source LMS and its LICENSE is AGPLv3.
- CBT Online README lists Indonesian CBT features such as server timer, autosave/reconnect, LaTeX, and proctoring signals; actual code behavior and license remain `NOT_INSPECTED`.
- ExamSense and AI-soal README descriptions provide examples of document ingestion and question generation; code quality and license remain `NOT_INSPECTED`.
- Ailyt/Quiz README describes local-first multi-format question generation; code quality and license remain `NOT_INSPECTED`.

Do not expand these statements beyond the cited repository content. Branch heads are mutable; pin exact 40-character commit SHAs before source-code audit.

---

## 2. Additional Sources Added in v2.0 (Reconciled in `DOC-MIG-04`, `2026-12-01`)

### 2.1 EduMotion Repository Sources (`CODE_OBSERVED` at Pinned Codebase SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)

*(Reconciled from mutable `main` URLs in v2.0 to exact pinned repository paths; runtime code is identical at `48394156c20c6eee9fa0082a7247515541bf93ce`.)*

16. EduMotion primary repository: https://github.com/mukhlistwet/edumotion-comprehensive-review (`commit 48394156c20c6eee9fa0082a7247515541bf93ce`)
17. EduMotion canonical schema: [`apps/api/migrations/001_canonical_schema.sql`](../../apps/api/migrations/001_canonical_schema.sql) & [`002_indexes_and_guards.sql`](../../apps/api/migrations/002_indexes_and_guards.sql)
18. EduMotion auth & token security: [`apps/api/src/services/auth-service.js`](../../apps/api/src/services/auth-service.js) & [`apps/api/src/security/tokens.js`](../../apps/api/src/security/tokens.js) *(source-path audit completed in `DOC-MIG-06`: [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md); live reproduction queued in `EM-000b..e`)*
19. EduMotion AI & assessment services: [`apps/api/src/services/ai-service.js`](../../apps/api/src/services/ai-service.js) & [`apps/api/src/services/assessment-service.js`](../../apps/api/src/services/assessment-service.js) *(source-path audit completed in `DOC-MIG-06`: [`research/SECURITY_FINDINGS_REGISTER.md`](research/SECURITY_FINDINGS_REGISTER.md); live reproduction queued in `EM-000b..e`)*
20. EduMotion question & domain engines: [`packages/domain/src/question-engine.js`](../../packages/domain/src/question-engine.js) & [`packages/domain/src/`](../../packages/domain/src/index.js)

### 2.2 Additional External Discovery References (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` — `CONF-14`, `CONF-16`)

*(Added in v2.0 as unpinned repository discovery links; downgraded in `DOC-MIG-04` from unverified `"Live-Verified"` / `"Live-Audited"` wording until pinned-commit audit and file-level license review occur per [`research/SOURCE_CODE_AUDIT_PROTOCOL.md`](research/SOURCE_CODE_AUDIT_PROTOCOL.md).)*

21. Frappe LMS: https://github.com/frappe/lms *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
22. GarudaCBT & Docs: https://github.com/garudacbt/cbt & https://garudacbt.github.io/cbt/ *(unpinned discovery URLs; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
23. QST Assessment Platform: https://github.com/bobb34/QST *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
24. QuizWeaver: https://github.com/robyn-collie/quizweaver *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
25. MK-QuizFlow: https://github.com/mk-knight23/MK-QuizFlow *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
26. Moodle GenAI Question Bank: https://github.com/cgrevisse/moodle-qbank_genai *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*
27. QTI Package Maker: https://github.com/vosslab/qti_package_maker *(unpinned discovery URL; `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)*

---

## 3. v2.1 evidence limitations and required additions

This source list documents external discovery references and pinned EduMotion product-capability paths, not a completed third-party code or license audit. Before any external reference can be upgraded from `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED` to `CODE_VERIFIED`, record:

- repository URL and exact immutable 40-character commit SHA (never use `main`, `master`, or `release_*` as a final pin);
- date checked and selected release/tag;
- exact source paths, symbols, and line ranges relevant to the capability;
- relevant automated tests and whether they were actually executed locally (with command and exit code);
- actual license file, file-header notices, asset/font licenses, and transitive dependency licenses in [`research/LICENSE_AND_REUSE_GUARDRAILS.md`](research/LICENSE_AND_REUSE_GUARDRAILS.md);
- `ADOPT / ADAPT / REJECT / DEFER / UNKNOWN` decision per feature, with rationale;
- confidence and uninspected areas.

A README or GitHub page feature claim must be labeled `PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`, never `CODE_VERIFIED` or `TEST_VERIFIED`. Use canonical underscore labels (`OWNER_DECISION`, `CODE_OBSERVED`, `TEST_VERIFIED`, `SOURCE_OBSERVED`, `PROPOSAL`, `PUBLICLY_DOCUMENTED`, `NOT_INSPECTED`, `OPEN_QUESTION`) consistently across `docs/specification-baseline/`.
