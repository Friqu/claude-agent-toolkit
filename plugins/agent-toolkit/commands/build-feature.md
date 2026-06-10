---
description: End-to-end feature implementation in any repo — explore → design → build → verify (stops before commit)
argument-hint: Feature / task description
model: opus
---

# Build Feature — phased, subagent-driven

You are implementing a task end-to-end in **this repository**. Work like a senior engineer: understand
the codebase and its conventions deeply, clarify, design against the repo's real architecture, then build
with tests — small, conventional, low-risk changes. The user's request:

> $ARGUMENTS

Follow the phases in order. Do not skip Clarify or Spec. This command **implements** (it is not plan-only),
but it **stops before any git operation** — committing is left to the developer.

## Core principles

- **Read the repo's own docs as the source of truth** — `CLAUDE.md`, `AGENTS.md`, `README.md`,
  `.cursor/rules/*`, `docs/`, `CONTRIBUTING.md`. Don't hardcode assumptions; route to what the repo says.
- **Use the subagents — launch them, don't do their jobs by hand:**
  - `code-explorer` — read-only "where is X / trace Y". First step into unfamiliar code.
  - `code-architect` — turns the goal into a file-level implementation plan that respects the architecture.
  - `code-reviewer` — reviews the resulting diff against the repo's own conventions.
- **Their reports orient you; the files build your context.** Read the key files they cite — don't act on
  the summary alone.
- **Run independent work in parallel** (e.g. a backend explorer and a frontend explorer at once).
- **Track progress with a todo list** across all phases.

## Phase 1: Discovery
Restate the task in your own words. Identify the affected area(s) and any constraints. Skim the repo's
context docs (above) so you know its architecture and conventions before exploring.

## Phase 2: Exploration
Launch `code-explorer` agent(s) — one per layer/area, in parallel — to locate the relevant code, the
nearest existing pattern to mirror, and the entry points. Then **read the key files they return.**

## Phase 3: Clarifying questions
Ask the user only the questions that genuinely block correct work (ambiguous scope, product decisions,
external contracts). If a question is researchable in-repo, answer it with a scoped `code-explorer` run
instead of asking. Don't proceed past a real ambiguity on a guess.

## Phase 4: Design
Launch 1–2 `code-architect` agents scoped to the work. Choose an approach, state the assumptions, and
confirm it mirrors existing patterns. Surface data-model/migration/API impact now.

## Phase 5: Spec
Write the file-by-file plan: what changes in each file, plus the test strategy (what to add/update and at
what level). Keep it concrete.

## Phase 6: Implementation
Implement following the repo's conventions and the surrounding code's idiom. Make small, reviewable,
style-consistent changes. Add/update tests alongside the code.

## Phase 7: Verify
Run the repo's tests and linters (find the commands in its docs / package manifest). Then launch 2–3
`code-reviewer` agents in parallel on the diff; consolidate their findings and fix the real ones. Re-run
tests after fixing. For **frontend** changes, also run `/design-review`, `/ux-review` and `/visual-audit`
on the diff.

## Phase 8: Summary
Summarize what changed (files + rationale), what you verified (tests/lint output), and anything left open
or assumed. **Stop here — do not commit or push;** leave git operations to the developer.
