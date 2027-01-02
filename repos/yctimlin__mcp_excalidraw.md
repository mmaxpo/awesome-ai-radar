# yctimlin/mcp_excalidraw

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/yctimlin/mcp_excalidraw)

> MCP server and Claude Code skill for Excalidraw — programmatic canvas toolkit to create, edit, and export diagrams via AI agents with real-time canvas sync.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Excalidraw MCP server: agents draw diagrams |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 2.8k |
| 🍴 **Forks** | 327 |
| 🐞 **Open issues + PRs** | [43](https://github.com/yctimlin/mcp_excalidraw/issues) |
| 💻 **Languages** | TypeScript 68% · JavaScript 31% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-03-16 |
| 📦 **Latest release** | [v2.2.1](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.2.1) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3.5 MB |
| 🌐 **Website** | https://mcp-excalidraw-landing.vercel.app/ |

## 📦 Recent releases

### [v2.2.1](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.2.1) — v2.2.1 — More Reliable Arrows, Labels & Canvas Editing
<sub>2026-12-31 · 2d ago</sub>

> - **Edit imported diagrams.** Rename a shape or change a connector label and the next export includes the new text. Multiline labels resize around their centers. Moving a shape brings its bound text and arrows along. ([#169](https://github.com/yctimlin/mcp_excalidraw/pull/169), thanks @ruixingshi)
> - **Keep arrows on course.** Bound arrows retain intermediate waypoints. Elbow arrows keep their right angles when you move or resize a connected shape. ([#153](https://github.com/yctimlin/mcp_excalidraw/pull/153), thanks @ldele, and [#172](https://github.com/yctimlin/mcp_excalidraw/pull/172))
> - **Draw lines and arrows to size.** Unbound lines and arrows use the supplied width and height when you omit `points`. Bind just one end of an arrow and the free end stays where you placed it. ([#167](https://github.com/yctimlin/mcp_excalidraw/pull/167), thanks @mvanhorn, and [#170](https://github.com/yctimlin/mcp_excalidraw/pull/170))
> - **Use the compact canvas toolbar.** Press `Ctrl+Alt+S` to sync or `Ctrl+Alt+Backspace` to open the clear confirmation. On macOS, use `⌘⌥S` or `⌘⌥Delete`. ([#156](https://github.com/yctimlin/mcp_excalidraw/pull/156), thanks @codewarnab)
> - **Restart a durable canvas in Docker.** After an unclean shutdown, the server can reclaim a stale lock when the container reuses its PID. Keep one writer per data directory. ([#162](https://github.com/yctimlin/mcp_excalidraw/pull/162), thanks @RamiNoodle733)
> - **Limit Obsidian decompression.** Imports reject compressed drawing blocks that expand beyond 10 MiB. ([#159](https://github.com/yctimlin/mcp_excalidraw/pull/159), thanks @adembilge)
> …

### [v2.2.0](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.2.0)
<sub>2026-11-10 · 1mo ago</sub>

> **Features**
> - **Act on the selection:** `get_selection` (MCP) and `selection` (CLI) return the IDs selected in the most recently active canvas tab. (#149, thanks @Totopo27; requested in #147 by @fgeierst)
> - **Editable PNGs:** export a PNG with the scene embedded (`--embed-scene` / `embedScene: true`, PNG only, off by default) and import or `render` it later. One `.excalidraw.png` file is both the README preview and the editable source. (#132, thanks @FortniteGamer747)
> - **Durable canvas (opt-in):** set `EXCALIDRAW_DATA_DIR` to keep elements, image files and named snapshots across canvas restarts. Each change is saved to disk before it is acknowledged, and one process owns the directory at a time. Unset, nothing changes. (#130, thanks @IndelibleVivi; #133)
> - **Self-hosted share links:** `share` / `export_to_excalidraw_url` can upload to your own Excalidraw instance via `EXCALIDRAW_SHARE_UPLOAD_URL` and `EXCALIDRAW_SHARE_BASE_URL`. Defaults still go to excalidraw.com. (#138, thanks @j2ali)
> **Fixes**
> …

### [v2.1.2](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.1.2)
<sub>2026-10-04 · 3mo ago</sub>

> **Fixes**
> - **Snapshot restore and import are atomic:** a rejected restore or replace-import no longer wipes the canvas. Native frames now restore, import, export and can be created through the CLI and MCP. (#101, thanks @sanjayy0612; #120)
> - **One label per shape:** updating or renaming a labelled shape while a canvas tab is open no longer stacks duplicate labels. (#121, thanks @sdrshn-nmbr)
> - **Dropped images survive reload:** the tab uploads image files on sync (only new ones), so they persist and appear in exports and headless screenshots. (#122, thanks @appdesigngeeks)
> - **No more clipped text:** the canvas tab loads Excalidraw's fonts before sizing text, so labels and text fit their boxes. (#123, #124)
> Also: the README was audited end to end against the code (headless screenshots, network use, environment variables, frames, tests).
> …

### [v2.1.1](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.1.1)
<sub>2026-10-04 · 3mo ago</sub>

> **Fixes**
> - **Exports always load:** valid order keys, so saved scenes with more than about 45 labelled shapes no longer fail with `invalid order key`. Free text exports left/top aligned, like the canvas. (#115, thanks @fernandovmacedo)
> - **No more drift on sync:** center- and right-aligned text, labels on arrows, and arrows no longer move or shrink each time an open canvas tab syncs. Text `x`/`y` is always the top-left corner. (#116, thanks @hidinginabunker)
> - **Canvas library:** installs from libraries.excalidraw.com work, the library persists across reloads, and labels re-wrap when their shape is resized through the API. (#113, thanks @lukemariano)
> ```
> npx -y mcp-excalidraw-server@2.1.1
> …

### [v2.1.0](https://github.com/yctimlin/mcp_excalidraw/releases/tag/v2.1.0) — v2.1.0 — Headless Rendering
<sub>2026-10-03 · 3mo ago</sub>

> **What's Changed**
> * Dev by @yctimlin in https://github.com/yctimlin/mcp_excalidraw/pull/11
> * Support windows by @PhantomPayne in https://github.com/yctimlin/mcp_excalidraw/pull/13
> * Fix MCP delete/update methods and add frontend sync functionality by @Songmengdi in https://github.com/yctimlin/mcp_excalidraw/pull/19
> * Dev by @yctimlin in https://github.com/yctimlin/mcp_excalidraw/pull/21
> * docs: set figure aligned by @ctchen222 in https://github.com/yctimlin/mcp_excalidraw/pull/25
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [fix: hide the PNG worker's console window on Windows (#174)](https://github.com/yctimlin/mcp_excalidraw/commit/842877e2e4a549bdd76305c8287d8c827e683fd0) | msetsma |
| 2027-01-02 | [fix: refuse a stale tab's sync so it cannot wipe newer canvas changes…](https://github.com/yctimlin/mcp_excalidraw/commit/04a45164022215b73c2a09a5e8cfbf1da1ba702b) | codewarnab |
| 2026-12-31 | [chore: release 2.2.1 (#173)](https://github.com/yctimlin/mcp_excalidraw/commit/20f49571865503500ab2be8ae55f69f6ba8db02e) | yctimlin |
| 2026-12-31 | [fix: keep elbow arrows orthogonal when bound shapes move or resize (#…](https://github.com/yctimlin/mcp_excalidraw/commit/70c0a221308e37fddd237f1e073c91311585977b) | yctimlin |
| 2026-12-31 | [Fix stale labels and arrow endpoints after editing an imported scene …](https://github.com/yctimlin/mcp_excalidraw/commit/ed0abbc68966eb165c8a287875aae67045a0a425) | ruixingshi |
| 2026-12-29 | [fix: preserve the free endpoint of partially bound arrows (#165) (#170)](https://github.com/yctimlin/mcp_excalidraw/commit/83b7989cbe623c7148531da6fe027b33978029f5) | yctimlin |
| 2026-12-28 | [fix: give unbound arrows and lines points from their width and height…](https://github.com/yctimlin/mcp_excalidraw/commit/62ced4fb2b59520284f2fd7dfca3c8697a0c62ed) | mvanhorn |
| 2026-12-28 | [fix: reclaim a stale canvas lock that names the server's own PID (#162)](https://github.com/yctimlin/mcp_excalidraw/commit/4b1e8a340dbcdf2e2ff8948b306e60db6bdd3831) | RamiNoodle733 |
| 2026-12-23 | [Compact canvas toolbar with SVG icons and keyboard shortcuts (#156)](https://github.com/yctimlin/mcp_excalidraw/commit/891b02d3425c4bda09b70dcc1232da5eb06b5180) | codewarnab |
| 2026-12-23 | [fix: cap Obsidian lz-string decompression at 10 MiB (#159)](https://github.com/yctimlin/mcp_excalidraw/commit/bc1c656fe777afc0cdea770c069f2d20f6c67e9b) | adembilge |

[See all commits ↗](https://github.com/yctimlin/mcp_excalidraw/commits)

## ⬇️ Get it

```bash
git clone https://github.com/yctimlin/mcp_excalidraw.git
```
