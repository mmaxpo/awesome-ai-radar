# anomalyco/opencode

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/anomalyco/opencode)

> The open source coding agent.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Open-source AI coding agent |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 232.0k |
| 🍴 **Forks** | 31.8k |
| 🐞 **Open issues + PRs** | [4.3k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0) — 2026-12-09 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 791.7 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.3**
> - **Full-session media viewer (`<leader>i`):** opening the media viewer or clicking an inline tile now collects images, attachments, generated images and mentioned videos across the entire session in the background without loading the full transcript into memory, keeping playback and zoom uninterrupted as older items load into the filmstrip.
> - **Expand/collapse scroll position:** collapsing a long summary group (from the sticky header, inline header, or command palette) now keeps the view in place instead of jumping several screens up.
> - **Low-verbosity viewport fill:** pressing `Home`, jumping via Timeline, switching to Low verbosity, or resizing the terminal taller while away from the tail now automatically loads enough pages to fill the screen when folded groups leave the first page short.
> …

### [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)
<sub>2026-12-09 · today</sub>

> **Highlights**
> - **One connection per remote MCP server**: Remote MCP servers now share one connection across all your open directories instead of opening one per directory, which with many directories open added up to hundreds of connections. Set `pool: false` on a server to opt out. ([#68977](https://github.com/anomalyco/opencode/pull/68977))
> - **Copilot Auto tiers**: Copilot Auto adds Efficiency, Balance and Intelligence variants, and models load for `COPILOT_GITHUB_TOKEN` connections. ([#63093](https://github.com/anomalyco/opencode/pull/63093), [#69152](https://github.com/anomalyco/opencode/pull/69152))
> - **Home search across the server**: Desktop Home search finds sessions by title across the whole server, not only the recent ones. ([#68892](https://github.com/anomalyco/opencode/pull/68892), [#69099](https://github.com/anomalyco/opencode/pull/69099))
> **Upgrade notes**
> - **`plugin.use` policy is stricter.** It now checks what npm actually installs, so a Git or URL plugin needs an allow rule for its exact source (`github:acme/plugin`, `git+https://…`): wildcards such as `allow acme-*` no longer match Git or URL sources, and under `deny *` they're blocked. Aliases are checked as the real package (`x@npm:pkg` as `pkg`), and a spec npm can't parse is blocked whenever any `plugin.use` deny exists. ([#69172](https://github.com/anomalyco/opencode/pull/69172))
> …

### [cli-rs-v0.1.0-preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3) — opencode-native 0.1.0-preview.3 _(pre-release)_
<sub>2026-12-08 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.2**
> - **Bounded session history and instant `Home`:** active sessions keep a sliding window of history pages instead of loading the entire transcript into memory. Pressing `Home` in a 25k-message session now jumps to the start in milliseconds without spiking memory.
> - **Eviction for background tabs and unviewed subagents:** background tabs and unviewed subagent transcripts are evicted when not in view, bringing resting memory under 100 MB on heavy multi-tab workloads.
> - **Zero-frame idle streaming and lower CPU:** streaming in a background tab no longer repaints the screen when animations are off, subagent family lookups walk each running job once, Find caches hashes instead of full text copies, and Mermaid/LaTeX fence detection avoids full layout.
> …

### [cli-rs-v0.1.0-preview.2](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.2) — opencode-native 0.1.0-preview.2 _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.1**
> - **Much lower memory and faster opens:** inline video tiles capture one still frame and close the decoder; images and thumbnails decode off the UI thread at their drawn size; long lists (like `/models`) mount only rows near the viewport and share model catalogs across directories; pending permissions and forms load once per location instead of per subagent; closed dialogs, drafts, failed terminals and unused sounds are freed; diff syntax trees are released once highlighted; tool updates and markdown hooks copy less; glibc returns freed memory on idle.
> - **Media viewer keys:** tab and session shortcuts no longer fire behind the fullscreen viewer; `←`/`→` always switch media items and `⇧←`/`⇧→` seek or pan.
> **Install**
> …

### [cli-rs-v0.1.0-preview.1](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1) — opencode-native 0.1.0-preview.1 _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **Install**
> Download the file for your computer:
> | Computer | File |
> | --- | --- |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [test(app): keep the composer mountable outside a session (#69495)](https://github.com/anomalyco/opencode/commit/c02dec9e3229ed24a4b9554a1e7af5385a83dd0c) | gsimone |
| 2026-12-09 | [chore(release): v2.5.0 (#69316)](https://github.com/anomalyco/opencode/commit/62376753f514bd5f4ca9d19e959e932d0657a62e) | github-actions[bot] |
| 2026-12-09 | [test(lab): give composer pages the session layout and location flags …](https://github.com/anomalyco/opencode/commit/e7f367cb6d4764e46b1b82e4e1efdc2a2754d374) | rekram1-node |
| 2026-12-09 | [test(app): run persistence, request-queue and offset timers on fake t…](https://github.com/anomalyco/opencode/commit/e26fec30dfcd89754c3f46c43429d9a946eee263) | rekram1-node |
| 2026-12-09 | [test(core): wait for every config watch's readiness reload (#69483)](https://github.com/anomalyco/opencode/commit/8a2ecaf585a9299c4367bfe6887401931ddd644c) | rekram1-node |
| 2026-12-09 | [test(cli): drop wall-clock races and deadlines from service, ACP and …](https://github.com/anomalyco/opencode/commit/61e1d34702c258200f356f5c5d3a5d501ea3a948) | rekram1-node |
| 2026-12-09 | [test(core): split the mutable and pinned Git package test (#69484)](https://github.com/anomalyco/opencode/commit/3d8db5b076dcf13b60f2300cae5416709b2a51ce) | rekram1-node |
| 2026-12-09 | [test(server): drop real-time waits from handoff, PTY, machine and OAu…](https://github.com/anomalyco/opencode/commit/e2205cdae351c8affabebbba243f3bbc179bfa99) | rekram1-node |
| 2026-12-09 | [test(gui-plugins): wait on signals and frozen time instead of sleeps …](https://github.com/anomalyco/opencode/commit/5633a62764bc8321f0e9b9533d72a24ae2b8fe8a) | rekram1-node |
| 2026-12-09 | [fix(app): sync composer model selector with external session model ch…](https://github.com/anomalyco/opencode/commit/1d80c29aaaddca39ec4e8c21af27483f737e0ef4) | hearnadam |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
