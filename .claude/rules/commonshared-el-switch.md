---
paths:
  - "**/*{Switch,switch,Toggle,toggle}*.{tsx,jsx,ts,js,vue,svelte,css,scss,html}"
status: current
verified_by:
  - "templates/ui-kit/examples.html#el-switch"
---
<!-- managed by __CommonShared/rules/elements/el-switch.md; sha256:e44f7fa2cb29a096; edit it there, put project rules in project-*.md -->
# Switch rules

Defaults from CommonShared, for what the project has not chosen: its own rule files, AGENTS.md,
DESIGN.md, PRODUCT.md and a choice marked in place with its reason (`design: <why>`) win.

## Look
- `<button role="switch" aria-checked>`; track 36×20 (the same on touch), pill radius, knob 12–22px. (docs/01 §6)
- Off track `--border-strong`, on track `--accent`, knob `--surface` or `--on-accent`; knob position carries state too. (docs/01 §1, docs/20 Switch)
- The label names the setting ("Email alerts"), not an action; 13–14px app. (docs/19 §4, §5)

## Behaviour
- For settings that apply immediately; form values use a checkbox. (docs/01 §6)
- Two named states that both matter use a segmented control. (docs/20 Switch)
- The whole row is clickable and is the target (drawn, ≥ 24px; the switch stays 36×20); Space toggles; the knob moves by `transform` at 150ms. (docs/01 §6, docs/19 §7)
- A whole-row switch is a `<label>` row around the switch button, or a row whose script forwards its click to the switch; the row itself is never the `role="switch"`. (docs/20 Switch, docs/17 §2)
- Remote saves: show loading until confirmed, or revert and announce on failure. (docs/03 §3)
- Never present an optimistic state as confirmed. (docs/03 §3)

## Uses
- Spinner — an async setting in progress. (docs/01 §5)
- Toast — reports a failed save after reverting. (docs/01 §6)
