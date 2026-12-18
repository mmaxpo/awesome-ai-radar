# open-webui/open-webui

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/open-webui/open-webui)

> User-friendly AI Interface (Supports Ollama, OpenAI API, ...)

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Self-hosted chat UI for Ollama and OpenAI-compatible APIs |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 161.4k |
| 🍴 **Forks** | 23.4k |
| 🐞 **Open issues + PRs** | [179](https://github.com/open-webui/open-webui/issues) |
| 💻 **Languages** | Svelte 40% · Python 37% · JavaScript 14% · TypeScript 7% · CSS 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ollama` `ollama-webui` `llm` `webui` `self-hosted` `llm-ui` `llm-webui` `llms` `rag` `ai` `open-webui` `ui` `openai` `mcp` `openapi` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-10-06 |
| 📦 **Latest release** | [v0.14.2](https://github.com/open-webui/open-webui/releases/tag/v0.14.2) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1069.6 MB |
| 🌐 **Website** | https://openwebui.com |

## 📦 Recent releases

### [v0.14.2](https://github.com/open-webui/open-webui/releases/tag/v0.14.2)
<sub>2026-12-18 · today</sub>

> **Added**
> - **Folders connected to machines.** When you open a folder with a machine and no preset model, you can start typing while Open WebUI looks for coding agents. In a test where that lookup took 2.5 seconds, the folder and message box were ready in 130 milliseconds, down from 2,689. [#36628](https://github.com/open-webui/open-webui/pull/36628), [#36627](https://github.com/open-webui/open-webui/discussions/36627)
> - **Opening and searching Notes.** The Notes list opens faster, especially when you have long notes. In a test with 250 notes holding 40 MB of text, the median load time fell from 438 to 77 milliseconds on SQLite and from 486 to 110 on PostgreSQL. Searching the same notes on PostgreSQL took 509 milliseconds, down from 906. [#36585](https://github.com/open-webui/open-webui/pull/36585), [#36584](https://github.com/open-webui/open-webui/discussions/36584)
> - **Usage statistics.** Settings > Usage and the Usage widget on Home load faster. In a PostgreSQL 16 test with 12,000 messages and 1,500 replies that used tools, median load time fell from 720 to 263 milliseconds in Settings and from 92 to 45 milliseconds on Home. [#36660](https://github.com/open-webui/open-webui/pull/36660), [#36658](https://github.com/open-webui/open-webui/discussions/36658)
> - **Chats with tool calls.** Chats with several tool calls open faster and use less browser processing time as the reply streams. In a Chromium test with 15 completed tool calls, the chat appeared in 511 milliseconds, down from 639. [#36625](https://github.com/open-webui/open-webui/pull/36625), [#36623](https://github.com/open-webui/open-webui/discussions/36623)
> - **Replies with skills.** Models with Builtin Tools and Skills enabled can start replying sooner because Open WebUI loads skill instructions and files only as needed. In a SQLite test with 30 skills and 1.5 MB of files per skill, loading the skill list took a median of 3.7 milliseconds, down from 51. [#36659](https://github.com/open-webui/open-webui/pull/36659), [#36657](https://github.com/open-webui/open-webui/discussions/36657)
> …

### [v0.14.1](https://github.com/open-webui/open-webui/releases/tag/v0.14.1)
<sub>2026-12-17 · yesterday</sub>

> **Added**
> - **Saved artifacts.** Ask the assistant to build an interactive page, or choose 'Save' on an HTML preview to keep it in Library > Artifacts. You can attach it to another chat or restore an earlier version while keeping its saved data. People you share it with see the same saved data. An artifact can use tools with your permission.
> - **Shared canvases.** Sketch a diagram in Library > Canvas with shapes, arrows, sticky notes and freehand drawings. You can see each other’s cursors as you work and leave comments at specific points. Export the board as a PNG or exchange it with other apps using JSON Canvas.
> - **Drawing with the assistant.** Ask the assistant to turn a description into a flowchart or sequence diagram on a canvas. Select part of the diagram to revise it together, then move the shapes or edit their labels yourself.
> - **Images on a canvas.** Paste an image onto a canvas and draw on it. Your marks follow the image when you move or resize it. Paste a link to a task, note or chat to add a reference to it.
> - **Home widgets.** Choose 'Edit Home' on the new chat screen to add, move and resize widgets. You can edit a note, check your calendar, see which chats need your approval or follow an automation’s latest run. Ask the assistant to make a custom widget or choose 'Add to Home' on a saved artifact. [#9339](https://github.com/open-webui/open-webui/discussions/9339)
> …

### [v0.14.0](https://github.com/open-webui/open-webui/releases/tag/v0.14.0)
<sub>2026-12-07 · 10d ago</sub>

> **Added**
> - **Sharing with teams.** Share a project folder, model or knowledge base with a team, then pin it on the team’s overview so members can find it. When an admin enables Teams and grants creation access, people can create public or invite-only teams. Owners can organize subteams. [#17858](https://github.com/open-webui/open-webui/issues/17858)
> - **Programmable automations.** Set up a scheduled check that only calls a model when something changes. Its Python action can read a value with an approved tool, compare it with the last run and save the new value for next time. A run triggered by an external service through a webhook uses the owner’s access too. [#35382](https://github.com/open-webui/open-webui/pull/35382), [#35384](https://github.com/open-webui/open-webui/pull/35384), [#35378](https://github.com/open-webui/open-webui/issues/35378), [#35379](https://github.com/open-webui/open-webui/issues/35379)
> - **Faster chat tabs in Safari.** Folder chats appear sooner in Safari when you already have several tabs open. In testing, the first frame of the third through eighth chat appeared in 0.6–0.8 seconds, down from 1.1–2.0. With eight tabs open, putting the cursor in the message box took 1–4 milliseconds, down from 227–410. [#35696](https://github.com/open-webui/open-webui/pull/35696), [#35703](https://github.com/open-webui/open-webui/pull/35703), [#35689](https://github.com/open-webui/open-webui/pull/35689), [#35205](https://github.com/open-webui/open-webui/pull/35205), [#35688](https://github.com/open-webui/open-webui/issues/35688), [#35188](https://github.com/open-webui/open-webui/issues/35188), [#35695](https://github.com/open-webui/open-webui/issues/35695), [#35702](https://github.com/open-webui/open-webui/issues/35702)
> - **Activity on new chats.** When the selected model has no suggested prompts, the new-chat page can show recent activity in places you can open. Jump to a reply or automation run, with chats waiting for your approval listed first. Filter by Teams to see who added a member, or choose You to include activity in chats and automations you own. [#35830](https://github.com/open-webui/open-webui/pull/35830), [#35827](https://github.com/open-webui/open-webui/pull/35827), [#35826](https://github.com/open-webui/open-webui/pull/35826), [#35823](https://github.com/open-webui/open-webui/issues/35823), [#35822](https://github.com/open-webui/open-webui/issues/35822), [#35809](https://github.com/open-webui/open-webui/issues/35809)
> - **Two-way calendar sync.** Move a meeting in Open WebUI and see the new time in your usual calendar app. Connect your iCloud, Fastmail or Nextcloud account using CalDAV and select which calendars to sync. Changes go both ways on calendars you can edit. [#24079](https://github.com/open-webui/open-webui/issues/24079)
> …

### [v0.13.5](https://github.com/open-webui/open-webui/releases/tag/v0.13.5)
<sub>2026-11-25 · 23d ago</sub>

> **Added**
> - **Folder workspaces.** Run your project’s tests in a terminal and try the app in a browser while your chat stays open beside them. Choose the computer and project directory once for the folder. Even in a shared folder, everyone can return to their own tabs and layout. If you used the standalone Open WebUI Computer (cptr) app, that workflow is now built into Open WebUI. [#34804](https://github.com/open-webui/open-webui/pull/34804), [#34805](https://github.com/open-webui/open-webui/pull/34805), [#34800](https://github.com/open-webui/open-webui/issues/34800), [#34803](https://github.com/open-webui/open-webui/issues/34803)
> - **Project instructions and skills.** Tell the assistant how your project works once in an `AGENTS.md` or `CLAUDE.md` file. Every new chat in that project folder reads those instructions. Connect the project machine with Open Terminal 0.18.0 or later and the assistant can also follow reusable project instructions called skills, run checks in your terminal and inspect the result in your browser tab.
> - **Long chat performance.** Sending a message was 34× faster in our 130 MB PostgreSQL test chat. The server accepted it in 0.32 seconds, down from 10.9, because it now saves just the messages that changed. Database writes fell from 533 MB to 2 KB per message. [#34689](https://github.com/open-webui/open-webui/pull/34689), [#34671](https://github.com/open-webui/open-webui/pull/34671), [#34688](https://github.com/open-webui/open-webui/issues/34688), [#34672](https://github.com/open-webui/open-webui/issues/34672), [#34674](https://github.com/open-webui/open-webui/issues/34674), [#34670](https://github.com/open-webui/open-webui/issues/34670), [#34646](https://github.com/open-webui/open-webui/issues/34646)
> - **Automatic model selection.** Put one router in the chat’s model picker and it can send coding questions to one model and writing requests to another. Admins choose text patterns or describe the kind of question each model should handle. If nothing matches, the router uses the first model on its list or picks one at random. [#34900](https://github.com/open-webui/open-webui/pull/34900), [#34895](https://github.com/open-webui/open-webui/pull/34895), [#34791](https://github.com/open-webui/open-webui/pull/34791), [#34796](https://github.com/open-webui/open-webui/pull/34796), [#34908](https://github.com/open-webui/open-webui/pull/34908), [#34662](https://github.com/open-webui/open-webui/pull/34662), [#34956](https://github.com/open-webui/open-webui/pull/34956), [#34957](https://github.com/open-webui/open-webui/pull/34957), [#34887](https://github.com/open-webui/open-webui/issues/34887), [#34786](https://github.com/open-webui/open-webui/issues/34786), [#34793](https://github.com/open-webui/open-webui/issues/34793), [#34897](https://github.com/open-webui/open-webui/issues/34897), [#34898](https://github.com/open-webui/open-webui/issues/34898), [#34466](https://github.com/open-webui/open-webui/discussions/34466), [#15996](https://github.com/open-webui/open-webui/discussions/15996)
> - **Citations beside the chat.** Hover over a source number for a quick excerpt, or click it to read the evidence beside the answer. You can compare passages from the same document, see how closely they match your question and jump to the cited PDF page when page information is available. [#34923](https://github.com/open-webui/open-webui/pull/34923), [#34836](https://github.com/open-webui/open-webui/pull/34836), [#34921](https://github.com/open-webui/open-webui/issues/34921), [#34828](https://github.com/open-webui/open-webui/issues/34828), [#34831](https://github.com/open-webui/open-webui/issues/34831), [#34832](https://github.com/open-webui/open-webui/issues/34832), [#34833](https://github.com/open-webui/open-webui/issues/34833), [#34913](https://github.com/open-webui/open-webui/issues/34913), [#34834](https://github.com/open-webui/open-webui/issues/34834), [#34829](https://github.com/open-webui/open-webui/issues/34829), [#20829](https://github.com/open-webui/open-webui/discussions/20829)
> …

### [v0.13.4](https://github.com/open-webui/open-webui/releases/tag/v0.13.4)
<sub>2026-11-17 · 1mo ago</sub>

> **Added**
> - **Bring your own computer with Tether.** Tether turns your own computer into part of Open WebUI: models from Ollama, LM Studio or any OpenAI-compatible server, OpenAPI and MCP tool servers and Open Terminal servers that you add in the Tether app now show up just for you in the model selector, the Tools list of the + menu and the terminal menu of any Open WebUI you connect, from whatever device you open it on, and Open WebUI reaches them through Tether, so their addresses, commands and keys never leave your computer. This needs Tether 0.1.14 or later, or 0.1.16 for MCP servers, tool servers and terminals need "ENABLE_TOOL_SERVERS" turned on, and a Tether model whose ID matches a model already in Open WebUI stays hidden. Tether replaces Direct Connections. [#34397](https://github.com/open-webui/open-webui/issues/34397)
> - **Sandboxed agents on your own computer.** Tether 0.1.13 or later can lock the terminal on your computer into a sandbox, so models and coding agents work in your real files without reaching the rest of your machine: on macOS and supported Windows devices, Open Terminal and everything it launches, coding agents included, can only touch the one folder you pick, run offline unless you turn on Network access and accept no incoming connections, with no Docker, virtual machine or administrator setup needed. If the sandbox cannot be enforced, the terminal stays stopped instead of quietly running without it, and browser and desktop control stay off while it is on. Turn it on in Tether under Settings > Open Terminal > Sandbox.
> - **Local MCP servers through Tether.** Open WebUI can now use MCP servers that run as a local command over stdio, the way many MCP servers are distributed, by launching them on your computer through Tether 0.1.16 or later, with no proxy such as mcpo and no port to open. Add one in Tether under Settings > Integrations > Tools with its command, or connect an MCP server by its web address, and pick it from the Tools list of the + menu. Local commands run with your own account's access, outside Tether's workspace sandbox.
> - **A computer for every user.** With Terminals 0.4.0 or later connected, Open WebUI now hands out sandboxed computers on demand: anyone with Write access to the connection can create a terminal right from the terminal menu of the message input, pick whether everyone shares one machine or each user, chat or model gets its own, and set its image, CPU, memory, storage, network profile, environment variables, start directory and a setup script that, for example, clones a repository and installs its dependencies, without an administrator setting up each one. Terminals can be shared with users and groups and their instances started, stopped, restarted or deleted, a View files option opens any terminal's files without selecting it for the chat, System info shows how the setup script went, and those who manage a terminal can open the files and system info of other people's running instances. Start and Stop need Terminals 0.4.1 or later, the start directory and setup script need Open Terminal 0.17.7 or later in the terminal's image, and network profiles are the ones an administrator defined with "TERMINALS_NETWORK_PROFILES".
> - **Coding agents as chat models.** Coding agents now work much like any other model in the chat. Hermes, Antigravity, GitHub Copilot, Goose and Qwen Code join Codex, Claude Code, Cursor, Grok, OpenCode, Cline, Gemini CLI and Pi, and any other ACP agent added to Open Terminal with "OPEN_TERMINAL_ACP_AGENTS" works as well, once it is installed and signed in on the terminal. Auto for tool permissions now lets Codex, Claude Code and Grok approve routine actions themselves and pass on only what they escalate, and the reasoning effort in the advanced parameters now also applies to Claude Code, Pi and ACP agents that offer effort levels, such as OpenCode, which stop with an error when the chosen level is not offered for the model. Replies can now be regenerated and earlier messages edited, and a forked or cloned agent chat picks up where the original left off: Codex continues its own conversation from that point, other agents start over from the chat so far, and file changes the agent already made stay. Claude Code continues its own conversation too with the next Open Terminal release after 0.17.20 and until then asks you to update Open Terminal instead. The new agents and Auto for Claude Code and Grok need Open Terminal 0.17.19 or later, and effort for Claude Code, Pi and ACP agents needs 0.17.9 or later. [#34167](https://github.com/open-webui/open-webui/issues/34167)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Merge pull request #36687 from open-webui/dev](https://github.com/open-webui/open-webui/commit/e18db2e4badac10eb50c219483694b6cccf1faea) | tjbck |
| 2026-12-18 | [refac](https://github.com/open-webui/open-webui/commit/13980d86de5ff1f0d26e46ca52b11b3c81b010eb) | tjbck |
| 2026-12-18 | [refac](https://github.com/open-webui/open-webui/commit/3cca42297635342aff3a328917067780294d7a0d) | tjbck |
| 2026-12-18 | [fix: changing a user's role or group signs them out or cuts off their…](https://github.com/open-webui/open-webui/commit/3590a369335e24c0198da51682e61daa4bc314b4) | Classic298 |
| 2026-12-18 | [fix: signing in without HTTPS signs out every tab when two other tabs…](https://github.com/open-webui/open-webui/commit/d6cb92a09175ec528a43a937b5dc82b4070d914d) | Classic298 |
| 2026-12-18 | [fix: people behind one network address are sent to the sign-in page a…](https://github.com/open-webui/open-webui/commit/df07b1c948c9d477d75b86b7d3f074d3bced3e2b) | Classic298 |
| 2026-12-18 | [fix(a11y): name the scrollable output and log boxes for screen reader…](https://github.com/open-webui/open-webui/commit/e041f740dbec01c66708a3a6f7db824c926e80d3) | silentoplayz |
| 2026-12-18 | [fix: thinking shows inside the answer when a reply mentions triple ba…](https://github.com/open-webui/open-webui/commit/aaa72c50655c7c33dab7c1806cf8ce09a727e331) | Classic298 |
| 2026-12-18 | [refac: a machine cannot sign in through its tunnel (#36692)](https://github.com/open-webui/open-webui/commit/e2e227d580de8f367b268f83a517c297686f2aa7) | Classic298 |
| 2026-12-18 | [fix: SCIM group renames can clear a group's name and searches return …](https://github.com/open-webui/open-webui/commit/80e087ccf3230498f6bde5c3776828f01fcdae11) | Classic298 |

[See all commits ↗](https://github.com/open-webui/open-webui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/open-webui/open-webui.git
```
