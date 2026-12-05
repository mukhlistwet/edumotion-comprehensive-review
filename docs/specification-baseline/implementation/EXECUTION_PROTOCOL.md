# AI Agent Execution Protocol — One Task per Session

## 1. Core rule

**Exactly one task/runner per session.** Session starts by identifying one `READY` task. Session ends with verified status and explicit handoff. Do not opportunistically implement neighboring work.

## 2. Start-of-session checklist

1. Read `README_FIRST.md`, `EXECUTION_PROTOCOL.md`, `ROADMAP_AND_TASK_REGISTRY.md`, `IMPLEMENTATION_STATUS.md`, and the active `HANDOFF` (`docs/migration/HANDOFF.md` during migration; `implementation/HANDOFF.md` post-migration).
2. Run `git status --short --branch`, `git log -5 --oneline`, inspect diff and current branch.
3. Preserve uncommitted user changes (including untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` and untouched `MANIFEST.json`); never reset/clean them.
4. Read task plan, dependency, open Owner gate status (`CONF-*`, `OPEN-*`), and acceptance criteria.
5. Verify that the task is `READY`, runtime authorization in `IMPLEMENTATION_STATUS.md` permits the task, and all prerequisites are `COMPLETE`. If blocked by an unresolved Owner gate, **STOP immediately and report `BLOCKED`**.
6. Record current commit SHA and working tree state in the task plan.

## 3. Required task plan before edits

- Objective and user-visible result.
- In-scope and out-of-scope changes.
- Requirement IDs (`EM-*`, `FEAT-*`, QA IDs) and approved design (`SCR-*`) / API / ADR references.
- Exact expected files/modules and dependencies.
- Domain/API/data changes and additive migration plan.
- Security/privacy/performance risks.
- Acceptance criteria (Given/When/Then).
- Tests to run, including positive, negative, permission, idempotency, failure, and race cases.
- Rollback and compatibility strategy.
- Expected screenshots/visual evidence where UI changes.

If required information is absent or an Owner gate is `OPEN`, stop and report a blocker; do not invent product behavior.

## 4. During implementation

- Follow approved specs and existing code conventions.
- Do not change framework, architecture, public API, data model or design direction without ADR/approval.
- No hidden fallback that changes security or product behavior (never fall back silently to hardcoded secrets, opt-out demo flags, or hardcoded `'tenant_cendekia'`).
- No TODO/stub/mock presented as complete behavior.
- No hard-coded demo data or credentials in production paths.
- Add tests with code changes; test negative permissions and state transitions (`CFG-FAIL-*`, `SEC-NEG-*`, `ASM-SNAP-*`, `ASM-RACE-*`, `AI-HARD-*`, `OPS-OUTBOX-*`, `I18N-NORM-*`).
- Keep diff scoped. Record new findings as separate tasks.

## 5. Verification gate

Run applicable checks using actual repository `package.json` scripts (never invented command names):

- Unit/component/contract/backend/integration tests: `npm test`, `npm run test:backend`, `npm run test:integration`.
- E2E & visual checks: `npm run test:e2e` (mock), `npm run test:e2e:integration` (real backend).
- Lint & build: `npm run lint`, `npm run build`.
- Database migrations & seed: `npm run db:migrate`, `npm run db:seed`.
- Security/authorization, accessibility, and RTL/multiscript tests where applicable to the task.
- Load/benchmark only when task requires it; write workload assumptions.

Record exact commands, exit codes, relevant output, environment (`ASM-DEC-02` `react-native-web` vs device; `ASM-DEC-09` PGlite vs PostgreSQL 16), and skipped tests. Do not claim a test passed if it was not run. Do not suppress a failure to create a green summary.

## 6. UI-specific verification

- Run the actual app.
- Capture screenshots at the approved `6` Web breakpoints (`320px`, `375px`, `768px`, `1024px`, `1440px`, `1920px`) and Mobile `390x844` in the required application states (`normal`, `loading`, `empty`, `error`, `locked`, `401`, `403`, validation error).
- Compare against approved design references (`SCREEN_COVERAGE_REGISTER.md` & historical `source-artifacts/*`), not personal taste.
- Check keyboard navigation (`Tab`, `Escape`, focus-visible, `>= 44x44` touch targets, `reducedMotion`, `highContrast`, `textScale`) and RTL/mixed-script `<bdi>` isolation when relevant.
- Record visual evidence path and any known mismatch (or mark `NOT_VISUALLY_VERIFIED` explicitly).

## 7. Git and change safety

- Never force-push, rewrite shared history, reset hard, delete untracked user files or amend a user commit.
- Stage only explicit task-scoped paths (never `git add .` when untracked local files such as `EduMotion_Specification_Baseline_Pack_v2.1.zip` are present).
- Inspect `git diff --cached --check`, `git diff --cached`, and `git status --short` for unrelated changes, secrets, `file:///` URIs, or broken relative Markdown links.
- Commit only the task scope with a clear message.
- Push only the intended branch and remote. If credentials, permissions, network or branch protection block push, report it exactly; do not claim push succeeded.
- Never commit secrets, personal data, raw uploads, temporary research clones or generated test artifacts that are not intended project assets.

## 8. Completion and handoff

A task is `COMPLETE` only if all acceptance criteria pass, mandatory tests run and pass, no P0/P1 blocker remains within scope, documentation/status are updated, commit exists and push status is accurately stated.

At end update:

- `IMPLEMENTATION_STATUS.md`
- `ROADMAP_AND_TASK_REGISTRY.md`
- Active `HANDOFF.md`
- `DECISIONS_AND_OPEN_QUESTIONS.md` and ADRs if needed
- Task report (`plans/[TASK-ID]_PLAN.md`, `reports/[TASK-ID]_REPORT.md`) and `test-evidence/`

The handoff must include the next task recommendation and one copy-ready prompt for the next session. The next session must still execute only one task.

---

## 9. Absorbed Architectural, FE-First & Portability Invariants (`OWNER_APPROVED` Phase 1–4 Strategy & Legacy Master Prompt)

Preserved from [`IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md`](../../migration/archive/phase-1-4/IMPLEMENTATION-STRATEGY-FE-FIRST-AND-PORTABLE-API.md), [`phase-gates.md`](../../migration/archive/phase-1-4/phase-gates.md), and [`edumotion-master-implementation-prompt.md`](../../migration/archive/legacy-prompts/edumotion-master-implementation-prompt.md):

1. **P0 Hardening Precedes Feature Expansion (`CONF-03` / `CONF-05`):**
   - For the existing Phase 1–4 codebase (`48394156`), security, config fail-closed, assessment snapshot, and race-condition hardening (`EM-000b..e`, `EM-001..005`, `EM-014b`) take precedence over any new LMS/CBT/multiscript expansion.
   - For any **new** user-facing vertical slice approved by the Product Owner, preserve the FE-first & contract-driven discipline: **Screen/UX Spec & Deterministic Mock Fixture Parity -> Contract Freeze (`contracts/openapi-v1.yaml`) -> Backend/DB Additive Migration -> Real FE/BE Integration via Adapter Config**. Do not let backend ORM/table shapes distort reviewed user flows.
2. **Backend-Agnostic Service Facade & Client Isolation:**
   - UI components in `apps/web/src/**` and `apps/mobile/src/**` **must never** import or invoke `fetch`, Axios, ORM entities, or hard-coded `/api/v1/...` paths directly (enforced by ESLint and `tests/unit/architecture-boundaries.test.js`).
   - All client data operations go through `@edumotion/services` (`SERVICE_NAMES`), maintaining contract and DTO parity between Mock Adapter and HTTP Adapter (`VITE_ADAPTER_MODE` / `EXPO_PUBLIC_ADAPTER_MODE`, single `VITE_API_BASE_URL` / `EXPO_PUBLIC_API_BASE_URL`).
   - `packages/*` and `apps/mobile/src/**` **must never** reference `window`, `document`, `localStorage`, or rely on browser-only cookies; mobile authentication uses Bearer tokens with `SecureStore` abstraction and single-flight refresh.
   - Public `/api/v1` REST/JSON contracts must remain portable across LoopBack 4, Express, or future contract-compatible backends without rewriting FE components.
3. **Technology & Styling Standards (`ASM-DEC-01..10`, `ADR-010`):**
   - Default to **JavaScript/JSX** (do not introduce TypeScript unless approved by ADR).
   - Web styling uses **Tailwind CSS v4** and `@edumotion/design-tokens` (`ADR-010`); do not use ordinary custom CSS files or Tailwind CDN in production, and reserve custom CSS strictly for unavoidable math/SVG/visual cases.
   - `source-artifacts/*` HTML files are **historical visual/interaction references only** — never copy prototype HTML/CDN scripts into runtime apps or treat prototypes as overriding canonical specs.
4. **Canonical Domain & Data Integrity Invariants (`ADR-001..009`, `ADR-PROD-002`):**
   - Single Journey hierarchy (`Curriculum -> Subject -> Learning Path -> Chapter -> Journey Node -> Activity -> Question Version(s)`, `ADR-001`), `6` renderers over one `JourneyViewModel` (`ADR-002`), immutable chapter snapshot with `pendingTemplateId` boundary (`ADR-003`), server-side `Random` once per chapter without reroll (`ADR-004`), and non-pay-to-win entitlements (`ADR-005`).
   - `14` canonical question types (`essay` mapped via adapter to `worked_solution`, `ADR-006`), allowlisted Student Delivery DTO (`ADR-007`), Mastery isolated from XP (`ADR-008`), server-authoritative exam timers with no hearts on formal exams (`ADR-009`), DB-enforced append-only `xp_ledger` & `audit_logs`, and AI items restricted to `draft` until human review (`ADR-PROD-002`).
5. **Zero Unverified Claims:**
   - Never fabricate test passes, benchmarks, screenshots, `REPRODUCED` security tags, or native mobile/external Postgres execution (`ASM-DEC-02`, `ASM-DEC-09`).
