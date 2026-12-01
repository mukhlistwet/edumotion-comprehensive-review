# Multiscript Text, Rendering and Grading Policy

**Status:** normative proposal pending domain-language and owner review. This supersedes destructive generic Arabic normalization suggestions in earlier v2 notes.

## 1. Preserve raw content

Always retain original text as `raw_value`. Derived display/search/grading values may be stored separately with a named and versioned normalization profile. Never overwrite raw text with normalized content.

Suggested metadata: `language_tag`, `script_code`, `text_direction`, `input_method`, `normalization_profile_id/version`, and generation/translation provenance.

## 2. Unicode normalization

- NFC is a reasonable baseline for canonical equivalence in comparison/search pipelines, but test against supported scripts and never use it to rewrite raw data.
- NFKC is not a universal default; compatibility folding can erase distinctions.
- Keep punctuation handling, numeric parsing, whitespace policy and language-specific folding separate. Never use `.replace(',', '.')` on arbitrary text answers.
- Version normalization profiles so historical grading can be reproduced.

## 3. Arabic

- Preserve harakat in raw text and display.
- Diacritic sensitivity must be configurable per question/subject/rubric, not a global switch.
- `strict_harakat` compares marks according to an approved orthographic/grading rule.
- `ignore_harakat` may remove only explicitly defined diacritics for that grading profile; retain original response and record transformation.
- Do not globally collapse `أ/إ/آ` to `ا`, `ى` to `ي`, or `ة` to `ه`. They may encode meaningful orthographic distinctions.
- Do not indiscriminately delete ZWJ/ZWNJ, LRM/RLM, isolates or other BiDi controls. Validate allowed controls, mitigate spoofing/control abuse and preserve controls required for layout.
- Render using semantic direction (`dir`, `bdi`, isolated inline runs). Test Arabic mixed with Latin IDs, URLs, numbers, code and math.

## 4. Regional scripts

Treat Javanese, Sundanese, Balinese, Batak and Buginese as distinct support targets. Database Unicode acceptance is not script support. Verify fonts, shaping/combining marks, input, line breaks, search, sorting, copy/paste, screen reader behavior, PDF/export and target devices.

Transliteration is optional and script-specific. It requires a documented scheme, tested corpus, ambiguity behavior, native input fallback and human review for educational content. Do not promise universal deterministic transliteration. If confidence is low, retain source-script or explicitly labeled Latin form and route to review.

## 5. Grading pipeline

1. Select language/script and approved grading profile.
2. Preserve raw student response.
3. Apply safe canonical normalization (versioned).
4. Apply only approved profile-specific transforms.
5. Compare to accepted-answer set/rubric.
6. Record matched rule, profile version and score rationale.
7. Send ambiguous/high-impact cases to human review.

Numeric grading uses locale-aware parsing and numeric constraints, not string punctuation replacement. Worked solutions use domain-specific rubric/evaluator rather than blind full-string equality.

## 6. Test corpus

Include Arabic with/without harakat, Alif variants, Ta Marbuta/Ha distinction, punctuation, mixed RTL/LTR, ZWJ/ZWNJ, NFC/NFD, Javanese pasangan/sandhangan, Sundanese and Balinese combining marks, whitespace, line breaks, emoji, math and code. Tests must prove raw value is unchanged and derived behavior matches the approved profile.
