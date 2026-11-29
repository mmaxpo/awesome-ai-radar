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
| ⭐ **Stars** | 229.9k |
| 🍴 **Forks** | 31.3k |
| 🐞 **Open issues + PRs** | [4.2k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | TypeScript 62% · MDX 24% · Rust 12% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2) — 2026-11-26 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 764.1 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.4.2](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)
<sub>2026-11-26 · 3d ago</sub>

> **Highlights**
> - **GPT-6.2 System Prompt**: GPT-6.2 Sol and Astra, and the `gpt-latest` aliases, use a system prompt written for GPT-6.2. ([#66297](https://github.com/anomalyco/opencode/pull/66297))
> - **OpenCode Go Onboarding Fix**: After you connect OpenCode, the model picker lists OpenCode Go first. ([#66363](https://github.com/anomalyco/opencode/pull/66363))
> - **Esc Takes Back Your Last Message**: If the composer is empty, stopping a response with Esc before the model has written anything or called a tool removes your message and puts it back in the composer, images included, so you can edit it and send again. ([#65505](https://github.com/anomalyco/opencode/pull/65505))
> **Upgrade notes**
> - **"Always allow" for a web fetch allows that site only.** It used to allow every URL. Approvals saved by earlier versions stay as they were. ([#66000](https://github.com/anomalyco/opencode/pull/66000))
> …

### [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)
<sub>2026-11-23 · 5d ago</sub>

> **Highlights**
> - **macOS 12 Session Fix**: OpenCode can save assistant messages again on the older SQLite version included with macOS 12. ([#65771](https://github.com/anomalyco/opencode/pull/65771))
> - **Config-Only Providers Show Their Models**: Providers you set up only in your config, such as Ollama, now show their models in `/models` without a `/connect` login. ([#65793](https://github.com/anomalyco/opencode/pull/65793))
> - **Unread `/btw` Answers**: When a side question finishes behind another side-panel tab, its tab shows an unread dot until you open it. ([#65821](https://github.com/anomalyco/opencode/pull/65821))
> **Core**
> **Improvements**
> …

### [v2.4.0](https://github.com/anomalyco/opencode/releases/tag/v2.4.0)
<sub>2026-11-23 · 6d ago</sub>

> **Highlights**
> - **Built-In Desktop Browser**: Import your sign-ins and browsing history from Chrome, Edge, Firefox or Safari, and add extensions from Chromium browsers or the Chrome and Edge stores. Everything stays in one persistent desktop profile: chat links open signed in, your tabs survive restarts and the agent can read and drive the same pages without you switching apps. ([#63002](https://github.com/anomalyco/opencode/pull/63002), [#65073](https://github.com/anomalyco/opencode/pull/65073))
> - **Automations**: Ask the agent to run a prompt, a script or a shell command on a timer, on a cron schedule or when an MCP server sends an event, and manage them with `/automation`. Set `"automations": false` in your config if you don't want them. ([#65296](https://github.com/anomalyco/opencode/pull/65296), [#65186](https://github.com/anomalyco/opencode/pull/65186))
> - **Generate Videos**: When a connected provider has a video model, the agent can make videos with `generate_video`. It keeps working while the video renders and saves the files into your workspace when they're ready. ([#63666](https://github.com/anomalyco/opencode/pull/63666), [#65664](https://github.com/anomalyco/opencode/pull/65664))
> - **New TUI Look**: The TUI's new designs are on by default, and the `opencode` theme is the new one. Pick `opencode-classic` in **Theme** to keep the previous colors. ([#64988](https://github.com/anomalyco/opencode/pull/64988))
> - **Windows Taskbar Status**: On Windows, the taskbar button shows session progress, counts sessions that need you and flashes when a permission or question is waiting. ([#65317](https://github.com/anomalyco/opencode/pull/65317), [#65318](https://github.com/anomalyco/opencode/pull/65318), [#65319](https://github.com/anomalyco/opencode/pull/65319))
> …

### [v2.3.2](https://github.com/anomalyco/opencode/releases/tag/v2.3.2)
<sub>2026-11-18 · 11d ago</sub>

> **Highlights**
> - **GPT-6.2 Prompt Caching**: GPT-6.2 models don't cache a system prompt sent in the Responses `instructions` field, so every step re-billed it as uncached input. OpenCode now sends it as a leading developer message on every Responses route, including OpenAI (API key and ChatGPT sign-in), GitHub Copilot, Zen, Azure and OpenRouter, so it is cached from the second step on. ([#64542](https://github.com/anomalyco/opencode/pull/64542), [#64544](https://github.com/anomalyco/opencode/pull/64544))
> **Core**
> **Bug fixes**
> - Fixed GPT-6.2 models re-billing the system prompt as uncached input on every step. On GitHub Copilot `gpt-6.2-sol`, uncached input per step dropped from about 14,000 tokens to 3. Compaction through `/responses/compact` now reads the same cached prefix. ([#64542](https://github.com/anomalyco/opencode/pull/64542), [#64544](https://github.com/anomalyco/opencode/pull/64544))
> - `webfetch` structured output no longer repeats the `url` and `format` it was called with. ([#64534](https://github.com/anomalyco/opencode/pull/64534))

### [v2.3.1](https://github.com/anomalyco/opencode/releases/tag/v2.3.1)
<sub>2026-11-18 · 11d ago</sub>

> **Highlights**
> - **Timed-Out Shell Commands Keep Running**: A shell command still running when its timeout expires now moves to the background instead of being killed, so long builds and test runs finish and report back. A foreground `timeout: 0` now means the default 120 seconds. ([#63699](https://github.com/anomalyco/opencode/pull/63699))
> - **Compaction Without the Wait**: As a session nears automatic compaction, the summary is now written in the background, so your next prompt doesn't pause for it. Set `compaction.background: false` to turn it off; a background summary that ends up unused still costs tokens. ([#64290](https://github.com/anomalyco/opencode/pull/64290))
> - **GPT 6.2 with ChatGPT Sign-In**: GPT 6.2 Sol and GPT 6.2 Astra, plus their fast variants, now show up in the model picker when you sign in with ChatGPT. ([#64508](https://github.com/anomalyco/opencode/pull/64508))
> - **Update Plugins from Settings**: Open **Settings › Extensions**, click **Check for updates**, then **Update** on any plugin with a new version. ([#64511](https://github.com/anomalyco/opencode/pull/64511))
> - **Comment on Selected Code**: Selecting code in diff and file viewers now just selects it, so you can copy it, and an **Add comment** toolbar appears beside the selection. ([#64410](https://github.com/anomalyco/opencode/pull/64410))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [fix(core): include current title when regenerating session titles (#6…](https://github.com/anomalyco/opencode/commit/7e1e0293f95a07cf2451f7e0587ba7577e4a72b3) | opencode-agent[bot] |
| 2026-11-29 | [perf(core): gzip request bodies sent to OpenCode endpoints (#67053)](https://github.com/anomalyco/opencode/commit/1564bd56ea7e733e98f5a017aa9eb63d92e9f472) | kitlangton |
| 2026-11-29 | [fix(codemode): say which call failed when a script stops on a tool er…](https://github.com/anomalyco/opencode/commit/4679fea038c4cd972c27a8b50dc8dcdb5e274aa1) | rekram1-node |
| 2026-11-29 | [fix(cli): use the working directory, not PWD, for run and mini (#67047)](https://github.com/anomalyco/opencode/commit/e1d864a24dec1507160e430597eae53487358c21) | rekram1-node |
| 2026-11-29 | [refactor(core): type worker file errors and listed processes as union…](https://github.com/anomalyco/opencode/commit/708873745a3af61e57d52477338a75d9060c55dc) | rekram1-node |
| 2026-11-29 | [fix(core): fail over random web search on quota and provider errors (…](https://github.com/anomalyco/opencode/commit/1a5b3804ac2c896ceb78cb078e65e234a2a8bbe3) | rekram1-node |
| 2026-11-29 | [fix(core): list only usable machines as available in the system promp…](https://github.com/anomalyco/opencode/commit/42ea4010e2d5d50f2df4f4b796ab595327367e1a) | rekram1-node |
| 2026-11-29 | [refactor(core): replace EnvironmentUnavailable pointer checks with En…](https://github.com/anomalyco/opencode/commit/ef02a612a8fa27647c2a28c3c8b2b4097dcf479a) | kitlangton |
| 2026-11-29 | [fix(core): make idle background timers demand-driven so workerd Durab…](https://github.com/anomalyco/opencode/commit/f6e7f87ba011f1d84cf8056f13e2644811dd5793) | kitlangton |
| 2026-11-29 | [feat(core): report each machine's status as one union (#67058)](https://github.com/anomalyco/opencode/commit/39b07123c762959f41c921b8f52bcb043c707cc5) | rekram1-node |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
