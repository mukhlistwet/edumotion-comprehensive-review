# UX/UI Specification and Visual Fidelity Contract

**Status:** design baseline; not a final brand system. Must be reconciled with actual EduMotion UI and owner-approved visual direction.

## 1. Non-negotiable design principles

- Role-specific navigation: teacher, student, institution admin, curriculum manager and examiner must not receive the same information architecture by default.
- Task-first screens: primary actions and status are visible; avoid dashboard decoration that hides work.
- Consistent interaction patterns across modules.
- Responsive layouts support desktop, tablet and mobile; exam-taking needs a separately validated mobile policy.
- Accessibility: semantic headings, keyboard navigation, visible focus, labels, error announcements, contrast and non-color status cues.
- Localization is structural: no hard-coded strings or LTR-only assumptions.
- Reuse the project's existing design tokens and component library where sound. Do not replace the frontend framework or design system without an approved ADR.

## 2. Information architecture (proposed)

### Institution Admin

- Overview
- Academic Setup: academic years, terms, calendar, classes, subjects, enrollments, teachers
- Curriculum: frameworks, versions, outcomes, mappings
- People & Access: users, groups, roles, permissions
- Reports: attendance, grades, progress
- Settings & Audit

### Teacher

- My Teaching
- Courses / Learning Paths
- Lessons & Materials
- Assignments & Submissions
- Question Bank
- Assessments / Exams
- AI Question Studio
- Gradebook & Feedback
- Learning Analytics

### Student

- Learning Home
- My Courses
- Learning Path
- Assignments
- Assessments / Exams
- Results & Feedback (according to release policy)
- Progress

### Reviewer / Examiner

- Review Queue
- Question Review
- Assessment Blueprint Review
- Approval History

This is a proposed navigation model. The agent must inspect existing routes and roles before changing them.

## 3. Required screen specification template

Every screen must document:

1. Screen ID, route, persona and permission.
2. Purpose and primary task.
3. Entry points and exit/next actions.
4. Data shown and field definitions.
5. Validation and business rules.
6. Primary/secondary/destructive actions.
7. Loading, skeleton, empty, error, success, partial and permission-denied states.
8. Responsive behavior at approved breakpoints.
9. Keyboard/focus and accessibility behavior.
10. LTR/RTL and mixed-direction behavior.
11. Analytics events and audit events, if applicable.
12. Screenshot/reference ID and acceptance criteria.

## 4. Critical screens to specify before implementation

- Institution/academic setup.
- Curriculum framework/version/outcome editor.
- Course builder and lesson editor.
- Student learning path.
- Assignment creation and submission.
- Question bank list, editor and preview.
- AI question generation setup, progress, results and review.
- Assessment blueprint and exam settings.
- Exam preview and publication approval.
- Student exam-taking screen.
- Grading/rubric screen.
- Gradebook/results/report.
- Arabic RTL and mixed-script sample screens.

## 5. Visual reference and anti-drift gate

Before implementing a critical screen:

- Provide a wireframe or high-fidelity reference for each viewport that materially changes layout.
- Include realistic data and empty/error/loading states, not just ideal screenshots.
- Define components, spacing, typography, tokens, button hierarchy, form behavior, tables and modal behavior.
- Obtain owner approval for the visual direction and critical screen references.
- After implementation, run the app and capture screenshots at the same viewport/state as the approved reference.
- Compare layout hierarchy, spacing, alignment, density, content, interaction and responsive behavior. Record mismatches and fix them before marking the screen complete.

Agent must not replace an approved reference with its own aesthetic preference.

## 6. Arabic, RTL and mixed-direction requirements

- Direction is contextual; a page may be RTL while code, email, IDs, URLs and numbers remain LTR.
- Use direction-aware/logical layout properties through the project's approved CSS framework and components.
- Isolate inline Latin identifiers/numbers from Arabic paragraph flow.
- Test question prompts, MCQ options, tables, breadcrumbs, forms, validation, timer, code/math blocks, charts and PDF/print.
- Preserve harakat and shaping. Do not use destructive text normalization.
- Verify fallback fonts and embedded fonts in exports.

## 7. Regional scripts

Release candidates include Javanese (Aksara Jawa), Sundanese (Aksara Sunda) and Balinese (Aksara Bali). The design must test real fonts, input methods, line breaks, shaping/combining marks, search, sorting, copy/paste and export. Do not claim script support because a database accepts Unicode.

## 8. UI implementation constraints

- Use existing project stack and component conventions unless ADR-approved otherwise.
- Prefer the existing utility/framework CSS strategy; Tailwind is the preferred default if compatible with the project. Do not introduce a second styling system casually.
- Avoid one-off visual styles when a token/component should be shared.
- Business validation and authorization must not live only in frontend code.
- Every async action must have clear pending/error/success feedback and safe retry semantics.

---

## 9. Pembaruan v2.0 — Kontrak Implementasi Multi-Aksara untuk `@edumotion/web` & `@edumotion/mobile`

- **Self-Hosted Offline Fonts (OFL):** Bundle font **Noto Naskh Arabic** / **Scheherazade New**, **Noto Sans Javanese**, **Noto Sans Sundanese**, **Noto Sans Balinese**, **Noto Sans Batak**, dan **Noto Sans Buginese** di `apps/web/public/fonts/` (dan aset Expo) agar tetap berjalan normal saat CBT LAN offline dan tertanam (*embedded*) saat cetak PDF.
- **Tipografi Vertikal & BiDi:** Jangan menetapkan satu `line-height` universal untuk semua aksara. Tentukan token per font/script melalui visual tests pada pasangan/sandhangan/combining marks dan ukuran viewport nyata. Untuk teks Arab di tengah kalimat LTR, gunakan isolasi arah yang tepat (mis. `<bdi dir="rtl">...</bdi>`) serta utility layout logis yang memang tersedia di stack project; verifikasi mixed-direction, copy/paste dan PDF.
- **Input Method Tanpa Keyboard Fisik:** Perluas `ManualQuestionBuilderPage.jsx` (922 baris) dan `QuestionRenderer.jsx` dengan **Virtual Arabic Keyboard** (lengkap dengan tombol harakat/tanwin/tasydid) serta **Transliterator Fonetik Latin → Aksara Daerah real-time**.


## 10. v2.1 — No UI implementation from prose-only specifications

The policy in this document is not, by itself, a complete screen design. Each critical screen needs a completed `SCREEN_SPECIFICATION_TEMPLATE.md`, an entry in `SCREEN_COVERAGE_REGISTER.md`, and owner-approved visual reference before implementation.

Minimum screen artifact:

- Stable Screen ID, exact route(s), role/persona, tenant scope and permission.
- Existing screen behavior (if any) and preserve/change decision.
- Entry points, exit paths and navigation context.
- Annotated wireframe or approved screenshot/Figma/HTML prototype.
- Realistic fixture data, content hierarchy, component layout and responsive variants.
- Field definitions, validation, destructive actions and permission-denied behavior.
- Loading/skeleton, empty, error, success, partial, offline and conflict states as relevant.
- Keyboard, focus order, screen reader labels, contrast and accessibility behavior.
- RTL/mixed-direction/long-string behavior and target script/font sample when relevant.
- Test IDs, viewport dimensions, visual acceptance criteria and screenshot comparison method.

The agent must not choose a new visual direction or replace an existing interaction pattern merely because it prefers another design. It must surface alternatives and wait for owner approval if the choice changes information hierarchy, primary workflow, navigation, branding, or interaction model.

## 11. Existing UI preservation

Before redesigning, capture the current route/screen baseline and classify each screen `PRESERVE`, `IMPROVE`, `EXTEND`, `REPLACE`, `DEPRECATE` or `UNKNOWN`. For replacement/deprecation, provide route/API compatibility and user migration plan. A screen that cannot be run or inspected must be labeled `NOT_VISUALLY_VERIFIED`, not guessed from filenames.
