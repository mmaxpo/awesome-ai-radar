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
| ⭐ **Stars** | 231.8k |
| 🍴 **Forks** | 31.7k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.6](https://github.com/anomalyco/opencode/releases/tag/v2.4.6) — 2026-12-08 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 785.7 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.2](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.2) — opencode-native 0.1.0-preview.2 _(pre-release)_
<sub>2026-12-08 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.1**
> - **Much lower memory and faster opens:** inline video tiles capture one still frame and close the decoder; images and thumbnails decode off the UI thread at their drawn size; long lists (like `/models`) mount only rows near the viewport and share model catalogs across directories; pending permissions and forms load once per location instead of per subagent; closed dialogs, drafts, failed terminals and unused sounds are freed; diff syntax trees are released once highlighted; tool updates and markdown hooks copy less; glibc returns freed memory on idle.
> - **Media viewer keys:** tab and session shortcuts no longer fire behind the fullscreen viewer; `←`/`→` always switch media items and `⇧←`/`⇧→` seek or pan.
> **Install**
> …

### [cli-rs-v0.1.0-preview.1](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1) — opencode-native 0.1.0-preview.1 _(pre-release)_
<sub>2026-12-08 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **Install**
> Download the file for your computer:
> | Computer | File |
> | --- | --- |
> …

### [v2.4.6](https://github.com/anomalyco/opencode/releases/tag/v2.4.6)
<sub>2026-12-08 · today</sub>

> **Highlights**
> - **Audio and video file reading**: Read supported audio and video files directly with the `read` tool on Gemini native APIs (`generate-content` and `interactions`), with dedicated rolling media budgets and compaction size estimates. ([#68384](https://github.com/anomalyco/opencode/pull/68384), [#68388](https://github.com/anomalyco/opencode/pull/68388))
> - **Automatic media and payload recovery**: Sessions recover automatically when a provider rejects too many attachments or an oversized request body by trimming older inline media before falling back to compaction, and password-protected PDFs are caught before send. ([#68824](https://github.com/anomalyco/opencode/pull/68824), [#68911](https://github.com/anomalyco/opencode/pull/68911))
> - **Inline attachment mentions in Desktop**: Pasting an image in the composer inserts an `@filename` pill at the cursor, typing `@` lists current attachments with thumbnails, and `Alt+Click` on an attachment inserts a mention. ([#68157](https://github.com/anomalyco/opencode/pull/68157))
> - **Managed policy to disable remote access**: Enterprise admins can deny `experimental.server.pair` (`*`) to block pairing links, paired sessions, non-loopback requests, and remote tunnel startup while keeping local access working. ([#68919](https://github.com/anomalyco/opencode/pull/68919))
> **Core**
> …

### [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)
<sub>2026-12-04 · 3d ago</sub>

> **Highlights**
> - **MCP Servers Survive Dropped Connections**: When an MCP server drops, its tools stay available and reconnect on the next call, and new sessions start with each server's saved tool list instead of waiting for it to connect. ([#67926](https://github.com/anomalyco/opencode/pull/67926), [#67899](https://github.com/anomalyco/opencode/pull/67899))
> - **New Question UI in Desktop**: Answer an agent's questions with a click, a number key or by typing your own answer, with Markdown in the question and answers checked before they're sent. Turn it off in Settings > Experimental. ([#68047](https://github.com/anomalyco/opencode/pull/68047))
> - **Run an Automation Now**: Click Run now next to Pause on an active timer automation in Desktop to run it right away. It counts as a normal run, and its schedule doesn't move. ([#68034](https://github.com/anomalyco/opencode/pull/68034))
> **Core**
> **Improvements**
> …

### [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)
<sub>2026-12-03 · 5d ago</sub>

> **Highlights**
> - **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
> - **Pop-Out Settings and Swatch Theme Picker**: Pop Settings into its own window with live cross-window sync, and browse themes in a searchable popover with 5-color swatches and live preview. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752))
> - **Jump to Sessions by ID and Deep Links**: Paste a session ID into the Command Palette in Desktop or TUI to jump straight to any session across servers, or open sessions directly via `opencode://session/<id>` deep links. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180))
> **Core**
> **Improvements**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [feat(core): pool remote MCP servers by default (#68977)](https://github.com/anomalyco/opencode/commit/383873d1b2f0f0d93e9efd69e047176ce7f79867) | rekram1-node |
| 2026-12-08 | [feat(core): turn on the Google AI Ultra plan sign-in (#69179)](https://github.com/anomalyco/opencode/commit/428b0e86635b7b5ebe16a17fdc1440f53e7306ae) | rekram1-node |
| 2026-12-08 | [fix(core): build macOS managed-preferences paths with posix separator…](https://github.com/anomalyco/opencode/commit/e61fd682951e77f6b6f888b34d029521817ddae3) | adamdotdevin |
| 2026-12-08 | [feat(server): keep paired sessions valid until password rotation (#69…](https://github.com/anomalyco/opencode/commit/0b5f9c8b1dcb52f932187d3b66a519e5f6306253) | rekram1-node |
| 2026-12-08 | [feat(core): handle the Google AI Ultra plan's monthly allowance (#69031)](https://github.com/anomalyco/opencode/commit/55c47dbd01916041a0a05900cbedf3aeddf02906) | rekram1-node |
| 2026-12-08 | [fix(codemode): fit the execute description under 2048 characters (#69…](https://github.com/anomalyco/opencode/commit/764f50723092772ad35847e0056c78f30cad50fc) | rekram1-node |
| 2026-12-08 | [feat: show MCP Apps in the desktop app (#68890)](https://github.com/anomalyco/opencode/commit/1eac5b253dd42cd2e3560834be5569edf4789aff) | neriousy |
| 2026-12-08 | [fix(cli-rs): paint no frames for store batches that change nothing on…](https://github.com/anomalyco/opencode/commit/150db507851c021a902a25c0cf5333209b6351bf) | simonklee |
| 2026-12-08 | [fix(core): resolve managed config from the machine, not the launch en…](https://github.com/anomalyco/opencode/commit/2b6d482ede3cbae830fe1c53354cff7c58c73eac) | adamdotdevin |
| 2026-12-08 | [test(core): fix artifact folder publish test on Windows (#69162)](https://github.com/anomalyco/opencode/commit/cbb0f0e2a096c8353f60ad13b398cd14b8c1197d) | neriousy |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
