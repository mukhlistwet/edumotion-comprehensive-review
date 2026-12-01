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
```
