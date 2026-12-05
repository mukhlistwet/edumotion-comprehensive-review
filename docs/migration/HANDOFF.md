# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-08` — Cross-document consistency, links & traceability audit (**`COMPLETE`** — fixed `3` broken `#L...` Markdown anchors in `CLEANUP_CHANGELOG.md`, `7` stale archive link display labels, and stale wave-status notes across `README_FIRST.md`, `AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`, `SOURCES_AND_VERIFICATION.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`, `PRD.md`, `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`, `BUSINESS_RULES.md`, `USER_JOURNEYS.md`, `FEATURE_COMPARISON.md`, `IMPLEMENTATION_STATUS.md`, `V2_1_CHANGELOG_AND_MERGE_GUIDE.md`, `README.md`, and `docs/README.md`; achieved `100%` bidirectional traceability across `50/50` `EM-*` RTM rows, `53/53` `BR-*`, `14/14` `J-*`, `37/37` `FEAT-*`, `50/50` QA IDs, `74/74` `SCR-*`, `21/21` PNGs, `11/11` `VF-*`, `38/38` hardening/multiscript IDs, `43/43` acyclic tasks with `0` RTM<->Roadmap mismatches, and `9/9` verbatim-synced prompts; closed [`CONF-17`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-17) as **`RESOLVED`** while keeping all Owner gates fail-closed **`OPEN`** and [`MANIFEST.json`](../specification-baseline/MANIFEST.json) untouched)
**Next Eligible Task:** **`DOC-MIG-09` — Independent final review & release of documentation baseline** ONLY
**Current Merged Baseline on `main`:** `DOC-MIG-01`..`DOC-MIG-08` + `CONF-15` cleanup merged into `main` (pre-migration runtime baseline pinned at `48394156c20c6eee9fa0082a7247515541bf93ce`)
**Active Migration Branch:** `docs/edumotion-v2.1-migration` (synced with `main`)

---

## 1. Pre-Flight Guardrails Relevant to `DOC-MIG-09` (Fail-Closed)

1. **Scope Boundary (`DOC-MIG-09` ONLY):** Perform an **independent final review** (adversarial / reviewer perspective, not author perspective) following [`docs/specification-baseline/prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`](../specification-baseline/prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md) across all migrated docs, high-risk owner-decision items (`CONF-01..17`, `OPEN-001..012`), link/syntax/traceability checks, and optionally produce a separate canonical repository documentation manifest under `docs/migration/reports/` without altering [`docs/specification-baseline/MANIFEST.json`](../specification-baseline/MANIFEST.json).
2. **Never Self-Promote Authorization:** Do **NOT** self-promote status to `APPROVED_FOR_IMPLEMENTATION`. The final documentation baseline status must be **`READY_FOR_OWNER_REVIEW`** (or **`BLOCKED`** if any critical gap is found) with an explicit, actionable Product Owner Sign-Off Checklist covering [`CONF-03`..`06`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), and [`OPEN-001`..`012`](../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15).
3. **Preserve Protected Assets:** Keep runtime code (`apps/*`, `packages/*`), `tests/*`, `contracts/*`, `source-artifacts/*`, `docker-compose.yml`, `package.json`, `eslint.config.js`, `docs/specification-baseline/MANIFEST.json` (SHA-256 intact), and untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`??`) completely untouched.
4. **Keep Fail-Closed Gates `OPEN`:** Unless the Product Owner explicitly answers them in the chat session, `CONF-03..06`, `CONF-07`, `CONF-08`, `CONF-09`, `CONF-11`, `CONF-12`, `CONF-14`, and `OPEN-001..012` MUST remain `OPEN` / `NOT_AUTHORIZED`.

---

## 2. Copy-Ready Prompt for Next Session (`DOC-MIG-09` ONLY)

```text
EduMotion — Documentation Cleanup, Reconciliation & v2.1 Migration (Session 10: DOC-MIG-09 ONLY)
MODE: DOCUMENTATION-ONLY INDEPENDENT FINAL REVIEW & RELEASE GATE
Target migration branch: docs/edumotion-v2.1-migration
Execution policy: Execute ONLY DOC-MIG-09 (Independent final review & release of documentation baseline) in this session. Do NOT modify any runtime source code, database schema, migrations, tests, dependencies, contracts/*, source-artifacts/*, docker-compose.yml, package.json, eslint.config.js, or docs/specification-baseline/MANIFEST.json. NEVER self-promote runtime execution to APPROVED_FOR_IMPLEMENTATION.

MANDATORY SESSION RULES (NON-NEGOTIABLE):
1. Strictly ONE task in this session: DOC-MIG-09 ONLY.
2. TEST / VALIDATE before commit: run an independent automated verification script across the entire repository verifying:
   - UTF-8 decoding and balanced Markdown code fences across README.md and all docs/**/*.md;
   - 0 broken relative Markdown links AND 0 broken #anchor fragments (GitHub slug rules) across README.md and all docs/**/*.md;
   - 0 actual file:/// Markdown links anywhere in README.md and docs/**;
   - 100% bidirectional traceability and uniqueness (50 EM-* rows, 0 blanks, 53 BR-*, 14 J-*, 37 FEAT-*, 50 QA IDs, 74 SCR-* rows, 21/21 PNGs, VF-01..11, 38 hardening/multiscript IDs, 43 bounded acyclic tasks with 0 RTM<->Roadmap mismatches, 9/9 prompts synced);
   - 100% navigation coverage in docs/README.md (0 unlinked files in docs/);
   - 0 active competing "RELEASE READY" / source-of-truth documents outside docs/migration/archive/**;
   - docs/specification-baseline/MANIFEST.json untouched (SHA-256 intact), 0 runtime/contract/source-artifacts modifications since 48394156, and EduMotion_Specification_Baseline_Pack_v2.1.zip still unstaged (??).
3. COMMIT & PUSH BRANCH: work on branch docs/edumotion-v2.1-migration (never commit directly on main), stage ONLY explicit DOC-MIG-09 documentation/report changes (NEVER run git add . so untracked EduMotion_Specification_Baseline_Pack_v2.1.zip stays unstaged ??), verify git diff --cached and git diff --check, commit cleanly, and push to origin docs/edumotion-v2.1-migration (no --force).
4. MERGE TO MAIN & PUSH MAIN: checkout main in D:/Experimen/edumotion-comprehensive-review, run git merge --ff-only docs/edumotion-v2.1-migration, and push origin main (no --force) so main and origin/main stay synced.
5. FINAL REPORT & OWNER SIGN-OFF PACKAGE: update docs/migration/HANDOFF.md BEFORE committing to reflect DOC-MIG-09 completion (READY_FOR_OWNER_REVIEW or BLOCKED, next step = Owner Decision Review + authorized EM-000b..e audits, NO DOC-MIG-10), and print BOTH the DOC-MIG-09 independent review report AND the actionable Product Owner Decision Checklist directly in your final chat response.

EXECUTION STEPS FOR DOC-MIG-09:
1. Read docs/specification-baseline/prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md and current migration state:
   - docs/README.md, docs/migration/DOCUMENTATION_MIGRATION_TASKS.md, docs/migration/HANDOFF.md
   - docs/migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md & MIGRATION_SESSION_REPORT_DOC-MIG-08.md
   - docs/specification-baseline/README_FIRST.md, implementation/IMPLEMENTATION_STATUS.md, product/DECISIONS_AND_OPEN_QUESTIONS.md, research/SECURITY_FINDINGS_REGISTER.md, and research/LICENSE_AND_REUSE_GUARDRAILS.md.
2. Conduct an independent, adversarial specification gap & honesty audit (not author perspective):
   - Challenge whether any unverified claim, unpinned external repo reference, unverified screenshot (63 NOT_VISUALLY_VERIFIED + ASM-DEC-02 react-native-web + ASM-DEC-09 PGlite caveats), or VF-01..11 risk path is overstated as complete/reproduced.
   - Verify all fail-closed Owner gates (CONF-03..06, CONF-09, CONF-11, CONF-14, OPEN-001..012) remain explicitly OPEN and blocked from silent agent assumption, and technical remediation items (CONF-07, CONF-08, CONF-12) remain honestly queued.
   - Fix only objective editorial/cross-reference defects if discovered (without altering settled runtime evidence or Owner decisions).
3. Produce docs/migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md (and optionally a separate canonical docs checksum manifest under docs/migration/reports/ without modifying docs/specification-baseline/MANIFEST.json) assigning final documentation baseline status READY_FOR_OWNER_REVIEW (never APPROVED_FOR_IMPLEMENTATION) and listing exact findings, residual risks, and the Owner Sign-Off Checklist.
4. Update DOCUMENTATION_MIGRATION_TASKS.md (mark DOC-MIG-09 COMPLETE), docs/README.md (link new DOC-MIG-09 report/manifest for 100% nav coverage), implementation/IMPLEMENTATION_STATUS.md, implementation/V2_1_CHANGELOG_AND_MERGE_GUIDE.md, and docs/migration/HANDOFF.md.
5. Re-run the full automated validation script (exit code 0), commit & push docs/edumotion-v2.1-migration, fast-forward merge & push main, and output the independent review report + Owner Sign-Off Checklist in chat.
```
