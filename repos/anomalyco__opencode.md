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
| ⭐ **Stars** | 230.5k |
| 🍴 **Forks** | 31.5k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 62% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3) — 2026-11-29 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 772.5 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)
<sub>2026-11-29 · 2d ago</sub>

> **Highlights**
> - **Automations in Desktop**: Open **Automations** from the sidebar or Home to view scheduled and event-driven automations across your servers, see which session each one wakes, and pause, resume, or delete them. ([#66393](https://github.com/anomalyco/opencode/pull/66393), [#66899](https://github.com/anomalyco/opencode/pull/66899))
> - **11 New Themes and Contrast Calibration**: Desktop adds Modus, Alabaster, VS Code, Cyberdream, Poimandres, Oxocarbon, Sakura, Espresso, Witch Hazel, E-Ink, and Dune, and calibrates all 35 existing non-default themes for WCAG 2.2 contrast. ([#66521](https://github.com/anomalyco/opencode/pull/66521), [#66528](https://github.com/anomalyco/opencode/pull/66528), [#66531](https://github.com/anomalyco/opencode/pull/66531))
> - **OpenMono Default Font**: Code blocks and the built-in terminal in Desktop now use OpenMono with bundled Nerd Font icons by default. Existing custom font settings stay unchanged. ([#64797](https://github.com/anomalyco/opencode/pull/64797))
> **Core**
> **Improvements**
> …

### [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)
<sub>2026-11-26 · 5d ago</sub>

> **Highlights**
> - **GPT-6.2 System Prompt**: GPT-6.2 Sol and Astra, and the `gpt-latest` aliases, use a system prompt written for GPT-6.2. ([#66297](https://github.com/anomalyco/opencode/pull/66297))
> - **OpenCode Go Onboarding Fix**: After you connect OpenCode, the model picker lists OpenCode Go first. ([#66363](https://github.com/anomalyco/opencode/pull/66363))
> - **Esc Takes Back Your Last Message**: If the composer is empty, stopping a response with Esc before the model has written anything or called a tool removes your message and puts it back in the composer, images included, so you can edit it and send again. ([#65505](https://github.com/anomalyco/opencode/pull/65505))
> **Upgrade notes**
> - **"Always allow" for a web fetch allows that site only.** It used to allow every URL. Approvals saved by earlier versions stay as they were. ([#66000](https://github.com/anomalyco/opencode/pull/66000))
> …

### [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)
<sub>2026-11-23 · 8d ago</sub>

> **Highlights**
> - **macOS 12 Session Fix**: OpenCode can save assistant messages again on the older SQLite version included with macOS 12. ([#65771](https://github.com/anomalyco/opencode/pull/65771))
> - **Config-Only Providers Show Their Models**: Providers you set up only in your config, such as Ollama, now show their models in `/models` without a `/connect` login. ([#65793](https://github.com/anomalyco/opencode/pull/65793))
> - **Unread `/btw` Answers**: When a side question finishes behind another side-panel tab, its tab shows an unread dot until you open it. ([#65821](https://github.com/anomalyco/opencode/pull/65821))
> **Core**
> **Improvements**
> …

### [v2.4.0](https://github.com/anomalyco/opencode/releases/tag/v2.4.0)
<sub>2026-11-23 · 8d ago</sub>

> **Highlights**
> - **Built-In Desktop Browser**: Import your sign-ins and browsing history from Chrome, Edge, Firefox or Safari, and add extensions from Chromium browsers or the Chrome and Edge stores. Everything stays in one persistent desktop profile: chat links open signed in, your tabs survive restarts and the agent can read and drive the same pages without you switching apps. ([#63002](https://github.com/anomalyco/opencode/pull/63002), [#65073](https://github.com/anomalyco/opencode/pull/65073))
> - **Automations**: Ask the agent to run a prompt, a script or a shell command on a timer, on a cron schedule or when an MCP server sends an event, and manage them with `/automation`. Set `"automations": false` in your config if you don't want them. ([#65296](https://github.com/anomalyco/opencode/pull/65296), [#65186](https://github.com/anomalyco/opencode/pull/65186))
> - **Generate Videos**: When a connected provider has a video model, the agent can make videos with `generate_video`. It keeps working while the video renders and saves the files into your workspace when they're ready. ([#63666](https://github.com/anomalyco/opencode/pull/63666), [#65664](https://github.com/anomalyco/opencode/pull/65664))
> - **New TUI Look**: The TUI's new designs are on by default, and the `opencode` theme is the new one. Pick `opencode-classic` in **Theme** to keep the previous colors. ([#64988](https://github.com/anomalyco/opencode/pull/64988))
> - **Windows Taskbar Status**: On Windows, the taskbar button shows session progress, counts sessions that need you and flashes when a permission or question is waiting. ([#65317](https://github.com/anomalyco/opencode/pull/65317), [#65318](https://github.com/anomalyco/opencode/pull/65318), [#65319](https://github.com/anomalyco/opencode/pull/65319))
> …

### [v2.3.2](https://github.com/anomalyco/opencode/releases/tag/v2.3.2)
<sub>2026-11-18 · 13d ago</sub>

> **Highlights**
> - **GPT-6.2 Prompt Caching**: GPT-6.2 models don't cache a system prompt sent in the Responses `instructions` field, so every step re-billed it as uncached input. OpenCode now sends it as a leading developer message on every Responses route, including OpenAI (API key and ChatGPT sign-in), GitHub Copilot, Zen, Azure and OpenRouter, so it is cached from the second step on. ([#64542](https://github.com/anomalyco/opencode/pull/64542), [#64544](https://github.com/anomalyco/opencode/pull/64544))
> **Core**
> **Bug fixes**
> - Fixed GPT-6.2 models re-billing the system prompt as uncached input on every step. On GitHub Copilot `gpt-6.2-sol`, uncached input per step dropped from about 14,000 tokens to 3. Compaction through `/responses/compact` now reads the same cached prefix. ([#64542](https://github.com/anomalyco/opencode/pull/64542), [#64544](https://github.com/anomalyco/opencode/pull/64544))
> - `webfetch` structured output no longer repeats the `url` and `format` it was called with. ([#64534](https://github.com/anomalyco/opencode/pull/64534))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(codemode): bump psychoscript to 0.6.0 for Node-style error stacks…](https://github.com/anomalyco/opencode/commit/ae5cdf10fdaef94859250bd4c21d635e9cac931c) | rekram1-node |
| 2026-12-01 | [chore(codemode): bump psychoscript to 0.5.0 (#67613)](https://github.com/anomalyco/opencode/commit/31aa826f541eb124c22488b7d3673666e3df476a) | rekram1-node |
| 2026-12-01 | [fix(app): disable touch composer on desktop (#67612)](https://github.com/anomalyco/opencode/commit/40ce89c032d204f6dd5e0f0c59e4d4ade59aff2b) | Hona |
| 2026-12-01 | [feat(codemode): raw text input blocks for execute (#67579)](https://github.com/anomalyco/opencode/commit/82fba138b072613a7e450a4407a8eb5ee9baf2cb) | rekram1-node |
| 2026-12-01 | [fix(core): recover parent wakes after subagent report acknowledgement…](https://github.com/anomalyco/opencode/commit/60085922be521b900e0dedff8f8be664cb350dd3) | jlongster |
| 2026-12-01 | [chore(app): update OpenMono to 1.001 (#66907)](https://github.com/anomalyco/opencode/commit/eaffc676b1cc07a43f51608ba33e1e1a14eed1cc) | iamdavidhill |
| 2026-12-01 | [feat(app): time out session deep-link lookups and toast when not foun…](https://github.com/anomalyco/opencode/commit/4afcc8e6beff067eff9e73fed5a30b6bbd54b36c) | jlongster |
| 2026-12-01 | [fix(core): show the neutral page when Google AI plan sign-in is cance…](https://github.com/anomalyco/opencode/commit/c31dca429a353902e85e40043813353dafc9be02) | rekram1-node |
| 2026-12-01 | [fix(client): keep AppImage runtime env out of the background service …](https://github.com/anomalyco/opencode/commit/18f5774097cdc2ac48ed96fa7eb1559f902d775b) | rekram1-node |
| 2026-12-01 | [fix(cli-rs): correctly identify localhost loopback URLs (#67574)](https://github.com/anomalyco/opencode/commit/7f13a1b5f5be883e50c540c9f53bb1559d003765) | simonklee |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
