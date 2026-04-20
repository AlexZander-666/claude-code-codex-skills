---
name: claude-code-agent-and-tasking
description: Preserve the built-in agent and task execution model of the claude-code repository. Use when working on subagents, task tools, plan mode, worktree isolation, background agents, or the task and delegation flow documented by claude-code.
---

# Claude Code Agent And Tasking

Use this skill when a change affects how Claude Code delegates work, tracks tasks, or isolates concurrent execution.

## Read First

- `docs/agent/sub-agents.mdx`
- `docs/tools/task-management.mdx`
- `docs/agent/worktree-isolation.mdx`

## Preserve the Existing Model

Claude Code already has a specific agent/task model. Preserve it instead of replacing it with a generic orchestration design.

Key elements:

- named agents versus fork/general-purpose fallback
- foreground versus background agent lifecycles
- optional worktree isolation
- TodoWrite V1 versus Task* V2 dual-track task systems
- plan/task flow rather than ad hoc progress tracking

## Agent Rules

- Keep specialized agents specialized. Do not casually widen their permissions or tool sets.
- Preserve the distinction between exact inherited tool pools and independently assembled worker tool pools.
- Treat background execution, notifications, and worktree cleanup as part of the lifecycle, not optional add-ons.

## Task Rules

- Respect the repository's two task systems and their activation boundaries.
- Preserve dependency tracking semantics such as `blocks` and `blockedBy`.
- Keep task ownership and reassignment behavior explicit in team or teammate flows.

## Worktree Rules

- Use worktree isolation when a task needs an isolated git working copy.
- Preserve cleanup behavior that depends on whether the worktree changed.
- Do not treat worktree mode as a generic temp directory substitute.

## Editing Heuristic

When changing agent/task behavior, identify:

1. Which path is affected: named, forked, or general-purpose
2. Whether the task flow is V1 or V2
3. Whether permissions, lifecycle, and worktree behavior still line up after the change

## Verification

After edits, verify:

- agent launch path still matches the intended mode
- task ownership and dependency behavior still make sense
- worktree lifecycle does not leak or delete the wrong state
