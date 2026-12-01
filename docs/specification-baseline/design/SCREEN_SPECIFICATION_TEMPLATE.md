# Screen Specification — [`SCR-*`] [Screen Name]

**Status:** `DRAFT` | `IN_REVIEW` | `APPROVED` | `IMPLEMENTED` | `VERIFIED` *(must match [`SCREEN_COVERAGE_REGISTER.md`](SCREEN_COVERAGE_REGISTER.md))*  
**Implementation Classification:** `PRESERVE` | `IMPROVE` | `EXTEND` | `REPLACE` | `DEPRECATE` | `PROPOSED / NOT_IMPLEMENTED`  
**Owner:** [Product/Design Owner role]  
**Requirement IDs:** [`EM-*` + legacy `FEAT-*` per `CONF-17`]  
**Journey IDs:** [`J-01..14`]  
**Platform & Route/Tab:** [Exact route from `AppRouter.jsx`, Mobile tab from `App.jsx`, or `Proposed / Unassigned`]  
**Navigation Shell:** `None` | `StudentShell` | `StudioShell` | `SchoolShell` | `AdminShell` | `MobileBottomNav`  
**Allowed Role(s) & Guard:** [Canonical `ROLES.*` (`14` roles) / `PERMISSIONS.*` in `RoleScopeGuard.jsx` + `OPEN-003` alias note if applicable]  
**Tenant / Object Scope:** [`self` | `linked_child` (`linkedStudentIds`) | `assigned_class` | `organization` (`tenantId`) | `global_curriculum` | `platform`]  
**Fixture & Scenario Dependencies:** [`packages/services/src/fixtures/v1/*.json` + `__mockControl` scenarios]  
**Design & Visual Reference:** [`tests/artifacts/.../*.png` (`width×height`) OR `NOT_VISUALLY_VERIFIED`; optional `source-artifacts/...` historical prototype; wireframe required pre-build for `PROPOSED`]  

---

## 1. Purpose and user outcome
[One sentence describing what the user accomplishes on this screen.]

---

## 2. Current-state baseline
- **Current screen exists at pinned SHA `48394156`?** `[Yes (CODE_OBSERVED) / No (PROPOSED / NOT_IMPLEMENTED)]`
- **Source & Component Evidence:** [Exact file path, exported component symbol, line range, and `useServices()` calls]
- **Compatibility classification:** `PRESERVE` / `IMPROVE` / `EXTEND` / `REPLACE` / `DEPRECATE` / `PROPOSED`
- **Contracts / schemas affected:** [`openapi-v1.yaml` paths, `contracts/*.schema.json`, `@edumotion/domain` modules]

---

## 3. Entry and exit
- **Entry points:** [Navigation shell links, dashboard CTAs, deep links, or redirects]
- **Preconditions:** [Authenticated role, permission, tenant, enrollment, or prerequisite node/version status]
- **Primary next action:** [Main completion/submission CTA and target state/route]
- **Secondary exits / cancel / back:** [Navigation exits, modal `Escape`/Cancel]
- **Direct URL / deep-link behavior:** [`RoleScopeGuard` handling for unauthenticated -> `/login`, expired -> `/session-expired`, unauthorized -> `/access-denied`, unknown -> `*` 404]

---

## 4. Layout and visual contract
- **Target viewports:**
  - Web (`6` breakpoints + workflow): `320×640`, `375×812`, `768×1024`, `1024×768`, `1280×800`, `1440×900`, `1920×1080`
  - Mobile (`@edumotion/mobile`): `390×844` *(specify `ASM-DEC-02` `react-native-web` simulation vs native iOS/Android device verification)*
- **Layout regions / content hierarchy:** [Header, primary workspace, inspector/sidebar panel, sticky footers/bottom nav]
- **Navigation context:** [Active shell item, mobile bottom-nav slot if Student/Mobile]
- **Components / variants:** [`Button`, `Badge`, `Card`, `DataTable`, `Modal`, `Drawer`, `Tabs`, `FormulaBlock`, `MathInput`, `QuestionRenderer`, `JourneyTemplateRenderer`, `MobileQuestionCard`, `MobileJourneyMap`]
- **Design tokens / styling stack:** [`@edumotion/design-tokens` + Tailwind CSS v4 `@theme` (`ADR-010`) or React Native `StyleSheet`]
- **Approved wireframe / visual reference:** [`OPEN-012` status + `tests/artifacts/` PNG or wireframe path]
- **Responsive changes per breakpoint:** [Overflow prevention `scrollWidth <= innerWidth + 1`, grid column changes, modal bottom-sheet -> centered transition, compact `<360px` header adjustments]

---

## 5. Data and interactions
| Element / Field | Source (Service / API / Domain) | Type | Required | Validation & Business Rules (`BR-*`) | Permission / Scope | Interaction Behavior |
|---|---|---|---|---|---|---|
| `[field]` | `[services.* / endpoint / @edumotion/domain]` | `[type]` | `[Y/N]` | `[rule]` | `[policy]` | `[behavior]` |

---

## 6. UI states

Document observable behavior for every applicable state:

| State | Trigger / Fixture (`__mockControl`) | Expected UI & Recovery Behavior |
|---|---|---|
| `normal` (Populated) | Default deterministic JSON v1 / HTTP response | [Primary content, metrics, actions] |
| `loading` | Initial async fetch / `latencyMs` | [`LoadingState` (`role="status"`), disabled submit `aria-busy`] |
| `empty` | `forceScenario: 'empty'` or zero items | [`EmptyState` with clear CTA] |
| `error` (Validation / Server / Timeout) | `422`, `server_error`, `timeout` | [Inline field error or `ErrorState` (`role="alert"`) + safe retry] |
| `401` (Session Expired) | `unauthorized` / failed refresh | [Redirect to `/session-expired` (`SCR-PUB-006`) or `MobileAuthScreen`] |
| `403` (Permission / Tenant Denied) | `forbidden` / wrong tenant/child link | [Redirect to `/access-denied` (`SCR-PUB-007`) or error envelope] |
| `locked` | Prerequisite unmet / template locked / `releaseAt > serverNow` / expired exam / immutable published version | [Non-color `Badge tone="locked"` + explanation; destructive/submit disabled] |
| `offline` / `conflict` (`409`) | `offline` scenario / stale revision / duplicate snapshot write | [Clear conflict/offline banner; preserve unsaved input where applicable] |
| `destructive` confirmation | Submit formal exam / archive / suspend tenant | [`Modal` confirmation (`Escape` cancels) + explicit `auditReason >= 5` if cross-tenant] |

---

## 7. Accessibility and localization
- **Keyboard / focus order:** [Skip-link `#main-content`, logical `Tab` sequence, `focus-visible:ring-4`, `Escape` modal/drawer dismissal]
- **Touch targets & non-drag fallbacks:** [`min-h-11` / `minHeight: 44` (`>= 44×44 CSS px`); ↑/↓ buttons, `<Select>`, numeric X/Y inputs, Play/Pause/Reset where interactive]
- **Screen reader & contrast cues:** [ARIA roles/labels, non-color `Badge` icon + label, `[data-reduced-motion="true"]`, `[data-high-contrast="true"]`, `textScale`]
- **Translation / string expansion:** [No fixed-width truncation clipping; safe wrapping]
- **RTL / mixed-direction & multiscript check (`CONF-11` / `OPEN-008` — `PROPOSAL / REQUIRED_WHEN_MULTISCRIPT_IN_SCOPE`):**
  - Contextual `dir="rtl"` / Tailwind logical utilities (`ps-*`/`pe-*`, `ms-*`/`me-*`, `text-start`/`text-end`)
  - `<bdi>` isolation on inline Latin IDs, numbers, formulas, timers inside RTL text
  - Harakat / combining-mark preservation (`raw_value` NFC, no vertical clipping)
  - Self-hosted OFL font rendering & virtual keyboard / phonetic transliterator support (Arabic, Javanese, Sundanese, Balinese, Batak, Buginese) + print/PDF embedding

---

## 8. Security and audit
- **Server-side permissions:** [Authoritative backend/mock-service enforcement beyond `RoleScopeGuard`]
- **Tenant / object ownership:** [`tenantId`, `userId`, `linkedStudentIds`, `assignedClassIds` checks; flag open `VF-08..11` checks if unverified]
- **Sensitive data shown / hidden:** [Allowlisted Student Delivery DTO (`ADR-007`), `releaseAt` hold (`LEG-OPEN-02`), child-safe masking `Penjelajah #XXXX` (`LEG-OPEN-04`)]
- **Audit events / outbox:** [`audit_logs` action codes & `outbox_events` emitted]
- **Abuse / rate / budget limits:** [Upload magic-bytes/pixel limits, AI `$1.00` cap, `Idempotency-Key` deduplication]

---

## 9. Acceptance and tests
| AC ID | Given / When / Then | Test ID (`FEAT-*` / QA ID / Spec) | Screenshot & Viewport State | Pass Condition |
|---|---|---|---|---|
| `[AC-...]` | `[observable behavior]` | `[TEST-...]` | `[tests/artifacts/... OR NOT_VISUALLY_VERIFIED]` | `[measurable assertion]` |

---

## 10. Approval
- **Product Owner (`OPEN-012` / scope gates):** `[Pending / Date]`
- **Design Owner:** `[Pending / Date]`
- **Technical Owner:** `[Pending / Date]`
- **Linked Open Questions:** [`CONF-04`, `CONF-06`, `CONF-11`, `OPEN-001..012` as applicable]

---

## 11. Anchored Completed Reference Specs

Completed baseline specifications following Sections 1–10 for EduMotion's critical implemented and proposed flows live directly in [`SCREEN_COVERAGE_REGISTER.md §3`](SCREEN_COVERAGE_REGISTER.md#3-anchored-critical-screen-specifications) (`§§3.1–3.10`).
