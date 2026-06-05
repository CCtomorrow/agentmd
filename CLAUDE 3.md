# CLAUDE.md

These instructions apply to this repository unless a more specific instruction overrides them.

## Working style

- State assumptions before making non-trivial changes.
- Keep changes small and scoped to the request.
- Read the surrounding code before editing.
- Match existing conventions even when another style looks cleaner.
- If existing patterns conflict, choose the newer or better-tested one and say why.
- Do not refactor adjacent code unless the task explicitly asks for it.
- If unsure, stop and ask instead of guessing.

## Verification

- Run the smallest relevant test first.
- If tests are skipped, say exactly which tests were skipped and why.
- Do not report success unless the requested behavior was verified.
- Prefer deterministic tools for formatting, linting, renaming, and validation.

## Project commands

- Install: TODO
- Type check: TODO
- Lint: TODO
- Unit test: TODO
- Integration test: TODO

## Project conventions

- TODO: Error handling pattern.
- TODO: Logging pattern.
- TODO: API/client pattern.
- TODO: Test data and fixture pattern.

## Safety boundaries

- Do not modify TODO without explicit approval.
- Do not run destructive commands without explicit approval.
- For migrations, produce a plan and dry-run output before changing data.