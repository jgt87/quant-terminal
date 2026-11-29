---
paths:
  - "**/*{IconButton,iconButton,icon-button,IconBtn}*.{tsx,jsx,ts,js,vue,svelte,css,scss,html}"
status: current
verified_by:
  - "templates/ui-kit/kit/test/theme.test.mjs"
  - "templates/ui-kit/examples.html#el-icon-button"
---
<!-- managed by __CommonShared/rules/elements/el-icon-button.md; sha256:7b5ba72aeb0d5511; edit it there, put project rules in project-*.md -->
# Icon button rules

Defaults from CommonShared, for what the project has not chosen: its own rule files, AGENTS.md,
DESIGN.md, PRODUCT.md and a choice marked in place with its reason (`design: <why>`) win.

## Look
- Square, width = height, ghost by default; one size per bar (28, 32 or 36). (docs/17 §2, docs/20 Icon button)
- Clickable box ≥ 28px; draw a smaller visible shape with `::before{inset:4px;z-index:-1}`. (docs/17 §2)
- Icon 16px in controls, 20px in rails, `currentColor`, `aria-hidden`, from the one project set. (docs/01 §10, docs/19 §4)
- Toggle state: `aria-pressed="true"` with `--accent-soft` fill. (docs/01 §5)
- Touch: the same drawn size as a mouse (≥ 24px), with no invisible hit area. (docs/17 §2)

## Behaviour
- `aria-label` names the action (with row context when generated); `title` is not a name. (docs/17 §8, docs/01 §6)
- Tooltip shows the name and shortcut: 500–800ms first hover, 0 on focus, instant on neighbours. (docs/19 §7)
- Loading swaps the icon for a same-size spinner; the box does not change. (docs/20 Icon button)
- Disabled is focusable `aria-disabled`, never `pointer-events:none` (it would hide the tooltip that says why); the handler ignores the press. (docs/20 §Conflicts #2, docs/19 §7)
- A short help note sits behind an info button, its sentence in `aria-label` and tooltip. (docs/17 §4)

## Uses
- Tooltip — the visible name of an icon-only control. (docs/01 §6)
- Icon — SVG from the set, never emoji or glyph arrows. (docs/17 §1)
- Spinner — loading in place of the icon. (docs/20 Icon button)
