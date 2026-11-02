# Docs Index

Every pre-existing document in the repo, what kind of document it is, and which wiki page synthesizes it. **The wiki is the structured entry point; the files below remain the detailed, dated record.** Many of them are append-only verification logs — read the newest dated section first.

## Legend

| Type | Meaning |
| --- | --- |
| **Guide** | How a feature works / how to use or operate it — mostly current |
| **Reference** | Measurements or catalogs used during implementation |
| **Log** | Dated, append-only verification or audit record — newest section wins |
| **Policy** | Rules for contributors, releases, privacy, licensing |
| **Snapshot** | One-time evaluation at a specific commit |

## Root

| File | Type | Summary | Wiki home |
| --- | --- | --- | --- |
| [README.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/README.md) | Guide/Log | ~75 KB feature-by-feature behavior description, run instructions, limits | [Home](Home), feature pages |
| [AGENTS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/AGENTS.md) | Policy | Interface requirements; gap-tally rules | [Interface Design Guidelines](Interface-Design-Guidelines) |
| [CONTRIBUTING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/CONTRIBUTING.md) | Policy | PR process, full check list, branch protection, site rules | [Contributing and Conventions](Contributing-and-Conventions) |
| [CODE_SIGNING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/CODE_SIGNING.md) | Policy | Signing status (unsigned Windows previews; SignPath pending) | [CI/CD and Releases](CI-CD-and-Releases) |
| [PRIVACY.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/PRIVACY.md) | Policy | Local data, fonts/network requests, team server data | [Desktop App](Desktop-App), [Hosting Modes](Hosting-Modes) |
| [SECURITY.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/SECURITY.md) | Policy | Private advisory reporting | [Contributing and Conventions](Contributing-and-Conventions) |
| [PROJECT_IDEAS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/PROJECT_IDEAS.md) | Snapshot | Saved direction and resume notes (2026-10-28) | [Project Status and Roadmap](Project-Status-and-Roadmap) |
| `roadmap.json` | Reference | Implemented/remaining scope, latest verification counts | [Project Status and Roadmap](Project-Status-and-Roadmap) |
| `inspector-parity.json` | Reference | Observed inspector controls per selection type | [Interface Design Guidelines](Interface-Design-Guidelines) |
| [LICENSE](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/LICENSE) | Policy | Pixel Perfect Community License 1.0 | [Contributing and Conventions](Contributing-and-Conventions) |

## `docs/`

| File | Type | Summary | Wiki home |
| --- | --- | --- | --- |
| [Interface reference log](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/FIGMA_UI_REFERENCE.md) | Reference/Log | Recorded live measurements by feature; approved extensions | [Interface Design Guidelines](Interface-Design-Guidelines) |
| [DETACHABLE_PANELS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/DETACHABLE_PANELS.md) | Guide/Log | Parent windows, icon docks, side flyouts, saved layouts and verification | [Panel Workspace](Panel-Workspace) |
| [CAPABILITY_MATRIX.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/CAPABILITY_MATRIX.md) | Log | Status source for roadmap: engine / UI / visual / installed per capability | [Project Status and Roadmap](Project-Status-and-Roadmap), [Testing and Verification](Testing-and-Verification) |
| [TT-Design-System-Gaps.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TT-Design-System-Gaps.md) | Log | Running gap tally: A = TerritoryIQ token gaps, B = PixlPrfct limitations | [Project Status and Roadmap](Project-Status-and-Roadmap) |
| [PROJECT_EVALUATION_2026-10-30.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/PROJECT_EVALUATION_2026-10-30.md) | Snapshot | Independent-style evaluation at alpha.10 with P1/P2 findings and follow-ups | [Project Status and Roadmap](Project-Status-and-Roadmap) |
| [RELEASE_ACCEPTANCE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/RELEASE_ACCEPTANCE.md) | Log | Daily-work acceptance checks per build | [Testing and Verification](Testing-and-Verification) |
| [PERFORMANCE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/PERFORMANCE.md) | Log | 727-layer measurements and optimizations | [Testing and Verification](Testing-and-Verification), [Web Editor Architecture](Web-Editor-Architecture) |
| [PILOT_PLAN.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/PILOT_PLAN.md) | Guide | Human pilot protocol (not yet run) | [Testing and Verification](Testing-and-Verification) |
| [MCP.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/MCP.md) | Guide | Agent install, live editor, saved projects, tools, operations | [MCP Server](MCP-Server) |
| [MCP_SETUP.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/MCP_SETUP.md) | Guide | AI-assisted team server installation | [MCP Server](MCP-Server), [Self-Hosted Server](Self-Hosted-Server) |
| [SELF_HOSTING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/SELF_HOSTING.md) | Guide | Databases, internet install, Docker, accounts, security | [Self-Hosted Server](Self-Hosted-Server) |
| [ADMIN_CONSOLE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/ADMIN_CONSOLE.md) | Guide | Admin UI, authorization | [Self-Hosted Server](Self-Hosted-Server) |
| [PROJECT_DELETION.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/PROJECT_DELETION.md) | Guide | Trash, restore, permissions | [Self-Hosted Server](Self-Hosted-Server), [Cloud API and Database](Cloud-API-and-Database) |
| [TEAM_WORKFLOWS.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TEAM_WORKFLOWS.md) | Guide | Single active editor, handoff, roles, reviews | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| [TEAM_LIBRARIES.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TEAM_LIBRARIES.md) | Guide | Protected library publishing and permissions | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| [LIBRARIES.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/LIBRARIES.md) | Guide | Adding libraries to existing projects (PixlPrfct + .fig) | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| [TEAM_RELEASE_WORK.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TEAM_RELEASE_WORK.md) | Log | Alpha.14 team follow-up evidence | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| [TEAM_SIMULATION_2026-10-30.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TEAM_SIMULATION_2026-10-30.md) | Log | Synthetic multi-actor acceptance | [Teams, Libraries and Collaboration](Teams-Libraries-and-Collaboration) |
| [DESKTOP.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/DESKTOP.md) | Guide/Log | Electron build/run, per-alpha changes, privacy, security boundaries | [Desktop App](Desktop-App) |
| [SVG_ANIMATION.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/SVG_ANIMATION.md) | Guide | SVG animator workflow and boundaries | [SVG Animator](SVG-Animator) |
| [Design-file import guide](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/DESIGN_FILE_IMPORT.md) | Guide | `.fig` import support and limits | [Import: Design Files and SVG](Import-Design-Files) |
| [CSS_EDITING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/CSS_EDITING.md) | Guide | Per-layer CSS editing | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| [TEXT_EDITING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TEXT_EDITING.md) | Guide | Canvas text entry/creation behavior table | [Canvas Tools and Editing](Canvas-Tools-and-Editing) |
| [development-behaviors.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/development-behaviors.md) | Guide | Development tab JavaScript behaviors | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |
| [starter-controls.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/starter-controls.md) | Guide/Log | Native control starters | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |
| [dropdown-starter.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/dropdown-starter.md) | Guide/Log | Dropdown starter configuration | [Prototyping, Behaviors and Controls](Prototyping-Behaviors-and-Controls) |
| [PRELOADER.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/PRELOADER.md) | Guide | Startup animation | [Build System](Build-System) |
| [TERRITORY_ICON_COVERAGE.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/TERRITORY_ICON_COVERAGE.md) | Log | Icon catalog coverage (679 icons) | [Icon Library](Icon-Library) |
| [LICENSING.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/LICENSING.md) | Policy | License intent, legacy MIT/Apache versions, third-party | [Contributing and Conventions](Contributing-and-Conventions) |
| [SECURITY_CHECK_2026-10-30.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/SECURITY_CHECK_2026-10-30.md) | Snapshot | Focused local security check + audit follow-up | [CI/CD and Releases](CI-CD-and-Releases) |
| [GRID_WORKFLOW_REVIEW.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/GRID_WORKFLOW_REVIEW.md) | Log | Hands-on grid walkthrough and follow-ups | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| [frames-auto-layout-comparison.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/frames-auto-layout-comparison.md) | Reference | Measured frame/auto-layout behavior | [Layout, Auto Layout and Grid](Layout-Auto-Layout-and-Grid) |
| [grouping-comparison.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/grouping-comparison.md) | Reference | Measured grouping behavior | [Canvas Tools and Editing](Canvas-Tools-and-Editing) |
| [RIGHT_DRAWER_AUDIT.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/RIGHT_DRAWER_AUDIT.md) | Log | Inspector geometry audit | [Interface Design Guidelines](Interface-Design-Guidelines) |
| [EFFECTS_GUIDES_AUDIT.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/EFFECTS_GUIDES_AUDIT.md) | Log | Effects and layout guides audit | [Styles, Variables and Paints](Styles-Variables-and-Paints) |
| [accessibility-review-2026-10-26.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/accessibility-review-2026-10-26.md) | Snapshot | WCAG 2.1 A/AA audit and remaining work | [Testing and Verification](Testing-and-Verification) |
| `accessibility-scan-2026-10-26.json` | Reference | Raw scan output for the audit | — |
| [assets-accessibility-review.md](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/docs/assets-accessibility-review.md) | Snapshot | WCAG 2.2 AA review of Assets cards | [Components, Variants and Slots](Components-Variants-and-Slots) |
| `licenses/` | Policy | Legacy license notices | [Contributing and Conventions](Contributing-and-Conventions) |

## Maintaining this wiki

- When you add a doc under `docs/`, add a row here and link it from the relevant wiki page's **Source of truth**.
- When behavior changes, update the wiki page in the same PR as the code. Dated logs keep their history; wiki pages describe the **current** state.
- Keep page filenames stable — they are GitHub-wiki compatible (`Title-With-Dashes.md`), so `docs/wiki/` can be pushed as-is to the repository's GitHub Wiki.

## Related pages

[Home](Home) · [Repository Map](Repository-Map) · [Project Status and Roadmap](Project-Status-and-Roadmap)

## Public development journal

[Dev Log](https://ninefingerwoodshop-ops.github.io/pixlprfct/dev-log.html) is the dated release journal; [Roadmap](https://ninefingerwoodshop-ops.github.io/pixlprfct/roadmap.html) separates available work from proposed features. Source: [site/dev-log.html](https://github.com/ninefingerwoodshop-ops/pixlprfct/blob/main/site/dev-log.html).
