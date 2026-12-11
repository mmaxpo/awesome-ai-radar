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
| ⭐ **Stars** | 232.5k |
| 🍴 **Forks** | 31.9k |
| 🐞 **Open issues + PRs** | [4.3k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 61% · MDX 22% · Rust 16% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) — 2026-12-09 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 803.8 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) — opencode-native 0.1.0-preview.6 _(pre-release)_
<sub>2026-12-11 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.5**
> - **Unified subagent popup & child session chrome:** replaces the inline bottom drawer with a floating 4-tab popup (`Subagents`, `Shell`, `Scripts`, `Terminals`; `←`/`→` or `Tab`/`Shift+Tab`, `space` fold, live type-to-filter, `ctrl+f` failed / `ctrl+a` all, two-press `ctrl+d` deepest-first stop). Child sessions hide the prompt for a `Parent › Title` (`k/N`) breadcrumb on top and a half-cell padded status/model bar at the bottom; permission prompts and forms hoist requests from nested subagents at any depth; the footer collapses background work into one priority pill.
> - **Layout, scroll & throughput fixes:** moves footers onto the terminal's last row, fixes phantom blank bottom rows when switching back to a scrolled session (and wheel-up sticky scroll from message navigation), stops `tok/s` spiking on burst token delivery or hidden reasoning, avoids placeholder rows for zero-height plugin slots, and adds the `ctrl+b` background hint for running Code Mode script jobs.
> - **Plugins & runtime:** moves script plugins onto upstream `psychoscript 0.6.0` with no forks, shuts down an idle Bun plugin host after 10 seconds, moves `malloc_trim` off the UI thread, stops `Mount::draw` cloning unchanged frames, waits the full 11.5-second shutdown deadline before `SIGKILL`, and explains unsupported CPUs instead of a bare `Illegal instruction`.
> …

### [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) — opencode-native 0.1.0-preview.5 _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.4**
> - **Built-in self-updater (`opencode-native update` / `upgrade`):** verifies `SHA256SUMS` and atomically replaces both `opencode-native` and its bundled `opencode` server across Linux, macOS and Windows (supports `--check` and explicit target versions; also fixes stale-server detection on Linux when the bundled `opencode` is replaced while running).
> - **Footer & sign-in polish:** hides bare `agents` / `commands` hints in the prompt footer when their shortcuts are unbound; treats company identity sign-ins as shared in `/connect`; displays OAuth sign-in notices in `auth login`; shows interrupted Code Mode sub-calls separately from errors and cuts reverts by position.
> - **Bundled server:** updated from `opencode 2.5.0` to **`opencode 2.5.1`**.
> …

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
<sub>2026-12-09 · 2d ago</sub>

> **Highlights**
> - **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
> - **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))
> **Core**
> **Improvements**
> - Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
> …

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · 2d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.3**
> - **Full-session media viewer (`<leader>i`):** opening the media viewer or clicking an inline tile now collects images, attachments, generated images and mentioned videos across the entire session in the background without loading the full transcript into memory, keeping playback and zoom uninterrupted as older items load into the filmstrip.
> - **Expand/collapse scroll position:** collapsing a long summary group (from the sticky header, inline header, or command palette) now keeps the view in place instead of jumping several screens up.
> - **Low-verbosity viewport fill:** pressing `Home`, jumping via Timeline, switching to Low verbosity, or resizing the terminal taller while away from the tail now automatically loads enough pages to fill the screen when folded groups leave the first page short.
> …

### [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)
<sub>2026-12-09 · 2d ago</sub>

> **Highlights**
> - **One connection per remote MCP server**: Remote MCP servers now share one connection across all your open directories instead of opening one per directory, which with many directories open added up to hundreds of connections. Set `pool: false` on a server to opt out. ([#68977](https://github.com/anomalyco/opencode/pull/68977))
> - **Copilot Auto tiers**: Copilot Auto adds Efficiency, Balance and Intelligence variants, and models load for `COPILOT_GITHUB_TOKEN` connections. ([#63093](https://github.com/anomalyco/opencode/pull/63093), [#69152](https://github.com/anomalyco/opencode/pull/69152))
> - **Home search across the server**: Desktop Home search finds sessions by title across the whole server, not only the recent ones. ([#68892](https://github.com/anomalyco/opencode/pull/68892), [#69099](https://github.com/anomalyco/opencode/pull/69099))
> **Upgrade notes**
> - **`plugin.use` policy is stricter.** It now checks what npm actually installs, so a Git or URL plugin needs an allow rule for its exact source (`github:acme/plugin`, `git+https://…`): wildcards such as `allow acme-*` no longer match Git or URL sources, and under `deny *` they're blocked. Aliases are checked as the real package (`x@npm:pkg` as `pkg`), and a spec npm can't parse is blocked whenever any `plugin.use` deny exists. ([#69172](https://github.com/anomalyco/opencode/pull/69172))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(core): keep the saved REPL when one of its blobs can't be read (#…](https://github.com/anomalyco/opencode/commit/3db2609c0ae54ce8df5301ec43bc7d99aa80d17a) | rekram1-node |
| 2026-12-11 | [refactor(ai-rs): remove dead native_keys and native_field lists (#70235)](https://github.com/anomalyco/opencode/commit/8d978f58c2c1cd28d42c056bbb5ff019dc4ac982) | rekram1-node |
| 2026-12-11 | [refactor(ai): derive Cohere known events and make addUsage exhaustive…](https://github.com/anomalyco/opencode/commit/4e1f6a887fd94444f66c8b748f5d4f3fee549d4e) | rekram1-node |
| 2026-12-11 | [fix(core): compress and decompress REPL snapshots off the main thread…](https://github.com/anomalyco/opencode/commit/df5134bd551fb7c618f33b00abd51756d5320035) | rekram1-node |
| 2026-12-11 | [fix(ai-rs): set MSRV rust-version to 1.88 for let-chains (#70160)](https://github.com/anomalyco/opencode/commit/70779bdcf4c6d3011536994f70db44e02aeb1d5a) | rekram1-node |
| 2026-12-11 | [fix(ai): forward body and HTTP query params on media prepare uploads …](https://github.com/anomalyco/opencode/commit/f4ea3f357b6ce2751c09f0cc4866747ab35a16e6) | rekram1-node |
| 2026-12-11 | [feat(ai): send audio input on OpenAI Responses (#70188)](https://github.com/anomalyco/opencode/commit/0145b9a97133675b0e43acc9816846a96f254597) | rekram1-node |
| 2026-12-11 | [fix(ai-rs): forward Venice typed promptCacheKey option (#70191)](https://github.com/anomalyco/opencode/commit/1a158cd915681111e95217caa3a7ba0ef2d6bcea) | rekram1-node |
| 2026-12-11 | [fix(ai-rs): forget idle WebSocketPool sessions after idle close (#70227)](https://github.com/anomalyco/opencode/commit/5e104b2f160a37cbd7f9f06d582ed65ffe69c187) | rekram1-node |
| 2026-12-11 | [refactor(ai): deduplicate fetch bridge, cause-chain, and transport er…](https://github.com/anomalyco/opencode/commit/f007116b1532c4909bacc5724f7dea752850d2ec) | rekram1-node |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
