# Claude Code Codex Skills Design

**Goal:** Extract the `claude-code` repository's engineering conventions into a dedicated multi-skill repository that Codex can reuse with minimal abstraction.

## Scope

This extraction stays close to the original repository instead of rewriting it into generic guidance. The output should preserve repository-specific assumptions, terminology, boundaries, and constraints.

## Source Repository

- Local path: `D:\BaiduNetdiskDownload\ClaudeCode\claude-code`
- Primary source files:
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
  - `docs/tools/search-and-navigation.mdx`
  - `tests/integration/tool-chain.test.ts`

## Repository Design

New repository name: `claude-code-codex-skills`

Top-level layout:

```text
claude-code-codex-skills/
  skills/
    claude-code-skill-index/
    claude-code-runtime-architecture/
    claude-code-tool-system/
    claude-code-context-building/
    claude-code-feature-flags/
    claude-code-testing-conventions/
    claude-code-agent-and-tasking/
    claude-code-repo-conventions/
  docs/
    specs/
    plans/
```

Each skill folder includes:

- `SKILL.md`
- `agents/openai.yaml`

No extra changelog or README files are added inside skill folders.

## Skill Inventory

### 1. `claude-code-skill-index`

Purpose: route Claude Code related tasks to the correct skill.

Use when:

- the task concerns the `claude-code` repository in general
- the correct specialized Claude Code skill is not obvious
- the user asks for Claude Code architecture or engineering guidance without naming a subsystem

### 2. `claude-code-runtime-architecture`

Purpose: preserve the repository's entrypoint and runtime layering.

Source focus:

- `src/entrypoints/cli.tsx`
- `src/main.tsx`
- `src/QueryEngine.ts`
- `src/query.ts`
- `src/services/api/claude.ts`
- `docs/introduction/architecture-overview.mdx`

### 3. `claude-code-tool-system`

Purpose: preserve how tools are defined, registered, filtered, and exposed.

Source focus:

- `src/Tool.ts`
- `src/tools.ts`
- `tests/integration/tool-chain.test.ts`
- `docs/tools/search-and-navigation.mdx`

### 4. `claude-code-context-building`

Purpose: preserve system/user context assembly and CLAUDE.md injection rules.

Source focus:

- `src/context.ts`
- `src/utils/claudemd.ts`
- `CLAUDE.md`

### 5. `claude-code-feature-flags`

Purpose: preserve Bun feature-gating and dead-code-elimination friendly patterns.

Source focus:

- `docs/internals/feature-flags.mdx`
- `CLAUDE.md`
- `scripts/defines.ts`
- `build.ts`
- `scripts/dev.ts`
- `src/tools.ts`

### 6. `claude-code-testing-conventions`

Purpose: preserve repository-specific testing and type-safety practices.

Source focus:

- `CLAUDE.md`
- `AGENTS.md`
- `package.json`
- `tests/integration/tool-chain.test.ts`

### 7. `claude-code-agent-and-tasking`

Purpose: preserve the built-in agent model, task system, worktree isolation, and plan/task execution behavior.

Source focus:

- `docs/agent/sub-agents.mdx`
- `docs/tools/task-management.mdx`
- `docs/agent/worktree-isolation.mdx`

### 8. `claude-code-repo-conventions`

Purpose: preserve repository layout, commands, contributor rules, and architectural guardrails.

Source focus:

- `AGENTS.md`
- `CLAUDE.md`
- `package.json`

## Writing Rules

Each skill should:

- describe what it does and when it should trigger in frontmatter
- preserve Claude Code terminology
- tell Codex which source files to read first
- emphasize non-obvious constraints from the repository
- avoid generic engineering advice unless the repository itself enforces it

Each skill should not:

- claim to be a universal best-practices guide
- duplicate the same long background text across multiple skills
- invent new abstractions that are not present in the source repository

## Validation

Validation for the first version should cover:

- every skill folder contains `SKILL.md`
- every skill folder contains `agents/openai.yaml`
- each `SKILL.md` has valid frontmatter with `name` and `description`
- skill folder names match frontmatter `name`

## Publishing

Publishing target:

- owner: `AlexZander-666`
- visibility: `public`
- repository: `claude-code-codex-skills`

Primary path:

- initialize local git repository
- create remote with `gh repo create`
- push `main`

Fallback:

- if remote creation fails, leave local repository fully prepared and report the exact blocking error
