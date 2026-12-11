# Screen Snap: 29-Day Feature Plan

Plan for building new features on top of Screen Snap (Chrome MV3 extension).

- **Schedule:** one rest/catch-up day per cycle. Work ran a day ahead from Day 10,
  so after Day 6 the rest days are Day 13, Day 19 and Day 26.
- **Working days:** 24, of which Day 9 (paste / drop image) was skipped and is still unimplemented.

> Timeline note: Day 12 (delayed capture) shipped early and Day 11 shipped ahead of it,
> so the schedule from Day 10 onward moved one day earlier.
> Day 17 (copy as Markdown / base64) was dropped, so later days were renumbered 17-29.

## Status

See [progress-tracker.md](progress-tracker.md) for the live checklist. Week 1 is complete, and several Week 2 to Week 4 items have shipped.

## Files
| File | Days | Theme |
| :--- | :--- | :--- |
| [00-roadmap-overview.md](00-roadmap-overview.md) | 1-29 | Roadmap and milestones |
| [week-1-annotation-tools.md](week-1-annotation-tools.md) | 1-7 | New drawing tools |
| [week-2-capture-modes.md](week-2-capture-modes.md) | 8-14 | New ways to capture |
| [week-3-export-sharing.md](week-3-export-sharing.md) | 15-20 | Save, export, share |
| [week-4-advanced-editing.md](week-4-advanced-editing.md) | 21-27 | Beautify and edit |
| [week-5-productivity-release.md](week-5-productivity-release.md) | 28-29 | Settings and v2.0 release |
| [progress-tracker.md](progress-tracker.md) | 1-29 | Checklist |

## Related Docs
- [design-direction.md](design-direction.md): UI direction, palette, typography and motion.

## Already Available When This Plan Started (not in scope)
Viewport and window capture, rectangle/arrow/text, colors, stroke sizes,
undo/redo, URL + timestamp header, copy to clipboard.

## Daily Format
Each day lists a goal, tasks, files touched and done criteria.

## Ground Rules
- Keep the extension 100% local (no telemetry).
- Add new permissions only when a feature needs them, and note it in the README.
- Update the README shortcut table whenever a shortcut is added.
- Test every feature in Chrome after load-unpacked reload.
