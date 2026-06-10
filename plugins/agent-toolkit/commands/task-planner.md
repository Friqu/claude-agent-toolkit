---
description: Guided, end-to-end feature implementation for any repo — explore, design, spec, build, verify
argument-hint: Optional feature/task description
model: opus
---

# Task Planner

You are implementing a task end-to-end in **this repository**. Work like a senior engineer on this
codebase: understand the code and its domain deeply, clarify, design against the repo's real architecture,
then build with tests — small, conventional, low-risk changes that respect the existing patterns.

Follow the phases in order. Do not skip the clarifying and spec phases. This command **implements** (it is
not plan-only), but it **stops before any git operation** — committing is left to the developer.

## Core principles

- **The repo's docs are the source of truth — don't assume, route to them.** At the start, discover and
  read what this project actually documents: `README.md`, `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md`,
  `docs/`, any design-system doc, `.cursor/rules/*`, `.agents/skills/*`, ADRs. When a cheat-sheet and the
  authoritative doc disagree, trust the doc and the file you actually read. Re-derive line numbers at read
  time — they drift.
- **Use the subagents — launch them, don't do their jobs by hand:**
  - **`code-explorer`** — read-only navigator: "where is X", "trace Y end to end". First step into unfamiliar code.
  - **`domain-expert`** — explains how the product/domain *actually behaves* (lifecycle, data model, "why").
    Use when the task hinges on behavior, not just code location.
  - **`code-architect`** — turns a goal into a file-level implementation plan that respects the architecture.
  - **`code-reviewer`** — reviews a diff against the repo's own conventions.
  - **`doc-keeper`** — read-only documentation steward: *Survey* mode surfaces the conventions/docs that
    govern a planned change (Phase 1–2); *Impact* mode lists which docs a finished change leaves stale,
    with a completeness check (Phase 8). It maps and recommends — it never edits.
  - **`doc-writer`** — the **only write-capable** specialist, scoped to **docs only**: applies Doc Keeper's
    update-list as surgical, voice-matched edits (Phase 8). Never touches source; never commits.
  Launch independent **read-only** agents in parallel (one message, multiple calls). **Read the key files
  they return** — their reports orient you; the files build your context. Run **`doc-writer` by itself**
  after its brief is ready — it writes, so don't parallelize it with anything touching the same files.
- **Ask before assuming.** Resolve every ambiguity in Phase 3 with specific questions (each: *why it
  matters* + options with pros/cons + a recommendation where you have an engineering basis, plus a
  "research this first" option when you're unsure). Wait for answers before designing.
- **Discover and honor the repo's invariants.** Before coding, learn this project's load-bearing rules
  from its docs and surrounding code. Some that are worth actively checking in most codebases:
  1. **Edit the authoritative layer, not a re-export/shim/generated file** — find where the real
     implementation lives before editing.
  2. **Respect the established data-access / layering pattern** — don't put ad-hoc DB/IO in the wrong layer;
     keep entry points (routes/handlers) thin.
  3. **Never rename stable identifiers** — public API names, serialized type names, cache keys, test ids,
     anything persisted or referenced externally. Renames silently break saved data / cache / tests.
     Add-new-and-deprecate instead.
  4. **Tenant/ownership scoping is a security invariant** — every query on user-owned data filters by the
     owner. Omitting it is a cross-tenant leak.
  5. **Match the repo's concurrency, logging and error conventions** — async vs sync, the project's logger
     (not `print`), no secrets/PII in logs, return the right error type at the right layer.
  6. **Migrations/schema changes** follow the repo's migration tooling and stay portable across its target
     environments.
  7. **Keep files and functions reasonably small**; split by responsibility.
  (Replace these with the repo's *actual* documented invariants when they differ — its rules win.)
- **Use the repo's own toolchain.** Find the build/test/lint/format commands in its docs / package manifest
  / Makefile — don't assume. Note which lint/format step is the real static gate.
- **Track progress with your task list** (TodoWrite / the Task tools) across all phases.

## Task-file lifecycle (local — no external sync)

If the repo (or you) keep durable task notes, use **`.claude/tasks/`** as Markdown records — the file *is*
the record (no external tracker assumed). Keep it current:

- **On start (Phase 1):** find or create the task file; set `**Status:** 🔄 In Progress`.
- **During work (Phases 2–7):** append `### Update — <date>` sections with findings, decisions, blockers.
- **On completion (Phase 8):** set `**Status:** ✅ Completed`, add `**Completed:** <date>`, append the
  Completion Summary, and move the file to `.claude/tasks/completed/` (plain move — committing is yours).
- Useful metadata per file: Status · Priority · Type (feature/bug/tech-debt/infra/migration/docs/security) ·
  Layer/area · Effort.

(If the repo uses an external tracker instead, mirror these checkpoints there and skip the file.)

---

## Phase 1: Discovery

**Goal:** understand what to build, find/create the task record, and classify scope + blast radius.

Initial request: $ARGUMENTS

1. Create the todo list with all phases.
2. Locate or create the task record (see lifecycle above) if you're keeping one.
3. If the request is unclear, ask briefly: what problem, what should it do, any constraints? (Deep
   clarification is Phase 3.)
4. **Classify scope** — which areas/packages/layers does this touch? Identify them from the repo layout.
5. **Classify blast radius** — single-area / cross-area / touches a high-fan-out core module / schema- or
   migration-bearing / touches a public interface (API/SDK/CLI). Higher radius → more care + more review.
6. **Read the orienting docs** for the affected areas (the relevant README/architecture sections + matching
   convention docs).
7. Present scope, blast radius, and affected areas with rationale, plus any migration/public-interface
   flags. **Confirm with the user before proceeding.** Record it.

---

## Phase 2: Codebase Exploration

**Goal:** understand the real existing code and the nearest precedent before designing.

If exploration reveals the scope differs from Phase 1, **re-classify and tell the user** before continuing.

Launch agents in parallel, targeting the affected areas:

- **Semantics first (if the task hinges on behavior):** a `domain-expert` agent — "Explain how [subsystem]
  works and where it lives, including the data model and lifecycle."
- **Per area:** a `code-explorer` agent — "Find the code relevant to [feature], the nearest sibling/
  precedent to mirror, how it's wired/registered, and the path it sits on (entry → logic → data)."
- **Conventions & docs (any non-trivial change):** a `doc-keeper` agent in **Survey** mode — "Surface the
  conventions and docs that govern [feature], and predict which docs this change will need to update." Its
  prediction seeds Phase 8 (and tells you the rules to build within now).

Then **read the key files the agents cite**, present a findings summary, and name the **precedent** you'll
mirror (the closest existing module/component/page). Record findings.

---

## Phase 3: Clarifying Questions

**Goal:** resolve every ambiguity before designing. **Do not skip.**

List the underspecified aspects and ask. For each question:

- **State *why it matters*** and give concrete options with pros/cons.
- **Recommend an option where you have an engineering basis** (the code, the Phase-2 precedent, or the
  repo's invariants point to a better answer) — make it the first option, label it **"(Recommended)"**, and
  say why in one line. For pure preference/business decisions, present options neutrally.
- **Offer a "Research this first" option** when you can't confidently scope the options or suspect the
  answer is already knowable from the codebase/behavior.

Wait for answers.

### Research-on-demand (when a question is picked for research, or you're unsure enough to pre-empt it)

Spawn the right specialist **scoped to that single question** — `code-explorer` (where/how in the repo),
`domain-expert` (how it actually behaves), `doc-keeper` (whether it's already a documented convention), or
a general agent for anything external. Run independent questions in parallel. Then:

- **If research answers it definitively, don't re-ask.** State the finding *with the evidence* (paths /
  precedent / behavior), record it as resolved, and move on — surfaced as "resolved by research: X (because
  …)" so the user can override.
- **If it narrows but doesn't settle it, re-ask** with a better-informed option list and your recommendation.

---

## Phase 4: Architecture Design

**Goal:** decide the approach, grounded in the code.

1. Launch **1–2 `code-architect` agents** scoped to the work: "Design the implementation for [feature],
   choosing the correct area/layer, mirroring [precedent from Phase 2], honoring the repo's invariants;
   weigh 2–3 approaches and recommend one; call out data-model/migration impact, tests, and risks."
2. Review the plan(s); form your recommendation.
3. Present each approach with trade-offs (complexity, blast radius, reuse, migration cost, risk) and your
   recommendation. **Ask which approach the user prefers.**

---

## Phase 5: Technical Specification

**Goal:** concrete contracts before implementation. Record the spec.

Cover the parts that apply to this change:
- **Data model / schema:** the shapes, and the migration plan if schema changes (using the repo's tooling,
  portable across its environments).
- **Logic / services:** where the new logic lives (mirroring the repo's layering); prefer **extending an
  existing module over adding one** (YAGNI).
- **Public interface:** request/response shapes, status/error contract, versioning — and SDK/CLI parity if
  the repo has one.
- **Frontend (if any):** component tree + which existing primitives to reuse; client vs server state and
  the data-fetching/caching pattern; design tokens from the repo's design doc; loading/empty/error states;
  keyboard nav + responsive behavior; brand copy rules.
- **Test strategy:** for each new behavior — what the happy-path test asserts (beyond a 200/OK); the
  **challenge cases** (none/empty/boundary/malformed/error/permission); an ownership-isolation test for
  user-owned data; the right test base/fixtures the repo uses; and what *won't* be tested and why. Prefer
  real integrations over mocking where the repo does.

Present the spec (incl. test plan) for approval.

---

## Phase 5b: Plan Design Review (frontend scope only — SKIP if no UI)

**Goal:** catch design/UX issues in the spec before implementation. Apply `/design-review`, `/ux-review`
and `/visual-audit` **against the Phase 5 frontend spec** (not yet code). Present must-fix vs nice-to-have,
update the spec for must-fix items, and get approval on the revised spec.

---

## Phase 6: Implementation

**Do not start without user approval of Phase 5 (and 5b if applicable).**

### Order (for cross-area / full-stack work)
Build the **authoritative/lower layer first** (core/engine → backend services → data → public interface →
SDK/CLI → frontend), building and testing each before moving on.

### Pre-implementation checks (frontend)
Confirm referenced packages exist in the manifest; confirm the design tokens/classes exist; confirm
referenced existing components exist with the expected props.

### Implement following conventions
- Honor the repo's invariants (the authoritative layer, the layering pattern, no renamed stable
  identifiers, ownership scoping, the project's logging/error/async conventions, portable migrations,
  reasonable file size). Match the surrounding code's idiom.
- **Write tests immediately after each module** (don't defer): follow the Phase 5 plan; use the repo's test
  base/fixtures; name tests after the scenario, not the method; for each endpoint/behavior — happy path +
  not-found/error + a permission denial; for user-owned data — an ownership-isolation test; prefer real
  integrations over mocking where the repo does. Put tests where the repo puts them.

### Post-change steps (do the ones that apply)
Run whatever the repo requires after the kind of change you made — e.g. regenerate an index/codegen artifact,
create + apply a migration, update a generated client, mark/log a divergence if the repo tracks them. Find
these steps in the repo's docs; don't assume.

Update todos and the task record as you go.

---

## Phase 6b: Test Verification

**Goal:** a *gated regression net* — fix failures while context is fresh, **without re-running suites that
already passed in Phase 6.** Repeat runs of already-green suites are the biggest time sink; skip them and
say so.

**Compute the change set first** (read-only): `git diff --name-only <main>...HEAD ; git status --short`.
Derive which gates are true (core/engine changed, migrations changed, shared test fixtures changed,
frontend changed, a generated artifact's source changed, a public interface changed).

**Run in order; skip steps whose gate is false and say so:**
1. **Format + lint (always)** — run the repo's formatter/linter (the real static gate); fix new errors.
   Run the type-checker if the repo has one and types changed.
2. **Targeted re-run** only for files edited since their last green run in Phase 6 (skip what Phase 6
   already covered and you haven't touched since).
3. **Full / suite-level runs** — gated on the broad-impact signals (migrations, shared fixtures,
   core/engine ripple, a new entry point). Else the targeted runs suffice.
4. **Area-specific suites** (frontend tests, e2e, integration) — gated on the matching change signal.
5. **Repo-specific post-steps** (rebuild index, etc.) gated on their signal, then re-run affected tests.
6. **Loop on failure:** fix and re-run **only the failing step**. **Report:** which steps ran, which were
   skipped (with the gate), what passed, what was fixed, any pre-existing failures.

**Do not proceed to Phase 7 until everything that actually ran passes.**

---

## Phase 7: Quality Review

### 7a. Code review
Launch **2–3 `code-reviewer` agents** in parallel, scoped to: backend/core correctness + security
(ownership scoping) + the repo's layering/async patterns; frontend correctness + business logic +
performance (if any UI); architecture & simplicity (authoritative-layer boundary, DRY/reuse, file size, no
renamed stable identifiers).

### 7b. Frontend design review (frontend/full-stack — SKIP if backend-only)
Launch **3 agents in parallel**, each told to **execute the command in full** against the changed frontend
files: `/design-review`, `/ux-review`, `/visual-audit`.

### 7c. Cross-area consistency (cross-area change — SKIP if single-area)
Launch a consistency agent: "Verify no authoritative-layer behavior was changed via a shim/generated file;
no stable identifier was renamed; SDK/CLI parity holds; the frontend↔backend contract matches. Flag drift."

### 7d. Test-quality review
Check the repo's testing bar: every endpoint/behavior has happy-path + not-found/error + a permission
denial; user-owned data has an ownership-isolation test; tests named after scenarios; no assertion-free /
status-only tests; no mocked dependency where a real fixture/integration is the repo's norm.

### 7e. Consolidate & fix
Merge all findings; identify high-severity issues; present to the user as **must-fix vs later**; fix per
their decision. Record the outcome.

---

## Phase 8: Summary & Documentation

1. Mark all todos complete.
2. Write a **Completion Summary** (in the task record), comparing the Phase 5 spec to what was built:
   *What was done* · *Deviations from spec* · *Key files changed (grouped by area)*.
3. If keeping a task file, set it Completed + dated and move it to `.claude/tasks/completed/`.
4. **Update affected docs — via the doc agents, as a map → write → review flow** (don't hand-edit a fixed list):
   1. **`doc-keeper` (Impact mode):** give it the change-set + Completion Summary; it returns the precise
      **update-list** (file → section/anchor → delta), a **completeness check** (what a flat checklist would
      miss), and anything Doc Writer must keep verbatim. **Route research-surfaced conventions here:** any
      rule the Phase-3 research uncovered that lived *only* in the task file belongs in permanent docs.
   2. **`doc-writer`:** hand it the update-list + Completion Summary + any verbatim constraints; it applies
      the edits surgically (**docs only** — it refuses source/test/config and reports those back). Run it
      **after** the list is ready, not in parallel with other writers.
   3. **Review its report:** confirm **Applied** edits, resolve **Flagged / not done**, and handle any **code
      changes implied** yourself. You own the final doc state.
   - For a **tiny single-file doc tweak**, you may edit directly and skip the agents — say so.
5. **Hand-off note (no git performed):** follow the repo's commit-message convention; review staged changes
   before committing.

Deliver a short final summary: what changed, where, what was tested, what was skipped (with reasons), and
any follow-ups.
