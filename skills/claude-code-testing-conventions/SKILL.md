---
name: claude-code-testing-conventions
description: Preserve the testing and type-safety conventions used by the claude-code repository. Use when adding tests, updating existing tests, deciding where tests live, choosing mocks, or validating that a claude-code change still satisfies strict typecheck requirements.
---

# Claude Code Testing Conventions

Use this skill when changing tests or making a code change that should carry repository-style verification.

## Read First

- `AGENTS.md`
- `CLAUDE.md`
- `package.json`
- `tests/integration/tool-chain.test.ts`

## Test Placement Rules

- Put pure logic unit tests close to the code in `src/**/__tests__/`.
- Put cross-module or end-to-end flows in `tests/integration/`.
- Keep shared fixtures and mocks in `tests/mocks/`.
- Name unit tests `<module>.test.ts`.

## Framework Rules

- Use `bun:test`.
- Keep `describe()` and `test()` titles in English.
- Use built-in mocks where possible.

## Mocking Rules

- Mock side-effect heavy dependency chains when necessary.
- Do not mock pure utility modules just to make a test easier.
- Keep import paths aligned with the repository's actual import style, including `.ts` and `src/*` alias usage where expected.

## Type Safety Rules

- `bun run typecheck` must pass with zero errors after changes.
- Avoid `as any` in production code.
- Prefer type guards, precise interfaces, or `as unknown as SpecificType` over unsafe coercion.

## Verification Baseline

Pick the smallest relevant verification set, then expand as needed:

- targeted `bun test <path>`
- broader `bun test`
- `bun run typecheck`
- build or lint when the change meaningfully touches those boundaries

## Change Heuristic

When a behavior changes, ask:

1. Does a co-located unit test cover the logic?
2. Does an integration test need to guard the wiring?
3. Does the change introduce a new type boundary that needs explicit coverage?
