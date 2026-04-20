# Claude Code Codex Skills Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a standalone Codex skill repository that captures the `claude-code` repository's engineering practices with minimal abstraction and push it to GitHub.

**Architecture:** Create a documentation-first repository with one folder per skill. Keep each skill narrowly mapped to an existing Claude Code subsystem so the trigger text stays precise and the guidance remains source-grounded. Add a small amount of repository-level documentation for design traceability and publishing.

**Tech Stack:** Markdown, YAML, Git, GitHub CLI

---

### Task 1: Create the repository skeleton

**Files:**
- Create: `README.md`
- Create: `LICENSE`
- Create: `.gitignore`
- Create: `docs/specs/2026-04-20-claude-code-codex-skills-design.md`
- Create: `docs/plans/2026-04-20-claude-code-codex-skills.md`

- [ ] Create the root documentation and metadata files.
- [ ] Record the source repository, intended skills, validation rules, and publishing target.

### Task 2: Create the skill index

**Files:**
- Create: `skills/claude-code-skill-index/SKILL.md`
- Create: `skills/claude-code-skill-index/agents/openai.yaml`

- [ ] Write the routing skill that tells Codex which Claude Code specific skill to use by subsystem.
- [ ] Keep the index skill short and navigation-focused.

### Task 3: Create architecture and tool-system skills

**Files:**
- Create: `skills/claude-code-runtime-architecture/SKILL.md`
- Create: `skills/claude-code-runtime-architecture/agents/openai.yaml`
- Create: `skills/claude-code-tool-system/SKILL.md`
- Create: `skills/claude-code-tool-system/agents/openai.yaml`

- [ ] Capture the runtime layering from CLI entrypoint to API provider.
- [ ] Capture the tool contract, tool registry, filtering, and assembly rules.

### Task 4: Create context, flags, and testing skills

**Files:**
- Create: `skills/claude-code-context-building/SKILL.md`
- Create: `skills/claude-code-context-building/agents/openai.yaml`
- Create: `skills/claude-code-feature-flags/SKILL.md`
- Create: `skills/claude-code-feature-flags/agents/openai.yaml`
- Create: `skills/claude-code-testing-conventions/SKILL.md`
- Create: `skills/claude-code-testing-conventions/agents/openai.yaml`

- [ ] Capture CLAUDE.md and git-based context rules.
- [ ] Capture `bun:bundle` feature gate rules and DCE-safe patterns.
- [ ] Capture test placement, mocking boundaries, and strict typecheck expectations.

### Task 5: Create agent/tasking and repo-convention skills

**Files:**
- Create: `skills/claude-code-agent-and-tasking/SKILL.md`
- Create: `skills/claude-code-agent-and-tasking/agents/openai.yaml`
- Create: `skills/claude-code-repo-conventions/SKILL.md`
- Create: `skills/claude-code-repo-conventions/agents/openai.yaml`

- [ ] Capture subagent, task, worktree, and plan/task flow conventions.
- [ ] Capture repo layout, scripts, commit style, and contributor rules.

### Task 6: Validate and publish

**Files:**
- Modify: repository git metadata only

- [ ] Verify each skill directory contains `SKILL.md` and `agents/openai.yaml`.
- [ ] Initialize git, create the GitHub repository, commit, and push `main`.
