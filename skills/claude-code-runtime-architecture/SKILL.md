---
name: claude-code-runtime-architecture
description: Preserve the runtime architecture of the claude-code repository. Use when working on entrypoints, CLI bootstrap, QueryEngine, query(), REPL flow, provider integration, or when a claude-code change needs to fit the repository's existing execution layers.
---

# Claude Code Runtime Architecture

Use this skill when a change touches how Claude Code starts, routes execution, or runs its main agent loop.

## Read First

- `src/entrypoints/cli.tsx`
- `src/main.tsx`
- `src/QueryEngine.ts`
- `src/query.ts`
- `src/services/api/claude.ts`
- `docs/introduction/architecture-overview.mdx`

## Preserve the Layering

Keep the repository's layering intact:

1. `src/entrypoints/cli.tsx`
   Handle fast-path startup routing and early exits.
2. `src/main.tsx`
   Define command wiring, CLI options, and top-level action setup.
3. `src/QueryEngine.ts`
   Own turn orchestration, bookkeeping, transcript/state coordination, and session-level flow.
4. `src/query.ts`
   Own the single-turn agent loop: request, stream, tool execution, follow-up.
5. `src/services/api/claude.ts`
   Own provider-specific API construction and stream adaptation.

Do not smear responsibilities across these layers just because it is expedient.

## Entry Point Rules

- Keep `src/entrypoints/cli.tsx` optimized for fast-path checks such as version and special runtime modes.
- Add new startup branches only when they are genuinely early-routing concerns.
- Do not move full CLI business logic into the entrypoint when it belongs in `main.tsx` or below.

## Query Loop Rules

- Treat `query()` as the main turn loop, not a dumping ground for unrelated UI concerns.
- Keep tool execution, follow-up logic, and streaming state transitions inside the core loop boundary.
- If a new behavior affects multiple turns or session bookkeeping, prefer `QueryEngine` instead of pushing it into `query()`.

## Provider Rules

- Keep provider selection and request adaptation near `src/services/api/claude.ts` and provider utilities.
- Preserve the existing provider precedence model instead of inventing a parallel selection path.

## Change Heuristic

Before editing, decide which layer the change belongs to. If a change spans layers, keep each piece in the narrowest responsible file.

## Verification

After architectural changes, verify at least:

- CLI startup path still resolves expected commands
- main loop still reaches `QueryEngine` and `query()` cleanly
- provider-specific logic remains isolated from UI and tool registration
