# Prompt — Deep Reference Repository Audit

Audit the following approved repository set for EduMotion: Moodle, Chamilo, Open edX, ILIAS, Canvas, CBT Online, ExamSense, AI-soal and Ailyt/Quiz. Work only on research documentation; do not copy code or alter EduMotion runtime code.

For every repository, pin a commit SHA and inspect the actual license, relevant models/schemas, migrations, services, controllers/routes/APIs, frontend screens/components, tests and documentation. Focus on course authoring/delivery, learning path, assignment, attendance, gradebook, question bank, exam blueprint/attempt/timer/autosave/grading, AI ingestion/generation/validation, i18n/RTL and security.

Produce one report per repository. Every finding must include file path, symbol, line range or commit permalink, and test evidence where available. Label README-only findings as README claims, not verified behavior. Record build/test blockers and confidence. Give per-feature Adopt/Adapt/Reject/Defer/Unknown decisions and map them to EduMotion requirement IDs. Audit per-file and dependency licenses. Do not declare a permissive license without inspecting the actual LICENSE at the pinned SHA.

Finish with a weighted feature comparison and recommended references by capability. No production code changes. No unsupported claims.
