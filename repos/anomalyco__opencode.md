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
| ⭐ **Stars** | 233.1k |
| 🍴 **Forks** | 32.0k |
| 🐞 **Open issues + PRs** | [4.4k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 41% · TypeScript 34% · MDX 22% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — 2026-12-11 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1010.4 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — process-daemon v0.6.1
<sub>2026-12-11 · 2d ago</sub>

> opencode-pty 0.6.1 (protocol 9) from packages/process-daemon, published to npm as @opencode/pty@0.6.1.

### [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) — opencode-native 0.1.0-preview.6 _(pre-release)_
<sub>2026-12-11 · 3d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.5**
> - **Unified subagent popup & child session chrome:** replaces the inline bottom drawer with a floating 4-tab popup (`Subagents`, `Shell`, `Scripts`, `Terminals`; `←`/`→` or `Tab`/`Shift+Tab`, `space` fold, live type-to-filter, `ctrl+f` failed / `ctrl+a` all, two-press `ctrl+d` deepest-first stop). Child sessions hide the prompt for a `Parent › Title` (`k/N`) breadcrumb on top and a half-cell padded status/model bar at the bottom; permission prompts and forms hoist requests from nested subagents at any depth; the footer collapses background work into one priority pill.
> - **Layout, scroll & throughput fixes:** moves footers onto the terminal's last row, fixes phantom blank bottom rows when switching back to a scrolled session (and wheel-up sticky scroll from message navigation), stops `tok/s` spiking on burst token delivery or hidden reasoning, avoids placeholder rows for zero-height plugin slots, and adds the `ctrl+b` background hint for running Code Mode script jobs.
> - **Plugins & runtime:** moves script plugins onto upstream `psychoscript 0.6.0` with no forks, shuts down an idle Bun plugin host after 10 seconds, moves `malloc_trim` off the UI thread, stops `Mount::draw` cloning unchanged frames, waits the full 11.5-second shutdown deadline before `SIGKILL`, and explains unsupported CPUs instead of a bare `Illegal instruction`.
> …

### [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) — opencode-native 0.1.0-preview.5 _(pre-release)_
<sub>2026-12-10 · 4d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.4**
> - **Built-in self-updater (`opencode-native update` / `upgrade`):** verifies `SHA256SUMS` and atomically replaces both `opencode-native` and its bundled `opencode` server across Linux, macOS and Windows (supports `--check` and explicit target versions; also fixes stale-server detection on Linux when the bundled `opencode` is replaced while running).
> - **Footer & sign-in polish:** hides bare `agents` / `commands` hints in the prompt footer when their shortcuts are unbound; treats company identity sign-ins as shared in `/connect`; displays OAuth sign-in notices in `auth login`; shows interrupted Code Mode sub-calls separately from errors and cuts reverts by position.
> - **Bundled server:** updated from `opencode 2.5.0` to **`opencode 2.5.1`**.
> …

### [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
<sub>2026-12-09 · 5d ago</sub>

> **Highlights**
> - **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
> - **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))
> **Core**
> **Improvements**
> - Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
> …

### [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) — opencode-native 0.1.0-preview.4 _(pre-release)_
<sub>2026-12-09 · 5d ago</sub>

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
| 2026-12-14 | [refactor(desktop): cut composer keystroke allocations with bounded tr…](https://github.com/anomalyco/opencode/commit/37ee119c490e4479f617e0c3900c6dba2812f78b) | Hona |
| 2026-12-14 | [refactor(desktop): compact terminal rows and stream terminal persiste…](https://github.com/anomalyco/opencode/commit/1530d047f1df6a6a95656633c3913caeaff64fea) | Hona |
| 2026-12-14 | [refactor(desktop): clear desktop warnings, stream boot gutters, and g…](https://github.com/anomalyco/opencode/commit/eacdae58dfddf07f93e88272d9fcc63a0d8c0bb9) | Hona |
| 2026-12-14 | [refactor(desktop): unify virtual keys, review filters, and diff poll …](https://github.com/anomalyco/opencode/commit/959f76c1813baef5b3818caa295372887cffd5cd) | Hona |
| 2026-12-14 | [chore(desktop): bump rune pin to 3a77eb6248 (#71093)](https://github.com/anomalyco/opencode/commit/fd5e17e8d6ec6d51f692e58010d568a682ccf4a1) | Hona |
| 2026-12-14 | [fix(desktop): calibrate fast-release dev raw wasm budget to 50 MiB (#…](https://github.com/anomalyco/opencode/commit/99632c6fec346337168cbfbb610ad00616540358) | Hona |
| 2026-12-14 | [refactor(release): skip no-op tag on non-latest and run plan-engines …](https://github.com/anomalyco/opencode/commit/ce22c53773318fcb814b1d921083276d5df75d83) | Hona |
| 2026-12-14 | [chore(desktop): bump rune pin to dcb89e8051 (#71085)](https://github.com/anomalyco/opencode/commit/080ce437ffc8a440532993c9731be61f29d6fd99) | Hona |
| 2026-12-14 | [refactor(desktop): inline code-view band/line IDs and cache file/revi…](https://github.com/anomalyco/opencode/commit/1ec2fce746a71b13702e9d688e1c3ceda9e25be1) | Hona |
| 2026-12-14 | [refactor(desktop): clear private_interfaces warnings, unify wasm32 fl…](https://github.com/anomalyco/opencode/commit/ffec1497d8e6597fc0b37068e63255a317e26708) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
