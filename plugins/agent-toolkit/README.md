# agent-toolkit (Claude Code plugin)

Project-agnostic agents and an orchestrator command for Claude Code. The agents ground themselves in
whatever repo they run in (they read its `CLAUDE.md` / `AGENTS.md` / `README.md` first), so this works in
any project.

## What's inside

| Kind | Name | Use |
|---|---|---|
| Subagent | `code-explorer` | Read-only "where is X / trace Y end to end". First step into unfamiliar code. |
| Subagent | `domain-expert` | Explains how the product/domain actually behaves (lifecycle, data model, "why"), grounded in code. |
| Subagent | `code-architect` | Goal → file-level implementation plan (advisory, never edits). |
| Subagent | `code-reviewer` | Reviews a pending diff against the repo's own conventions. |
| Subagent | `doc-keeper` | Read-only doc steward: Survey (pre-change) / Impact (which docs a change leaves stale). |
| Subagent | `doc-writer` | The ONLY write-capable agent, scoped to docs only; applies Doc Keeper's update-list. |
| Command | `/task-planner` | Phased end-to-end implementation that orchestrates all six subagents. |
| Command | `/debug` | Symptom-driven debug workflow: understand → reproduce → diagnose → fix → verify. |
| Command | `/design-review` | Static review of changed frontend code for design-system compliance. |
| Command | `/ux-review` | Static review of changed frontend code for interaction completeness & accessibility. |
| Command | `/visual-audit` | Static visual + brand audit of changed frontend markup (no app launch). |

## How they relate

`/task-planner` is the conductor: Discovery → Exploration (`code-explorer` / `domain-expert` / `doc-keeper`
Survey) → Clarify → Design (`code-architect`) → Spec → Implement → Verify (`code-reviewer` + the three
frontend reviews) → Docs (`doc-keeper` Impact → `doc-writer`). You can also invoke any subagent or review
command directly ("use code-explorer to map the auth path", `/debug <symptom>`).

## Design notes

See `../../docs/agent-patterns-playbook.md` for the principles these follow, and `../../templates/` for
blank skeletons to author your own. Customize an agent for a specific repo by replacing the generic
"ground yourself in THIS repo" section with that repo's concrete cheat-sheet (where code lives, the
load-bearing conventions) — that's the single highest-value edit.
