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
| ⭐ **Stars** | 232.6k |
| 🍴 **Forks** | 31.9k |
| 🐞 **Open issues + PRs** | [4.4k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 60% · MDX 23% · Rust 15% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — 2026-12-11 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 810.6 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — process-daemon v0.6.1
<sub>2026-12-11 · today</sub>

> opencode-pty 0.6.1 (protocol 9) from packages/process-daemon, published to npm as @opencode/pty@0.6.1.

### [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) — opencode-native 0.1.0-preview.6 _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.5**
> - **Unified subagent popup & child session chrome:** replaces the inline bottom drawer with a floating 4-tab popup (`Subagents`, `Shell`, `Scripts`, `Terminals`; `←`/`→` or `Tab`/`Shift+Tab`, `space` fold, live type-to-filter, `ctrl+f` failed / `ctrl+a` all, two-press `ctrl+d` deepest-first stop). Child sessions hide the prompt for a `Parent › Title` (`k/N`) breadcrumb on top and a half-cell padded status/model bar at the bottom; permission prompts and forms hoist requests from nested subagents at any depth; the footer collapses background work into one priority pill.
> - **Layout, scroll & throughput fixes:** moves footers onto the terminal's last row, fixes phantom blank bottom rows when switching back to a scrolled session (and wheel-up sticky scroll from message navigation), stops `tok/s` spiking on burst token delivery or hidden reasoning, avoids placeholder rows for zero-height plugin slots, and adds the `ctrl+b` background hint for running Code Mode script jobs.
> - **Plugins & runtime:** moves script plugins onto upstream `psychoscript 0.6.0` with no forks, shuts down an idle Bun plugin host after 10 seconds, moves `malloc_trim` off the UI thread, stops `Mount::draw` cloning unchanged frames, waits the full 11.5-second shutdown deadline before `SIGKILL`, and explains unsupported CPUs instead of a bare `Illegal instruction`.
> …

### [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) — opencode-native 0.1.0-preview.5 _(pre-release)_
<sub>2026-12-10 · 2d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.4**
> - **Built-in self-updater (`opencode-native update` / `upgrade`):** verifies `SHA256SUMS` and atomically replaces both `opencode-native` and its bundled `opencode` server across Linux, macOS and Windows (supports `--check` and explicit target versions; also fixes stale-server detection on Linux when the bundled `opencode` is replaced while running).
> - **Footer & sign-in polish:** hides bare `agents` / `commands` hints in the prompt footer when their shortcuts are unbound; treats company identity sign-ins as shared in `/connect`; displays OAuth sign-in notices in `auth login`; shows interrupted Code Mode sub-calls separately from errors and cuts reverts by position.
> - **Bundled server:** updated from `opencode 2.5.0` to **`opencode 2.5.1`**.
> …

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
<sub>2026-12-09 · 3d ago</sub>

> **Highlights**
> - **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
> - **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))
> **Core**
> **Improvements**
> - Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
> …

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · 3d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.3**
> - **Full-session media viewer (`<leader>i`):** opening the media viewer or clicking an inline tile now collects images, attachments, generated images and mentioned videos across the entire session in the background without loading the full transcript into memory, keeping playback and zoom uninterrupted as older items load into the filmstrip.
> - **Expand/collapse scroll position:** collapsing a long summary group (from the sticky header, inline header, or command palette) now keeps the view in place instead of jumping several screens up.
> - **Low-verbosity viewport fill:** pressing `Home`, jumping via Timeline, switching to Low verbosity, or resizing the terminal taller while away from the tail now automatically loads enough pages to fill the screen when folded groups leave the first page short.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [feat(core): honour a remote kill switch for the Go onboarding A/B (#7…](https://github.com/anomalyco/opencode/commit/e1a687445419128660796da08b176b9fa47e3615) | MrMushrooooom |
| 2026-12-12 | [feat(ai): support OpenAI persistent reasoning (experimental) (#70449)](https://github.com/anomalyco/opencode/commit/6aa57b16132d4d6b8c84574f18212973234b0171) | rekram1-node |
| 2026-12-12 | [feat(app): localize the Go price unit (#70469)](https://github.com/anomalyco/opencode/commit/a95930292be7d7e16333755e99e1760b0c2faca5) | MrMushrooooom |
| 2026-12-12 | [fix(app): let the Go intro hint wrap in long locales (#70467)](https://github.com/anomalyco/opencode/commit/836a8d3d9380c7f8f1289a9b3ddbe4a81ec20e88) | MrMushrooooom |
| 2026-12-12 | [feat(app): translate Go usage meters (#70465)](https://github.com/anomalyco/opencode/commit/1537876b9f59c312748e85033197f8049e6ea157) | MrMushrooooom |
| 2026-12-12 | [feat(app): translate Go onboarding (#70463)](https://github.com/anomalyco/opencode/commit/3d943082af14292ad50b9f2543465e6a1d0bc35c) | MrMushrooooom |
| 2026-12-12 | [feat(app): split Go onboarding into an A/B by install (#70459)](https://github.com/anomalyco/opencode/commit/8f354321a5017c2712f03a2f62ef47911aa464cf) | MrMushrooooom |
| 2026-12-12 | [feat(app): offer Go on first run and in provider lists (#70458)](https://github.com/anomalyco/opencode/commit/b4b1e53ba13fa24c4c24ce63146ff8657c0f8bf3) | MrMushrooooom |
| 2026-12-12 | [fix(app): say Use balance in the Go limit tray (#70456)](https://github.com/anomalyco/opencode/commit/028697b788dccffc09db41aa964b76bffd4726f2) | MrMushrooooom |
| 2026-12-12 | [feat(app): drive the Go onboarding dialog (#70448)](https://github.com/anomalyco/opencode/commit/f3c7736940a4996b40608ff394792f1153337856) | MrMushrooooom |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
