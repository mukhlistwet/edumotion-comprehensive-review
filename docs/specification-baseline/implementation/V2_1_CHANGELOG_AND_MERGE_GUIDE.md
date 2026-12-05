# v2.1 Changelog and Merge Guide

## Changes included

1. Corrected audit status language: preliminary source observations are not automatically confirmed vulnerabilities.
2. Added a single source of truth for VF-01–VF-11 and evidence maturity.
3. Added current product capability preservation inventory.
4. Added object-level authorization, exam snapshot, autosave race and production configuration requirements.
5. Corrected destructive Arabic normalization recommendations; raw source text must remain intact.
6. Added screen-by-screen visual approval requirements and coverage register.
7. Added complete RTM schema and orphan checks.
8. Split oversized CBT and security tasks; Redis/BullMQ now requires an ADR based on evidence.
9. Reworked master planning as a bounded-session orchestrator.
10. Regenerated manifest after all changes.

## Files changed from v2

- `README_FIRST.md`
- `SOURCES_AND_VERIFICATION.md`
- `architecture/TECHNICAL_DESIGN_BASELINE.md`
- `design/UX_UI_SPECIFICATION.md`
- `implementation/IMPLEMENTATION_STATUS.md`
- `implementation/ROADMAP_AND_TASK_REGISTRY.md`
- `product/PRD.md`
- `product/REQUIREMENTS_TRACEABILITY.md`
- `prompts/00_MASTER_PLANNING_PROMPT.md`
- `prompts/ALL_AGENT_PROMPTS.md`

## New files

- `architecture/MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`
- `design/SCREEN_SPECIFICATION_TEMPLATE.md`
- `design/SCREEN_COVERAGE_REGISTER.md`
- `implementation/SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`
- `product/CURRENT_PRODUCT_CAPABILITY_BASELINE.md`
- `product/RTM_SCHEMA_AND_COMPLETENESS_RULES.md`
- `research/SECURITY_FINDINGS_REGISTER.md`
- `prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md`
- `prompts/06_CURRENT_PRODUCT_PRESERVATION_AUDIT_PROMPT.md`
- `prompts/07_SCREEN_SPECIFICATION_PROMPT.md`
- `prompts/08_INDEPENDENT_SPECIFICATION_GAP_REVIEW_PROMPT.md`

## How to merge safely

1. Keep a backup/branch of the current EduMotion documentation.
2. Compare existing project documentation against this package; do not blindly overwrite owner-approved content.
3. Use this package as the proposed v2.1 baseline and merge differences deliberately.
4. The agent must report every conflict and preserve decisions already approved by the product owner.
5. Do not run runtime implementation prompts until the owner has approved the specification gates.

## Integrity validation

After extraction, run from the package root:

```bash
python - <<'PY'
import hashlib, json
from pathlib import Path
root = Path('.')
manifest = json.loads((root / 'MANIFEST.json').read_text(encoding='utf-8'))
for item in manifest['documents']:
    p = root / item['path']
    data = p.read_bytes()
    assert len(data) == item['bytes'], f"size mismatch: {item['path']}"
    assert hashlib.sha256(data).hexdigest() == item['sha256'], f"sha mismatch: {item['path']}"
print(f"OK: {len(manifest['documents'])} documents verified")
PY
```

---

## Repository Migration History (`DOC-MIG-01` through `DOC-MIG-09`)

Harmonized onto `docs/specification-baseline/` on branch `docs/edumotion-v2.1-migration` against pinned runtime codebase SHA `48394156c20c6eee9fa0082a7247515541bf93ce`:

| Wave | Scope & Outcome | Key Artifacts / Dispositions |
|---|---|---|
| `DOC-MIG-01` | Full inventory of `100` repo docs/artifacts, ZIP CRC/SHA-256 & `37/37` equivalence check (`CONF-01` `RESOLVED`), conflict register (`CONF-01..15`). | `DOC_MIG_01_DOCUMENT_INVENTORY.md`, `DOC_MIG_01_SOURCE_MATRIX.csv`, `DOC_MIG_01_V21_PACKAGE_VALIDATION.md`, `DOC_MIG_01_CONFLICT_REGISTER.md` |
| `DOC-MIG-02` | Tier A safe cleanup: removed duplicate `prototypes/journey-experience-engine.html`, archived `4` milestone docs (`FE-FINAL-REVIEW.md`, `PHASE-1-FE-COMPLETION-REPORT.md`, `PHASE-3-BE-DB-COMPLETION-REPORT.md`, `IMPLEMENTATION-ROADMAP.md`), converted first `12` `file:///` URIs. | `CLEANUP_CHANGELOG.md`, `docs/migration/archive/` |
| `DOC-MIG-03` | Built `LEGACY_TO_V21_MAPPING.md` (`64` legacy + `37` reverse rows + `14` topics + `CONF-05` preservation), resolved `CONF-10` (`13 -> 17` personas), resolved `CONF-13` (`47/47` `file:///` URIs eliminated), resolved `CONF-02` (instantiated `docs/specification-baseline/` + `docs/README.md`). | `LEGACY_TO_V21_MAPPING.md`, `docs/README.md`, `docs/specification-baseline/` (`37` files) |
| `DOC-MIG-04` + `CONF-15` | Harmonized root guides, `research/` (`CONF-16` `RESOLVED`), and `product/` (`18/18` capabilities `CODE_OBSERVED`/`TEST_VERIFIED`, `44/44` Vitest PASS, `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, `50` `EM-*` + `37` `FEAT-*` + `50` QA IDs); archived `6` absorbed product docs; removed redundant untracked `docs v2/` & root duplicate prompt while keeping `.zip` backup untracked (`CONF-15` `RESOLVED`). | `CURRENT_PRODUCT_CAPABILITY_BASELINE.md`, `PRD.md`, `USER_JOURNEYS.md`, `BUSINESS_RULES.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`, `REQUIREMENTS_TRACEABILITY.md`, `REPOSITORY_CATALOG.md`, `LICENSE_AND_REUSE_GUARDRAILS.md` |
| `DOC-MIG-05` | Harmonized `design/` against `48394156`: `74` unique `SCR-*` rows (`57+1` Web, `8` Mobile, `8` Proposed), `21/21` existing PNGs mapped (`ASM-DEC-02` caveat), `63` `NOT_VISUALLY_VERIFIED`, `10` anchored mini-specs, `0` RTL/OFL fonts (`VF-07`), and `45` RTM `SCR-*` pointers resolved. | `SCREEN_COVERAGE_REGISTER.md`, `SCREEN_SPECIFICATION_TEMPLATE.md`, `UX_UI_SPECIFICATION.md` |
| `DOC-MIG-06` | Harmonized `architecture/`, `SECURITY_FINDINGS_REGISTER.md` (`VF-01..11` pinned to `48394156`: `7` `RISK_PATH_CONFIRMED`, `4` `CODE_OBSERVED`, `0` `REPRODUCED`), `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md`, `ADR-TECH-001` (`CONF-09`), `I18N-NORM-01..05`, targeted `CONF-07..09` accuracy fixes in `README.md` & `DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`, and `26` RTM pointers resolved. | `TECHNICAL_DESIGN_BASELINE.md`, `MULTISCRIPT_TEXT_AND_GRADING_POLICY.md`, `SECURITY_FINDINGS_REGISTER.md`, `SECURITY_AND_ASSESSMENT_HARDENING_PLAN.md` |
| `DOC-MIG-07` | Harmonized `implementation/` (`43` bounded tasks, `CONF-03` dual-track status, FE-first & portability protocol) and stage-separated `prompts/00..08` + `ALL_AGENT_PROMPTS.md` (absorbing `edumotion-master-implementation-prompt.md`); safely archived `18` absorbed Phase 1–4 `docs/*.md` + `DOC-ROOT-02` into `docs/migration/archive/` while preserving [`docs/DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md`](../../DEPLOYMENT-RUNBOOK-AND-ROLLBACK.md) active and [`MANIFEST.json`](../MANIFEST.json) untouched (`36/36` original baseline checksum record, LF SHA-256 `e39b6f6ace21c560988da947c3b1d98f232b791ec2f34a5676db64e2c7cae8e5`). | `ROADMAP_AND_TASK_REGISTRY.md`, `EXECUTION_PROTOCOL.md`, `IMPLEMENTATION_STATUS.md`, `HANDOFF_TEMPLATE.md`, `V2_1_CHANGELOG_AND_MERGE_GUIDE.md`, `prompts/*`, `docs/migration/archive/**` |
| `DOC-MIG-08` | Full automated cross-document consistency, relative link/anchor, heading-numbering, navigation coverage, and 100% bidirectional traceability audit (`0` broken links/anchors, `0` `file:///` links, `53/53` non-I18N `BR-*` checked, `14/14` `J-*`, `50/50` `EM-*`, `37/37` `FEAT-*`, `50/50` QA IDs, `74/74` `SCR-*`, `21/21` PNGs, `38/38` hardening/multiscript IDs, `43/43` acyclic tasks, `9/9` prompts synced); resolved `CONF-17` while keeping Owner gates (`CONF-03..06`, `CONF-09`, `CONF-11`, `CONF-14`, `OPEN-001..012`) fail-closed `OPEN`. | `CLEANUP_CHANGELOG.md`, `README_FIRST.md`, `AUDIT_COMPARISON_AND_UPGRADE_NOTES.md`, `DECISIONS_AND_OPEN_QUESTIONS.md`, `REQUIREMENTS_TRACEABILITY.md`, `ROADMAP_AND_TASK_REGISTRY.md`, `DOC_MIG_01_CONFLICT_REGISTER.md`, `MIGRATION_SESSION_REPORT_DOC-MIG-08.md` |
| `DOC-MIG-09` | Independent adversarial specification gap & honesty review completed (`READY_FOR_OWNER_REVIEW`; runtime expansion remains `NOT_AUTHORIZED`): caught & fixed `DOC-MIG-08` regex blind spot (`58/58` `BR-*` = `53` non-I18N + `5` `BR-I18N-01..05`), resolved remaining stale wave/archived-path references, generated separate canonical docs checksum manifest while preserving original [`MANIFEST.json`](../MANIFEST.json) untouched, and issued actionable Product Owner Decision & Sign-Off Checklist. | [`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](../../migration/reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md), [`DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](../../migration/reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json), `IMPLEMENTATION_STATUS.md`, `V2_1_CHANGELOG_AND_MERGE_GUIDE.md`, `DOCUMENTATION_MIGRATION_TASKS.md`, `docs/README.md`, `HANDOFF.md` |
