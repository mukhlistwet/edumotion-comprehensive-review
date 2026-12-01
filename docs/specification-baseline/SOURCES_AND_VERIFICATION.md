# Sources and Verification Notes

Research snapshot date: **2026-12-01**. These sources support repository identity, project purpose, public feature claims and visible license signals. They do not substitute for pinned source-code review.

1. Moodle repository/README: https://github.com/moodle/moodle
2. Moodle quiz view implementation example: https://github.com/moodle/moodle/blob/main/public/mod/quiz/view.php
3. Chamilo LMS repository/README: https://github.com/chamilo/chamilo-lms
4. Chamilo releases: https://github.com/chamilo/chamilo-lms/releases
5. Chamilo documentation repo: https://github.com/chamilo/docs
6. Open edX platform repository/README/license: https://github.com/openedx/openedx-platform
7. Open edX license file: https://github.com/openedx/openedx-platform/blob/master/LICENSE
8. ILIAS official repository: https://github.com/ILIAS-eLearning/ILIAS
9. Canvas LMS repository: https://github.com/instructure/canvas-lms
10. Canvas license file: https://github.com/instructure/canvas-lms/blob/master/LICENSE
11. Indonesian CBT Online repository: https://github.com/septianrahmadw/cbt-online
12. Student Online Exam System candidate: https://github.com/MPC2080/student-online-exam-system
13. ExamSense: https://github.com/dawidth17/ExamSense
14. AI-soal: https://github.com/SAJADDIPURO/AI-soal
15. Ailyt/Quiz: https://github.com/Ailyt/Quiz

## Verified public facts reflected in this pack

- Moodle README describes Moodle as an open-source learning platform and states GPL v3; its quiz module has a public code path under `public/mod/quiz/`.
- Chamilo README lists learning paths, assignments, attendance, gradebook, analytics, multilingual/RTL and quiz capabilities; its README says AI features may require configured external services/subscriptions. Project materials refer to GPLv3+.
- Open edX README describes the LMS and Studio, a modular monolith plus independently deployable applications and React micro-frontends; repository metadata/readme state AGPL v3 unless otherwise noted.
- ILIAS repository describes an open-source LMS and displays GPL-3.0.
- Canvas README states open-source LMS and its LICENSE is AGPLv3.
- CBT Online README lists Indonesian CBT features such as server timer, autosave/reconnect, LaTeX and proctoring signals; actual code behavior and license remain to be audited.
- ExamSense and AI-soal README descriptions provide examples of document ingestion and question generation; code quality and license remain to be audited.
- Ailyt/Quiz README describes local-first multi-format question generation; code quality and license remain to be audited.

Do not expand these statements beyond the cited repository content. Branch heads are mutable; pin commits for the next audit.

---

## Additional Live-Verified Sources Added in v2.0 (2026-12-01)

16. EduMotion repository (`main`): https://github.com/mukhlistwet/edumotion-comprehensive-review
17. EduMotion canonical schema: https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/apps/api/migrations/001_canonical_schema.sql
18. EduMotion auth & token security: https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/apps/api/src/services/auth-service.js & https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/apps/api/src/security/tokens.js
19. EduMotion AI & assessment services: https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/apps/api/src/services/ai-service.js & https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/apps/api/src/services/assessment-service.js
20. EduMotion question engine: https://github.com/mukhlistwet/edumotion-comprehensive-review/blob/main/packages/domain/src/question-engine.js
21. Frappe LMS: https://github.com/frappe/lms
22. GarudaCBT & Docs v1.6.0: https://github.com/garudacbt/cbt & https://garudacbt.github.io/cbt/
23. QST Assessment Platform: https://github.com/bobb34/QST
24. QuizWeaver: https://github.com/robyn-collie/quizweaver
25. MK-QuizFlow: https://github.com/mk-knight23/MK-QuizFlow
26. Moodle GenAI Question Bank: https://github.com/cgrevisse/moodle-qbank_genai
27. QTI Package Maker: https://github.com/vosslab/qti_package_maker


## v2.1 evidence limitations and required additions

This source list documents discovery references and public claims, not a completed source audit. Before a reference can be marked `CODE-VERIFIED`, record:

- repository URL and exact immutable commit SHA (do not use `main` as the final pin);
- date checked and selected release/tag;
- exact source paths, symbols and line ranges relevant to the capability;
- relevant automated tests and whether they were run;
- actual license file, file-header notices, asset/font licenses and transitive dependency licenses;
- `Adopt / Adapt / Reject / Defer / Unknown` decision per feature, with rationale;
- confidence and uninspected areas.

A README feature claim must be labeled `PUBLICLY-DOCUMENTED`, not `CODE-VERIFIED`. If no current source evidence is available, mark `NOT-INSPECTED` and do not fill the gap from general LMS knowledge.
