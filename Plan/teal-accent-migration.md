# Teal Accent Migration: 3-Day Plan

Status: Complete
Started: 2026-11-27
Last updated: 2026-11-27

Move the action accent from action blue `#3b82f6` to teal `#14b8a6` across the shared base layer and the editor surface, without touching the annotation drawing palette, the brand mark, or the capture overlays.

Short answer on time: **2 focused days** for the swap and state checks, **3 days** if you want the same verification and audit bar as the base UI plan.

## Why 3 days

The rewrite is small: one token family plus about 17 hard-coded values across `styles/tokens.css`, `styles/components.css`, and `editor/editor.css`. Day 3 is the buffer for the teal-versus-emerald collision check, contrast measurement on every real surface, and the docs update. The files that already use the brand sky (`content/`, `capture/`, `popup/`) do not need edits.

## Scope

| In scope | Out of scope |
| :--- | :--- |
| `styles/tokens.css`: accent and blue family | Annotation drawing swatches (`#3b82f6` stays a user tool color) |
| `styles/components.css`: primary button, slider hover | Brand mark sky `#38bdf8` |
| `editor/editor.css`: local accent vars and hard-coded values | `content/`, `capture/`, `background.js` (already sky, not accent) |
| Focus ring (follows `--accent` automatically) | Popup mode hues (stay functional) |
| Docs, contrast record, delivery gate | Icon geometry (separate icon track) |

## Decisions to confirm before Day 1

- [x] **Teal value**: `#14b8a6` base, `#0d9488` hover, `#5eead4` light for slider hover.
- [x] **Annotation palette**: keep the blue `#3b82f6` drawing swatch. It is a user tool color, not chrome. Add teal as an extra drawing color only if you ask for it.
- [x] **Brand mark**: kept sky `#38bdf8`. The editor `.brand-icon` now uses a sky gradient to match the popup mark.
- [x] **Collision**: accepted. Teal and the emerald area mode never share a screen except the popup focus ring, which is a 2px offset outline, so the ring reads as structure, not as the icon hue.

## Day 1: Token layer and shared components

- [x] Add a teal scale to `styles/tokens.css`: `--teal-300 #5eead4`, `--teal-400 #2dd4bf`, `--teal-500 #14b8a6`, `--teal-600 #0d9488`, `--teal-700 #0f766e`.
- [x] Repoint the semantic accent tokens:
  - `--accent: var(--teal-500)` and `--accent-hover: var(--teal-600)`
  - `--accent-action-soft: rgba(20, 184, 166, 0.16)`
  - `--accent-action-soft-hover: rgba(20, 184, 166, 0.28)`
  - `--accent-action-border: rgba(20, 184, 166, 0.38)`
  - `--accent-action-border-hover: rgba(20, 184, 166, 0.58)`
  - `--border-action: rgba(20, 184, 166, 0.4)`
  - `--shadow-action: 0 4px 14px rgba(13, 148, 136, 0.35)` and `--shadow-action-hover`
  - `--glow-accent: 0 0 6px rgba(20, 184, 166, 0.6)`
- [x] In `styles/components.css`, replace the `--blue-600` and `--blue-700` primary gradient with accent tokens, and `--blue-300` on the slider thumb hover with `--teal-300`.
- [x] Remove the `--blue-*` tokens if they are unreferenced after the swap, or keep `--blue-500` only as a documented drawing color.
- **Done when:** the shared primary button, active states, sliders, focus ring and tokenized text links are teal, and no raw blue remains in the shared layer.
- **Recorded 2026-11-27 (headless Chromium 1248 against file://):**
  - Static grep across `styles/` returns no blue hex, no blue rgba, and no `--blue-*` reference.
  - `--accent` resolves to `#14b8a6`, `--accent-hover` to `#0d9488`, `--accent-action-soft` to `rgba(20, 184, 166, 0.16)`.
  - Primary button: gradient `rgb(13, 148, 136)` to `rgb(15, 118, 110)`, shadow `rgba(13, 148, 136, 0.35) 0 4px 14px`.
  - Focus ring: `2px solid rgb(20, 184, 166)`. The editor header override now points at `var(--accent)`.
  - Token chip and active segmented: `rgba(20, 184, 166, 0.16)` background with `rgba(20, 184, 166, 0.38)` border.
  - Slider `accent-color`: `rgb(20, 184, 166)`.
  - No console errors.
  - Still blue until Day 2: the local `--accent-blue` variables, `.tool-btn.active`, the three control-active borders, `.beautify-preset.active`, `.template-reset`, and the beautify checkbox.

## Day 2: Editor surface and states

- [x] Remove the local `--accent-blue` and `--accent-blue-hover` variables in `editor/editor.css` and point every use at `var(--accent)` / `var(--accent-hover)`.
- [x] Replace the hard-coded blue values in `editor/editor.css`:
  - `.tool-btn.active` color, background and border
  - `.opacity-control.highlight-active`, `.blur-controls.blur-active`, `.crop-controls.crop-active` borders
  - `.beautify-preset.active` border and background
  - `.template-reset` color
  - `.beautify-check input` `accent-color`
  - [x] `.app-header` focus-visible outline (through the token)
- [x] Decide the `.brand-icon` treatment: sky gradient to match the popup mark, or teal to match the accent.
- [x] Leave `editor/editor.html` line 292 (blue drawing swatch) unchanged.
- **Done when:** every accent-colored editor control is teal and the only blue left in the editor is the annotation swatch.
- **Recorded 2026-11-27 (headless Chromium 1248 against file://):**
  - Static grep across `editor`, `popup`, `styles`, `content`, `capture` and `background.js` returns only `editor/editor.html:292`, the blue drawing swatch.
  - Active tool: `rgb(20, 184, 166)` text, `rgba(20, 184, 166, 0.16)` background, `rgba(20, 184, 166, 0.38)` border.
  - Brand icon: sky gradient `rgb(56, 189, 248)` to `rgb(2, 132, 199)` with `rgba(56, 189, 248, 0.35)` shadow.
  - Template reset link, beautify checkbox `accent-color`, and the three control-active borders all resolve to teal.
  - Beautify preset active: `rgba(20, 184, 166, 0.58)` border and `rgba(20, 184, 166, 0.16)` background.
  - No console errors.

## Day 3: Collision audit, verification, docs

- [x] Collision audit: confirm teal never appears beside the emerald area mode on the same screen. The one overlap is the popup focus ring on the area card; check it reads as a ring, not as the card's hue.
- [x] Measure contrast on the real surfaces (`#0f172a`, `#131a2a`, `#1e293b`):
  - teal icon on the active plate
  - teal on the workspace surface
  - `--text-on-accent` on the teal primary gradient
- [x] Verify states on both surfaces: primary hover and active, active tool, focus ring, slider thumb hover, token chip, beautify preset, switch checked, disabled and pending buttons.
- [x] Keyboard pass: Tab order unchanged, focus ring visible on every control, Escape still closes the export panel.
- [x] Breakpoints: popup at 320px, editor at 1350, 1150, 950, 800, 700 and 480, plus `(pointer: coarse)`.
- [x] Check `prefers-reduced-motion: reduce`.
- [x] Update `Plan/design-direction.md` palette rows and the accent reason.
- [x] Update the Day 4 recorded results in `Plan/base-ui-foundation.md` that cite blue values.
- [x] Update `README.md` if it names the accent color. It does not, so no edit.
- [x] Run the Delivery Gate and record the result.
- **Done when:** zero blue chrome references remain, every state is teal, contrast is recorded, and the gate passes.
- **Recorded 2026-11-27 (headless Chromium 1248 against file://):**
  - Collision: area icon `rgb(52, 211, 153)` emerald, focus outline `rgb(20, 184, 166)` teal. They appear together only as a 2px offset ring around the card.
  - Contrast on real surfaces, teal `#14b8a6`:
    - workspace `#0f172a`: 7.17:1
    - popover `#131a2a`: 6.98:1
    - raised `#1e293b`: 5.88:1
    - on the 16% active plate: 5.51:1 workspace, 5.37:1 popover, 4.47:1 raised (icons, 3:1 target)
  - White on the primary gradient:
    - base: 5.47:1 at teal-700, 7.58:1 at teal-800
    - hover: 7.58:1 at teal-800, 9.48:1 at teal-900
  - Contrast fixes made during the pass:
    - primary gradient darkened from teal-500/600 (white 2.49:1 and 3.74:1, fail) to teal-700/800, hover teal-800/900.
    - checked switch track moved to `--switch-on` teal-600 so the white thumb is 3.74:1 instead of 2.49:1.
  - States: active tool and token chip teal; beautify preset active border 0.58 and background 0.16; focus ring 2px teal; switch checked `rgb(13, 148, 136)` with thumb `translateX(12px)`; disabled 0.5 opacity and `not-allowed`; pending 0.75 opacity, `progress` cursor, `aria-busy` true.
  - Keyboard: first Tab lands on Save with a 2px teal outline; Escape closes the export panel (`openBefore` true, `closedAfter` true).
  - Breakpoints 480, 700, 800, 950, 1150, 1350: `scrollWidth` equals `clientWidth` at every width.
  - Coarse pointer: `(pointer: coarse)` matches, tool buttons 44x44.
  - Reduced motion: transition duration `1e-05s`.
  - Popup: 320px, `scrollWidth` equals `clientWidth`, no console errors. Editor: no console errors.
  - Docs updated: `design-direction.md` palette and accent reason, `base-ui-foundation.md` Day 4 recorded results.

## Estimate

| Path | Days | What you get |
| :--- | :--- | :--- |
| Core | 2 | Token swap, editor cleanup, state checks |
| Full | 3 | Core plus collision audit, full breakpoint and keyboard pass, docs, gate |

A 1-day path is possible if you only want the editor accent changed. I do not recommend it, because the hard-coded blue values in `editor.css` would stay and drift from the tokens.

## Risks and mitigations

| Risk | Mitigation |
| :--- | :--- |
| Teal reads as the emerald area mode | They never share a screen except the popup focus ring; keep mode icons labeled and the ring offset. Shift the area hue only if the audit finds confusion. |
| Hard-coded blues missed | Run the grep below after the swap and require zero matches outside the annotation swatch. |
| Contrast drop from blue to teal | Teal is brighter than blue. Day 3 recorded 7.17:1 on the workspace, 6.98:1 on the popover and 5.88:1 on raised cards. |
| Dead tokens left behind | Remove `--blue-*` once unreferenced, or keep only `--blue-500` as a documented drawing color. |
| Teal primary button looks like success | Success stays emerald and only appears in toasts. Do not reuse teal for success. |

## Verification command

```
grep -rn -E "3b82f6|2563eb|1d4ed8|93c5fd|59, ?130, ?246|37, ?99, ?235|accent-blue" editor popup styles content capture background.js
```

Expected after Day 2: only `editor/editor.html` line 292 (the blue drawing swatch) and any intentionally kept `--blue-500` palette token.

## Definition of done

- [x] Teal is the only action accent; no blue chrome remains.
- [x] Annotation palette, brand mark and mode hues are unchanged unless a decision above says otherwise.
- [x] Contrast is recorded on every real surface.
- [x] Every interactive state is verified on both surfaces.
- [x] Docs and the gate are updated.
