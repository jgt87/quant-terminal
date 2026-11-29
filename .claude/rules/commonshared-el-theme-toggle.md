---
paths:
  - "**/*{ThemeToggle,ThemeSwitch,ThemePicker,themeToggle,theme-toggle,theme-switch}*.{tsx,jsx,ts,js,vue,svelte,css,scss,html}"
status: current
verified_by:
  - "templates/ui-kit/examples.html#el-theme-toggle"
---
<!-- managed by __CommonShared/rules/elements/el-theme-toggle.md; sha256:64dffb4d6be99a40; edit it there, put project rules in project-*.md -->
# Theme toggle rules

Defaults from CommonShared, for what the project has not chosen: its own rule files, AGENTS.md,
DESIGN.md, PRODUCT.md and a choice marked in place with its reason (`design: <why>`) win.

## Look
- A square icon button in the header; the icon shows the target theme. (docs/22 Theme toggle)
- `aria-label` and tooltip name the action ("Switch to dark theme"); no `aria-pressed`. (docs/22 Theme toggle)
- Settings offer a System / Light / Dark segmented control as a radio group. (docs/22 Theme toggle)
- Touch: the same drawn size as a mouse (≥ 24px), with no invisible tap area. (docs/17 §2)

## Behaviour
- The first value comes from `prefers-color-scheme`; a manual choice persists. (docs/01 §2)
- Apply before first paint with an inline `<head>` script setting `data-theme` on `<html>`. (docs/22 Theme toggle)
- Wrap every storage read and write in `try/catch` and fall back to the OS value. (docs/22 Theme toggle)
- On "System", listen to `prefers-color-scheme` changes. (docs/22 Theme toggle)
- Each theme sets `color-scheme` and styles `option`. (docs/17 §7)
- Dispatch one theme-change event; canvases and charts re-read their tokens on it. (docs/01 §2, docs/17 §7)
- Suppress transitions for the frame of the switch so all surfaces change together. (docs/22 Theme toggle)

## Uses
- Button (icon variant), Icon, Tooltip — the quick toggle. (docs/22 Theme toggle)
- Segmented control — the three-way setting. (docs/22 Theme toggle)
