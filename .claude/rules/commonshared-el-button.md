---
paths:
  - "**/*{Button,button}*.{tsx,jsx,ts,js,vue,svelte,css,scss,html}"
status: current
verified_by:
  - "templates/ui-kit/kit/test/dialog.test.mjs"
  - "templates/ui-kit/kit/test/toast.test.mjs"
  - "templates/ui-kit/examples.html#el-button"
---
<!-- managed by __CommonShared/rules/elements/el-button.md; sha256:7a0d94463495f6ec; edit it there, put project rules in project-*.md -->
# Button rules

Defaults from CommonShared, for what the project has not chosen: its own rule files, AGENTS.md,
DESIGN.md, PRODUCT.md and a choice marked in place with its reason (`design: <why>`) win.

## Look
- Native `<button>`; `--surface` fill, 1px `--border-strong` edge, radius `--radius-element`, padding 0 12px, height `--control-h`. (docs/20 Button, docs/01 §5)
- Label 13–14px app, 16px brand; weight 500, primary 600; sentence case, one verb. (docs/19 §5, docs/20 Button)
- If the project opts into `text-box-trim: trim-both` (cap / alphabetic): only on fixed-height controls, inside `@supports`, rendered heights checked after. (docs/01 §3)
- Variants: primary (`--accent` + `--on-accent`), secondary, ghost, danger (`--danger-soft`), link. (docs/01 §5)
- Solid danger fill only on the final confirm of an irreversible action. (docs/01 §5)
- One primary per view, on the forward path; Save stays secondary, disabled until a change. (docs/01 §5, §6)
- Icons 16px from the project set, 8px gap, in their own `inline-flex` box. (docs/01 §5, docs/17 §1)
- Heights 28/32/36 from tokens, one height per bar, the same on touch; no invisible hit area. (docs/17 §2)

## Behaviour
- Hover is a tint of its own token under `(hover: hover)`; never scale, never a grey swap. (docs/19 §4, §7)
- Active `translateY(1px)` or `scale(.98)`; focus is the global 2px `--ring`. (docs/01 §5, docs/17 §8)
- Loading: spinner already turning, label changes inside the button, width kept, `aria-busy`, double press ignored. (docs/19 §7, docs/02 §7)
- Success reuses the verb ("Publish" → "Published"); failure shows near the control or in an error toast. (docs/19 §4)
- `type="button"` unless it submits; `touch-action: manipulation`; pointer cursor on web. (docs/20 Button, docs/02 §6)
- Toggle buttons use `aria-pressed` with `--accent-soft`; links that navigate are `<a href>`. (docs/01 §5, docs/17 §8)
- Disabled: opacity .4–.5, `not-allowed`, focusable `aria-disabled` (never `disabled`), press ignored in the handler, no hover or press paint, ring on keyboard focus; turning disabled while focused (Save → Saving) keeps focus. (docs/19 §7, §10 #24)

## Uses
- Spinner — busy state inside the button. (docs/01 §5)
- Tooltip — shortcut `kbd` and longer hint, never the label. (docs/02 §5)
- Icon — one set, one size per view. (docs/19 §4)
