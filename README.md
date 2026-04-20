# claude-code-codex-skills

Codex skills extracted almost one-to-one from the engineering conventions and architecture of the `claude-code` repository at `D:\BaiduNetdiskDownload\ClaudeCode\claude-code`.

The goal of this repository is not to generalize Claude Code into generic "best practices". It captures how that codebase is actually organized and how changes are expected to be made.

## Skills

- `claude-code-skill-index`: route Claude Code tasks to the right skill
- `claude-code-runtime-architecture`: entrypoints, orchestration, query loop, providers
- `claude-code-tool-system`: tool contracts, registry, assembly, filtering
- `claude-code-context-building`: system and user context assembly rules
- `claude-code-feature-flags`: Bun `feature()` usage and build-time gating
- `claude-code-testing-conventions`: `bun:test`, mocks, typecheck, test placement
- `claude-code-agent-and-tasking`: subagents, tasks, worktrees, plan/task flow
- `claude-code-repo-conventions`: repo layout, commands, contributor constraints

## Source Basis

The extracted guidance is grounded in these repository artifacts:

- `CLAUDE.md`
- `AGENTS.md`
- `package.json`
- `src/tools.ts`
- `src/Tool.ts`
- `src/context.ts`
- `docs/introduction/architecture-overview.mdx`
- `docs/internals/feature-flags.mdx`
- `docs/agent/sub-agents.mdx`
- `docs/tools/task-management.mdx`
- `tests/integration/tool-chain.test.ts`

## Layout

```text
skills/
  <skill-name>/
    SKILL.md
    agents/openai.yaml
docs/
  specs/
  plans/
```

## Usage

Install or copy individual skill folders into your Codex skills directory, or consume this repository as a source-of-truth library for Claude Code oriented work.

## Scope

This repository intentionally preserves Claude Code specific assumptions:

- Bun runtime instead of Node-first assumptions
- `bun:bundle` feature gating
- `bun:test`
- strict TypeScript expectations
- tool-first agent loop architecture
- CLAUDE.md driven context injection

## License

MIT
