# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-07` — Roadmap, task registry & agent prompt alignment + safe Phase 1–4 archival (**`COMPLETE`** — harmonized `implementation/` [`IMPLEMENTATION_STATUS.md`](../specification-baseline/implementation/IMPLEMENTATION_STATUS.md) with `CONF-03` dual-track readiness separation, [`ROADMAP_AND_TASK_REGISTRY.md`](../specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md) with `43` single-session bounded tasks covering `100%` of RTM task IDs and all `38` hardening/multiscript test IDs with actual `package.json` verification commands & rollback plans, [`EXECUTION_PROTOCOL.md §9`](../specification-baseline/implementation/EXECUTION_PROTOCOL.md#9-absorbed-architectural-fe-first--portability-invariants-owner_approved-phase-14-strategy--legacy-master-prompt) with absorbed FE-first/portability invariants, [`HANDOFF_TEMPLATE.md`](../specification-baseline/implementation/HANDOFF_TEMPLATE.md), and [`V2_1_CHANGELOG_AND_MERGE_GUIDE.md`](../specification-baseline/implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md); harmonized stage-separated [`prompts/00..08`](../specification-baseline/prompts/00_MASTER_PLANNING_PROMPT.md) and [`ALL_AGENT_PROMPTS.md`](../specification-baseline/prompts/ALL_AGENT_PROMPTS.md) absorbing `edumotion-master-implementation-prompt.md` (`DOC-ROOT-02`) with fail-closed `03` gates; resolved `REQUIREMENTS_TRACEABILITY.md §5.1` task-orphan marker; safely archived `18` absorbed Phase 1–4 `docs/*.md` + `DOC-ROOT-02` into `docs/migration/archive/` while keeping [`docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](../DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md) active and [`MANIFEST.json`](../specification-baseline/MANIFEST.json) untouched)
**Next Eligible Task:** **`DOC-MIG-08` — Cross-document consistency, links & traceability audit** ONLY
**Current Merged Baseline on `main`:** `DOC-MIG-01`..`DOC-MIG-07` + `CONF-15` cleanup merged into `main` (pre-migration runtime baseline pinned at `48394156c20c6eee9fa0082a7247515541bf93ce`)
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Guardrails Relevant to `DOC-MIG-08` (Fail-Closed)

1. **Scope Boundary (`DOC-MIG-08` ONLY):** Audit cross-document consistency, relative Markdown links & `#anchor` fragments, bidirectional ID uniqueness/traceability (`50` `EM-*`, `37` `FEAT-*`, `50` QA IDs, `74` `SCR-*`, `43` `EM-*` tasks, `VF-01..11`, `38` hardening/multiscript IDs, `14` roles/`32` perms, `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, `OPEN-001..012`, `CONF-01..17`), zero `file:///` URIs, zero active competing `"RELEASE READY"` / `"latest"` source-of-truth labels outside clearly tagged historical archives, and complete `docs/README.md` navigation.
2. **Do NOT Start `DOC-MIG-09`:** Independent final review & `READY_FOR_OWNER_REVIEW` sign-off belongs strictly to `DOC-MIG-09`. Do NOT self-promote any gate to `APPROVED_FOR_IMPLEMENTATION`.
3. **Preserve Protected Assets:** Keep runtime code (`apps/*`, `packages/*`), `tests/*`, `contracts/*`, `source-artifacts/*`, `docs/specification-baseline/MANIFEST.json` (SHA-256 intact), and untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`??`) completely untouched.
4. **Close `CONF-17` Only If Proven:** Mark `CONF-17` `RESOLVED` in `DOC_MIG_01_CONFLICT_REGISTER.md` ONLY after every bidirectional link, ID, anchor, and heading-numbering check passes with `0` errors. Keep Owner-gated conflicts (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`) strictly `OPEN` (`fail-closed`).

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-08` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 9: DOC-MIG-08 ONLY)
MODE: DOCUMENTATION-ONLY MIGRATION
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-08 (Cross-document consistency, links & traceability audit) in this session. Do NOT start DOC-MIG-09, do NOT self-promote status to APPROVED_FOR_IMPLEMENTATION, and do NOT modify any runtime source code, database schema, migrations, tests, dependencies, contracts/*, source-artifacts/*, docker-compose.yml, package.json, or docs/specification-baseline/MANIFEST.json.

MANDATORY SESSION RULES (NON-NEGOTIABLE):
1. Strictly ONE task in this session: DOC-MIG-08 ONLY.
2. TEST / VALIDATE before commit: run a comprehensive automated Python audit script across the entire repository verifying:
   - UTF-8 decoding and balanced Markdown code fences across README.md and all docs/**/*.md;
   - 0 broken relative Markdown links AND 0 broken #anchor fragments (GitHub slug rules) across README.md and all docs/**/*.md (including docs/specification-baseline/** and docs/migration/**);
   - 0 file:/// URIs anywhere in README.md and docs/**;
   - 100% bidirectional traceability and uniqueness across PRD.md, BUSINESS_RULES.md, USER_JOURNEYS.md, CURRENT_PRODUCT_CAPABILITY_BASELINE.md (18 capabilities), REQUIREMENTS_TRACEABILITY.md (50 EM-* rows, 0 blanks, 37 FEAT-*, 50 QA IDs), SCREEN_COVERAGE_REGISTER.md (74 SCR-* rows, 21 PNGs), SECURITY_FINDINGS_REGISTER.md (VF-01..11), SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md & MULTISCRIPT_TEXT_AND_GRADING_POLICY.md (38 hardening/multiscript IDs), ROADMAP_AND_TASK_REGISTRY.md (43 bounded tasks, acyclic DAG, 0 dangling IDs), and prompts/00..08 + ALL_AGENT_PROMPTS.md;
   - 0 active competing source-of-truth files or unflagged conflicting "RELEASE READY" labels outside clearly marked historical archive files;
   - complete navigation coverage in docs/README.md;
   - docs/specification-baseline/MANIFEST.json untouched (SHA-256 intact) and 0 out-of-scope runtime modifications.
3. COMMIT & PUSH BRANCH: work on branch docs/edumotion-v2.1-migration (never commit directly on main), stage ONLY explicit DOC-MIG-08 documentation/audit changes (NEVER run git add . so untracked EduMotion_Specification_Baseline_Pack_v2.1.zip stays unstaged ??), verify git diff --cached and git diff --check, commit cleanly, and push to origin docs/edumotion-v2.1-migration (no --force).
4. MERGE TO MAIN & PUSH MAIN: checkout main in D:/Experimen/edumotion-comprehensive-review, run git merge --ff-only docs/edumotion-v2.1-migration, and push origin main (no --force) so main and origin/main stay synced.
5. GIVE PROMPT FOR NEXT SESSION: update docs/migration/HANDOFF.md BEFORE committing with ONE copy-ready prompt for DOC-MIG-09 ONLY (preserving the mandatory TEST -> PUSH -> MERGE MAIN -> NEXT PROMPT rules), and print both the DOC-MIG-08 session report AND the copy-ready DOC-MIG-09 prompt directly in your final chat response.

EXECUTION STEPS FOR DOC-MIG-08:
1. Read current migration state & inputs:
   - docs/README.md, docs/migration/DOCUMENTATION_MIGRATION_TASKS.md, docs/migration/HANDOFF.md
   - docs/migration/mappings/LEGACY_TO_V21_MAPPING.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md & MIGRATION_SESSION_REPORT_DOC-MIG-07.md
   - docs/specification-baseline/README_FIRST.md, AUDIT_COMPARISON_AND_UPGRADE_NOTES.md, SOURCES_AND_VERIFICATION.md
2. Run a full automated cross-document consistency, link, anchor, ID-uniqueness, and bidirectional traceability Python audit across README.md and docs/**. Fix any discovered link/anchor, stale path, heading-numbering, or cross-reference drift surgically without altering settled runtime evidence or Owner decisions.
3. Verify README.md, docs/README.md, and docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md remain aligned with docs/specification-baseline/ and that CONF-03..06, CONF-09, CONF-11, CONF-14, and OPEN-001..012 remain fail-closed OPEN; resolve CONF-17 in DOC_MIG_01_CONFLICT_REGISTER.md once all cross-doc checks pass with 0 errors.
4. Update DOCUMENTATION_MIGRATION_TASKS.md (mark DOC-MIG-08 COMPLETE), LEGACY_TO_V21_MAPPING.md, create docs/migration/reports/MIGRATION_SESSION_REPORT_DOC-MIG-08.md (including exact audit script metrics and exit code 0), and update docs/migration/HANDOFF.md with ONE copy-ready prompt for DOC-MIG-09 ONLY.
5. Re-run the full automated validation suite (exit code 0), commit & push docs/edumotion-v2.1-migration, fast-forward merge & push main, and output the session report + copy-ready DOC-MIG-09 prompt.
```
