# Current Product Capability Baseline — EduMotion

**Status:** inventory template and candidate areas; not a claim that every capability is complete.  
**Purpose:** prevent a generic LMS plan from unintentionally erasing existing EduMotion behavior.

## Classification

- `PRESERVE`: keep current behavior and compatibility.
- `IMPROVE`: correct implementation/UX without changing user outcome unexpectedly.
- `EXTEND`: add approved functionality compatibly.
- `REPLACE`: owner-approved replacement with migration/compatibility plan.
- `DEPRECATE`: owner-approved removal.
- `UNKNOWN`: insufficient evidence; do not change.

## Candidate capabilities to inspect

These are candidate items surfaced by project documentation/v2 review. Verify against current routes, code, tests and owner intent; do not assume README text proves working behavior.

| Capability | Evidence to inspect | Classification | Owner decision | Notes |
|---|---|---|---|---|
| Adaptive learning / Journey Engine | Domain modules, APIs, learner routes, state transitions, tests | UNKNOWN | TBD | Identify mastery, recommendations and progression. |
| B2C learner journey | Signup/onboarding, personal learning space, entitlement assumptions | UNKNOWN | TBD | Distinguish from institution-managed B2B. |
| B2B institution/school | Tenant model, institution admin, roster, roles and academic setup | UNKNOWN | TBD | Verify membership and tenant cardinality. |
| Family/parent/guardian | Parent routes, relationship model, consent and access policy | UNKNOWN | TBD | Do not assume guardian permissions. |
| Academic mastery/grades | Domain model, gradebook, calculations and reports | UNKNOWN | TBD | Keep distinct from XP unless explicit rule exists. |
| Gamification XP/streaks/badges | Services, events, screens and tests | UNKNOWN | TBD | Never treat XP as academic grade by default. |
| Math and Physics learning | Interactive renderers, KaTeX, question types and tests | UNKNOWN | TBD | Preserve pedagogical interactions. |
| Existing question types | Schemas, validators, renderers, builder, scoring, tests | UNKNOWN | TBD | Record each type/payload compatibility. |
| Manual Question Builder | Route, editor, preview, save/draft/publish lifecycle | UNKNOWN | TBD | Capture current screenshots before redesign. |
| AI Question Generator | UI, pipeline, provider adapter, worker, lifecycle, tests | UNKNOWN | TBD | Distinguish mock from live provider. |
| Role/persona model | Auth, roles, permission matrix, seed data, guards | UNKNOWN | TBD | Verify least privilege and production defaults. |
| Web route inventory | Router, guards, route tests | UNKNOWN | TBD | Generate count from source, not README claim. |
| Mobile screen inventory | Expo navigation, screens, API parity and tests | UNKNOWN | TBD | Record offline/feature differences. |
| OpenAPI contracts | Spec, controllers, clients and contract tests | UNKNOWN | TBD | Preserve compatibility or version breaking changes. |
| Domain/service facades | Exports, dependency graph, service tests | UNKNOWN | TBD | Identify canonical business logic. |
| Existing data/schema | Migrations, constraints, indexes, seed and DB compatibility | UNKNOWN | TBD | Do not infer schema from filenames alone. |

## Evidence required per capability

Record full HEAD SHA/date, source path/symbol/line, route/API/schema/test IDs, screenshot or explicit `NOT_VISUALLY_VERIFIED`, one reproducible behavior, actor/permission, data dependencies and owner decision.

## Compatibility contract

Before modifying an existing capability, document current behavior, reason for change, target behavior, affected routes/APIs/data, migration, regression tests, rollout/rollback and owner approval. Capabilities still `UNKNOWN` must be preserved conservatively.

## Exit criteria

Every candidate is classified, unsupported documentation claims are labeled, critical behaviors have source/test/screen evidence, and all `REPLACE`/`DEPRECATE` actions have explicit owner approval.
