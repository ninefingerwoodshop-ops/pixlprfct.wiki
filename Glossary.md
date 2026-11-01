# Glossary

Terms used across the code, docs and this wiki, with the page that explains each. **If a term here disagrees with code, the code wins — fix the entry.**

## Engine and document

| Term | Definition | Page |
| --- | --- | --- |
| **Editor** | The WASM-exported Rust struct holding the document, undo/redo stacks and ID counters; the only engine entry point | [Rust Document Engine](Rust-Document-Engine) |
| **Commit pipeline** | `commit` → `commit_validated_document`: normalize, validate, resolve styles/variables, lay out, sync components, write-guard, then push history | [Rust Document Engine](Rust-Document-Engine) |
| **Snapshot** | `Editor::snapshot()` — JSON of the current document; identical to `.pixl` file content | [Document Model and File Format](Document-Model-and-File-Format) |
| **Shape** | The single record type for every layer kind (frame, group, rectangle, ellipse, text, image, line, arrow, polygon, star, pen, pencil) | [Document Model and File Format](Document-Model-and-File-Format) |
| **`.pixl`** | Project file: the verbatim `Document` JSON, `version: 2` (v1 migrates by adding Page 1); 5 MB cap | [Document Model and File Format](Document-Model-and-File-Format) |
| **`.pixllib`** | Portable library release (`format:"pixlprfct-library"`, v1) wrapping a reduced document | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Layer clipboard payload** | `{format:"pixlprfct.layers", version:1, shapes}` (MIME `application/x-pixlprfct-layers`); also the output of SVG import | [Document Model and File Format](Document-Model-and-File-Format) |
| **Write guard** | JS callback (`set_write_guard`) the engine calls before commit/undo/redo; non-empty return rejects (team leases, protected libraries) | [Rust Document Engine](Rust-Document-Engine) |
| **Text measurer** | JS callback (`set_text_measurer`) returning `[w, h, baseline]` during layout | [Rust Document Engine](Rust-Document-Engine) |
| **`layout_class`** | Engine-assigned unique CSS class per layer, used by the CSS renderer and code export | [Rendering and Export](Rendering-and-Export) |
| **ID range reservation** | `reserve_ids(start, end)` — confines new IDs to a server-assigned block (100,000 wide) during live team editing | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Library maps** | `document.libraries[].maps` — source-ID → local-ID tables for imported library content | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |

## Components

| Term | Definition | Page |
| --- | --- | --- |
| **Main component** | A frame with `component: {type:"master"}`; the source for linked instances | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Instance / instance root** | A fully materialized copy rebuilt from its main on every commit; the root is the layer where `master == source` — swap, variant switch and reset act there | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Source** | On an instance layer, the ID of the main-component layer it mirrors | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Override path** | String such as `text` or `typography.font_size` in an instance layer's `overrides`, marking values kept instead of inherited | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Instance appearance protection** | Instances may change only content/state fields (name, text, hidden, locked, control state, root position/width); appearance edits fail outside slots | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Push to main** | Applies eligible instance overrides back to the main component | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Component set** | Variant group with properties, value combinations and an optional container frame | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Component property** | Text, boolean (visibility) or slot binding exposed on a main and its instances | [Components, Variants and Slots](Components-Variants-and-Slots) |
| **Slot** | Nested frame in a main whose content instances may replace; limits are advisory | [Components, Variants and Slots](Components-Variants-and-Slots) |

## Styles, variables and paints

| Term | Definition | Page |
| --- | --- | --- |
| **Paint stack** | Ordered `appearance.fills` / `strokes` arrays (top first, ≤ 64); legacy scalar fields summarize the top paint | [Styles, Variables and Paints](Styles-Variables-and-Paints) |
| **Variable binding** | `variable_bindings` entry mapping a property path to a variable ID | [Styles, Variables and Paints](Styles-Variables-and-Paints) |
| **Mode inheritance** | Variable mode comes from the layer → ancestors → page → collection default | [Styles, Variables and Paints](Styles-Variables-and-Paints) |
| **Detach** | Removing a style/variable link while keeping the last resolved value; happens automatically on direct edit | [Styles, Variables and Paints](Styles-Variables-and-Paints) |
| **Input Base** | Preset variable collection whose tokens style starter controls | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |
| **Shared overrides** | Per-starter list of control style paths that stop inheriting from the source starter | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |

## Layout

| Term | Definition | Page |
| --- | --- | --- |
| **Hug / Fill / Fixed** | Per-axis sizing modes (`auto_layout.hug_*`, `layout_item.fill_*`, or neither) | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Automatic spacing** | `justify` = `between` / `around` / `evenly`; ignores the stored gap | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Strokes included** | `auto_layout.strokes_included` — inside strokes reserve space before padding | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Canvas stacking** | `auto_layout.canvas_stacking` (`first`/`last`) — paint and hit order only | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Absolute child** | `layout_item.absolute` — excluded from flow and hug, positioned by constraints | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Constraints** | Per-axis `min`/`max`/`center`/`stretch`/`scale` rules applied when a parent frame resizes | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Cell container** | Engine-created vertical-flex wrapper frame (`layout_item.grid_container`) occupying a grid cell or named area | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Named area** | `GridArea` binding children to a rectangular span of tracks | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Layout media** | `layout_media` breakpoint overrides from Layout CSS; evaluated against the root frame width; ignored by Canvas 2D | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| **Frame enclosure** | Drawing *or moving* a frame adopts sibling layers fully inside it (PixlPrfct extension on move) | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |

## Editor UI

| Term | Definition | Page |
| --- | --- | --- |
| **`refresh()`** | app.js routine: re-snapshot, re-render panels/inspector, schedule canvas draw, persist | [Web Editor Architecture](Web-Editor-Architecture) |
| **Gesture** | app.js object for the active pointer interaction (move, resize, rotate, marquee, node, grid-span…); previews only until pointer-up | [Canvas Tools and Editing](Canvas-Tools-and-Editing) |
| **Selection roots** | Selected IDs minus any whose ancestor is also selected | [Canvas Tools and Editing](Canvas-Tools-and-Editing) |
| **Drill / deep select** | Double-click enters one nesting level; Ctrl/Cmd-click selects the deepest hit | [Canvas Tools and Editing](Canvas-Tools-and-Editing) |
| **Editor marks** | Layers with `editor_meta.role` (section, slice, comment, annotation, measurement, spec); stripped from export by `artworkShapes` | [Rendering and Export](Rendering-and-Export) |
| **CSS canvas** | Shadow-DOM HTML/CSS rendering of the page inside the editor, used for controls, grid, breakpoints and custom CSS | [Rendering and Export](Rendering-and-Export) |
| **`compileCssScene`** | The single compiler producing both the CSS canvas and HTML/CSS exports | [Rendering and Export](Rendering-and-Export) |
| **`compositeGeometry`** | Shared pass computing content and effect bounds for all renderers | [Rendering and Export](Rendering-and-Export) |
| **Viewport renderer** | Offscreen raster cache of artwork with 256 px overscan | [Rendering and Export](Rendering-and-Export) |
| **Local draft** | Browser-stored project in `localStorage["pixlprfct.drafts.v1"]`, Web-Lock guarded, with a per-tab recovery copy | [Web Editor Architecture](Web-Editor-Architecture) |
| **Flow starting point** | Named frame (`flow_name`) offered as a start in the prototype player | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |
| **Behavior** | User JavaScript on a layer (trigger: load/click/hover/view); runs only in sandboxed preview and exports | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |

## Import

| Term | Definition | Page |
| --- | --- | --- |
| **fig-kiwi** | The binary `.fig` container; deflate/Zstandard chunks decoded with a hand-written Kiwi reader | [Import: Design Files and SVG](Import-Design-Files) |
| **Import review report** | Grouped conversion warnings shown before confirming a design-file import | [Import: Design Files and SVG](Import-Design-Files) |

## SVG Animator

| Term | Definition | Page |
| --- | --- | --- |
| **SVG Animation (design type)** | Separate document type (`design_type:"svg-animation"`) that animates imported SVG and exports SMIL; bypasses the Rust engine | [SVG Animator](SVG-Animator) |
| **Track** | Keyframes for one (element, property) pair in `svg_animation.tracks` | [SVG Animator](SVG-Animator) |
| **Keyframe easing** | Preset or cubic-Bézier `[x1,y1,x2,y2]` governing the segment *leaving* a key | [SVG Animator](SVG-Animator) |
| **Transform origin** | Per-element pivot in `svg_animation.origins` for rotate/scale | [SVG Animator](SVG-Animator) |
| **Motion path** | Route snapshot (`motion.d`) + `motionProgress` track; exported as `animateMotion` | [SVG Animator](SVG-Animator) |
| **Morph** | `d` animation between node arrays with the same topology | [SVG Animator](SVG-Animator) |
| **Interaction trigger** | Export start mode `load` / `hover` / `click`; hover/click embed a tiny SVG-scoped player | [SVG Animator](SVG-Animator) |
| **pxv IDs** | Stable element IDs (`pxv<n>`) assigned by `sanitizeSvg` and referenced by tracks | [SVG Animator](SVG-Animator) |

## Teams, hosting and storage

| Term | Definition | Page |
| --- | --- | --- |
| **Workspace** | `?workspace=` scope: `personal`, `org:<id>`, `team:<id>` | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Owner key** | `documents.owner` value (`user:`/`org:`/`team:` prefix; raw user ID on Sites) | [Cloud API and Database](Cloud-API-and-Database) |
| **File role** | Per-file access: none, viewer, commenter, editor (owner derived) | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Editing lease** | 90-second single-editor token (`x-pixl-edit-token`) required to save in handoff mode | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Handoff** | Transferring the lease to a teammate who requested it | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Edit together (live mode)** | `editing_mode='live'`: ~1 s polling with server-side three-way field merge; no CRDT | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Write fence** | SQL `EXISTS` conditions that re-verify lease, policy revision and membership at commit time | [Self-Hosted Server](Self-Hosted-Server) |
| **Policy revision** | `document_collaboration.revision`; bumped by sharing changes, invalidating leases and live tokens | [Self-Hosted Server](Self-Hosted-Server) |
| **Automatic checkpoint** | `document_versions` row (`kind='automatic'`) of the previous save, at most every 5 minutes | [Cloud API and Database](Cloud-API-and-Database) |
| **Content-addressed body** | Document body > 1.5 MB stored once by SHA-256, referenced as `@pixlprfct-r2:<hash>` | [Cloud API and Database](Cloud-API-and-Database) |
| **Library link** | Entry in `doc.libraries[]` tying a consumer file to a library release | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Author-approved overrides** | `editor_meta.library_overrides` flags (properties, sizing, variants) a library author enables for consumers | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Device library** | Library release stored in IndexedDB `pixlprfct.libraries.v1` (workspace `local`) | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| **Installation administrator** | Verified account whose email equals `PIXL_ADMIN_EMAIL`; gates `/api/installation/*` | [Self-Hosted Server](Self-Hosted-Server) |
| **vinext** | Vite implementation of the Next.js app router used for the Sites/Cloudflare app | [Build System](Build-System) |
| **Execution profile** | `portable` or `managed-linux` (`.sites-runtime/execution-profile.json`) selecting how Sites installs/builds run | [Build System](Build-System) |

## Desktop

| Term | Definition | Page |
| --- | --- | --- |
| **`pixlprfct://app`** | Privileged custom protocol serving bundled editor assets with a CSP | [Desktop App](Desktop-App) |
| **Workspace partition** | Per-origin persistent Electron session (`persist:pixlprfct-local`, `persist:workspace-<hash>`) | [Desktop App](Desktop-App) |
| **Team server connection** | Desktop window on a validated HTTPS/loopback self-hosted origin, with no native bridge | [Desktop App](Desktop-App) |
| **Update feed** | Squirrel.Mac JSON feed URL embedded at build time (`PIXL_UPDATE_URL`); Mac release builds only | [Desktop App](Desktop-App) |
| **Signing modes** | `test`, `signed`, `release`, `app-store` in `scripts/desktop/signing.mjs` | [CI/CD and Releases](CI-CD-and-Releases) |
| **BUILD-PROVENANCE.json** | Windows prerelease record of repo, commit, run URL, platform and signing status | [CI/CD and Releases](CI-CD-and-Releases) |

## MCP and agents

| Term | Definition | Page |
| --- | --- | --- |
| **Live session (`live:<uuid>`)** | MCP session routed over the loopback bridge to an open editor | [MCP Server](MCP-Server) |
| **File session (`file:<uuid>`)** | Saved `.pixl` loaded into a headless WASM engine inside the MCP process | [MCP Server](MCP-Server) |
| **Editor bridge** | WebSocket server `ws://127.0.0.1:<port>/bridge` (default 4317) pairing editors with an MCP server | [MCP Server](MCP-Server) |
| **Pairing code** | 43-character random token entered in a browser editor; rotates each server restart | [MCP Server](MCP-Server) |
| **Scoped token** | HMAC-SHA256(origin) keyed by the pairing code, given to desktop renderers via discovery | [MCP Server](MCP-Server) |
| **Discovery record** | Private `~/.pixlprfct/mcp/<uuid>.json` announcing a running bridge | [MCP Server](MCP-Server) |
| **Revision (MCP)** | Opaque `epoch:counter` string every mutation must supply; changes on content edits only | [MCP Server](MCP-Server) |
| **Build batch** | Atomic list of 1–200 operations applied on a scratch `Editor` as one undo step | [MCP Server](MCP-Server) |
| **`$ref` / `as`** | Names a batch operation's result (`as`) and references it later (`{"$ref":"name"}`) | [MCP Server](MCP-Server) |
| **Engine command catalog** | `web/editor-api.js` — generated `engineCommands` + `modelReference` (100 commands, 51 models) | [MCP Server](MCP-Server) |
| **Installation operator** | Opt-in MCP tools (`--installation`) that configure, migrate, start and back up a self-hosted server | [MCP Server](MCP-Server) |

## Icons and testing

| Term | Definition | Page |
| --- | --- | --- |
| **PixlPrfct Icons / `pxi`** | MIT icon font and CSS prefix (`pxi pxi-<name> pxi-<weight>`); weights map to stroke widths 1 / 1.5 / 2.5 | [Icon Library](Icon-Library) |
| **Territory Track icon manifest** | `territory-track.json` mapping Territory Track web/iOS icon references to PixlPrfct icons | [Icon Library](Icon-Library) |
| **cloudDatabase shim** | `tests/cloud-db.mjs` — `node:sqlite` presented as a D1 binding with Drizzle migrations applied | [Testing and Verification](Testing-and-Verification) |
| **Responsiveness gate** | Playwright 727-layer test requiring p95 < 100 ms edit-to-second-frame | [Testing and Verification](Testing-and-Verification) |
| **B-items** | Numbered PixlPrfct limitations (B1–B39) in the gap tally | [Project Status and Roadmap](Project-Status-and-Roadmap) |

## Related pages

[Home](Home) · [Architecture Overview](Architecture-Overview) · [Repository Map](Repository-Map)
