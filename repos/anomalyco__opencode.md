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
| ⭐ **Stars** | 233.4k |
| 🍴 **Forks** | 32.0k |
| 🐞 **Open issues + PRs** | [4.5k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 41% · TypeScript 34% · MDX 22% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — 2026-12-11 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1013.3 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — process-daemon v0.6.1
<sub>2026-12-11 · 4d ago</sub>

> opencode-pty 0.6.1 (protocol 9) from packages/process-daemon, published to npm as @opencode/pty@0.6.1.

### [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) — opencode-native 0.1.0-preview.6 _(pre-release)_
<sub>2026-12-11 · 4d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.5**
> - **Unified subagent popup & child session chrome:** replaces the inline bottom drawer with a floating 4-tab popup (`Subagents`, `Shell`, `Scripts`, `Terminals`; `←`/`→` or `Tab`/`Shift+Tab`, `space` fold, live type-to-filter, `ctrl+f` failed / `ctrl+a` all, two-press `ctrl+d` deepest-first stop). Child sessions hide the prompt for a `Parent › Title` (`k/N`) breadcrumb on top and a half-cell padded status/model bar at the bottom; permission prompts and forms hoist requests from nested subagents at any depth; the footer collapses background work into one priority pill.
> - **Layout, scroll & throughput fixes:** moves footers onto the terminal's last row, fixes phantom blank bottom rows when switching back to a scrolled session (and wheel-up sticky scroll from message navigation), stops `tok/s` spiking on burst token delivery or hidden reasoning, avoids placeholder rows for zero-height plugin slots, and adds the `ctrl+b` background hint for running Code Mode script jobs.
> - **Plugins & runtime:** moves script plugins onto upstream `psychoscript 0.6.0` with no forks, shuts down an idle Bun plugin host after 10 seconds, moves `malloc_trim` off the UI thread, stops `Mount::draw` cloning unchanged frames, waits the full 11.5-second shutdown deadline before `SIGKILL`, and explains unsupported CPUs instead of a bare `Illegal instruction`.
> …

### [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) — opencode-native 0.1.0-preview.5 _(pre-release)_
<sub>2026-12-10 · 5d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.4**
> - **Built-in self-updater (`opencode-native update` / `upgrade`):** verifies `SHA256SUMS` and atomically replaces both `opencode-native` and its bundled `opencode` server across Linux, macOS and Windows (supports `--check` and explicit target versions; also fixes stale-server detection on Linux when the bundled `opencode` is replaced while running).
> - **Footer & sign-in polish:** hides bare `agents` / `commands` hints in the prompt footer when their shortcuts are unbound; treats company identity sign-ins as shared in `/connect`; displays OAuth sign-in notices in `auth login`; shows interrupted Code Mode sub-calls separately from errors and cuts reverts by position.
> - **Bundled server:** updated from `opencode 2.5.0` to **`opencode 2.5.1`**.
> …

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
<sub>2026-12-09 · 6d ago</sub>

> **Highlights**
> - **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
> - **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))
> **Core**
> **Improvements**
> - Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
> …

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · 6d ago</sub>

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
| 2026-12-16 | [docs(desktop): point dev download links to blue OpenCode Dev feed (#7…](https://github.com/anomalyco/opencode/commit/edb8d036c33e572cae937e0f689b848d2d6673a8) | Hona |
| 2026-12-16 | [feat(schema): default subagent_join on in local and dev builds (#71501)](https://github.com/anomalyco/opencode/commit/629c5d91ea24c678036dfedcf19cf305acf18662) | jlongster |
| 2026-12-16 | [feat(core): join owned work in Code Mode agents under subagent_join (…](https://github.com/anomalyco/opencode/commit/78ca3553009438ea4d32146e1cd0a720933c16e3) | jlongster |
| 2026-12-15 | [feat(desktop): preview Find matches before jumping (#71497)](https://github.com/anomalyco/opencode/commit/d57ce580e15c0914cf9cb2a2f54d935ce2c4d83e) | gsimone |
| 2026-12-15 | [feat(desktop): quote selected text from Markdown previews (#71498)](https://github.com/anomalyco/opencode/commit/bc2411bac3d53e8f45cc5971ba7b4ba7e52c8a6e) | gsimone |
| 2026-12-15 | [refactor(desktop): prepare session Find results for previews (#71494)](https://github.com/anomalyco/opencode/commit/cc633e186b0b9d5860f3cc46aa7377300ae7b5c6) | gsimone |
| 2026-12-15 | [refactor(desktop): make quote toolbar states explicit (#71496)](https://github.com/anomalyco/opencode/commit/c21a8e911ce54b343ad8c271eba8afbd08e946cd) | gsimone |
| 2026-12-15 | [feat(desktop): mark unsent replies in the sidebar (#71495)](https://github.com/anomalyco/opencode/commit/2716f754beadbfb26605a84c9dbe392c33a5d484) | gsimone |
| 2026-12-15 | [feat(desktop): browse indexed session media from a Rune panel (#71507)](https://github.com/anomalyco/opencode/commit/87b7b9c13c5fe29f24dbd8081ad3172e3389f97e) | gsimone |
| 2026-12-15 | [feat(desktop): render finished replies from the session asset index (…](https://github.com/anomalyco/opencode/commit/bbc500c7617d024647eaaafea999d38c37345aff) | gsimone |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
