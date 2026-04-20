---
name: claude-code-tool-system
description: Preserve the tool system used by the claude-code repository. Use when defining a tool, changing tool registration, adjusting tool filtering, assembling the tool pool, or working on MCP tool integration and tool discovery behavior.
---

# Claude Code Tool System

Use this skill when a task changes what tools exist, how they are described, or how the model sees them.

## Read First

- `src/Tool.ts`
- `src/tools.ts`
- `tests/integration/tool-chain.test.ts`
- `docs/tools/search-and-navigation.mdx`

## Preserve the Core Shape

- Define tools through the `Tool` contract in `src/Tool.ts`.
- Prefer `buildTool()` so defaults stay centralized and behavior stays consistent.
- Keep `getAllBaseTools()` as the source of truth for built-in tool availability.
- Use `assembleToolPool()` when combining built-in and MCP tools.

## Registration Rules

- Add built-in tools in `src/tools.ts`, not through ad hoc side registries.
- Respect existing lazy `require()` patterns where they are used for dead code elimination, circular dependency control, or optional features.
- Keep tool names unique. Update or add tests if registration semantics change.

## Filtering Rules

- Filter deny rules before the model sees tools, not only at call time.
- Preserve built-in tools as a contiguous sorted prefix when assembling the prompt-facing tool list. This is done for prompt-cache stability.
- Keep MCP tool merging and deduplication inside the established assembly utilities.

## Tool Design Rules

- Keep input schema, permission checks, and result mapping on the tool itself.
- Use `searchHint`, `shouldDefer`, and related fields only when they match the existing discovery and prompt-budget model.
- Do not bypass `ToolPermissionContext` with custom side channels.

## When Adding a Tool

Work through this order:

1. Define or extend the tool contract behavior in the tool implementation.
2. Register it in `src/tools.ts`.
3. Confirm filtering and lazy-loading behavior still make sense.
4. Add or update tests that cover discovery and registration.

## Verification

At minimum, verify:

- tool name uniqueness still holds
- `findToolByName()` behavior still matches expectations
- the full/base tool list is still non-empty and structurally valid
