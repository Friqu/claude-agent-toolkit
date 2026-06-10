# claude-agent-toolkit

A personal, version-controlled toolkit of reusable **Claude Code** agents, commands and design patterns.
Push it once; reference it from every project.

This repo is **both a Claude Code plugin marketplace and the plugin itself**, so you install it directly
from git — no copy-pasting per project.

## Contents

```
.claude-plugin/marketplace.json     # makes this repo an installable marketplace
plugins/agent-toolkit/              # the plugin
  ├── .claude-plugin/plugin.json
  ├── agents/                       # code-explorer, domain-expert, code-architect, code-reviewer, doc-keeper, doc-writer
  ├── commands/                     # /task-planner (orchestrator), /debug, /design-review, /ux-review, /visual-audit
  └── README.md
docs/agent-patterns-playbook.md     # the "why" — principles for designing agents/commands
templates/                          # blank skeletons to author your own agent / command
```

## Install (do this once per machine)

```bash
# in any Claude Code session:
/plugin marketplace add <your-gh-username>/claude-agent-toolkit
/plugin install agent-toolkit
```

After that, the six subagents and the commands (`/task-planner`, `/debug`, `/design-review`, `/ux-review`,
`/visual-audit`) are available in **every project** you open. Update later with
`/plugin marketplace update agent-toolkit-marketplace`.

Prefer not to use the plugin system? You can also just copy `plugins/agent-toolkit/agents/*` and
`commands/*` into a project's `.claude/` directory.

## Why agents grounded in the host repo

The bundled agents are intentionally generic: instead of hardcoded facts about one codebase, they start
by reading the host repo's own `CLAUDE.md` / `AGENTS.md` / `README.md`. The highest-value customization
is to fork an agent and replace its "ground yourself" section with a concrete cheat-sheet for a specific
repo (where code lives, the load-bearing conventions). See `docs/agent-patterns-playbook.md`.

## Authoring your own

1. `cp templates/subagent.template.md plugins/agent-toolkit/agents/<name>.md` and fill it in.
2. Reference any new command from `/task-planner`'s phases, or add a new orchestrator command.
3. Commit and push; bump `version` in `plugins/agent-toolkit/.claude-plugin/plugin.json`.
4. `/plugin marketplace update agent-toolkit-marketplace` in your sessions to pull the update.
