---
name: claude-code-context-building
description: Preserve how the claude-code repository builds model context. Use when changing system context, user context, CLAUDE.md discovery, git snapshotting, memory file injection, or cache invalidation for prompt context.
---

# Claude Code Context Building

Use this skill when changing what contextual information Claude Code prepends to a conversation.

## Read First

- `src/context.ts`
- `src/utils/claudemd.ts`
- `CLAUDE.md`

## Preserve the Split

Keep the current split between:

- system context: environment-level facts such as git snapshot and cache-breaker injection
- user context: CLAUDE.md content, memory files, and current date

Do not collapse these into one generic builder unless the repository itself changes direction.

## Context Rules

- Treat git status as a snapshot at conversation start, not a live-updating feed.
- Keep git status bounded. The current code truncates long output and tells the model how to fetch more if needed.
- Skip expensive or irrelevant context in the same cases the repository already skips it, such as tests, remote contexts, or disabled git instructions.

## CLAUDE.md Rules

- Preserve the `--bare` behavior: skip implicit discovery, but still honor explicitly added directories.
- Respect `CLAUDE_CODE_DISABLE_CLAUDE_MDS`.
- Cache discovered CLAUDE.md content through the existing state helpers to avoid cycles and repeated filesystem work.

## Caching Rules

- Keep `getSystemContext` and `getUserContext` memoized.
- Clear caches when system prompt injection changes.
- Avoid adding non-deterministic data that would destroy cache value unless the repository already has an escape hatch for it.

## Editing Heuristic

If a proposed change alters what the model sees at turn start, ask:

1. Is it system context or user context?
2. Is it cheap enough to compute at startup?
3. Does it belong in the default path, or should it be gated or bounded?

## Verification

After edits, verify:

- CLAUDE.md discovery still behaves correctly in bare and non-bare modes
- git snapshot text still remains bounded
- context cache invalidation still works when injection changes
