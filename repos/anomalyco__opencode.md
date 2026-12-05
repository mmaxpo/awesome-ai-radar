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
| ⭐ **Stars** | 231.2k |
| 🍴 **Forks** | 31.6k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5) — 2026-12-04 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 781.2 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)
<sub>2026-12-04 · today</sub>

> **Highlights**
> - **MCP Servers Survive Dropped Connections**: When an MCP server drops, its tools stay available and reconnect on the next call, and new sessions start with each server's saved tool list instead of waiting for it to connect. ([#67926](https://github.com/anomalyco/opencode/pull/67926), [#67899](https://github.com/anomalyco/opencode/pull/67899))
> - **New Question UI in Desktop**: Answer an agent's questions with a click, a number key or by typing your own answer, with Markdown in the question and answers checked before they're sent. Turn it off in Settings > Experimental. ([#68047](https://github.com/anomalyco/opencode/pull/68047))
> - **Run an Automation Now**: Click Run now next to Pause on an active timer automation in Desktop to run it right away. It counts as a normal run, and its schedule doesn't move. ([#68034](https://github.com/anomalyco/opencode/pull/68034))
> **Core**
> **Improvements**
> …

### [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)
<sub>2026-12-03 · 2d ago</sub>

> **Highlights**
> - **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
> - **Pop-Out Settings and Swatch Theme Picker**: Pop Settings into its own window with live cross-window sync, and browse themes in a searchable popover with 5-color swatches and live preview. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752))
> - **Jump to Sessions by ID and Deep Links**: Paste a session ID into the Command Palette in Desktop or TUI to jump straight to any session across servers, or open sessions directly via `opencode://session/<id>` deep links. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180))
> **Core**
> **Improvements**
> …

### [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)
<sub>2026-11-29 · 5d ago</sub>

> **Highlights**
> - **Automations in Desktop**: Open **Automations** from the sidebar or Home to view scheduled and event-driven automations across your servers, see which session each one wakes, and pause, resume, or delete them. ([#66393](https://github.com/anomalyco/opencode/pull/66393), [#66899](https://github.com/anomalyco/opencode/pull/66899))
> - **11 New Themes and Contrast Calibration**: Desktop adds Modus, Alabaster, VS Code, Cyberdream, Poimandres, Oxocarbon, Sakura, Espresso, Witch Hazel, E-Ink, and Dune, and calibrates all 35 existing non-default themes for WCAG 2.2 contrast. ([#66521](https://github.com/anomalyco/opencode/pull/66521), [#66528](https://github.com/anomalyco/opencode/pull/66528), [#66531](https://github.com/anomalyco/opencode/pull/66531))
> - **OpenMono Default Font**: Code blocks and the built-in terminal in Desktop now use OpenMono with bundled Nerd Font icons by default. Existing custom font settings stay unchanged. ([#64797](https://github.com/anomalyco/opencode/pull/64797))
> **Core**
> **Improvements**
> …

### [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)
<sub>2026-11-26 · 9d ago</sub>

> **Highlights**
> - **GPT-6.2 System Prompt**: GPT-6.2 Sol and Astra, and the `gpt-latest` aliases, use a system prompt written for GPT-6.2. ([#66297](https://github.com/anomalyco/opencode/pull/66297))
> - **OpenCode Go Onboarding Fix**: After you connect OpenCode, the model picker lists OpenCode Go first. ([#66363](https://github.com/anomalyco/opencode/pull/66363))
> - **Esc Takes Back Your Last Message**: If the composer is empty, stopping a response with Esc before the model has written anything or called a tool removes your message and puts it back in the composer, images included, so you can edit it and send again. ([#65505](https://github.com/anomalyco/opencode/pull/65505))
> **Upgrade notes**
> - **"Always allow" for a web fetch allows that site only.** It used to allow every URL. Approvals saved by earlier versions stay as they were. ([#66000](https://github.com/anomalyco/opencode/pull/66000))
> …

### [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)
<sub>2026-11-23 · 11d ago</sub>

> **Highlights**
> - **macOS 12 Session Fix**: OpenCode can save assistant messages again on the older SQLite version included with macOS 12. ([#65771](https://github.com/anomalyco/opencode/pull/65771))
> - **Config-Only Providers Show Their Models**: Providers you set up only in your config, such as Ollama, now show their models in `/models` without a `/connect` login. ([#65793](https://github.com/anomalyco/opencode/pull/65793))
> - **Unread `/btw` Answers**: When a side question finishes behind another side-panel tab, its tab shows an unread dot until you open it. ([#65821](https://github.com/anomalyco/opencode/pull/65821))
> **Core**
> **Improvements**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [docs(console): improve the Batch API page (#68481)](https://github.com/anomalyco/opencode/commit/67e59247f17f44bf631a58db8896f6b590834169) | vimtor |
| 2026-12-05 | [feat(ui): step through an agent reply's images with the arrow keys (#…](https://github.com/anomalyco/opencode/commit/5b2875caf8c39163786e06fdcbad434b052fed55) | opencode-agent[bot] |
| 2026-12-05 | [refactor(core): add WorkspaceProvider with HostIdentity and fix keepW…](https://github.com/anomalyco/opencode/commit/99d24420c78678f67a0a5d3b0b41b493c52739a7) | kitlangton |
| 2026-12-05 | [refactor(schema): promote Environment, Workspace, and Tool.Registrati…](https://github.com/anomalyco/opencode/commit/d2992c5617a1420d0100799348198fba94bb9eb0) | kitlangton |
| 2026-12-05 | [fix(core): make peer link revocation interruption-safe and clear ende…](https://github.com/anomalyco/opencode/commit/2909c664d613ac96376d6712e7ecae053e96129e) | kitlangton |
| 2026-12-05 | [refactor(core): encapsulate CodeModeTool resume/discard and break han…](https://github.com/anomalyco/opencode/commit/3809c867fe88a22d8589b3d2a755f7f470db6f64) | jlongster |
| 2026-12-05 | [fix(core): replace agent script polling, tighten fetch response track…](https://github.com/anomalyco/opencode/commit/d5294b6fd08e053197bb360f8f4bb52db3cb8cae) | jlongster |
| 2026-12-05 | [fix(core): fix handoff rejection, failed-handoff settlement, and canc…](https://github.com/anomalyco/opencode/commit/bd362dfb242da7ee74dbec62de57db5e608d7012) | jlongster |
| 2026-12-05 | [chore(release): v2.4.5 (#68396)](https://github.com/anomalyco/opencode/commit/612bedeb7509a2ce7e52a97457e4ef2af9babe5a) | github-actions[bot] |
| 2026-12-05 | [feat(tui): add setting to hide prompt shortcut hints (#68395)](https://github.com/anomalyco/opencode/commit/bd37a06be2fd7e7db39cb9ca8cfb6512785d16d9) | neriousy |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
