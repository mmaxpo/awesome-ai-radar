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
| ⭐ **Stars** | 230.7k |
| 🍴 **Forks** | 31.5k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 63% · MDX 23% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4) — 2026-12-03 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 775.1 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)
<sub>2026-12-03 · today</sub>

> **Highlights**
> - **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
> - **Pop-Out Settings and Swatch Theme Picker**: Pop Settings into its own window with live cross-window sync, and browse themes in a searchable popover with 5-color swatches and live preview. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752))
> - **Jump to Sessions by ID and Deep Links**: Paste a session ID into the Command Palette in Desktop or TUI to jump straight to any session across servers, or open sessions directly via `opencode://session/<id>` deep links. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180))
> **Core**
> **Improvements**
> …

### [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)
<sub>2026-11-29 · 3d ago</sub>

> **Highlights**
> - **Automations in Desktop**: Open **Automations** from the sidebar or Home to view scheduled and event-driven automations across your servers, see which session each one wakes, and pause, resume, or delete them. ([#66393](https://github.com/anomalyco/opencode/pull/66393), [#66899](https://github.com/anomalyco/opencode/pull/66899))
> - **11 New Themes and Contrast Calibration**: Desktop adds Modus, Alabaster, VS Code, Cyberdream, Poimandres, Oxocarbon, Sakura, Espresso, Witch Hazel, E-Ink, and Dune, and calibrates all 35 existing non-default themes for WCAG 2.2 contrast. ([#66521](https://github.com/anomalyco/opencode/pull/66521), [#66528](https://github.com/anomalyco/opencode/pull/66528), [#66531](https://github.com/anomalyco/opencode/pull/66531))
> - **OpenMono Default Font**: Code blocks and the built-in terminal in Desktop now use OpenMono with bundled Nerd Font icons by default. Existing custom font settings stay unchanged. ([#64797](https://github.com/anomalyco/opencode/pull/64797))
> **Core**
> **Improvements**
> …

### [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)
<sub>2026-11-26 · 7d ago</sub>

> **Highlights**
> - **GPT-6.2 System Prompt**: GPT-6.2 Sol and Astra, and the `gpt-latest` aliases, use a system prompt written for GPT-6.2. ([#66297](https://github.com/anomalyco/opencode/pull/66297))
> - **OpenCode Go Onboarding Fix**: After you connect OpenCode, the model picker lists OpenCode Go first. ([#66363](https://github.com/anomalyco/opencode/pull/66363))
> - **Esc Takes Back Your Last Message**: If the composer is empty, stopping a response with Esc before the model has written anything or called a tool removes your message and puts it back in the composer, images included, so you can edit it and send again. ([#65505](https://github.com/anomalyco/opencode/pull/65505))
> **Upgrade notes**
> - **"Always allow" for a web fetch allows that site only.** It used to allow every URL. Approvals saved by earlier versions stay as they were. ([#66000](https://github.com/anomalyco/opencode/pull/66000))
> …

### [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)
<sub>2026-11-23 · 9d ago</sub>

> **Highlights**
> - **macOS 12 Session Fix**: OpenCode can save assistant messages again on the older SQLite version included with macOS 12. ([#65771](https://github.com/anomalyco/opencode/pull/65771))
> - **Config-Only Providers Show Their Models**: Providers you set up only in your config, such as Ollama, now show their models in `/models` without a `/connect` login. ([#65793](https://github.com/anomalyco/opencode/pull/65793))
> - **Unread `/btw` Answers**: When a side question finishes behind another side-panel tab, its tab shows an unread dot until you open it. ([#65821](https://github.com/anomalyco/opencode/pull/65821))
> **Core**
> **Improvements**
> …

### [v2.4.0](https://github.com/anomalyco/opencode/releases/tag/v2.4.0)
<sub>2026-11-23 · 9d ago</sub>

> **Highlights**
> - **Built-In Desktop Browser**: Import your sign-ins and browsing history from Chrome, Edge, Firefox or Safari, and add extensions from Chromium browsers or the Chrome and Edge stores. Everything stays in one persistent desktop profile: chat links open signed in, your tabs survive restarts and the agent can read and drive the same pages without you switching apps. ([#63002](https://github.com/anomalyco/opencode/pull/63002), [#65073](https://github.com/anomalyco/opencode/pull/65073))
> - **Automations**: Ask the agent to run a prompt, a script or a shell command on a timer, on a cron schedule or when an MCP server sends an event, and manage them with `/automation`. Set `"automations": false` in your config if you don't want them. ([#65296](https://github.com/anomalyco/opencode/pull/65296), [#65186](https://github.com/anomalyco/opencode/pull/65186))
> - **Generate Videos**: When a connected provider has a video model, the agent can make videos with `generate_video`. It keeps working while the video renders and saves the files into your workspace when they're ready. ([#63666](https://github.com/anomalyco/opencode/pull/63666), [#65664](https://github.com/anomalyco/opencode/pull/65664))
> - **New TUI Look**: The TUI's new designs are on by default, and the `opencode` theme is the new one. Pick `opencode-classic` in **Theme** to keep the previous colors. ([#64988](https://github.com/anomalyco/opencode/pull/64988))
> - **Windows Taskbar Status**: On Windows, the taskbar button shows session progress, counts sessions that need you and flashes when a permission or question is waiting. ([#65317](https://github.com/anomalyco/opencode/pull/65317), [#65318](https://github.com/anomalyco/opencode/pull/65318), [#65319](https://github.com/anomalyco/opencode/pull/65319))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(core): revive dropped MCP servers when opening event subscription…](https://github.com/anomalyco/opencode/commit/b6eedbdcc2cd30f4b528c0ba2e44aab7c246cb12) | rekram1-node |
| 2026-12-03 | [fix(core): drop stale MCP tools on credential change and recover need…](https://github.com/anomalyco/opencode/commit/650650ecd66b414751d0d33ecf86b503d41a11f0) | rekram1-node |
| 2026-12-03 | [fix(core): accept both sap-ai-provider package names (#67848)](https://github.com/anomalyco/opencode/commit/86aee9c4b4b9e2f1882c383bbd9d059c01185e31) | jerome-benoit |
| 2026-12-03 | [fix(core): use dedicated savedKey for MCP tool cache (#67896)](https://github.com/anomalyco/opencode/commit/c94d53cee0877367c775277473792e129fbd622d) | rekram1-node |
| 2026-12-03 | [fix(core): classify connect-time MCP 401 after refresh as needs_auth …](https://github.com/anomalyco/opencode/commit/3bc182ce5491f0b7210999c1a59b2c0ffea2e4a4) | rekram1-node |
| 2026-12-03 | [fix(core): treat HTTP 400 missing session ID as MCP session expiry (#…](https://github.com/anomalyco/opencode/commit/270b872ce64e422c916a33f499fc108068fc450b) | rekram1-node |
| 2026-12-03 | [chore(release): v2.4.4 (#67894)](https://github.com/anomalyco/opencode/commit/1855aa2465be117e0669aaa6e0dd9f3936c1a997) | github-actions[bot] |
| 2026-12-03 | [fix(core): harden hello-refused close, remote paging, and legacy upda…](https://github.com/anomalyco/opencode/commit/e094ba1af7876b6ff8b7f558fd92dadd561de882) | kitlangton |
| 2026-12-02 | [test(app): provide save patterns in permission dock e2e fixtures (#67…](https://github.com/anomalyco/opencode/commit/00599646774b196de659281e73d2072e8eb85358) | rekram1-node |
| 2026-12-02 | [chore(schema): keep google_ai_plan local-only outside dev builds (#67…](https://github.com/anomalyco/opencode/commit/0d7474c9f4cbbb155638dc2bcd39d1b85d08c849) | rekram1-node |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
