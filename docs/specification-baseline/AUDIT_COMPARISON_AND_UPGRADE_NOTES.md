# Audit Comparison and Upgrade Notes — v1 → v2.0 → v2.1

## 1. Purpose

This file records how the specification pack changed over time. It is a change history, not an independent audit report and not proof that every source-code observation has been reproduced.

## 2. v2.0 changes inherited into v2.1

The v2.0 pack expanded the reference catalog, added source-path observations for EduMotion, added curriculum/LMS/CBT/AI requirements, and introduced more detailed Arabic and regional-script considerations. It also recorded candidate concerns VF-01 through VF-07 and added task candidates such as `EM-002b`, `EM-005b`, `EM-012b`, `EM-014b`, `EM-016b` and `EM-017b`.

**Evidence qualification:** the v2.0 narrative used stronger wording such as “confirmed” and assigned P0/P1 severity. v2.1 treats these as reported source observations until the current full commit, complete call path, deployment configuration and test evidence are pinned and reviewed in `research/SECURITY_FINDINGS_REGISTER.md`.

## 3. v2.1 hardening corrections

1. Resolved conflicting audit statuses by classifying source inspection as preliminary/partial, not a completed full audit.
2. Replaced the old standalone claim list with a central VF-01–VF-11 finding register and status/evidence taxonomy.
3. Added security reproduction tasks for AI run/item object ownership and assessment authorization.
4. Added assessment snapshot/version pinning, participant eligibility, attempt state transitions, autosave concurrency and submit/expiry race requirements.
5. Removed universal destructive Arabic folding recommendations. Raw text is preserved; grading normalization is profile-specific, versioned and tested.
6. Added current-product capability inventory so existing adaptive learning, B2C/B2B, family, academic mastery, gamification, Math/Physics, question types, mobile and API capabilities are evaluated before replacement or removal.
7. Added RTM completeness schema and bidirectional orphan checks.
8. Added screen-specification template and screen coverage register; prose-only UI policy is not sufficient for visual implementation.
9. Split oversized CBT/session/proctor/offline tasks. Redis/BullMQ is now an ADR decision, not a mandatory assumption.
10. Reworked master planning into an orchestrator and added focused prompts for security reproduction, current-product preservation, single-screen design and independent gap review.
11. Regenerated the manifest from final files. v2.1 manifest includes every documentation file except itself, with exact byte count and SHA-256.

## 4. Known limitations remain

- This pack-hardening step did not run a fresh complete EduMotion build/test suite.
- It did not complete the full source audit of Moodle, Chamilo, Open edX, ILIAS, Canvas, CBT and AI reference repositories.
- VF-08–VF-11 are reported concerns that still require current-HEAD inspection and reproduction.
- Candidate current-product capabilities remain `UNKNOWN` until verified against source, tests and owner intent.
- Screen coverage entries are templates/examples; actual route inventory and owner-approved visual references still need to be created.

## 5. v2.1 readiness position

Planning/audit work may proceed. Runtime feature implementation remains **NO-GO** until the owner-approved gates in `README_FIRST.md` are satisfied or a documented risk/exception is approved.
