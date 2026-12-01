# Security and Assessment Hardening Plan

**Status:** requirements for audit and specification; not authorization to modify runtime code.

## 1. Object-level authorization matrix

For each protected resource, specify read/create/update/delete/cancel/approve/publish/export, tenant scope and owner/assignment rule. Candidate resources: AI generation run, AI generated item, question/version, assessment, attempt, answer and grade/result. Fill the matrix with actual role IDs after source/domain audit; do not invent permission names.

## 2. Negative test matrix

- Cross-tenant resource ID.
- Cross-user object ID within the same tenant.
- Missing tenant context.
- Revoked membership after token issuance.
- Role exists but user is not assigned/enrolled.
- Student accesses draft/unpublished question or assessment.
- Teacher publishes without approval permission.
- Proctor reads data beyond assigned scope.
- Background job acts after owner/tenant access is revoked.

## 3. Immutable assessment snapshot

Acceptance criteria:

1. Publish validates question versions are approved and publishable.
2. Snapshot stores exact `question_version_id` or immutable content hash and scoring settings.
3. Attempt references that snapshot, never a runtime `latest version` query.
4. Editing a question after publish does not mutate the published assessment or active attempt.
5. New assessment version requires explicit republish/versioning and does not rewrite history.
6. Snapshot is tenant-scoped, immutable and auditable.

## 4. Attempt and answer concurrency

- Only legal server-side state transitions are permitted.
- Submit-vs-expiry race resolves atomically to one terminal state.
- Duplicate submit is idempotent and returns canonical result.
- Stale autosave cannot overwrite a later answer revision.
- Multi-tab behavior is explicit and enforced.
- Offline replay is ordered and flags conflicts without silent data loss.
- Every answer save records revision and server receipt time.

## 5. AI generation ownership

For run/item create/read/list/cancel/retry/accept/reject/export/delete, enforce tenant plus object ownership/delegation. Validate context at API boundary and service/query boundary where appropriate. Background workers carry and validate tenant/owner context. Audit every state transition and provider usage.

## 6. Evidence format

For each test record ID, preconditions, actor/tenant, exact request/command, expected and actual state, DB assertions, logs, exit code and commit SHA. Redact tokens and personal data.
