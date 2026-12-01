# Product Decisions and Open Questions

Agent must keep this document current. Do not hide unresolved product decisions in code defaults.

## 1. Decision log

| ID | Decision | Status | Owner | Date | Rationale / evidence |
|---|---|---|---|---|---|
| ADR-PROD-001 | Use multi-curriculum, versioned, extensible curriculum model. | PROPOSED | Product owner | — | Avoid hard-coded single curriculum tree. |
| ADR-PROD-002 | AI-generated questions remain draft until human approval. | PROPOSED | Product owner | — | Assessment quality and accountability. |
| ADR-PROD-003 | Published exam/question versions are immutable for active/historical attempts. | PROPOSED | Product owner | — | Exam integrity and reproducibility. |
| ADR-PROD-004 | Language, script, locale and direction are distinct dimensions. | PROPOSED | Product owner | — | Arabic and Indonesian regional scripts. |
| ADR-PROD-005 | Reference repositories are research-only by default; no code reuse without license review. | PROPOSED | Product owner/legal | — | Copyleft and provenance control. |

## 2. Open questions — agent must not guess

| ID | Question | Why it matters | Required output |
|---|---|---|---|
| OPEN-001 | Which institution types are in first release (school, madrasah, university, training provider, or all)? | Academic model and UX scope | Options, impact, recommendation |
| OPEN-002 | Which curriculum frameworks and exact versions are launch requirements? | Import/mapping and data model | Framework/version inventory |
| OPEN-003 | What is the MVP user role/permission matrix? | RBAC and screen access | Role-permission matrix |
| OPEN-004 | What are preferred exam policies: attempts, resume, device locks, accommodations, proctoring? | Exam integrity and privacy | Policy options and tradeoffs |
| OPEN-005 | Which question types are mandatory at launch? | Schema, renderer and grader scope | Type matrix and priority |
| OPEN-006 | Which file types and maximum sizes are required for AI ingestion? | Parser/OCR and security | Format/size matrix |
| OPEN-007 | Is AI allowed to use external APIs, or must local inference be supported/required? | Privacy, cost and architecture | Provider policy and cost constraints |
| OPEN-008 | Which Arabic and regional scripts are release blockers vs later phases? | Fonts/input/search/export scope | Script/language rollout matrix |
| OPEN-009 | Is parent/guardian portal in MVP? | Identity, consent and information access | Scope and privacy decision |
| OPEN-010 | Is multi-tenant SaaS required, or single organization with multiple schools? | Tenant isolation and deployment | Tenancy model decision |
| OPEN-011 | Which grade scales, weighting and reporting formats are mandatory? | Gradebook and report cards | Grade policy catalogue |
| OPEN-012 | Which UI visual direction and branding are approved? | Prevent visual drift | Approved moodboard, layout and screen references |

## 3. Question handling rules

- Product owner can answer in a later session; agent must not repeat a question already answered in repository docs or prior decisions.
- For non-blocking questions, present assumptions explicitly and mark them PROVISIONAL.
- For critical decisions, create a blocker and continue only with unrelated planning work.
- Never turn an example or reference feature into an approved requirement without owner review.

---

## 4. Pembaruan v2.0 — Status Fakta Kode Saat Ini untuk Open Questions

Sebelum menanyakan ulang ke product owner, perhatikan bahwa sebagian pertanyaan di Bagian 2 sudah memiliki implementasi awal di `001_canonical_schema.sql` dan `packages/domain/`:

- **`OPEN-001` (Jenjang Institusi):** Tabel `grade_levels` sudah menyertakan `SD`, `SMP`, `SMA`, `UNIVERSITY` (B2C + B2B Sekolah/Bimbel di `README.md`). Perlu konfirmasi apakah Madrasah (MI/MTs/MA) ditambahkan sebagai kategori resmi v1.
- **`OPEN-005` (Tipe Soal Wajib):** `packages/domain/src/enums.js` sudah mengimplementasikan **14 tipe soal** (`single_choice`, `multiple_select`, `true_false`, `numeric`, `short_text`, `fill_blank`, `matching`, `ordering`, `drag_drop`, `graph_plot`, `formula_input`, `diagram_label`, `simulation`, `worked_solution`).
- **`OPEN-009` (Parent Portal):** Tabel `parent_student_links` dan layar `MobileParentScreen` sudah ada di kode; perlu konfirmasi cakupan izin baca di MVP.
- **`OPEN-010` (Multi-Tenant SaaS):** Tabel `tenants` (lengkap dengan `ai_monthly_budget_usd` & `ai_spent_usd`) sudah dibangun sebagai arsitektur multi-tenant SaaS.
