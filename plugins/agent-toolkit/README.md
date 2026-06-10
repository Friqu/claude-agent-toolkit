# agent-toolkit (Claude Code plugin)

Project-agnostic agents and an orchestrator command for Claude Code. The agents ground themselves in
whatever repo they run in (they read its `CLAUDE.md` / `AGENTS.md` / `README.md` first), so this works in
any project.

## What's inside

| Kind | Name | Use |
|---|---|---|
| Subagent | `code-explorer` | Read-only "where is X / trace Y end to end". First step into unfamiliar code. |
| Subagent | `code-architect` | Goal → file-level implementation plan (advisory, never edits). |
| Subagent | `code-reviewer` | Reviews a pending diff against the repo's own conventions. |
| Command | `/build-feature` | Phased end-to-end implementation that orchestrates the three subagents. |
| Command | `/debug` | Symptom-driven debug workflow: understand → reproduce → diagnose → fix → verify. |
| Command | `/design-review` | Static review of changed frontend code for design-system compliance. |
| Command | `/ux-review` | Static review of changed frontend code for interaction completeness & accessibility. |
| Command | `/visual-audit` | Static visual + brand audit of changed frontend markup (no app launch). |

## How they relate

`/build-feature` is the conductor: Discovery → Exploration (`code-explorer`) → Clarify → Design
(`code-architect`) → Spec → Implement → Verify (`code-reviewer`) → Summary. You can also invoke any
subagent directly ("use code-explorer to map the auth path").

## Design notes

See `../../docs/agent-patterns-playbook.md` for the principles these follow, and `../../templates/` for
blank skeletons to author your own. Customize an agent for a specific repo by replacing the generic
"ground yourself in THIS repo" section with that repo's concrete cheat-sheet (where code lives, the
load-bearing conventions) — that's the single highest-value edit.
