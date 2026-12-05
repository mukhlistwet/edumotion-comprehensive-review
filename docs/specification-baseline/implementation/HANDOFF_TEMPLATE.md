# Session Handoff

- Date/time and timezone:
- Task ID:
- Status: `COMPLETE` / `PARTIAL` / `BLOCKED`
- Branch:
- Pinned codebase baseline SHA: `48394156c20c6eee9fa0082a7247515541bf93ce`
- Starting commit SHA:
- Ending commit SHA:
- Commit hash/message:
- Push status and remote/branch:
- Merge status (`main` fast-forward / not applicable):
- Working tree status (`git status --short`, untracked `.zip` preserved `??`):

## Objective and outcome

## Owner gates & conflict status checked (`CONF-*`, `OPEN-*`)

| Gate / Conflict ID | Status at session end | Impact on task / next task |
|---|---|---|

## Acceptance criteria

| Criterion | Result | Evidence |
|---|---|---|

## Files/modules changed

## Commands, link/hygiene checks, and test results

| Command | Exit code | Result / notes |
|---|---:|---|

- Patch hygiene (`git diff --cached --check`):
- Portable links (`0` `file:///` URIs, `0` broken relative links/anchors):
- `MANIFEST.json` untouched check (`git diff HEAD -- docs/specification-baseline/MANIFEST.json`):

## Responsive / device & visual evidence

| Target / Viewport / Mode | Result | Evidence path / Caveat (`ASM-DEC-02` / `NOT_VISUALLY_VERIFIED`) |
|---|---|---|

## Security/data/migration notes

## Known issues and unresolved questions

## Next task recommendation

- Task ID:
- Why it is next:
- Dependencies:
- Required inputs/approvals:

## Copy-ready prompt for next session

```text
Read docs/specification-baseline/README_FIRST.md, docs/specification-baseline/implementation/EXECUTION_PROTOCOL.md, docs/specification-baseline/implementation/ROADMAP_AND_TASK_REGISTRY.md, docs/specification-baseline/implementation/IMPLEMENTATION_STATUS.md, and this HANDOFF.md.
Verify Git branch, status, HEAD SHA, and open Owner gates (CONF-*, OPEN-*) first; preserve all untracked/user changes and MANIFEST.json untouched.
Execute ONLY ONE bounded task: [TASK-ID]. If IMPLEMENTATION_STATUS.md is NOT_AUTHORIZED or any required Owner gate for [TASK-ID] is OPEN, STOP immediately and report BLOCKED (zero runtime edits, zero fabricated behavior).
First prepare/update its task plan, verify prerequisites and acceptance criteria, then execute only the approved scope following FE-first/service-facade portability and canonical domain invariants.
Run actual package.json verification commands (never invented scripts), inspect git diff --cached --check, verify 0 file:/// URIs and 0 broken relative links, commit explicitly staged files only, and push only to the intended branch without --force.
Update IMPLEMENTATION_STATUS.md, ROADMAP_AND_TASK_REGISTRY.md, task report, test evidence, and HANDOFF.md with one copy-ready prompt for the next single task. Do not start another task.
```
