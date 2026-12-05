# Prompt 08 — Independent Specification Gap Review

> **Stage:** `INDEPENDENT REVIEW ONLY` (`Release Gate` — Group A). Do not implement runtime code, silently overwrite Owner decisions, or self-promote status to `APPROVED_FOR_IMPLEMENTATION`.

Review one bounded release slice/feature group (or the full documentation baseline in `DOC-MIG-09`) from an independent reviewer perspective, checking:

- **Evidence:** pinned commit SHAs (`48394156` for codebase; 40-char SHAs for external refs), source paths/lines, actual `package.json` test logs, licenses (`CONF-14`), and honest confidence (`0` fabricated `REPRODUCED` or screenshots).
- **Product preservation:** all `18` current capabilities (`CURRENT_PRODUCT_CAPABILITY_BASELINE.md`), `ADR-001..010`, `ASM-DEC-01..10`, `LEG-OPEN-01..05`, and `CONF-04`/`CONF-05` classifications.
- **Requirements & traceability:** unique/testable IDs (`50` `EM-*`, `37` `FEAT-*`, `50` QA IDs), actors, priorities, positive/negative acceptance, `0` blank RTM cells, `0` dangling task/screen/test IDs (`CONF-17`).
- **Journeys/business rules:** happy, error, permission, retry, and recovery paths (`J-01..14`).
- **Design:** `74` `SCR-*` rows, `21` existing PNGs (`ASM-DEC-02` caveat), `63` `NOT_VISUALLY_VERIFIED` flags, role navigation (`AppRouter.jsx` `CONF-06` nuance), responsive/accessibility/RTL (`OPEN-012`).
- **Architecture:** domain boundaries (`@edumotion/domain`, `@edumotion/services`), `58`-table ERD, `86`-path OpenAPI, `14` outbox events, `ADR-TECH-001` (`CONF-09`), state machines, additive migration/rollback.
- **Security & assessment integrity:** `VF-01..11` pinned records, tenant/object ownership (`SEC-NEG-01..12`), publish-time snapshots (`ASM-SNAP-01..04`), autosave/submit races (`ASM-RACE-01..06`), fail-closed startup (`CFG-FAIL-01..05`), and outbox atomicity (`OPS-OUTBOX-01..03`).
- **AI:** `VF-04` defects, source ingestion (`OPEN-006`), provider adapter (`OPEN-007`), `AI-HARD-01..03`, deterministic verifier, quota/cost, and human draft-only approval (`ADR-PROD-002`).
- **Multiscript:** raw text preservation, versioned `NFC`/harakat profiles (`I18N-NORM-01..05`), regional scripts, religious corpus provenance (`OPEN-001`), and OFL font licenses.
- **Execution readiness & hygiene:** `43` single-session bounded tasks, acyclic dependencies, rollback plans, `0` broken relative links/anchors, `0` `file:///` URIs, `0` active competing source-of-truth docs, and `docs/specification-baseline/MANIFEST.json` untouched.

Create `implementation/reports/SPEC_GAP_REVIEW_[SCOPE].md` with severity, evidence, consequence, recommendation, Owner decision needed (`CONF-03..14`, `OPEN-001..012`), affected IDs, and whether it blocks implementation. Identify forward and reverse orphans. End with **`GO`**, **`CONDITIONAL GO`**, or **`NO-GO`** (never self-promoting to `APPROVED_FOR_IMPLEMENTATION`) and explicit criteria. Stop after the selected scope.
