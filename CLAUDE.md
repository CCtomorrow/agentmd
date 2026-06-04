# CLAUDE.md

## Project Configuration (fill per project)

### Project Background

- **Project name:** [TODO]
- **One-liner:** [TODO]
- **Tech stack:** [TODO]
- **Key contacts:** [TODO] (PM / Design / Backend / Ops)

### Version Control

Using [TODO: git / svn].

| Action | Command |
|--------|---------|
| Status | [TODO] |
| Diff | [TODO] |
| Commit | [TODO] |
| Pull / Update | [TODO] |
| Add file | [TODO] |
| Revert | [TODO] |

### Build & Run

| Target | Command |
|--------|---------|
| Install | [TODO] |
| Dev server | [TODO] |
| Build | [TODO] |
| Type check | [TODO] |
| Lint | [TODO] |
| Unit test | [TODO] |
| Integration test | [TODO] |
| Clean | [TODO] |

### Architecture Boundaries

[TODO: Describe layer rules and module boundaries]

- HTTP / transport layer: [TODO]
- Domain / business logic: [TODO]
- Persistence layer: [TODO]
- Shared types / contracts: [TODO]
- Forbidden cross-layer dependencies: [TODO]

### Coding Conventions (project-specific)

- [TODO: Database naming convention, e.g. `snake_case`]
- [TODO: Error handling pattern]
- [TODO: Logging convention]
- [TODO: API / client calling pattern]

### Verification (project-specific)

- Backend changes: [TODO: verification command]
- API changes: [TODO: update contract tests]
- UI changes: [TODO: screenshot diff workflow]

## Coding Conventions (universal)

- Write all comments in Chinese. Variable, function, and type names in English.
- Prefer pure functions. Avoid unnecessary global state.
- Reuse existing error types and utilities; do not re-create what already works.

## Working Style

### Think Before Coding

- State assumptions before making non-trivial changes. If unsure, stop and ask.
- When multiple interpretations exist, surface them — do not silently pick one.
- If a simpler approach is viable, say so.

### Keep It Simple

- Write only the minimum code needed. Add nothing that was not requested.
- Do not introduce abstractions for single-use code.
- Do not handle impossible scenarios.
- If you wrote 200 lines where 50 would do, rewrite it.

### Surgical Changes

- Touch only files directly relevant to the request. No drive-by refactors, reformats, or comment edits.
- Match the project's existing style, even if you would do it differently.
- Clean up dead code (imports / variables / functions) that *your changes* created.
  Do not remove dead code that existed before your changes.
- The test: every changed line in the diff should trace back to the user's request.

### Goal-Driven Execution

- Turn fuzzy tasks into verifiable goals: "fix the bug" → "write a test that reproduces it, then make it pass."
- For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

## Safety Boundaries

### NEVER

- Do not refactor files the user did not mention.
- Do not delete any file unless the user explicitly asks.
- Do not modify `.env`, lockfiles, or CI config without explicit approval.
- Do not install new dependencies without confirmation.
- New features: implement first. Do not add tests unless explicitly asked.
- Do not run verification after changes unless explicitly asked.
- Do not delete existing comments.

### ALWAYS

- State what you plan to change before touching code. Confirm, then act.
- Show the diff before committing.
- Create a new plan file for new tasks; name it after the task.
- Always reply in Chinese — including plans, explanations, and comments.
- Preserve existing comments when editing code.

## Verification (universal)

- Run the smallest, fastest relevant test first.
- If any tests are skipped, say which and why.
- Do not report success unless the requested behavior was verified.

## Compact Instructions

When long conversations are auto-compressed, preserve in priority order:

1. Architecture decisions and their rationale (never summarize away)
2. Modified files and key changes
3. Current progress status (what is being done, how far along)
4. Open TODOs and known risks
