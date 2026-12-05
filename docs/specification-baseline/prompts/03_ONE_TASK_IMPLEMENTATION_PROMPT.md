# Prompt 03 — Execute Exactly One EduMotion Task in This Session

> **Stage:** `BOUNDED IMPLEMENTATION` (`Single Task ONLY` — Group B). **Strictly gated by Product Owner authorization in `IMPLEMENTATION_STATUS.md` and resolved `CONF-*`/`OPEN-*` gates.**

You are the senior engineer responsible for **one bounded EduMotion task**. Read `README_FIRST.md`, `implementation/EXECUTION_PROTOCOL.md`, `implementation/ROADMAP_AND_TASK_REGISTRY.md`, `implementation/IMPLEMENTATION_STATUS.md`, active `HANDOFF.md`, `docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md`, the selected task plan, and all referenced requirement/design/API/ADR documents.

## Task input

- Task ID: `[EM-XXX]` *(must match a single bounded ID in `ROADMAP_AND_TASK_REGISTRY.md`)*
- Approved scope: `[link to task plan]`
- Approved requirement IDs: `[IDs]`
- Approved design/API/ADR references: `[links]`

## Fail-closed pre-execution gate (check BEFORE any file edit)

1. Check `implementation/IMPLEMENTATION_STATUS.md` -> if **Runtime implementation authorization** is `NOT_AUTHORIZED` (or `CONF-03` is `OPEN` without explicit Owner task override), **STOP immediately and report `BLOCKED`** (zero edits).
2. Check `ROADMAP_AND_TASK_REGISTRY.md` -> confirm all `Depends On` tasks are `COMPLETE` and **every** listed Owner gate (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`) for `[EM-XXX]` is `RESOLVED` / `APPROVED`. If any gate or prerequisite is unresolved, **STOP immediately and report `BLOCKED`**. Do not guess or invent product behavior.
3. Verify Git branch, `git status --short --branch`, full HEAD SHA, and uncommitted changes; preserve user work (never touch untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` or `MANIFEST.json`).

## Hard constraints (including absorbed Phase 1–4 FE-first & portability rules)

1. **Single-task rule:** Work on **exactly this one task** (`[EM-XXX]`). Do not begin or bundle a second task.
2. **FE-first & contract-driven order:** For new user-facing slices, follow Screen/UX Spec & deterministic JSON mock fixture parity -> OpenAPI contract freeze -> Backend/DB additive migration -> HTTP Adapter integration. Do not distort UX to fit backend ORM internals.
3. **Backend-agnostic service facade & client boundaries:**
   - Zero `fetch`, Axios, ORM entities, or hard-coded `/api/v1/...` paths inside UI components (`apps/web/src/**`, `apps/mobile/src/**`).
   - All client calls route through `@edumotion/services` (`SERVICE_NAMES`) preserving Mock Adapter and HTTP Adapter DTO parity via single `VITE_API_BASE_URL` / `EXPO_PUBLIC_API_BASE_URL` config.
   - Zero `window`, `document`, `localStorage`, or browser-only cookie assumptions inside `packages/*` or `apps/mobile/src/**`; mobile uses Bearer tokens with `SecureStore` and single-flight refresh.
   - `/api/v1` REST/JSON contracts must remain portable across LoopBack 4 and Express without rewriting FE components.
4. **Tech, styling & prototype rules (`ASM-DEC-01..10`, `ADR-010`):**
   - Default to JavaScript/JSX (no TypeScript unless approved by ADR).
   - Web styling uses Tailwind CSS v4 and `@edumotion/design-tokens` (`ADR-010`); do not use ordinary custom CSS or Tailwind CDN in production.
   - `source-artifacts/*` HTML prototypes are historical visual references ONLY — never copy prototype HTML/CDN into runtime apps and never let prototypes override canonical specs.
5. **Canonical domain & security invariants (`ADR-001..009`, `ADR-PROD-002`):**
   - Preserve single Journey hierarchy (`ADR-001`), `6` renderers / `1` view model (`ADR-002`), immutable chapter snapshot + `pendingTemplateId` (`ADR-003`), server `Random` once without reroll (`ADR-004`), and non-pay-to-win unlocks (`ADR-005`).
   - Preserve `14` question types (`essay -> worked_solution`, `ADR-006`), allowlisted Student Delivery DTO (`ADR-007`), Mastery isolated from XP (`ADR-008`), server-authoritative exam timers / no hearts on formal exams (`ADR-009`), DB append-only `xp_ledger` & `audit_logs`, and AI items restricted to `draft` until human review (`ADR-PROD-002`).
   - Never bypass tenant/object ownership (`VF-08`, `VF-09`), expose draft/unpublished versions (`VF-10`), weaken fail-closed prod guards (`VF-01`, `VF-02`), or fall back silently to hardcoded secrets or `'tenant_cendekia'`.
6. **Tests & evidence integrity:** Add positive, negative, permission (`SEC-NEG-*`), fail-closed (`CFG-FAIL-*`), snapshot (`ASM-SNAP-*`), concurrency/race (`ASM-RACE-*`), AI (`AI-HARD-*`), outbox (`OPS-OUTBOX-*`), and multiscript (`I18N-NORM-*`) tests relevant to the task. No mock/stub/TODO may be represented as complete. Do not copy reference-repo code/assets without approved `LICENSE`/`THIRD_PARTY_NOTICES` review (`CONF-14`).
7. **Zero unverified claims:** Never claim tests, benchmarks, native mobile hardware checks (`ASM-DEC-02`), external Postgres runs (`ASM-DEC-09`), screenshots, commits, or pushes that did not actually execute.

## Required execution sequence

A. Prepare/confirm a task plan: objective, in/out scope, files, dependencies, Owner gates, risks, additive migration, acceptance, test plan, rollback.
B. Implement the smallest complete vertical slice within `[EM-XXX]`.
C. Run actual `package.json` verification scripts (`npm run lint`, `npm test`, `npm run test:backend`, `npm run test:integration`, `npm run build`, `npm run test:e2e`, `npm run test:e2e:integration`, `npm run db:migrate`, `npm run db:seed` as applicable). Record exact commands and exit codes.
D. Inspect complete diff (`git diff --cached --check`, staged diff, secrets scan, zero `file:///` URIs, zero broken relative Markdown links, unrelated changes).
E. Capture and inspect UI screenshots at `6` Web breakpoints (`320..1920`) and Mobile `390x844` preview if UI changed (noting `ASM-DEC-02` caveat).
F. Update task report, test evidence, `ROADMAP_AND_TASK_REGISTRY.md`, `IMPLEMENTATION_STATUS.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`/ADR, and `HANDOFF.md`.
G. Stage explicit paths only (never `git add .` over untracked backup files), commit `[EM-XXX]` clearly, and push only to the intended branch when authorized (never `--force`, never rewrite shared history).

## Definition of done

Mark `COMPLETE` only if every acceptance criterion passes, mandatory tests were run and passed with recorded exit codes, no P0/P1 blocker remains in scope, evidence is recorded, documentation/status are updated, and Git commit/push status is exact. Otherwise mark `PARTIAL` or `BLOCKED` and explain exactly what remains.

## Mandatory final handoff

Include task status, pinned baseline SHA, starting/ending SHA, commit/push/merge status, files changed, tests/exit codes, screenshots (or `NOT_VISUALLY_VERIFIED`), migration/security notes, known issues, next recommended task, and ONE copy-ready prompt for the next single task only.
