# Figma Parity Requirements

**PixlPrfct must look and behave like Figma's current Design UI for every equivalent tool — measured against the live Figma interface, not approximated.** This is a standing product requirement recorded in [AGENTS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/AGENTS.md) and [FIGMA_UI_REFERENCE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/FIGMA_UI_REFERENCE.md). PixlPrfct keeps its own logo and branding, and may add tools Figma doesn't have, but those additions extend the familiar foundation rather than redesigning it.

## At a glance

| | |
| --- | --- |
| **Rule source** | [AGENTS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/AGENTS.md) (binding for humans and AI agents) |
| **Measurements log** | [docs/FIGMA_UI_REFERENCE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/FIGMA_UI_REFERENCE.md) — dated, per-feature reference observations |
| **Machine-readable status** | `inspector-parity.json` (observed Figma inspector controls by selection type), `roadmap.json` |
| **Design tokens** | `web/ui-colors.css`, `ui-spacing.css`, `ui-radii.css`, `ui-typography.css`, `ui-shadows.css`, `ui-states.css`, `ui-motion.css` |
| **Gap tally** | [docs/TT-Design-System-Gaps.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TT-Design-System-Gaps.md) (B-numbered items) |
| **Audits** | [RIGHT_DRAWER_AUDIT.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/RIGHT_DRAWER_AUDIT.md), [EFFECTS_GUIDES_AUDIT.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/EFFECTS_GUIDES_AUDIT.md), [frames-auto-layout-comparison.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/frames-auto-layout-comparison.md), [grouping-comparison.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/grouping-comparison.md) |

## The rules (from AGENTS.md)

1. **Inspect the live Figma UI before implementing or changing an equivalent tool.** Use screenshots and rendered measurements: layout, dimensions, spacing, typography, icon shapes, placement, states, interactions.
2. **No invented panels or simplified layouts.** Example called out explicitly: Motion uses a **full-width docked timeline** with tracks and a time ruler; animation properties belong in the **right inspector**, not in a floating card.
3. **Visual match ≠ feature complete.** Controls must work. Never present placeholders as finished, never claim exact parity without verification.
4. **Keep equivalent tools visually consistent with Figma.** New PixlPrfct-only tools build on the same foundation.
5. **Use the shared custom dropdown and input components** (`web/inspector-settings.js` — `numberField`, `settingRow`, `settingsMenu`, `colorField` — and `web/inspector-dropdown.js`). **No browser-native visible `<select>` menus.** Code may still create `<select>` elements; `installInspectorDropdowns()` hides them behind a custom trigger and one shared popover listbox.
6. **Figma dark palette everywhere** — projects, account/setup, editor chrome, dialogs, popovers. **Document paint colors are independent of the UI theme.**
7. **PixlPrfct logo and branding**, never Figma's.

A second standing rule governs the gap tally: keep `docs/TT-Design-System-Gaps.md` current; never delete completed entries — check/strike them and append a dated resolution with evidence; distinguish local fixes from shipped changes and workarounds from full resolution. TerritoryIQ app/design-file work is tracked separately from PixlPrfct fixes.

## Design tokens

All chrome styling flows through CSS custom properties. Document artwork never reads these tokens.

| Token file | Key values |
| --- | --- |
| `ui-colors.css` | `--ui-workspace #1e1e1e`, `--ui-surface #2c2c2c`, `--ui-field #383838`, `--ui-hover`/`--ui-border #444444`, `--ui-border-hover #666666`, text `#eeeeee` / strong `#ffffff` / muted `#b3b3b3`, `--ui-accent #0d99ff`, `--ui-selected #35465a`, `--ui-instance #80caff`, variable purple `#d6bbfb`, plus danger/warning/success pairs |
| `ui-spacing.css` | 4/8/12/16/24 px scale (`--ui-space-1…6`), `--ui-control-height 28px`, `--ui-icon-button 24px`, `--ui-section-height 48px` |
| `ui-radii.css` | control 6px, menu 8px, dialog 12px |
| `ui-typography.css` | Inter, 11px body, 10px caption, 14px title; weights 400/500/600 |
| `ui-motion.css` | 120ms fast, 160ms enter, `cubic-bezier(.2,0,0,1)` |
| `ui-shadows.css`, `ui-states.css` | Elevation and hover/focus/selected/disabled states |

Selectors in these files scope to chrome containers (`.navigation-rail`, `.left-panel`, `.right-panel`, `.toolbox`, `dialog`, `.paint-popover`, menus). When you add a new chrome surface, add it to those selector lists rather than hard-coding colors.

## Reference measurements worth knowing

These are recorded observations at specific viewports — recheck the live UI rather than treating them as universal constants.

| Surface | Observation (source: FIGMA_UI_REFERENCE.md) |
| --- | --- |
| Bottom toolbelt | Groups: Move (Move/Hand/Scale), Region (Frame/Section/Slice), Shape (Rectangle/Line/Arrow/Ellipse/Polygon/Star/Image), Creation (Pen/Pencil), Type (Text/Text on path), Code, Comment, Actions, plus Draw/Design/Motion/Dev Mode segment. Plugins excluded by request. |
| Motion dock | Full-width bottom dock, 200px default height, 48px controls/ruler header, resize handle + collapse, left track column aligned with left sidebar, playhead + blue scrubber, zoom bottom-right; Motion inspector holds Animations / Transform / Layout / Appearance with keyframe diamonds |
| Paint picker | 240px wide, 12px corners, 40px header, 41px paint-mode toolbar, 16px inset, 208px square spectrum, 24px fields, 16px swatches in 9 columns with 8px gaps; editing a gradient stop opens a second picker to the left |
| Shell (1330×924) | 56px navigation rail; 240px file panel; 240px inspector |
| SVG Animator (1800×965) | ~200px dock, 48px controls/ruler, 296px track column, 241px inspector |

## Intentional extensions (approved deviations)

The reference doc records where the user explicitly asked to diverge. Treat these as requirements, not bugs:

| Extension | Why |
| --- | --- |
| Right-drawer section **label-click collapse/expand**, no chevrons | Explicit request (2026-10-29). Collapsing never disables properties; header "+" actions stay independent and reveal the section. |
| **Layout header menu** with *Flexbox* and *CSS Grid* | Explicit request; Grid tools live inside Layout and collapse with it |
| **Frame enclosure on move** (dragging a frame over layers adopts them) | Figma only adopts on draw; PixlPrfct does both by request. Only fully enclosed, visible, unlocked sibling trees are adopted. |
| Set-label collision safeguard | PixlPrfct-only behavior to avoid overlapping variant-set labels |
| Review threads, page/layer comment links, presence avatars and cursors | Team features beyond the inspected reference |
| SVG Animator selection Start/Duration, reuse, reverse, snapping guide, prev/next keyframe items | SVG-workspace extensions built on the Motion dock |

## How to do a parity change

```mermaid
flowchart TD
  A[Pick the Figma-equivalent surface] --> B[Inspect live Figma at a recorded viewport + dark theme]
  B --> C[Record measurements/screenshots<br/>append dated section to FIGMA_UI_REFERENCE.md]
  C --> D[Implement with shared tokens + shared controls<br/>no native select, no new palette]
  D --> E[Browser-verify states: hover, selected, keyboard, resize, persistence]
  E --> F[Update/approve Playwright screenshot baseline on macOS 15]
  F --> G[Record evidence; update CAPABILITY_MATRIX / roadmap.json /<br/>TT gap tally without claiming full parity]
```

Checklist:

- Compare at the **same viewport and theme**; check expanded/collapsed, hover/selected, keyboard, resizing, scrolling/zooming, mode switching and persistence.
- Prefer measurements (DOM boxes) plus screenshots; record which you used.
- Keep reference screenshots in `.local/` (gitignored) — never commit screenshots of reference products or private designs (see [CONTRIBUTING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/CONTRIBUTING.md) "Product site").
- Wording: "verified for the inspected layout/workflow" — never "pixel-perfect" or "full parity" without exhaustive matched-state evidence.

## Known open parity gaps (2026-10-30 snapshot)

From `roadmap.json` `remaining` and the project evaluation: complete measured visual/workflow parity; rich text and links; masks and Boolean operations; advanced corner smoothing and slices; Smart Animate and drag/scroll prototype interactions; full variable/style picker metadata workflows; exhaustive set-label placement; Pages list placement differences noted in the evaluation. See [Project Status and Roadmap](Project-Status-and-Roadmap).

## Related pages

[Web Editor Architecture](Web-Editor-Architecture) · [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) · [SVG Animator](SVG-Animator) · [Testing and Verification](Testing-and-Verification) · [Contributing and Conventions](Contributing-and-Conventions)

## Source of truth

[AGENTS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/AGENTS.md), [FIGMA_UI_REFERENCE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/FIGMA_UI_REFERENCE.md), `inspector-parity.json`, `web/ui-*.css`, [TT-Design-System-Gaps.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TT-Design-System-Gaps.md).
