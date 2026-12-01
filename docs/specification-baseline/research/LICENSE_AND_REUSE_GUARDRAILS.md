# License and Code Reuse Guardrails

**Reconciled in `DOC-MIG-04`:** `2026-12-01` (`CONF-16` `RESOLVED`; `CONF-14` tracked `OPEN_QUESTION` for Owner decision)

## 1. Default policy

Treat all external repositories as **reference-only (`PUBLICLY_DOCUMENTED` / `NOT_INSPECTED`)** until legal and technical review approves a specific reuse at a pinned commit SHA. Public GitHub visibility does not mean public-domain, permissive, or unrestricted use.

## 2. Current repository-level license signals (`17` Cataloged Repositories)

All visible license signals below come from repository discovery metadata only (`UNVERIFIED`) until file-level `LICENSE`, headers, assets, and dependencies are verified at a pinned 40-character commit SHA:

| Catalog ID | Repository | Current visible signal (Unverified) | Required follow-up |
|---|---|---|---|
| `REF-LMS-01` | [moodle/moodle](https://github.com/moodle/moodle) | `GPL-3.0` | Check root `LICENSE`, per-file notices, bundled assets, and dependencies at pinned SHA. |
| `REF-LMS-02` | [chamilo/chamilo-lms](https://github.com/chamilo/chamilo-lms) | `GPL-3.0+` project statement / GPLv3 license files | Check exact release branch, file headers, dependencies, and assets at pinned SHA. |
| `REF-LMS-03` | [openedx/openedx-platform](https://github.com/openedx/openedx-platform) | `AGPL-3.0` unless otherwise noted | Review file-level exceptions, services, and dependencies. Network-use obligations require legal review. |
| `REF-LMS-04` | [ILIAS-eLearning/ILIAS](https://github.com/ILIAS-eLearning/ILIAS) | `GPL-3.0` | Check component and bundled dependency notices at pinned SHA. |
| `REF-LMS-05` | [instructure/canvas-lms](https://github.com/instructure/canvas-lms) | `AGPL-3.0` | Review `LICENSE`, file exceptions, assets, and dependencies at pinned SHA. |
| `REF-CBT-01` | [septianrahmadw/cbt-online](https://github.com/septianrahmadw/cbt-online) | Not established by this catalog | Inspect actual repository `LICENSE` and all notices at pinned SHA before any reuse. |
| `REF-CBT-02` | [MPC2080/student-online-exam-system](https://github.com/MPC2080/student-online-exam-system) | Not established by this catalog | Inspect actual repository `LICENSE` and all notices at pinned SHA before any reuse. |
| `REF-AI-01` | [dawidth17/ExamSense](https://github.com/dawidth17/ExamSense) | Not established by this catalog | Inspect actual `LICENSE` and dependency notices at pinned SHA. |
| `REF-AI-02` | [SAJADDIPURO/AI-soal](https://github.com/SAJADDIPURO/AI-soal) | Not established by this catalog | Inspect actual `LICENSE` and dependency notices at pinned SHA. |
| `REF-AI-03` | [Ailyt/Quiz](https://github.com/Ailyt/Quiz) | Not established by this catalog | Inspect actual `LICENSE`, bundled assets, and dependency notices at pinned SHA. |
| `REF-LMS-06` | [frappe/lms](https://github.com/frappe/lms) | `AGPL-3.0` (visible signal) | Strong network copyleft; clean-room behavioral reference only unless legal review clears file exceptions, assets, and AGPL network obligations. |
| `REF-CBT-03` | [garudacbt/cbt](https://github.com/garudacbt/cbt) | `MIT` (visible signal) | Inspect actual root `LICENSE` at pinned SHA plus all bundled PHP/JS libraries, Arabic/school templates, and fonts before any reuse. |
| `REF-CBT-04` | [bobb34/QST](https://github.com/bobb34/QST) | `GPL-2.0` (visible signal) | Strong copyleft; copying source code or bundled assets prohibited without explicit legal approval; clean-room behavioral reference only. |
| `REF-AI-04` | [robyn-collie/quizweaver](https://github.com/robyn-collie/quizweaver) | `MIT` (visible signal) | Inspect root `LICENSE` at pinned SHA and transitive Python/LLM dependency licenses; clean-room architecture reference only. |
| `REF-AI-05` | [mk-knight23/MK-QuizFlow](https://github.com/mk-knight23/MK-QuizFlow) | `MIT` (visible signal) | Inspect root `LICENSE` at pinned SHA and transitive npm/PDF parser dependency licenses; clean-room pattern reference only. |
| `REF-AI-06` | [cgrevisse/moodle-qbank_genai](https://github.com/cgrevisse/moodle-qbank_genai) | `GPL-3.0` (visible signal) | Strong copyleft Moodle plugin; code reuse prohibited without explicit legal approval; clean-room behavioral reference only. |
| `REF-INT-01` | [vosslab/qti_package_maker](https://github.com/vosslab/qti_package_maker) | `LGPL-3.0` (visible signal) | Weak copyleft; check linking/modification/redistribution obligations, file headers, and Python dependencies at pinned SHA; prefer clean-room QTI writer/reader. |

## 3. What must be checked before code reuse

1. Repository root license and exact 40-character commit revision.
2. File-level copyright/license headers and exceptions.
3. Third-party components, frontend packages, fonts, icons, sample data, and media.
4. Whether a component is copied, modified, linked, generated, or merely reimplemented from observed behavior.
5. Distribution/deployment model and whether GPL/AGPL/LGPL obligations apply.
6. Required attribution, source-offer, notice preservation, trademark, and patent terms.
7. Legal approval where code is to be integrated or redistributed.

This document is engineering guidance, not legal advice.

## 4. Prohibited agent behavior

- Do not copy code from GPL/AGPL/LGPL repositories into EduMotion without explicit legal approval.
- Do not copy screenshots, branding, icons, fonts, illustrations, or CSS without license/permission review.
- Do not remove copyright headers.
- Do not assume a repository is MIT/Apache because a blog, README badge, or generated summary says so; inspect the actual `LICENSE` at the checked-out pinned commit.
- Do not silently add packages with non-permissive or unknown licensing.

## 5. Safe default

Analyze functional behavior and architecture, write independent specifications, and implement clean-room equivalents using EduMotion's own code and approved dependencies. Maintain a `THIRD_PARTY_NOTICES` inventory for every shipped dependency and asset.

## 6. EduMotion Repository Governance & License Gap (`CONF-14`, `OPEN_QUESTION`)

- **Observed Baseline (`CODE_OBSERVED` at pinned codebase SHA `48394156c20c6eee9fa0082a7247515541bf93ce`):**
  - Repository root currently has **no `LICENSE`**, **no `NOTICE` / `THIRD_PARTY_NOTICES`**, **no `SECURITY.md`**, **no `CONTRIBUTING.md`**, and **no `CHANGELOG.md`**.
  - [`package.json`](../../../package.json) declares `"private": true` without a `"license"` field.
  - Documentation entrypoint [`docs/README.md`](../../README.md) was created in `DOC-MIG-03` Phase B (`CONF-02` `RESOLVED`).
- **Owner / Legal Follow-Up Required (`CONF-14`, `EM-I18N-005`):**
  - Confirm EduMotion's proprietary or open-source repository license policy before external distribution or public onboarding.
  - Produce a `THIRD_PARTY_NOTICES` inventory covering npm workspace packages (`packages/*`, `apps/*`, KaTeX, LoopBack 4, PGlite, Playwright, Vite, etc.) and any future self-hosted OFL fonts for Arabic or Indonesian regional scripts (`EM-I18N-005`, tracked through `DOC-MIG-09`).
