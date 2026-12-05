# Documentation Migration Handoff

**Current Task Status:** `DOC-MIG-09` — Independent final review & release of documentation baseline (**`COMPLETE`** — Documentation Baseline Status: **`READY_FOR_OWNER_REVIEW`**; v2.1 Runtime Implementation remains **`NOT_AUTHORIZED`** / **`NO-GO`**)
**Migration Program Status:** **`COMPLETE`** (`DOC-MIG-01`..`DOC-MIG-09` finished; **NO `DOC-MIG-10` exists**)
**Next Eligible Step:** **Product Owner Decision Review** ([`DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md#6-actionable-product-owner-decision--sign-off-checklist)) + **Authorized Bounded Docs-Only Security Reproduction Audits (`EM-000b..e`)**
**Current Merged Baseline:** `DOC-MIG-01`..`DOC-MIG-09` on branch `docs/edumotion-v2.1-migration` and synced to `main` (pre-migration runtime codebase pinned untouched at `48394156c20c6eee9fa0082a7247515541bf93ce`)

---

## 1. Release Gate Summary & Protected Assets (`DOC-MIG-09`)

1. **Documentation Baseline Verdict (`READY_FOR_OWNER_REVIEW`):** Independent adversarial review completed in [`reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md) with separate canonical checksum manifest [`reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json`](reports/DOC_MIG_09_CANONICAL_DOCS_MANIFEST.json). Corrected `DOC-MIG-08`'s `BR-*` regex blind spot (`58/58` `BR-*` = `53` non-I18N + `5` `BR-I18N-01..05` traced in RTM) and remaining stale wave-status/archived-path text.
2. **Runtime Execution Remains Fail-Closed (`NOT_AUTHORIZED`):** Never treat `READY_FOR_OWNER_REVIEW` as `APPROVED_FOR_IMPLEMENTATION`. All Owner gates ([`CONF-03`..`06`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-03), [`CONF-09`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-09), [`CONF-11`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`CONF-14`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-14), [`OPEN-001`..`012`](../specification-baseline/product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)) and technical hardening queues ([`CONF-07`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-07), [`CONF-08`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-08), [`CONF-12`](reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-12); `VF-01..11`) remain explicitly **`OPEN`**.
3. **Protected Assets Preserved Untouched:** `apps/*`, `packages/*`, `tests/*`, `contracts/*`, `source-artifacts/*`, `docker-compose.yml`, `package.json`, `eslint.config.js`, [`docs/specification-baseline/MANIFEST.json`](../specification-baseline/MANIFEST.json) (LF SHA-256 `e39b6f6ace21c560988da947c3b1d98f232b791ec2f34a5676db64e2c7cae8e5`), and untracked `EduMotion_Specification_Baseline_Pack_v2.1.zip` (`??`).

---

## 2. Next Actions After `DOC-MIG-09` (Owner Review & `EM-000b..e` Audits)

### A. Product Owner Decision Review (Required First Gate)
Review and sign off on the checklist in [`reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md`](reports/DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md#6-actionable-product-owner-decision--sign-off-checklist) covering `CONF-03..06`, `CONF-09` (`ADR-TECH-001`), `CONF-11`, `CONF-14`, `OPEN-001..012`, and authorization for bounded P0 security reproduction audits (`EM-000b..e`) and P0 remediation (`CONF-07`, `CONF-08`, `CONF-12`).

### B. Copy-Ready Prompt for Next Bounded Audit Session (`EM-000b` ONLY — Requires Owner Authorization)

```text
EduMotion — Bounded Security Reproduction Audit (Session: EM-000b ONLY)
MODE: AUDIT & ISOLATED REPRODUCTION ONLY (NO RUNTIME REMEDIATION)
Pinned Codebase Baseline SHA: 48394156c20c6eee9fa0082a7247515541bf93ce
Prerequisite: Product Owner authorization of EM-000b from DOC_MIG_09_INDEPENDENT_REVIEW_REPORT.md.

MANDATORY RULES:
1. Follow docs/specification-baseline/prompts/05_SECURITY_REPRODUCTION_AUDIT_PROMPT.md strictly for ONE bounded task: EM-000b (VF-08: AI run/item ownership & question-service tenant isolation).
2. Inspect apps/api/src/services/ai-service.js (L52-95, L122, L263-366), apps/api/src/http/api-v1-router.js (L151-159), and apps/api/src/services/question-service.js (L93, L284-345).
3. Produce isolated reproduction evidence (command + exit code + exact observed response) corresponding to SEC-NEG-01..05 and SEC-NEG-10 without modifying production runtime logic or promoting unverified claims.
4. Update docs/specification-baseline/research/SECURITY_FINDINGS_REGISTER.md (VF-08 status: REPRODUCED / PARTIAL / REFUTED with exact test log), ROADMAP_AND_TASK_REGISTRY.md (EM-000b), and docs/migration/HANDOFF.md.
5. Never run git add . over untracked EduMotion_Specification_Baseline_Pack_v2.1.zip, and never alter docs/specification-baseline/MANIFEST.json.
```
