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
| ⭐ **Stars** | 232.3k |
| 🍴 **Forks** | 31.8k |
| 🐞 **Open issues + PRs** | [4.3k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 22% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) — 2026-12-09 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 791.0 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) — opencode-native 0.1.0-preview.5 _(pre-release)_
<sub>2026-12-10 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.4**
> - **Built-in self-updater (`opencode-native update` / `upgrade`):** verifies `SHA256SUMS` and atomically replaces both `opencode-native` and its bundled `opencode` server across Linux, macOS and Windows (supports `--check` and explicit target versions; also fixes stale-server detection on Linux when the bundled `opencode` is replaced while running).
> - **Footer & sign-in polish:** hides bare `agents` / `commands` hints in the prompt footer when their shortcuts are unbound; treats company identity sign-ins as shared in `/connect`; displays OAuth sign-in notices in `auth login`; shows interrupted Code Mode sub-calls separately from errors and cuts reverts by position.
> - **Bundled server:** updated from `opencode 2.5.0` to **`opencode 2.5.1`**.
> …

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
<sub>2026-12-09 · yesterday</sub>

> **Highlights**
> - **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
> - **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))
> **Core**
> **Improvements**
> - Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
> …

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.3**
> - **Full-session media viewer (`<leader>i`):** opening the media viewer or clicking an inline tile now collects images, attachments, generated images and mentioned videos across the entire session in the background without loading the full transcript into memory, keeping playback and zoom uninterrupted as older items load into the filmstrip.
> - **Expand/collapse scroll position:** collapsing a long summary group (from the sticky header, inline header, or command palette) now keeps the view in place instead of jumping several screens up.
> - **Low-verbosity viewport fill:** pressing `Home`, jumping via Timeline, switching to Low verbosity, or resizing the terminal taller while away from the tail now automatically loads enough pages to fill the screen when folded groups leave the first page short.
> …

### [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)
<sub>2026-12-09 · yesterday</sub>

> **Highlights**
> - **One connection per remote MCP server**: Remote MCP servers now share one connection across all your open directories instead of opening one per directory, which with many directories open added up to hundreds of connections. Set `pool: false` on a server to opt out. ([#68977](https://github.com/anomalyco/opencode/pull/68977))
> - **Copilot Auto tiers**: Copilot Auto adds Efficiency, Balance and Intelligence variants, and models load for `COPILOT_GITHUB_TOKEN` connections. ([#63093](https://github.com/anomalyco/opencode/pull/63093), [#69152](https://github.com/anomalyco/opencode/pull/69152))
> - **Home search across the server**: Desktop Home search finds sessions by title across the whole server, not only the recent ones. ([#68892](https://github.com/anomalyco/opencode/pull/68892), [#69099](https://github.com/anomalyco/opencode/pull/69099))
> **Upgrade notes**
> - **`plugin.use` policy is stricter.** It now checks what npm actually installs, so a Git or URL plugin needs an allow rule for its exact source (`github:acme/plugin`, `git+https://…`): wildcards such as `allow acme-*` no longer match Git or URL sources, and under `deny *` they're blocked. Aliases are checked as the real package (`x@npm:pkg` as `pkg`), and a spec npm can't parse is blocked whenever any `plugin.use` deny exists. ([#69172](https://github.com/anomalyco/opencode/pull/69172))
> …

### [cli-rs-v0.1.0-preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3) — opencode-native 0.1.0-preview.3 _(pre-release)_
<sub>2026-12-08 · 2d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.2**
> - **Bounded session history and instant `Home`:** active sessions keep a sliding window of history pages instead of loading the entire transcript into memory. Pressing `Home` in a 25k-message session now jumps to the start in milliseconds without spiking memory.
> - **Eviction for background tabs and unviewed subagents:** background tabs and unviewed subagent transcripts are evicted when not in view, bringing resting memory under 100 MB on heavy multi-tab workloads.
> - **Zero-frame idle streaming and lower CPU:** streaming in a background tab no longer repaints the screen when animations are off, subagent family lookups walk each running job once, Find caches hashes instead of full text copies, and Mermaid/LaTeX fence detection avoids full layout.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [feat(ai): return only complete answers from ai.text and ai.object (#6…](https://github.com/anomalyco/opencode/commit/0648721ec23a1459b325ccdfa5406084afe312bc) | rekram1-node |
| 2026-12-10 | [feat(ai): accept Duration for time options in the Effect API (#69417)](https://github.com/anomalyco/opencode/commit/e9b6e19e117a8ac483cc5ab90974ee1c802ba29a) | rekram1-node |
| 2026-12-10 | [fix(ai): keep Effect types out of the Promise API (#69746)](https://github.com/anomalyco/opencode/commit/38eb9c27f7a1cb77d254ccfe9c012ee1fb5b7505) | rekram1-node |
| 2026-12-10 | [fix(site): keep the announcement and banner usable in dev (#69751)](https://github.com/anomalyco/opencode/commit/190caced2a9464ee002f23e5d65ead30bfe6ab6a) | rekram1-node |
| 2026-12-10 | [refactor(ai): delete unused synchronous jsonPost (#69740)](https://github.com/anomalyco/opencode/commit/eaf9fba1d2a77e813484ecaa54c0617dd4ab672f) | rekram1-node |
| 2026-12-10 | [fix(app): keep the text after a sign-in notice's link (#69737)](https://github.com/anomalyco/opencode/commit/291783a9c28a1ffea685f6c7370d3565b9416425) | rekram1-node |
| 2026-12-10 | [chore(ai): regenerate bundled catalog (#69423)](https://github.com/anomalyco/opencode/commit/b36b0900a0faf876d541ac0d04c49911a2d86f15) | rekram1-node |
| 2026-12-10 | [feat(tui): show the full plan notice while signing in (#69539)](https://github.com/anomalyco/opencode/commit/4b81bbc7ab24e69c8a89a9e63d394aadbacfe96c) | rekram1-node |
| 2026-12-10 | [test(core): expect a native path for the found appiconset (#69732)](https://github.com/anomalyco/opencode/commit/12814480fde13d6beef891e023280152e7114bd1) | rekram1-node |
| 2026-12-10 | [fix(core): skip the empty-REPL notice while the interpreter is still …](https://github.com/anomalyco/opencode/commit/54ebadb030d5094e19a53c8641ec79f65e6496e0) | rekram1-node |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
