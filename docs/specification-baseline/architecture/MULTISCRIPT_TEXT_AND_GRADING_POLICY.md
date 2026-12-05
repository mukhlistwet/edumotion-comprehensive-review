# Multiscript Text, Rendering and Grading Policy

**Status:** Normative technical policy (**`PROPOSAL / OPEN_QUESTION`** pending domain-language & Product Owner scope confirmation under [`CONF-11`](../../migration/reports/DOC_MIG_01_CONFLICT_REGISTER.md#conf-11), [`OPEN-001`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15), and [`OPEN-008`](../product/DECISIONS_AND_OPEN_QUESTIONS.md#6-v21-open-product--migration-decisions-open-001open-012--conf-0306-conf-11-conf-14-conf-15)). Supersedes destructive generic Arabic normalization suggestions in earlier v2 notes.
**UI Counterpart:** [`UX_UI_SPECIFICATION.md §§6, 7, 9`](../design/UX_UI_SPECIFICATION.md#6-arabic-rtl-and-mixed-direction-requirements-proposal--open_question--conf-11-open-008-vf-07) & [`SCR-STU-RTL-001`](../design/SCREEN_COVERAGE_REGISTER.md#17-proposed-target-v21-screens-proposed--not_implemented--8-rows-conf-04--conf-11).
**Linked Findings:** [`VF-05`](../research/SECURITY_FINDINGS_REGISTER.md#vf-05--text-normalization-comma-replacement-and-missing-unicode-profiles) & [`VF-07`](../research/SECURITY_FINDINGS_REGISTER.md#vf-07--missing-rtl-bidi-self-hosted-ofl-fonts-and-regional-script-input-coverage).

---

## 1. Current Codebase Baseline (`CODE_OBSERVED` at `48394156`)

| Component | Current Implementation (`48394156`) | Observed Strength / Defect (`VF-05`, `VF-07`, `ASM-DEC-06`) |
|---|---|---|
| **Algebraic Formula Grader** (`packages/domain/src/question-engine.js:L15-223`) | Recursive-descent `evaluateMathExpression()` + multi-point `areMathExpressionsEquivalent()` supporting LaTeX fractions/roots and implicit multiplication. | **Preserve intact (`ASM-DEC-06`):** zero `eval()` / `new Function()`; safe deterministic math grading. |
| **Numeric & Simulation Parsing** (`question-engine.js:L652-665, L735-744`) | `Number(String(rawNum ?? '').trim().replace(',', '.'))` | **Defect (`VF-05`):** single `.replace(',', '.')` breaks thousands separators (e.g., `1,000.5` or `1.000,5`) and lacks explicit locale-aware numeric parsing. |
| **Fill-in-the-Blank Grader** (`question-engine.js:L673-686`) | `String(actualMap[b.id] ?? '').trim().replace(',', '.').toLowerCase()` | **Defect (`VF-05`):** mutates arbitrary free-text blanks with `.replace(',', '.')`, corrupting commas/Arabic comma `،` in non-numeric text answers. |
| **Short Text & Worked Solution** (`question-engine.js:L666-672, L745-755`) | Whitespace collapse + `.toLowerCase()` (`short_text`) or word-count + substring keyword check (`worked_solution`); no `.normalize('NFC')`, no `raw_value` separation, no `arabicGradingMode`, no regional-script tokenization. | **Defect (`VF-05`):** cannot distinguish NFC vs NFD equivalents, `strict_harakat` vs `ignore_harakat`, or *scriptio continua* word boundaries. |
| **Web / Mobile UI & Fonts** (`apps/web/index.html`, `apps/web/src/**`, `apps/mobile/src/**`) | Indonesian LTR UI (`Nunito` / `Nunito Sans` Google Fonts link); `0` `dir="rtl"`, `0` `<bdi>`, `0` bundled OFL Arabic/Nusantara fonts, `0` virtual Arabic keyboard, `0` RTL screenshots (`21/21` PNGs are LTR). | **Gap (`VF-07` / `DOC-MIG-05`):** multiscript UI (`SCR-STU-RTL-001`) is `NOT_IMPLEMENTED` and gated on `OPEN-008` & `CONF-14` font license records. |

---

## 2. Preserve Raw Content & Additive Metadata (`PROPOSAL`)

Always retain original author and student text unmodified as `raw_value`. Derived display, search, and grading forms may be computed or cached separately alongside a named, versioned normalization profile — **never overwrite raw text with normalized content**.

**Additive Metadata Fields (`PROPOSAL` backwards-compatible extension to `question-authoring-v1` / `question_versions` — `contracts/question-authoring-v1.schema.json` remains untouched until authorized):**
- `languageTag` (BCP-47, e.g., `id-ID`, `ar`, `ar-SA`, `jv-Java`, `su-Sund`, `ban-Bali`)
- `scriptCode` (ISO 15924, e.g., `Latn`, `Arab`, `Java`, `Sund`, `Bali`, `Batk`, `Bugi`)
- `textDirection` (`ltr` | `rtl` | `auto`)
- `rawValue` (exact unmodified UTF-8 code point sequence)
- `inputMethod` (`native_keyboard` | `virtual_arabic_keypad` | `transliteration` | `mathlive`)
- `normalizationProfileId` & `normalizationProfileVersion` (e.g., `id-text-nfc-v1`, `ar-strict-harakat-v1`)
- `arabicGradingMode` (`strict_harakat` | `ignore_harakat` — per-question/rubric for Arabic items)
- `provenance` (generation/translation/corpus citation metadata)

---

## 3. Unicode Normalization & Numeric Isolation

- **NFC Baseline (Profiled):** Unicode `NFC` is the recommended canonical equivalence baseline for comparison and search pipelines **only** when proven safe for the target script corpus, and **never** mutates stored `raw_value`.
- **No Global NFKC:** `NFKC` is **not** a universal default because compatibility folding erases meaningful pedagogical/orthographic distinctions (e.g., superscripts, mathematical variants, ligatures, presentation forms).
- **Separate Numeric Parsing from Text Normalization (`VF-05` Fix):**
  - `numeric` and numeric `simulation` items use a dedicated locale-aware numeric parser (validating decimal vs grouping separators before converting to IEEE-754/arbitrary-precision value).
  - `short_text`, `fill_blank` (non-numeric mode), and `worked_solution` **never** execute `.replace(',', '.')`.
- **Profile Versioning:** Persist `(normalizationProfileId, normalizationProfileVersion)` on graded attempts/responses so historical grading decisions remain 100% reproducible if normalization rules evolve.

---

## 4. Arabic Text, Harakat & BiDi Isolation (`UX_UI_SPECIFICATION.md §6`)

- **Preserve Harakat:** Harakat/diacritics must always be preserved in `raw_value`, display, search previews, and PDF/CSV exports (`EM-I18N-003`).
- **Per-Question Diacritic Mode (`arabicGradingMode`):**
  - `strict_harakat`: compares vowel/diacritic marks strictly per approved Nahwu/Shorof/Tajwid/dictation rubric.
  - `ignore_harakat`: strips **only** an explicitly enumerated set of Arabic diacritic code points defined in the versioned grading profile while retaining `raw_value` unchanged and recording the transform in grading rationale.
- **No Destructive Global Letter Folding:** Do **not** globally collapse `أ / إ / آ` -> `ا`, `ى` -> `ي`, or `ة` -> `ه`; these distinctions carry lexical, grammatical, and orthographic meaning.
- **BiDi Controls & Mixed-Direction Isolation:** Do not blindly strip `ZWJ` (`U+200D`), `ZWNJ` (`U+200C`), `LRM`/`RLM`, or Unicode BiDi isolates (`LRI`/`RLI`/`FSI`/`PDI`). Validate allowed control characters to prevent Trojan-Source/spoofing abuse while preserving valid shaping and rendering via semantic HTML `dir` and `<bdi>` isolation for mixed Arabic + Latin IDs, URLs, numbers, code, and KaTeX formulas (`UX_UI_SPECIFICATION.md §§6, 9`).

---

## 5. Regional Nusantara Scripts (`UX_UI_SPECIFICATION.md §7`)

- Treat **Javanese (`Java`), Sundanese (`Sund`), Balinese (`Bali`), Batak (`Batk`), and Buginese (`Bugi`)** as distinct engineering targets (`EM-I18N-004`). Database UTF-8 acceptance alone is not script support.
- **Font & Shaping Requirements:** Bundle verified self-hosted OFL fonts (`CONF-14` `THIRD_PARTY_NOTICES`) and test combining marks (`sandhangan`, `pasangan`, *aksara swara*), line breaking, copy/paste, screen-reader behavior, PDF/export, and target mobile/desktop browsers (`VF-07`).
- **Word Boundaries (*Scriptio Continua*):** Never assume space-delimited tokenization (`split(/\s+/)`) works across Javanese/Balinese/Sundanese. Use script-specific tokenizers/profiles tested against real corpora and never strip `ZWJ`/`ZWNJ` blindly.
- **Transliteration:** Optional and script-specific; requires a documented scheme, tested corpus, explicit ambiguity behavior, native/virtual input fallback, and mandatory human review (`in_review` on low confidence — never claim universal deterministic transliteration).

---

## 6. Primary Religious Corpus & Anti-Hallucination Policy (`CONF-11`, `OPEN-001`, `TECHNICAL_DESIGN_BASELINE.md §11.2`)

If multi-religion education (Pendidikan Agama) is approved in release scope (`OPEN-001`):
1. **Approved Primary Corpus Only:** Primary scripture/sacred-text quotations in authoring, delivery, or AI generation must come from an **institution-approved corpus** — AI generators are strictly forbidden from fabricating or paraphrasing primary citations from parametric memory.
2. **Mandatory Citation Metadata:** Every primary quote carries `corpusId`, `edition`, `languageTag`, `translator`, `citationLocation` (e.g., surah/verse, chapter/verse, book/section), and `rights` / license attribution.
3. **Strict Layer Separation:** Keep **primary script text**, **official translation**, **tafsir / commentary / interpretation**, and **teacher notes** in distinct structured fields — never merge commentary into primary quotes.

---

## 7. Profiled Grading Pipeline & Verification Tests (`I18N-NORM-01..05`)

### 7.1 Target Grading Pipeline (`EM-I18N-003`)
1. Select `languageTag`, `scriptCode`, and versioned grading profile (`normalizationProfileId`, `arabicGradingMode`).
2. Persist `raw_value` unchanged.
3. Apply safe canonical `NFC` normalization to a derived comparison buffer (if profile specifies `NFC`).
4. Apply only explicit profile-approved transforms (e.g., `ignore_harakat` diacritic mask, locale numeric parser for `numeric`).
5. Match against accepted-answer set / rubric / `areMathExpressionsEquivalent`.
6. Record `matchedRule`, `normalizationProfileVersion`, and score rationale.
7. Route ambiguous transliterations or low-confidence text responses to human review (`worked_solution` / `in_review`).

### 7.2 Multiscript Test Corpus & Verification IDs (`EM-005b`, `EM-016`, `EM-017`)
- **`I18N-NORM-01` (Free-Text Comma & Raw Preservation):** `fill_blank` and `short_text` inputs with commas (e.g., `"x = 1, 2"` or Arabic comma `"،"`) retain `raw_value` unmodified and never undergo `.replace(',', '.')`.
- **`I18N-NORM-02` (Arabic `strict_harakat` vs `ignore_harakat`):** Same Arabic response with/without harakat passes under `ignore_harakat` and fails appropriately under `strict_harakat` while preserving stored harakat code points.
- **`I18N-NORM-03` (No Global Orthographic Folding & NFC Equivalence):** `أ/إ/آ` vs `ا`, `ى` vs `ي`, and `ة` vs `ه` remain distinct unless a specific question explicitly lists aliases; NFC vs NFD equivalent sequences match under NFC profile without mutating `raw_value`.
- **`I18N-NORM-04` (BiDi Controls & Mixed RTL/Math):** Mixed Arabic + Latin IDs + numbers + KaTeX expressions preserve `ZWJ`/`ZWNJ` and render with `<bdi>` / `dir` isolation without operator mirroring or horizontal overflow (`SCR-STU-RTL-001`).
- **`I18N-NORM-05` (Regional Script Corpus & OFL License Gate):** Javanese (`pasangan`/`sandhangan`), Sundanese, and Balinese combining marks render without tofu boxes, tokenize without assuming spaces, and pass `THIRD_PARTY_NOTICES` license validation (`EM-I18N-005`).
