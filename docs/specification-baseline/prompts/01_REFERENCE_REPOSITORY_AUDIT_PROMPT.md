# Prompt 01 — Deep Reference Repository Audit

> **Stage:** `AUDIT ONLY` (`Research Documentation` — Group A). Do not copy external code or alter EduMotion runtime source, schema, tests, or `MANIFEST.json`.

Audit one approved repository or bounded capability slice per session (`EM-000g`) from the `17` cataloged references in `research/REPOSITORY_CATALOG.md` and `research/LICENSE_AND_REUSE_GUARDRAILS.md` (including Moodle, Chamilo, Open edX, ILIAS, Canvas, Frappe LMS, GarudaCBT, and QTI/AI quiz references).

1. **Pin Immutable Commit SHA:** Never rely on unpinned branch URLs (`CONF-14`, `CONF-16`). Record repository URL, default branch, and exact 40-character commit SHA.
2. **Inspect Actual License at Pinned SHA:** Read the actual `LICENSE`, `COPYING`, and `NOTICE` files at that SHA. Do not declare a permissive license or promote README-only claims to `CODE_OBSERVED` (`CONF-16`). Flag copyleft (`AGPL-3.0`, `GPL-2.0/3.0`, `LGPL-3.0`) incompatibility risks explicitly.
3. **Inspect Concrete Artifacts:** Inspect relevant models/schemas, migrations, services, controllers/routes/APIs, frontend screens/components, tests, and documentation covering course authoring/delivery, learning path, assignment, attendance, gradebook, question bank, exam blueprint/attempt/timer/autosave/grading, AI ingestion/generation/validation, i18n/RTL, and security.
4. **Produce Bounded Report:** Create one report per repository with file path, symbol, line range or commit permalink, test evidence where available, build/test blockers, and confidence. Assign per-feature `Adopt / Adapt / Reject / Defer / Unknown` decisions mapped to EduMotion `EM-*` requirement IDs.

Update `research/REPOSITORY_CATALOG.md`, `research/LICENSE_AND_REUSE_GUARDRAILS.md`, and `research/FEATURE_COMPARISON.md` only for the audited repository/slice. No production code changes. No unsupported claims.
