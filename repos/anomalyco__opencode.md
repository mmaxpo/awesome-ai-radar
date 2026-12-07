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
| ⭐ **Stars** | 231.6k |
| 🍴 **Forks** | 31.7k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5) — 2026-12-04 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 784.6 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)
<sub>2026-12-04 · 2d ago</sub>

> **Highlights**
> - **MCP Servers Survive Dropped Connections**: When an MCP server drops, its tools stay available and reconnect on the next call, and new sessions start with each server's saved tool list instead of waiting for it to connect. ([#67926](https://github.com/anomalyco/opencode/pull/67926), [#67899](https://github.com/anomalyco/opencode/pull/67899))
> - **New Question UI in Desktop**: Answer an agent's questions with a click, a number key or by typing your own answer, with Markdown in the question and answers checked before they're sent. Turn it off in Settings > Experimental. ([#68047](https://github.com/anomalyco/opencode/pull/68047))
> - **Run an Automation Now**: Click Run now next to Pause on an active timer automation in Desktop to run it right away. It counts as a normal run, and its schedule doesn't move. ([#68034](https://github.com/anomalyco/opencode/pull/68034))
> **Core**
> **Improvements**
> …

### [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)
<sub>2026-12-03 · 4d ago</sub>

> **Highlights**
> - **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
> - **Pop-Out Settings and Swatch Theme Picker**: Pop Settings into its own window with live cross-window sync, and browse themes in a searchable popover with 5-color swatches and live preview. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752))
> - **Jump to Sessions by ID and Deep Links**: Paste a session ID into the Command Palette in Desktop or TUI to jump straight to any session across servers, or open sessions directly via `opencode://session/<id>` deep links. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180))
> **Core**
> **Improvements**
> …

### [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)
<sub>2026-11-29 · 7d ago</sub>

> **Highlights**
> - **Automations in Desktop**: Open **Automations** from the sidebar or Home to view scheduled and event-driven automations across your servers, see which session each one wakes, and pause, resume, or delete them. ([#66393](https://github.com/anomalyco/opencode/pull/66393), [#66899](https://github.com/anomalyco/opencode/pull/66899))
> - **11 New Themes and Contrast Calibration**: Desktop adds Modus, Alabaster, VS Code, Cyberdream, Poimandres, Oxocarbon, Sakura, Espresso, Witch Hazel, E-Ink, and Dune, and calibrates all 35 existing non-default themes for WCAG 2.2 contrast. ([#66521](https://github.com/anomalyco/opencode/pull/66521), [#66528](https://github.com/anomalyco/opencode/pull/66528), [#66531](https://github.com/anomalyco/opencode/pull/66531))
> - **OpenMono Default Font**: Code blocks and the built-in terminal in Desktop now use OpenMono with bundled Nerd Font icons by default. Existing custom font settings stay unchanged. ([#64797](https://github.com/anomalyco/opencode/pull/64797))
> **Core**
> **Improvements**
> …

### [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)
<sub>2026-11-26 · 11d ago</sub>

> **Highlights**
> - **GPT-6.2 System Prompt**: GPT-6.2 Sol and Astra, and the `gpt-latest` aliases, use a system prompt written for GPT-6.2. ([#66297](https://github.com/anomalyco/opencode/pull/66297))
> - **OpenCode Go Onboarding Fix**: After you connect OpenCode, the model picker lists OpenCode Go first. ([#66363](https://github.com/anomalyco/opencode/pull/66363))
> - **Esc Takes Back Your Last Message**: If the composer is empty, stopping a response with Esc before the model has written anything or called a tool removes your message and puts it back in the composer, images included, so you can edit it and send again. ([#65505](https://github.com/anomalyco/opencode/pull/65505))
> **Upgrade notes**
> - **"Always allow" for a web fetch allows that site only.** It used to allow every URL. Approvals saved by earlier versions stay as they were. ([#66000](https://github.com/anomalyco/opencode/pull/66000))
> …

### [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)
<sub>2026-11-23 · 14d ago</sub>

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
| 2026-12-07 | [refactor(codemode): harden REPL lifecycle state and fix suspend/resum…](https://github.com/anomalyco/opencode/commit/5ddb4ca83ca8958e84414dff72857721e3466b61) | rekram1-node |
| 2026-12-07 | [fix(core): replace PDFs that need a password before sending them (#68…](https://github.com/anomalyco/opencode/commit/57f28ac6fc4cb5cb61c9efb56a93cba030280d62) | neriousy |
| 2026-12-07 | [fix(cli-rs): regenerate the API for artifact providers (#68915)](https://github.com/anomalyco/opencode/commit/fe587e38e6de9b1458c4f077e83b80fb8f07ee08) | simonklee |
| 2026-12-07 | [feat(plugins): Cloudflare and Vercel artifact providers (#68910)](https://github.com/anomalyco/opencode/commit/b76f34a50a1376c9ef800ee5abb542080aae96bb) | adamdotdevin |
| 2026-12-07 | [docs: Step 5 limited-time Go limits (#68895)](https://github.com/anomalyco/opencode/commit/32e842e47595caaa08e2b24705d5a774def50189) | MrMushrooooom |
| 2026-12-07 | [feat(plugins): S3 artifact provider (#66231)](https://github.com/anomalyco/opencode/commit/57d16e9b27e777cdeedb179a2b584252366a2043) | adamdotdevin |
| 2026-12-07 | [feat(core): artifact provider interface (#66227)](https://github.com/anomalyco/opencode/commit/6fb0acca7900c5aff230de99267bdae50f994010) | adamdotdevin |
| 2026-12-07 | [feat(core): store artifacts in their own table (#66209)](https://github.com/anomalyco/opencode/commit/3d7498c78db12c0983081ba616f394d11ab5782a) | adamdotdevin |
| 2026-12-07 | [feat(app): show subagent provider logos with model and effort tooltip…](https://github.com/anomalyco/opencode/commit/65d023de3aa8f407743901e12e521d0ea9bcccab) | gsimone |
| 2026-12-07 | [feat(app): add a New navigation sidebar playground to the Lab (#68241)](https://github.com/anomalyco/opencode/commit/736eee925684b26e042bfbd55df105dc49ea63d6) | usrnk1 |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
