# UX/UI Specification and Visual Fidelity Contract

**Reconciled in `DOC-MIG-05`:** `2026-12-01` (pinned codebase baseline SHA `48394156c20c6eee9fa0082a7247515541bf93ce`)  
**Status:** Design baseline harmonized with implemented Phase 1–4 `@edumotion/design-tokens`, Tailwind CSS v4 (`ADR-010`), `57` explicit Web routes (`+ *`), and `8` Mobile screens. Visual direction approval remains **`Pending` (`OPEN-012`)**, and v2.1 LMS/CBT/Multiscript additions remain **`PROPOSAL` / `OPEN_QUESTION`** ([`CONF-04`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-04), [`CONF-11`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11)).  
**Multiscript / RTL Honest Disclosure (`CONF-11`, `VF-07`):** Current runtime UI ([`apps/web/index.html`](../../../apps/web/index.html), [`theme.css`](../../../apps/web/src/styles/theme.css), [`AppShells.jsx`](../../../apps/web/src/app/AppShells.jsx), [`MobileScreens.jsx`](../../../apps/mobile/src/screens/MobileScreens.jsx)) uses Indonesian Latin (`Nunito` / `Nunito Sans`) + KaTeX math rendering only (`0` `dir="rtl"`, `0` `<bdi>`, `0` self-hosted OFL Arabic/Nusantara fonts, `0` Virtual Arabic Keyboard or regional transliterator).

---

## 1. Non-negotiable design principles

- Role-specific navigation: teacher, student, parent, counselor, content studio roles, institution admin, curriculum manager, and platform super admin receive permission-filtered navigation shells ([`AppShells.jsx`](../../../apps/web/src/app/AppShells.jsx)), never a single flat menu.
- Task-first screens: primary actions, mastery/progress metrics, and status indicators are visible without decorative dashboard clutter.
- Consistent interaction patterns across modules via shared UI primitives ([`apps/web/src/shared/ui/`](../../../apps/web/src/shared/index.js)).
- Responsive layouts support desktop, tablet, and mobile across `6` verified Web breakpoints (`320px`–`1920px`) plus Mobile `390x844` ([`UX-AND-RESPONSIVE-AUDIT.md`](../../migration/archive/phase-1-4/UX-AND-RESPONSIVE-AUDIT.md)); mobile formal exam policy remains subject to [`OPEN-004`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15).
- Accessibility: semantic headings and landmarks, keyboard `Tab`/`Escape` navigation, `focus-visible` rings, explicit `<label>` bindings, live error/status announcements, contrast toggles (`highContrast`, `reducedMotion`, `textScale`), `>= 44×44 CSS px` targets (`min-h-11` / `minHeight: 44`), non-color status cues (`Badge` icons + Indonesian status text), and non-drag/coordinate keyboard fallbacks on all interactive question types.
- Localization & script readiness (`PROPOSAL`, `CONF-11`): target multiscript architecture forbids hardcoded LTR assumptions or destructive Unicode normalization (see §§6, 7, 9).
- Design-token & framework reuse (`ADR-010`): reuse [`@edumotion/design-tokens`](../../../packages/design-tokens/src/index.js) and Tailwind CSS v4 (`@theme`); do not introduce a second CSS framework without an approved ADR.

---

## 2. Information architecture (Implemented Phase 1–4 vs Proposed v2.1)

### 2.1 Implemented Navigation Shells (`CODE_OBSERVED` at `48394156`)

All Web authenticated shells extend `BaseResponsiveShell` ([`AppShells.jsx:L59-L221`](../../../apps/web/src/app/AppShells.jsx#L59-L221)): skip-to-content link `<a href="#main-content">`, sticky `w-64` desktop sidebar (`lg:flex`), slide-over `<Drawer>` with `Escape` handling (`<1024px`), `h-16` sticky header (`max-w-[1440px]`), `<main id="main-content">`, and fixed mobile bottom nav (`pb-[max(0.5rem,env(safe-area-inset-bottom))] lg:hidden`) when configured:

| Shell / App | Active Primary & Secondary Navigation (`CODE_OBSERVED`) | Guard & Role Scoping |
|---|---|---|
| **Public / Auth (`None`)** | `/`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/session-expired`, `/access-denied`, `/upgrade`, `*` (`NotFoundPage`) | Public/guest & redirect targets from [`RoleScopeGuard.jsx`](../../../apps/web/src/app/RoleScopeGuard.jsx) (`401` / `403`) |
| **`StudentShell`** (`/student/*`) | Primary (`6`): `Beranda` (`/student/dashboard`), `Jalur Belajar` (`/student/journeys/:journeyId/chapters/:chapterId`), `Latihan` (`/student/practice`), `Ujian & Tryout` (`/student/assessments`), `Penguasaan` (`/student/mastery`), `Liga & Misi` (`/student/leaderboard`). Secondary (`6`): `Mata Pelajaran` (`/student/subjects`), `Galeri 14 Tipe Soal` (`/student/gallery`), `Riwayat Belajar` (`/student/history`), `Notifikasi` (`/student/notifications`), `Paket Langganan` (`/student/subscription` standalone `UpgradePlanPage`), `Profil & Aksesibilitas` (`/student/profile`). Mobile Bottom Bar (`5`): `Beranda`, `Belajar`, `Latihan`, `Liga`, `Profil`. | `allowedRoles={[ROLES.STUDENT]}` (`student` only); header hides `Streak` text below `360px` (`min-[360px]:inline`) to prevent overflow |
| **`StudioShell`** (`/studio/*`) | Permission-filtered (`2–5` items): `Ringkasan Studio` (`/studio`), `Bank Soal` (`/studio/questions`), `Manual Builder` (`/studio/questions/new`, `question.create_draft`), `AI Generator` (`/studio/ai-generator`, `ai.generate`), `Antrean Review` (`/studio/reviews`, `question.review`/`publish`/`edit_draft`). | `STUDIO_ROLES` + route `PERMISSIONS.*` (`content_author`, `reviewer`, `publisher`, `teacher`, `platform_curriculum_admin`, `platform_super_admin`) |
| **`SchoolShell`** (`/school/*`) | **Parent branch:** `Pantau Anak` (`/school/parent`) only. **School Staff branch (`1–12` items):** `Dashboard Sekolah` (`/school/dashboard`), `Siswa` (`/school/students`), `Guru & Staf` (`/school/staff`), `Kelas & Rombel` (`/school/classes`), `Mapel & Penugasan` (`/school/subjects`), `Kalender Akademik` (`/school/calendar`), `Asesmen & Rubrik` (`/school/assessments`), `Laporan Akademik` (`/school/reports`), `Konseling / BK` (`/school/counseling`), `Peran Kustom` (`/school/roles`), `Pengaturan Sekolah` (`/school/settings`), plus shortcut `Studio Bank Soal` (`/studio/questions`, `question.create_draft`). | `PERMISSIONS.SCHOOL_*` / `PARENT_VIEW_LINKED` (`teacher`, `homeroom_teacher`, `counselor`, `school_academic_admin`, `vice_principal`, `principal`, `school_owner`, `parent`, `platform_super_admin`) |
| **`AdminShell`** (`/admin/*`) | Permission-filtered (`1–11` items): `Ringkasan Platform` (`/admin/dashboard`), `Institusi & Tenant` (`/admin/institutions`), `Pengguna Global` (`/admin/users`), `Kurikulum & Taksonomi` (`/admin/curricula`), `Bank Soal Global` (`/admin/questions`), `Journey Templates` (`/admin/journey-templates`), `Paket & Entitlement` (`/admin/billing`), `Operasi & Kuota AI` (`/admin/ai-usage`), `Matriks RBAC` (`/admin/roles`), `Audit Log` (`/admin/audit-logs`), `Pengaturan Platform` (`/admin/settings`). | `platform_curriculum_admin` sees only Overview, Curricula, Global Questions, Journey Templates; `platform_super_admin` holds all `PLATFORM_*` perms |
| **`@edumotion/mobile`** ([`App.jsx`](../../../apps/mobile/App.jsx)) | Pre-login `MobileAuthScreen`; **Student bottom nav (`6` tabs, `minHeight: 44`):** `Beranda`, `Journey`, `Latihan`, `Mastery`, `Liga`, `Profil`; **Parent bottom nav (`2` tabs):** `Anak`, `Profil`. | React Native + Expo + `SecureStore` token adapter; simulated at `390×844` in `react-native-web` (`ASM-DEC-02`) |

### 2.2 Proposed v2.1 Information Architecture Additions (`PROPOSAL / OPEN_QUESTION` — `CONF-04`, `CONF-06`)

The following target v2.1 IA modules are **not yet implemented** at SHA `48394156` and remain `PROPOSAL` pending Owner scope and RBAC decisions ([`CONF-04`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-04), [`OPEN-001`..`011`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)):
- **Institution Admin:** Academic Setup (`academic_years`, `terms`, bulk CSV import/error reports), Attendance & Promotion workflows (`SCR-SCH-GRD-001`), Curriculum framework/outcome crosswalks (`SCR-CUR-XWK-001`).
- **Teacher / Examiner / Proctor (`OPEN-003`):** Course & Lesson Builder (`SCR-TEA-CRS-001`), Assignment Authoring & Submissions (`SCR-TEA-ASN-001`), Assessment Blueprint Builder (`SCR-TEA-ASM-001`), Moderation/Appeals Queue, Weighted Gradebook & Item Analysis, CBT Proctor Console (`SCR-PRO-CBT-001`).
- **Student:** Assignments & Resubmissions (`SCR-STU-ASN-001`), Arabic RTL & Regional-Script Learning Preview (`SCR-STU-RTL-001`).

---

## 3. Implemented Design System, Tokens, Renderers & Deterministic Fixtures (`CODE_OBSERVED`)

### 3.1 `@edumotion/design-tokens` & Tailwind CSS v4 (`ADR-010`)

- **Token Source:** [`packages/design-tokens/src/index.js`](../../../packages/design-tokens/src/index.js) (zero DOM dependencies; shared across `@edumotion/web` and `@edumotion/mobile`) paired with Tailwind CSS v4 `@theme` in [`apps/web/src/styles/theme.css`](../../../apps/web/src/styles/theme.css).
- **Color Palette:** `brand` (`#58CC02` primary / `#46A302` hover / `#347D02` 700 / `#F2FFE8` 50), `navy` (`#172B4D` 900, `#344563` 700), `blue` (`#1CB0F6` 500, `#0C7BB3` 700), `purple` (`#A560E8` 500, `#7834BE` 700), `orange` (`#FF9600` 500, `#B86200` 700), `yellow` (`#FFC800` 400, `#9A7200` 700), `red` (`#FF4B4B` 500, `#C42323` 700), `success` (`#238636` 600), `surface` (`#FFFFFF` base, `#F7F9FC` muted, `#EEF2F6` subtle, `#DCE3EA` border), `text` (`#172B4D`, `#52637A`, `#718096`), and `dark` tokens (`#101827`, `#172235`).
- **Non-Color Semantic Status Tokens (`9`):** `success`, `error`, `warning`, `info`, `ai`, `locked`, `completed`, `in_progress`, `mastered` — each pairing color with a Lucide icon and explicit Indonesian label (e.g., `Tepat`, `Draf AI`, `Terkunci`, `Selesai`, `Sedang berjalan`, `Dikuasai`).
- **Typography, Radii & Spacing:** `Nunito` (`display`, weights `600/700/800/900`) and `Nunito Sans` (`sans`, weights `400/600/700/800`) loaded via Google Fonts in [`apps/web/index.html`](../../../apps/web/index.html) (`katex/dist/katex.min.css` imported in `theme.css`); `scale` (`display 36/44` down to `caption 12/18` & `button 15/20`); `spacing` (`4`–`64`); `radii` (`8px`–`9999px`); `breakpoints` (`320`, `640`, `768`, `1024`, `1280`, `1536`).
- **User Accessibility Root Controls ([`ServiceContext.jsx`](../../../apps/web/src/app/ServiceContext.jsx), `theme.css`):** `[data-reduced-motion="true"]` + `@media (prefers-reduced-motion: reduce)` (`0.01ms` transition/animation collapse), `[data-high-contrast="true"]` (darkens `--color-app-border`, `--color-text-secondary`, `--color-text-muted` to high-contrast navy), and `textScale` root font scaling (`StudentProfileSettingsPage`).

### 3.2 Shared UI Primitives, `6` Journey Renderers & `14` Question Renderers

- **Shared Web Components (`apps/web/src/shared/ui/`):** `Button` (`6` variants: `primary`, `secondary`, `outline`, `ghost`, `danger`, `reward`; `4` sizes with `md` `min-h-11` default; `aria-busy` spinner), `Badge` (`10` tones with Lucide icons), `Card`/`SectionHeader`, `DataTable`, `FeedbackStates` (`LoadingState` `role="status"`, `EmptyState`, `ErrorState` `role="alert"` + retry, `ProgressBar` `role="progressbar"`, `StatCard`, `Tabs` `role="tablist"`, `ToastBanner`), `FormControls` (`FormField`, `Input`, `Select`, `Textarea`), `Modal` (`rounded-t-3xl` bottom sheet on mobile -> centered `sm:items-center` dialog + `Escape` close) & `Drawer`, `FormulaBlock` (KaTeX `trust: false` XSS-safe rendering), and `MathInput` (`10`-key symbol keypad + live KaTeX preview, `LEG-OPEN-05`).
- **`6` Journey Visual Renderers (`JourneyRenderers.jsx` & `MobileJourneyMap.jsx`, `ADR-001`/`002`):** `AdventureRenderer` (`adventure`), `BoardGameRenderer` (`board`), `WorldExplorationRenderer` (`explore`), `SkillTreeRenderer` (`skill`), `RacingTrackRenderer` (`racing`), and `GalaxyMissionRenderer` (`galaxy`) all consume one normalized `JourneyViewModel` (`journey-view-v1.schema.json`).
- **`14` Question Renderers + Accessible Alternatives (`QuestionRenderer.jsx` & `MobileQuestionCard.jsx`, `ADR-006`):** `single_choice`, `multiple_select`, `true_false`, `numeric`, `short_text`, `fill_blank`, `matching`, `ordering` (explicit ↑/↓ buttons), `drag_drop` (draggable cards + click-to-place + keyboard `<Select>` zone fallback), `graph_plot` (clickable SVG Cartesian grid + numeric X/Y inputs; Mobile `-1`/`+1` step buttons), `formula_input` (`MathInput` + KaTeX preview), `diagram_label` (SVG diagram + `<Select>` bank), `simulation` (2D Newton's Second Law lab with Play/Pause/Reset + range sliders + numeric inputs), and `worked_solution` (`essay` alias with word-counter textarea).

### 3.3 Responsive Audit Breakpoints & Deterministic Fixtures (`UX-AND-RESPONSIVE-AUDIT.md`, `MOCK-DATA-CATALOG.md`)

- **Audited Breakpoints & Navigation Rules:**
  - `320×640` (Small Mobile) & `375×812` (Common Mobile): Drawer trigger + compact header (`Streak` label hidden `<360px`) + Student `5`-tab bottom nav (`0` horizontal overflow in Playwright).
  - `768×1024` (Tablet Portrait): Drawer navigation, 2-column card grids, centered modals (`sm:items-center`).
  - `1024×768` (Tablet Landscape), `1280×800` (Workflow Studio/School/Admin), `1440×900` (Desktop), `1920×1080` (Wide Desktop): Sticky `w-64` sidebar (`lg:`), `max-w-[1440px]` centered container, right-hand node/preview inspector panels (`0` horizontal overflow).
  - `390×844` Mobile Preview (`@edumotion/mobile` via `react-native-web` — `ASM-DEC-02` simulation caveat): Native header, scrollable body, `minHeight: 44` bottom tabs (`0` overflow).
- **Accepted Minor Post-Phase-4 Notes ([`UX-AND-RESPONSIVE-AUDIT.md §3`](../../migration/archive/phase-1-4/UX-AND-RESPONSIVE-AUDIT.md#3-catatan-sisa-minor-low-severity--accepted-untuk-pasca-phase-4)):** In `mock` adapter mode only, floating `MockScenarioBar` pill can overlap the bottom-right corner of the last card at `320px` (absent in `VITE_ADAPTER_MODE=http`); Rollup/Rolldown vendor chunk split for `katex`/`react` remains an optional post-release optimization (`797 kB` current main chunk).
- **Deterministic Fixtures & Scenario Controls ([`MOCK-DATA-CATALOG.md`](../../migration/archive/phase-1-4/MOCK-DATA-CATALOG.md)):** `8` JSON v1 files (`curricula-taxonomy.json`, `personas-users-tenants.json`, `learning-paths-journeys.json`, `questions-bank.json`, `activities-assessments.json`, `mastery-gamification.json`, `ai-generation-runs.json`, `school-platform-admin.json`), `17` seeded personas across `14` roles (`CONF-10` `RESOLVED`), and `MockScenarioBar`/`__mockControl` supporting `normal`, `empty`, `server_error`, `offline`, `timeout`, `unauthorized` (`401`), `forbidden` (`403`), `latencyMs`, and `clientClockOffsetMs`.

---

## 4. Required screen specification template and critical screens

Every critical screen must document all `12` contract topics (now structured into [`SCREEN_SPECIFICATION_TEMPLATE.md`](SCREEN_SPECIFICATION_TEMPLATE.md) `§§1–10`):

1. Screen ID (`SCR-*`), exact route/tab, role/persona, and permission/guard (`14` roles + `OPEN-003` alias note).
2. Purpose and primary task.
3. Entry points and exit/next actions (including deep-link/redirect rules).
4. Data shown and field definitions (`@edumotion/domain` & `contracts/*` schema alignment).
5. Validation and business rules (`BR-*`).
6. Primary/secondary/destructive actions.
7. Loading, empty, populated/normal, error/retry, `401` (`/session-expired`), `403` (`/access-denied`), `locked` (prerequisite/entitlement/`releaseAt`), partial, and offline/conflict states.
8. Responsive behavior at all `6` Web breakpoints (`320`–`1920`) and `390×844` Mobile.
9. Keyboard/focus order (`Tab`/`Escape`), screen reader labels, and non-color contrast cues.
10. LTR/RTL and mixed-direction behavior (`CONF-11`).
11. Analytics/outbox and immutable audit events, if applicable.
12. Screenshot/visual reference ID (`tests/artifacts/...` or `NOT_VISUALLY_VERIFIED`) and acceptance criteria.

**Critical Screens Scope (`SCREEN_COVERAGE_REGISTER.md`):**
- **Implemented (`CODE_OBSERVED`, `Pending` `OPEN-012`):** `SCR-PUB-002` (`/login`), `SCR-STU-001` (`/student/dashboard`), `SCR-STU-JRN-001` (`/student/journeys/...`), `SCR-STU-GAL-001` (`/student/gallery`), `SCR-STU-ACT-001` (`/student/activities/:activityId`), `SCR-STU-ASM-000`/`001`/`002` (`/student/assessments*`), `SCR-TEA-QB-001..003` (`/studio/questions*`), `SCR-TEA-REV-001` (`/studio/reviews`), `SCR-TEA-AI-001` (`/studio/ai-generator`), `SCR-ADM-001` (`/school/dashboard`), `SCR-TEA-GRD-001` (`/school/assessments`), `SCR-PLT-001` (`/admin/dashboard`), `SCR-PLT-010` (`/admin/audit-logs`), `SCR-MOB-002`/`003`/`004` (`MobileScreens`).
- **Proposed (`PROPOSED / NOT_IMPLEMENTED`, `CONF-04`, `CONF-11`):** `SCR-CUR-XWK-001` (curriculum framework/crosswalk), `SCR-TEA-CRS-001` (course/lesson builder), `SCR-TEA-ASN-001` & `SCR-STU-ASN-001` (assignment authoring & submission), `SCR-TEA-ASM-001` (assessment blueprint builder), `SCR-SCH-GRD-001` (weighted gradebook/attendance/promotion), `SCR-PRO-CBT-001` (CBT proctor console), and `SCR-STU-RTL-001` (Arabic RTL & regional-script preview).

---

## 5. Visual reference, anti-drift gate & historical `source-artifacts/` policy

Before implementing or modifying any critical screen:

- Provide a wireframe or high-fidelity reference for each viewport that materially changes layout.
- Include realistic fixture data and empty/error/loading/locked/401/403 states, not only happy-path screenshots.
- Define components, spacing, `@edumotion/design-tokens` / Tailwind utilities, button hierarchy, form behavior, tables, and modal behavior.
- Obtain explicit Owner visual sign-off ([`OPEN-012`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)).
- After implementation, capture screenshots at target viewports/states (without fabricating or extrapolating missing PNGs) and resolve visual mismatches before marking `VERIFIED`.

**Historical Prototype Archive (`source-artifacts/` — `KEEP_HISTORICAL_REFERENCE`):** Pre-Phase-1 design documents and standalone HTML prototypes under `source-artifacts/` are non-authoritative historical visual references and must never override `@edumotion/design-tokens`, `contracts/*`, or approved ADRs:

| Bundle | Retained Reference Files | Relationship to Current Product |
|---|---|---|
| [`edumotion_design/`](../../../source-artifacts/edumotion_design/design.md) | `design.md`, `admin-roles-and-permissions.md`, `3` HTML mockups | Pre-Phase-1 visual tokens & portal wireframes; superseded by `@edumotion/design-tokens` & Tailwind v4 (`ADR-010`) |
| [`edumotion_quiz_templates/`](../../../source-artifacts/edumotion_quiz_templates/quiz-ui-specification.md) | `quiz-ui-specification.md`, `quiz-interaktif-reference.html` | Reference for practice/quiz card transitions (`SCR-STU-ACT-001`, `SCR-STU-PRC-001`) |
| [`edumotion-interactive-gallery/`](../../../source-artifacts/edumotion-interactive-gallery/interactive-question-patterns.md) | `interactive-question-patterns.md`, `edumotion-interactive-gallery.html` | Early `12`-pattern prototype expanded to `14` canonical types (`QuestionRenderer.jsx`) |
| [`edumotion-question-builder/`](../../../source-artifacts/edumotion-question-builder/README.md) | `README.md`, `manual-question-builder-spec.md`, `manual-question-builder.html` | Historical ref for `5`-tab `ManualQuestionBuilderPage.jsx` (`SCR-TEA-QB-002`/`003`) |
| [`edumotion-ai-question-generator/`](../../../source-artifacts/edumotion-ai-question-generator/README.md) | `README.md`, `ai-question-generator-spec.md`, `ai-question-generator.html` | Historical ref for `AIQuestionGeneratorPage.jsx` (`SCR-TEA-AI-001`) |
| [`edumotion-journey-engine/`](../../../source-artifacts/edumotion-journey-engine/README.md) | `README.md`, `journey-experience-engine-spec.md`, `journey-experience-engine.html` | Canonical Journey multi-template visual prototype (`SCR-STU-JRN-001`, `SCR-MOB-003`) |
| [`edumotion-achievement-path/`](../../../source-artifacts/edumotion-achievement-path/README.md) & [`edumotion-achievement-adventure/`](../../../source-artifacts/edumotion-achievement-adventure/README.md) | `6` files (`README.md`, `*-spec.md`, `*.html`) | **Superseded as standalone engines by [`ADR-001`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#1-preserved-legacy-approved-architecture-decisions-adr-001adr-010)**; retained only as template visual inspiration |

Agent must not replace an approved reference with its own aesthetic preference.

---

## 6. Arabic, RTL and mixed-direction requirements (`PROPOSAL / OPEN_QUESTION` — `CONF-11`, `OPEN-008`, `VF-07`)

> [!IMPORTANT]
> **Implementation Status (`CODE_OBSERVED` at `48394156`):** **NOT IMPLEMENTED.** Repository inspection confirms `apps/web/index.html` declares `<html lang="id">` with `Nunito` / `Nunito Sans` Google Fonts only, and zero files under `apps/web/` or `apps/mobile/` define `dir="rtl"`, `<bdi>`, RTL logical wrappers, or bundled Arabic fonts (`VF-07`). All requirements below remain **`PROPOSAL` / `OPEN_QUESTION` (`CONF-11`, `OPEN-008`)**.

- Direction is contextual (`language_tag`, `script_code`, `text_direction`); a page or question block may be RTL while code, email, IDs, URLs, and mathematical/numeric runs remain LTR.
- Use CSS logical layout properties (`ps-*`, `pe-*`, `ms-*`, `me-*`, `text-start`, `text-end` in Tailwind CSS v4) instead of physical `left`/`right` utilities whenever multiscript support is enabled.
- Isolate inline Latin identifiers, formulas, and numbers inside Arabic paragraphs using `<bdi>` / BiDi isolation.
- Test question prompts, MCQ options, tables, breadcrumbs, forms, validation banners, exam timer, KaTeX/math blocks, charts, and PDF/print outputs (`SCR-STU-RTL-001`).
- Preserve harakat and shaping (`raw_value` NFC preservation); never apply destructive diacritic stripping before storage (`VF-05`).
- Verify fallback fonts and embedded fonts in print/PDF exports.

---

## 7. Regional scripts (`PROPOSAL / OPEN_QUESTION` — `CONF-11`, `OPEN-008`, `VF-07`)

> [!NOTE]
> **Implementation Status (`CODE_OBSERVED` at `48394156`):** **NOT IMPLEMENTED** (`0` Javanese, Sundanese, Balinese, Batak, or Buginese fonts, tokenizers, or input methods in `apps/web/` or `apps/mobile/`).

Release candidates (if approved under [`OPEN-008`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) include Javanese (Aksara Jawa), Sundanese (Aksara Sunda), Balinese (Aksara Bali), Batak, and Buginese. Design verification requires real OFL fonts, input methods, line-break and *scriptio continua* checks, shaping/combining marks (*sandhangan* / *pasangan*), search, sorting, copy/paste, and print/PDF export. Do not claim script support merely because PostgreSQL accepts UTF-8 strings.

---

## 8. UI implementation constraints (`ADR-010` & `FRONTEND-ARCHITECTURE.md`)

Reconciled with [`docs/FRONTEND-ARCHITECTURE.md`](../../migration/archive/phase-1-4/FRONTEND-ARCHITECTURE.md), `eslint.config.js`, and `tests/unit/architecture-boundaries.test.js`:

- **Layer Boundary Enforcement:** UI components (`apps/web/src/features|shared|app`, `apps/mobile/src/screens|components`) interact with data **only** via `useServices()` (`ServiceContext.jsx`) or the `services` prop in Mobile. Direct `fetch()`, `XMLHttpRequest`, or hardcoded `/api/v1` paths inside UI files are forbidden and enforced by automated lint + boundary tests.
- **Domain & Mobile Purity:** `packages/domain/src/*` and `apps/mobile/src/*` must remain free of browser globals (`window`, `document`, `localStorage`, `sessionStorage`).
- **Tailwind CSS v4 Strategy (`ADR-010`):** Prefer `@edumotion/design-tokens` + Tailwind CSS v4 utilities on Web and token-backed React Native `StyleSheet` on Mobile; do not introduce a second CSS framework casually.
- **Route Code Splitting:** Keep `AuthPages` and core `StudentPages` eagerly imported in `AppRouter.jsx`, and lazy-load Journey, Practice/Gallery, Assessment, Gamification, Studio/Manual Builder, AI Generator, School Portal, and Admin Console via `React.lazy`.
- **Authoritative Validation & Async States:** Business validation and RBAC authorization must never live solely in frontend `RoleScopeGuard` checks; every async mutation requires clear pending/error/success feedback and safe `Idempotency-Key` retry semantics.

---

## 9. Multi-Script Implementation Contract (`PROPOSAL / OPEN_QUESTION` — `CONF-11`, `VF-07`)

When [`OPEN-008`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15) and [`CONF-14`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14) approve multiscript delivery, `@edumotion/web` and `@edumotion/mobile` must implement:

- **Self-Hosted Offline Fonts (OFL, `EM-I18N-005`):** Bundle **Noto Naskh Arabic** / **Scheherazade New**, **Noto Sans Javanese**, **Noto Sans Sundanese**, **Noto Sans Balinese**, **Noto Sans Batak**, and **Noto Sans Buginese** inside `apps/web/public/fonts/` (replacing external-only Google Fonts assumption for offline LAN CBT) and Expo font assets, recording each license in `THIRD_PARTY_NOTICES` ([`LICENSE_AND_REUSE_GUARDRAILS.md`](../research/LICENSE_AND_REUSE_GUARDRAILS.md)).
- **Script-Specific Line-Height & BiDi Isolation:** Do not apply a single `line-height` across Latin, Arabic harakat, and stacked *pasangan*/*sandhangan* marks; define per-script typography tokens validated visually across breakpoints, and isolate inline Arabic/LTR runs using `<bdi>` + logical Tailwind utilities (`ps-*`/`pe-*`).
- **Physical-Keyboard-Free Input Methods:** Extend `ManualQuestionBuilderPage.jsx` (`922` lines) and `QuestionRenderer.jsx` with a **Virtual Arabic Keyboard** (harakat, tanwin, tasydid keys) and real-time **Latin → Regional Script Phonetic Transliterator**.

---

## 10. No UI implementation from prose-only specifications

The policy in this document is not, by itself, a complete screen design. Any **new or materially modified** screen requires a completed spec following [`SCREEN_SPECIFICATION_TEMPLATE.md`](SCREEN_SPECIFICATION_TEMPLATE.md), an entry in [`SCREEN_COVERAGE_REGISTER.md`](SCREEN_COVERAGE_REGISTER.md), and an Owner-approved visual reference (`OPEN-012`) before implementation.

Minimum screen artifact checklist:
- Stable `SCR-*` ID, exact route(s)/tab, allowed roles/permissions (`14` roles + `OPEN-003` alias note), and tenant scope.
- Existing screen baseline (`CODE_OBSERVED` vs `PROPOSED / NOT_IMPLEMENTED`) and compatibility decision (`PRESERVE`, `IMPROVE`, `EXTEND`, `REPLACE`, `DEPRECATE`, `UNKNOWN`).
- Entry points, exit paths, and navigation shell context.
- Annotated wireframe, historical prototype link (`source-artifacts/`), or verified `tests/artifacts/` PNG.
- Realistic JSON v1 fixture data (`MOCK-DATA-CATALOG.md`), layout hierarchy, and responsive rules across `6` Web breakpoints + `390×844` Mobile.
- Field validation, destructive confirmation, and `401`/`403`/`locked` states.
- Accessibility (`>= 44px`, keyboard `Tab`/`Escape`, `reducedMotion`, `highContrast`, `textScale`, non-drag alternatives) and target RTL/BiDi/multiscript rules (`CONF-11`).
- Acceptance test IDs, viewport dimensions, and screenshot comparison criteria.

---

## 11. Existing UI preservation

All `57` explicit Web routes (`+ *`) and `8` Mobile screens have been inventoried and classified (`PRESERVE`, `IMPROVE`, `EXTEND`) at pinned commit SHA `48394156c20c6eee9fa0082a7247515541bf93ce` in [`SCREEN_COVERAGE_REGISTER.md §1`](SCREEN_COVERAGE_REGISTER.md#1-complete-web-mobile--target-screen-coverage-register-74-rows), while `8` target v2.1 screens are separated as `PROPOSED / NOT_IMPLEMENTED`. Uncaptured screens remain explicitly `NOT_VISUALLY_VERIFIED` — never extrapolated from source filenames.
