---
name: claude-code-feature-flags
description: Preserve the claude-code repository's Bun feature-flag system. Use when adding or changing `feature()` gates, build-time conditional imports, default feature sets, or any code that depends on `bun:bundle` dead code elimination behavior.
---

# Claude Code Feature Flags

Use this skill when changing how Claude Code gates functionality behind Bun build-time features.

## Read First

- `CLAUDE.md`
- `docs/internals/feature-flags.mdx`
- `scripts/defines.ts`
- `build.ts`
- `scripts/dev.ts`
- `src/tools.ts`

## Non-Negotiable Rules

- Import `feature` from `bun:bundle`.
- Keep the repository's standard pattern: `feature('FLAG')` directly in an `if` condition or ternary condition.
- Do not replace `feature()` with a custom helper.
- Do not hide feature checks behind abstractions that break Bun's dead code elimination.

## Usage Pattern

Prefer patterns like:

- `if (feature('FLAG')) { ... }`
- `const X = feature('FLAG') ? require('...').X : null`

Avoid patterns that turn the gate into a less direct expression or a reusable wrapper.

## Registration Rules

- Add new defines in the same places the repository already uses for build/dev defaults.
- Keep dev-mode and build-mode defaults explicit instead of assuming they stay aligned automatically.
- If a feature affects a documented user-facing capability, update the relevant docs.

## Architectural Rule

Use feature gates for real optional capability boundaries. Do not use them as a substitute for ordinary runtime branching when the code should always ship.

## Editing Heuristic

When adding a feature:

1. Decide whether it is truly build-time gated.
2. Register it with the repository's existing define/default machinery.
3. Gate imports and registration points in the DCE-friendly style already used by the codebase.

## Verification

After edits, verify:

- the gate still uses `bun:bundle`
- the code path compiles in the expected style
- dev/build defaults still match the intended availability
