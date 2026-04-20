---
name: claude-code-skill-index
description: Route work in the claude-code repository to the correct Claude Code specific skill. Use when the task is about claude-code in general, when the correct subsystem is unclear, or when Codex needs a source-grounded overview before choosing a more specific claude-code skill.
---

# Claude Code Skill Index

Use this skill to route Claude Code work before loading a more specific skill.

## Start Here

Treat `claude-code` as a Bun-first, tool-first, agentic CLI codebase. Do not generalize it into a generic Node CLI unless the user explicitly asks for abstraction.

## Choose the Right Skill

- Use `claude-code-runtime-architecture` for entrypoints, bootstrap, `QueryEngine`, `query()`, REPL flow, or provider layering.
- Use `claude-code-tool-system` for tool definitions, tool registration, lazy loading, deny-rule filtering, MCP tool merging, or tool tests.
- Use `claude-code-context-building` for system prompt context, git snapshotting, CLAUDE.md loading, memory files, or bare/remote context behavior.
- Use `claude-code-feature-flags` for `bun:bundle`, `feature()`, build-time gating, dead-code elimination friendly imports, or feature registration.
- Use `claude-code-testing-conventions` for `bun:test`, test placement, mock boundaries, or strict typecheck expectations.
- Use `claude-code-agent-and-tasking` for subagents, task tools, worktree isolation, background agents, or plan/task execution.
- Use `claude-code-repo-conventions` for repository layout, package/workspace structure, scripts, commit style, and contributor guardrails.

## Source Files

Read these files first when you need broad orientation:

- `CLAUDE.md`
- `AGENTS.md`
- `package.json`
- `docs/introduction/architecture-overview.mdx`

## Working Rule

If a task crosses multiple Claude Code subsystems, load this index skill first, then load only the smallest set of subsystem skills needed for the job.
