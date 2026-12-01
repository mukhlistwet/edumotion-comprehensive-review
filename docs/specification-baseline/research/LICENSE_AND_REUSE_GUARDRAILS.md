# License and Code Reuse Guardrails

## 1. Default policy

Treat all external repositories as **reference-only** until legal and technical review approves a specific reuse. Public GitHub visibility does not mean public-domain, permissive, or unrestricted use.

## 2. Current repository-level license signals

| Repository | Current visible signal | Required follow-up |
|---|---|---|
| Moodle | GPL-3.0 | Check root LICENSE, per-file notices, bundled assets and dependencies. |
| Chamilo | GPL-3.0+ project statement / GPLv3 license files | Check exact release branch, file headers, dependencies and assets. |
| Open edX platform | AGPL-3.0 unless otherwise noted | Review file-level exceptions, services and dependencies. Network-use obligations require legal review. |
| ILIAS | GPL-3.0 | Check component and bundled dependency notices. |
| Canvas LMS | AGPL-3.0 | Review LICENSE, file exceptions, assets and dependencies. |
| CBT Online | Not established by this catalog | Inspect actual repository LICENSE and all notices before any reuse. |
| ExamSense | Not established by this catalog | Inspect actual LICENSE and all notices. |
| AI-soal | Not established by this catalog | Inspect actual LICENSE and all notices. |
| Ailyt/Quiz | Not established by this catalog | Inspect actual LICENSE and all notices. |

## 3. What must be checked before code reuse

1. Repository root license and exact revision.
2. File-level copyright/license headers and exceptions.
3. Third-party components, frontend packages, fonts, icons, sample data and media.
4. Whether a component is copied, modified, linked, generated, or merely reimplemented from observed behavior.
5. Distribution/deployment model and whether GPL/AGPL network obligations apply.
6. Required attribution, source-offer, notice preservation, trademark and patent terms.
7. Legal approval where code is to be integrated or redistributed.

This document is engineering guidance, not legal advice.

## 4. Prohibited agent behavior

- Do not copy code from GPL/AGPL repositories into EduMotion without explicit legal approval.
- Do not copy screenshots, branding, icons, fonts, illustrations or CSS without license/permission review.
- Do not remove copyright headers.
- Do not assume a repository is MIT/Apache because a blog, README badge or generated summary says so; inspect the actual LICENSE at the checked-out commit.
- Do not silently add packages with non-permissive or unknown licensing.

## 5. Safe default

Analyze functional behavior and architecture, write independent specifications, and implement clean-room equivalents using EduMotion's own code and approved dependencies. Maintain a `THIRD_PARTY_NOTICES` inventory for every shipped dependency and asset.
