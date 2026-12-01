# Source Code Audit Protocol

## 1. Purpose

Mengubah repository catalog menjadi bukti implementasi yang dapat ditelusuri. README hanya dipakai untuk discovery; keputusan arsitektur dan product behavior harus didasarkan pada code, tests, schemas, migrations, API, dan UI behavior.

## 2. Audit record wajib per repository

Buat satu report per repository dengan field:

- Repository URL dan upstream owner.
- Branch/tag yang dipilih dan alasan pemilihan.
- Exact commit SHA (`git rev-parse HEAD`).
- Date checked.
- License metadata + actual LICENSE/COPYING + per-file notices + dependency license findings.
- Build/test feasibility dan environment blockers.
- Relevant directories, files, symbols, line ranges.
- Architecture summary (runtime, modules, persistence, jobs/events, frontend).
- Feature workflows reconstructed from code.
- UI routes/screens/components and interaction states.
- Tests covering the behavior; note missing tests.
- Security observations (authz, tenant boundaries, upload, secrets, timer, grading, audit).
- Performance/reliability observations only where evidence exists.
- Adopt / Adapt / Reject decision per capability, rationale, and EduMotion mapping.
- Confidence: High / Medium / Low with explanation.

## 3. Minimum audit dimensions

### LMS core

1. Tenant/school/org boundary and RBAC.
2. Academic year, term, class, subject/course offering, enrollment.
3. Course authoring, module, lesson, activity, prerequisites, completion.
4. Assignments, submissions, feedback, resubmission.
5. Attendance and calendar.
6. Gradebook, assessment aggregation, report cards.
7. Notifications, discussion/collaboration, exports/imports.
8. Localization, accessibility, mobile/responsive behavior.

### Question bank and exams

1. Question schema and supported types.
2. Question versioning, review/publish lifecycle, ownership and reuse.
3. Stimulus/media, equation/math rendering, scoring and rubric.
4. Exam blueprint and constraints.
5. Immutable exam snapshot at publication/start.
6. Participant authorization and attempt creation.
7. Timer source of truth, reconnect, autosave, idempotent submit.
8. Randomization and equivalent forms.
9. Objective/manual/rubric grading and result release.
10. Item analysis, appeals, remedial and audit trail.

### AI generation

1. Upload validation and malware/sandbox controls.
2. PDF/DOCX/PPTX/image parsing and OCR pipeline.
3. Chunking, provenance and source page/paragraph citation.
4. Curriculum/outcome/blueprint conditioning.
5. Prompt templates and structured schema.
6. Provider/model abstraction, timeout, retries, quotas and cost tracking.
7. JSON/schema validation and self-repair.
8. Correctness/evidence validation and duplicate detection.
9. Human approval and question bank integration.
10. Data retention, privacy, tenant isolation, observability.

### Internationalization and scripts

1. Locale/language metadata and translation fallback.
2. Script metadata distinct from language.
3. RTL layout and bidirectional isolation for mixed Arabic/Latin/numbers.
4. Arabic harakat/diacritics and shaping.
5. Javanese, Sundanese, Balinese scripts and font availability/licensing.
6. Search/sort, normalization, input methods, clipboard and PDF/export.
7. Accessibility, screen readers, responsive layouts and test fixtures.

## 4. Evidence standard

Every non-trivial claim must be backed by at least one of:

- Exact source path + line range + symbol name.
- Database migration/schema and corresponding model/repository code.
- API route/handler + authorization middleware/policy.
- UI route/component + screenshot or reproducible interaction.
- Automated test file + test name + command + actual output.
- Official license file and applicable notices.

Do not fabricate line numbers. If line numbers are unstable, store a permalink to the commit SHA and a short snippet/hash in the report.

## 5. Suggested reproducible workflow

```bash
# Example; adapt repo and branch after inspecting upstream.
git clone --filter=blob:none --no-checkout https://github.com/OWNER/REPO.git /tmp/refs/REPO
git -C /tmp/refs/REPO fetch --depth=1 origin BRANCH_OR_TAG
git -C /tmp/refs/REPO checkout --detach FETCH_HEAD
git -C /tmp/refs/REPO rev-parse HEAD

# Record license files and relevant directory tree.
find /tmp/refs/REPO -maxdepth 3 \( -iname 'license*' -o -iname 'copying*' -o -iname 'notice*' \) -print
```

Large repositories may need a focused sparse checkout after commit selection. Never clone third-party source into EduMotion runtime directories. Keep research clones outside the application repository or in a clearly excluded research workspace.

## 6. Decision vocabulary

- **ADOPT:** adopt a concept/behavior or (only after license approval) a component with explicit scope.
- **ADAPT:** redesign the pattern to fit EduMotion's domain, stack, and UX.
- **REJECT:** unsuitable due to security, complexity, licensing, product mismatch, or poor implementation quality.
- **DEFER:** useful but outside current release.
- **UNKNOWN:** evidence insufficient; must not become a requirement or implementation assumption.

## 7. Exit criteria

Source audit may be marked COMPLETE only if all primary references have commit SHA, relevant feature path evidence, license status, test coverage notes, and per-feature decision. A reference with failed build or unavailable test dependencies may still be audited partially, but that limitation must be explicit.
