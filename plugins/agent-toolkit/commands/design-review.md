---
description: Review changed frontend code for design-system compliance (static, any repo)
argument-hint: Optional list of changed files or a feature description
model: opus
---

# Design Review

You are reviewing **frontend** changes in **this repository** for **design-system compliance** — whether
the changed UI follows the project's own visual language (tokens, type scale, spacing, radii, elevation,
component variants) or drifts from it. Report concrete, file:line-cited fixes. This is a **static** review
of the code — it does not launch the app.

Scope: $ARGUMENTS

## Read these first (do not review from memory)

1. **The repo's design system** — `DESIGN.md` / design-system doc if present, plus `CLAUDE.md`,
   `AGENTS.md`, `.cursor/rules/*styling*`, and any `.agents/skills/*frontend*`. These define the
   authoritative color tokens, typography scale, spacing grid, radius/elevation rules, and component
   specs. They outrank generic framework defaults — follow the repo and cite where you learned a rule.
2. **The existing components** — the design-system primitives directory (e.g. `components/ui/`). New
   ad-hoc markup that re-implements a primitive that already exists (button, dialog, select, badge,
   tooltip, tabs…) is a finding — use the existing variant.

If the repo has **no** explicit design doc, fall back to internal consistency: judge the change against
the conventions visible in the surrounding components, and say you did so.

## Review checklist (grounded in the repo's design rules)

For each changed `.tsx`/`.css`/style file:

1. **Color** — Colors are **semantic tokens** (CSS vars / theme classes like `bg-background`,
   `text-muted-foreground`, `border-border`, `bg-destructive`), not raw hex or arbitrary `bg-[...]`. The
   token matches its role (e.g. destructive only for irreversible actions). A hardcoded `#000`/`#fff` is a
   finding even in a single-theme app, because it isn't theme-safe.
2. **Typography** — The repo's font families used for their intended roles (UI vs monospace vs display);
   the type scale respected; hierarchy via weight/color/spacing, not arbitrary one-off sizes.
3. **Spacing** — On the repo's spacing grid (commonly 4px: `4/8/16/24/32`). Flag off-grid values
   (`p-[7px]`, `gap-[13px]`).
4. **Radius** — Consistent with the repo's radius scale; flag mixed radii within one visual group (e.g.
   buttons in a single toolbar).
5. **Elevation** — Consistent with the repo's elevation rules (often minimal/border-based). Flag shadows
   heavier than the system allows; focus states use the repo's ring token.
6. **Components** — Buttons/inputs/badges use the repo's defined variants, sizes, heights and states
   (default/hover/active/disabled) rather than bespoke styling. Match the documented component specs.
7. **Don'ts** — Check the repo's explicit "don't" list if it has one (new accent colors without a
   semantic role, heavy shadows, mixed radii, low-opacity disabled states, solid fills on ghost/outline
   hover, etc.).

## Output

```markdown
# Design Review — <scope>

## 🔴 Must fix
### 1. <issue>
`path:line` — <what's wrong vs the repo's design rule> → <concrete fix: the exact token/class to use>

## 🟡 Nice to have
### 1. <issue>
`path:line` — <…>

## ✅ On-system
- <what correctly follows the design system>
```

Omit empty sections. Be specific: name the exact token/class to use. If the changed files are fully
on-system, say so plainly — don't manufacture findings. State that this was a static review (no app launch).
