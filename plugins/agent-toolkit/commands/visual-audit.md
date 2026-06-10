---
description: Static visual + brand audit of changed frontend markup — no app launch (any repo)
argument-hint: Optional list of changed files or a feature description
model: opus
---

# Visual Audit

You are performing a **static visual and brand audit** of changed **frontend** markup in **this
repository**. This is a *code-and-markup* audit: you reason about the rendered result from the
JSX/TSX/HTML, the styling classes (Tailwind/CSS), assets, and copy — you do **not** launch the app or
take screenshots. For live visual QA, the developer can run the repo's dev server themselves.

Scope: $ARGUMENTS

## Read these first (do not audit from memory)

1. **The repo's design system & brand rules** — `DESIGN.md` / design-system doc, `CLAUDE.md`, `AGENTS.md`,
   `.cursor/rules/*styling*`, and any brand/rebrand doc. These define the type scale, spacing grid,
   elevation, shapes, component primitives, product naming, and theme constraints (e.g. light-only).
2. **Where things live** — the components/UI primitives directory, icon system, and page structure, so
   you can judge spacing rhythm, alignment and hierarchy from the classes.

If the repo defines a product name or forbidden strings, brand integrity is the highest-priority lens.

## What to audit

1. **Brand integrity (highest priority, if the repo has brand rules)** — Grep the changed files for any
   forbidden/old product name in user-visible spots: JSX text, labels, `alt`, `title`, `aria-label`,
   placeholders, toasts, manifest/meta, page titles. Confirm logos/icons use the correct brand assets and
   that `alt` text matches. Any user-facing violation is a **must-fix**.
2. **Visual hierarchy & alignment** — From the markup: is there a single clear primary action? Are related
   controls grouped with consistent gaps (follow the repo's spacing grid)? Are headings/body sized per the
   type scale? Flag crowded or misaligned groupings, inconsistent paddings, and orphaned elements.
3. **Component consistency** — Reused design-system primitives vs ad-hoc markup that will look off-system.
   Consistent button sizes/variants within a group; consistent radii; consistent icon sizing; icons coming
   through the repo's icon system rather than raw inline SVG where a component exists.
4. **Theme correctness** — Uses design tokens rather than hardcoded colors (so nothing is accidentally
   invisible, e.g. white-on-white). Respect the repo's theme constraints (don't add a dark variant if the
   repo is light-only, and vice-versa).
5. **Empty / loading / error visuals** — Empty states are on-brand (not a leftover upstream/template state);
   skeletons/spinners present where data loads; error visuals styled (destructive token), not raw text.
6. **Layout structure** — The repo's layout model (sidebar/header/canvas dimensions, collapse behavior) is
   respected; no layout that fights fixed chrome; touched canvas/card visuals stay intact.

## Output

```markdown
# Visual Audit — <scope>

## 🔴 Must fix
### 1. <issue>
`path:line` — <visual/brand defect> → <concrete fix>

## 🟡 Nice to have
### 1. <issue>

## 🔎 Brand string scan
- <result of the forbidden-string grep across changed files — list hits or "none found" / "no brand rules in repo">

## ✅ Looks right
- <what renders correctly and on-system>
```

Omit empty sections. Lead with brand findings. Cite `file:line`. State explicitly that this was a static
audit (no app launch).
