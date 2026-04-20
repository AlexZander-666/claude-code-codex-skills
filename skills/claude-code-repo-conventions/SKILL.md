---
name: claude-code-repo-conventions
description: Preserve the repository-level conventions of the claude-code project. Use when deciding where code belongs, which commands to run, how to follow commit and testing rules, or how to respect contributor constraints documented in AGENTS.md and CLAUDE.md.
---

# Claude Code Repo Conventions

Use this skill when a Claude Code task needs repository-level guidance instead of a subsystem-specific rule set.

## Read First

- `AGENTS.md`
- `CLAUDE.md`
- `package.json`

## Repository Shape

- `src/` contains the Bun CLI runtime and app code.
- `packages/` contains internal workspaces and supporting packages.
- `tests/integration/` holds cross-module flows.
- `tests/mocks/` holds shared fixtures.
- `docs/` holds long-form documentation.
- `dist/` is generated output and should not be hand-edited.

## Command Baseline

Use the repository's existing commands first:

- `bun install`
- `bun run dev`
- `bun run build`
- `bun test`
- `bun run typecheck`
- `bun run lint`
- `bun run format`

## Coding Rules

- Treat Bun as the runtime baseline.
- Follow repository formatting and linting conventions instead of introducing a second style system.
- Preserve `src/*` path alias usage where the repository already relies on it.
- Keep strict TypeScript expectations intact.

## Contributor Guardrails

- Do not commit secrets.
- Keep feature-gated behavior behind `FEATURE_*` or the repository's established gating path.
- Do not hand-edit generated build output.
- Follow Conventional Commit style for commit messages.

## Architecture Guardrails

- Keep Ink-related framework work in `packages/@ant/ink/` when that is where the repository already locates it.
- Respect feature-flag and provider registration patterns instead of bypassing them locally.
- Preserve the repository's separation between command definitions, tool system, context building, and runtime flow.

## Verification

After a change, choose verification commands that match the touched surface, but keep `bun run typecheck` as a default expectation for meaningful code changes.
