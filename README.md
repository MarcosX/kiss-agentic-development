# Keep it Short and Simple Agentic Development Framework

A library of skills that make AI agents more reliable without the complexity of multi-agent setups, custom commands, or role-specific orchestration. Keep it Short and Simple!

Drop them into any coding agent — OpenCode, Claude Code, Cursor — and the agent will leverage skills instead of guessing what "good" looks like. One agent, a library of skills. That's the idea.

## Table of Contents

- [How it works](#how-it-works)
- [When it doesn't](#when-it-doesnt)
- [Why use it?](#why-use-it)
- [Skills](#skills)
- [Installation](#installation)
  - [With `npx skills`](#with-npx-skills)
  - [Manual: clone the repo](#manual-clone-the-repo)
  - [OpenCode](#opencode)
  - [Claude Code](#claude-code)
  - [GitHub Copilot CLI](#github-copilot-cli)
  - [Cursor](#cursor)
- [Verification](#verification)
- [Updating](#updating)
- [Contributing](#contributing)
- [References](#references)

## How it works

This framework throws out the multi-agent playbook. No swarms, no role-specific agents, no custom commands to wire up. One agent, a library of skills. The agent figures out what needs to be done — the skill makes sure it follows best practices doing it. That's what Keep it Short and Simple means: fewer agents, fewer abstractions, fewer things to break.

**The secret sauce is a global instruction.** Every session starts with a simple rule: check for skills before you do anything. This instruction is loaded automatically — the agent doesn't need to discover or load it. It's always there, forcing every interaction through the skill framework. Skill adoption is enforced, not optional.

**When an agent is about to cut a corner — skip the failing test, guess at a root cause — the skill catches it.** Red flags and HARD-GATEs turn "I know it works" into "prove it." It sounds rigid, but it saves the time you'd waste on wrong fixes.

**Write a skill once and every session across every agent benefits.** The library pays for itself faster than you can maintain it.

## When it doesn't

**This approach assumes a generalist agent that picks up skills as needed.** If you've already tuned agents for specific roles — a frontend agent, a devops agent — the global skill-checking instruction can step on their toes. Skip it when your agent's instructions are already tight enough.

**It also assumes your agent can follow multi-step instructions reliably.** Some models treat process steps as suggestions and will blow past a HARD-GATE without reading it.

## Why use it?

Most skills provide list of guidelines that agents can rationalize around or misinterpret, especially on less capable models. **KISS skills provide a tight workflow**, with clear reasoning and a workflow the agent must follow.

Skills that drive a workflow open with a checklist whose items name the artifact that proves them, so a step is only ticked once the evidence exists. Where a flow already names its own proof, no list is needed.

Another commong issue is that most skill are written for humans, not agents — verbose prose, token-heavy tables, and diagrams that cost context without adding signal. **KISS skills follow an agent-first authoring pattern**: flat structure, clear reasoning over bare imperatives, no visual formatting that wastes tokens.

**Each skill is validated against behavioral test scenarios** (see `skills/<name>/evals/evals.json`) that verify the skill produces the intended agent behavior — not just that keywords are present.

Skills are evaluated through the `skill-creator` workflow — every skill carries evaluation scenarios in the repo that measure whether the skill produces the expected behavior, ensuring improvements are measurable, not anecdotal. In any agent, invoke the `skill-creator` skill and ask it to run the eval workflow for a skill.

The workflow spawns an agent run per eval prompt, grades each against the expectations, and aggregates results into a `benchmark.json` with pass-rate, timing, and token deltas. Baseline selection follows skill-creator: a new skill is compared against no skill, a revision against its own previous version — which answers whether a change helped. Output lands in `<skill>-workspace/iteration-N/` (gitignored). Skill frontmatter is validated with skill-creator's `scripts/quick_validate.py <skill>` after changes.

## Skills

Every session is gated by a [global using-skills instruction](instructions/using-skills.md) that forces the agent to find and invoke the right skill before doing anything else.

From there the workflow follows a natural rhythm: `brainstorming` to explore and design, `writing-plans` to turn the design into categorized tasks (coding vs non-coding), `executing-plans` to dispatch each task to an isolated subagent, `practicing-tdd` which each subagent follows to implement with tests first, and `reviewing-code` to catch issues before merge.

When something breaks, `debugging` makes sure the agent finds the root cause before proposing a fix.

```mermaid
flowchart TB
    B[brainstorming] --> C[writing-plans]
    C --> D[executing-plans]

    subgraph "Per-task loop: dispatch, implement, review"
        direction TB
        E[dispatch-agent N] --> F[practicing-tdd]
        F --> G[spec-review]
        G --> H[code-review]
        H -->|next task| E
    end

    D -.->|fan-out| E
    H -.->|fan-in| D
    D --> I[reviewing-code]
```

| Skill             | What it enforces                                                                                                           |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `brainstorming`   | Design before implementation — explore, question, get approval                                                             |
| `writing-plans`   | Executable plans with acceptance criteria per task                                                                         |
| `executing-plans` | Isolated subagent tasks with spec and code review gates                                                                    |
| `practicing-tdd`  | Test-first discipline — no code without a failing test                                                                     |
| `reviewing-code`  | Five-axis review (correctness, readability, architecture, security, performance) with structured severity-labeled feedback |
| `debugging`       | Root cause investigation before any fix                                                                                    |

## Installation

**Recommended**: Point your agent to the install prompt URL — it handles everything:

```
Install https://raw.githubusercontent.com/MarcosX/kiss-agentic-development/refs/tags/latest/INSTALL.prompt.md
```

The agent will detect your tool, install domain skills, and configure global [using-skills](./instructions/using-skills.md) instruction.

### With `npx skills`

If you have Node.js installed, the [skills CLI](https://github.com/vercel-labs/skills) manages the domain skills:

```bash
npx skills add MarcosX/kiss-agentic-development -g -y -a <AGENT>
```

Replace `<AGENT>` with your tool's CLI name (`opencode`, `claude-code`, `github-copilot`, `cursor`) or omit `-a` to install to every detected agent. Update later with `npx skills update -g -y`.

### Manual: clone the repo

```bash
git clone https://github.com/MarcosX/kiss-agentic-development.git /tmp/kiss-agentic-dev
cp -r /tmp/kiss-agentic-dev/skills/* <TARGET_PATH>/
```

Replace `<TARGET_PATH>` with your tool's global skills path (see the per-tool table in the install prompt). This installs 6 domain skills. You then need to manually add the [using-skills](./instructions/using-skills.md) global instruction to your tool's config (see per-tool sections below).

### OpenCode

Append the content of [using-skills](./instructions/using-skills.md) to `~/.config/opencode/AGENTS.md`.

Opencode global rules apply across all opencode session. See [Opencode Rules](https://opencode.ai/docs/rules/) for more details.

### Claude Code

Append the content of [using-skills](./instructions/using-skills.md) to `~/.claude/CLAUDE.md`.

This ensures the instruction is present at the start of every session. See [Claude Code memory docs](https://code.claude.com/docs/en/memory) for more details.

### GitHub Copilot CLI

Append the content of [using-skills](./instructions/using-skills.md) to `~/.copilot/copilot-instructions.md`.

See [Copilot CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference).

### Cursor

Append the content of [using-skills](./instructions/using-skills.md) to:

- **Global**: Cursor Settings > Rules > User Rules
- **Project-level**: Create `.cursor/rules/using-skills.mdc` with `alwaysApply: true` and the content

See [Cursor rules docs](https://cursor.com/docs/rules) for more details.

## Verification

After installation, restart your agent session and run:

> What should you do before responding to me?

**Expected**: The agent explains it checks for and invokes skills before acting.

You can also confirm the domain skills are installed:

```bash
ls <TARGET_PATH>/
# Expected: brainstorming  debugging  executing-plans  practicing-tdd  reviewing-code  writing-plans
```

Where `<TARGET_PATH>` is your tool's global skills path from the manual install section. If you installed with `npx skills`, run `npx skills list -g` instead.

## Updating

Run `npx skills update -g -y` if you installed with `npx skills`. If you installed manually, re-run the clone-and-copy steps in [INSTALL.prompt.md](INSTALL.prompt.md) section 5B. In both cases, keep your global [using-skills](./instructions/using-skills.md) instruction matching the canonical copy, then restart your session.

## Contributing

Skill-development vocabulary (value-add, conformance, hook vs rule, shipped artifact) is defined in [CONTEXT.md](CONTEXT.md).

For local development setup, adding new skills, and validation strategy, see [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md).

## References

Heavily influenced by [Superpowers](https://github.com/obra/superpowers) and [skills](https://github.com/mattpocock/skills).
