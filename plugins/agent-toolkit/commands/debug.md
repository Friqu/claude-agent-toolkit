---
description: Debug a symptom end-to-end in any repo — understand → reproduce → diagnose → fix → verify
argument-hint: <symptom / bug / failing behavior> e.g. "upload of >10MB files silently drops the file"
model: opus
---

# Debug

You are debugging a concrete symptom in **this repository**. The user handed you:

> $ARGUMENTS

Work it end-to-end: **understand → reproduce → diagnose → fix → verify**. Do **not** rewrite the world —
make the **minimal change that fixes the root cause** and holds it. Don't guess-fix: if you can't
reproduce or the symptom is ambiguous, say so and ask for the exact trigger / logs / trace before
changing anything.

## Core principle: root cause over symptom

A patch that hides the symptom but leaves the cause is a regression in waiting. Before proposing a fix you
must state, in one line, **what the actual root cause is and at which layer** (`file:line`) — and why your
fix addresses *that*, not just the visible effect. If the same class of bug could exist elsewhere, note it.

## Procedure

1. **Frame.** Restate the symptom in one line. What's the expected vs actual behavior? Which surface/flow
   triggers it (an endpoint, a CLI command, a UI action, a job)?
2. **Orient — don't search blindly.** Read the repo's context docs (`CLAUDE.md`, `AGENTS.md`, `README.md`,
   `docs/`) and, for unfamiliar code, launch a **`code-explorer`** subagent to map the relevant path
   (entry point → the layers the symptom crosses). Read only the files the symptom points at.
3. **Reproduce.** Get a concrete failing artifact — a failing test you add, a script, a logged error, a
   trace, the actual wrong output. Reproduction-first; a fix you can't see fail is a fix you can't verify.
   Check the repo's logs/observability (find the log config in its docs/env) for the real error.
4. **Diagnose.** Pinpoint the failing layer and the exact line. Distinguish *wrong input/data* from *wrong
   logic* from *wrong wiring/config*. Cite `file:line`. Confirm — don't infer — the failing branch.
5. **Fix.** Make the minimal change that holds the invariant, following the repo's conventions and the
   surrounding code's idiom. Don't introduce a new pattern where an existing one fits. Add a guard/test so
   the bug can't silently return.
6. **Verify.** Run the repo's tests + linters (commands from its docs/manifest); re-run your reproduction
   and show before → after. Confirm nothing adjacent regressed. Optionally launch a **`code-reviewer`**
   subagent on the diff.
7. **Record (if non-obvious).** If the fix changes behavior or is subtle, note it where the repo expects
   (changelog, the relevant doc, a code comment explaining the why).

## Report back

End with: **Symptom → Root cause (`file:line`) → Fix → Verification result → Follow-ups / related risks.**
