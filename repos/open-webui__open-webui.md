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
| ⭐ **Stars** | 162.1k |
| 🍴 **Forks** | 23.5k |
| 🐞 **Open issues + PRs** | [291](https://github.com/open-webui/open-webui/issues) |
| 💻 **Languages** | Svelte 40% · Python 37% · JavaScript 14% · TypeScript 7% · CSS 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ollama` `ollama-webui` `llm` `webui` `self-hosted` `llm-ui` `llm-webui` `llms` `rag` `ai` `open-webui` `ui` `openai` `mcp` `openapi` |
| 🕒 **Last activity** | 2026-12-25 (yesterday) |
| 📅 **Created** | 2023-10-06 |
| 📦 **Latest release** | [v0.14.3](https://github.com/open-webui/open-webui/releases/tag/v0.14.3) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1071.3 MB |
| 🌐 **Website** | https://openwebui.com |

## 📦 Recent releases

### [v0.14.3](https://github.com/open-webui/open-webui/releases/tag/v0.14.3)
<sub>2026-12-18 · 7d ago</sub>

> **Added**
> - **Chat controls.** When the machine and working directory labels don’t fit beside the message box, you can find both controls in the “+” menu. Choosing a setting under Tool Permissions returns you to that menu.
> - **Large canvas edits.** The assistant can add or remove large groups of canvas elements more quickly while Open WebUI continues to handle other requests.
> - **Accessibility improvements.** Screen readers announce how long ago each sidebar chat was updated, distinguish note pages from their action buttons and identify new activity, unsaved changes and loading states. Accessibility Mode keeps group message avatars from overlapping, enlarges the Back and Expand buttons in the automation editor and improves contrast for green and yellow text in light mode.
> - **General improvements.** Various improvements were implemented across the application to enhance performance, stability, and security.
> - **Translation updates.** Updated the Latin-script Uzbek translation.
> …

### [v0.14.2](https://github.com/open-webui/open-webui/releases/tag/v0.14.2)
<sub>2026-12-18 · 8d ago</sub>

> **Added**
> - **Folders connected to machines.** When you open a folder with a machine and no preset model, you can start typing while Open WebUI looks for coding agents. In a test where that lookup took 2.5 seconds, the folder and message box were ready in 130 milliseconds, down from 2,689. [#36628](https://github.com/open-webui/open-webui/pull/36628), [#36627](https://github.com/open-webui/open-webui/discussions/36627)
> - **Opening and searching Notes.** The Notes list opens faster, especially when you have long notes. In a test with 250 notes holding 40 MB of text, the median load time fell from 438 to 77 milliseconds on SQLite and from 486 to 110 on PostgreSQL. Searching the same notes on PostgreSQL took 509 milliseconds, down from 906. [#36585](https://github.com/open-webui/open-webui/pull/36585), [#36584](https://github.com/open-webui/open-webui/discussions/36584)
> - **Usage statistics.** Settings > Usage and the Usage widget on Home load faster. In a PostgreSQL 16 test with 12,000 messages and 1,500 replies that used tools, median load time fell from 720 to 263 milliseconds in Settings and from 92 to 45 milliseconds on Home. [#36660](https://github.com/open-webui/open-webui/pull/36660), [#36658](https://github.com/open-webui/open-webui/discussions/36658)
> - **Chats with tool calls.** Chats with several tool calls open faster and use less browser processing time as the reply streams. In a Chromium test with 15 completed tool calls, the chat appeared in 511 milliseconds, down from 639. [#36625](https://github.com/open-webui/open-webui/pull/36625), [#36623](https://github.com/open-webui/open-webui/discussions/36623)
> - **Replies with skills.** Models with Builtin Tools and Skills enabled can start replying sooner because Open WebUI loads skill instructions and files only as needed. In a SQLite test with 30 skills and 1.5 MB of files per skill, loading the skill list took a median of 3.7 milliseconds, down from 51. [#36659](https://github.com/open-webui/open-webui/pull/36659), [#36657](https://github.com/open-webui/open-webui/discussions/36657)
> …

### [v0.14.1](https://github.com/open-webui/open-webui/releases/tag/v0.14.1)
<sub>2026-12-17 · 9d ago</sub>

> **Added**
> - **Saved artifacts.** Ask the assistant to build an interactive page, or choose 'Save' on an HTML preview to keep it in Library > Artifacts. You can attach it to another chat or restore an earlier version while keeping its saved data. People you share it with see the same saved data. An artifact can use tools with your permission.
> - **Shared canvases.** Sketch a diagram in Library > Canvas with shapes, arrows, sticky notes and freehand drawings. You can see each other’s cursors as you work and leave comments at specific points. Export the board as a PNG or exchange it with other apps using JSON Canvas.
> - **Drawing with the assistant.** Ask the assistant to turn a description into a flowchart or sequence diagram on a canvas. Select part of the diagram to revise it together, then move the shapes or edit their labels yourself.
> - **Images on a canvas.** Paste an image onto a canvas and draw on it. Your marks follow the image when you move or resize it. Paste a link to a task, note or chat to add a reference to it.
> - **Home widgets.** Choose 'Edit Home' on the new chat screen to add, move and resize widgets. You can edit a note, check your calendar, see which chats need your approval or follow an automation’s latest run. Ask the assistant to make a custom widget or choose 'Add to Home' on a saved artifact. [#9339](https://github.com/open-webui/open-webui/discussions/9339)
> …

### [v0.14.0](https://github.com/open-webui/open-webui/releases/tag/v0.14.0)
<sub>2026-12-07 · 18d ago</sub>

> **Added**
> - **Sharing with teams.** Share a project folder, model or knowledge base with a team, then pin it on the team’s overview so members can find it. When an admin enables Teams and grants creation access, people can create public or invite-only teams. Owners can organize subteams. [#17858](https://github.com/open-webui/open-webui/issues/17858)
> - **Programmable automations.** Set up a scheduled check that only calls a model when something changes. Its Python action can read a value with an approved tool, compare it with the last run and save the new value for next time. A run triggered by an external service through a webhook uses the owner’s access too. [#35382](https://github.com/open-webui/open-webui/pull/35382), [#35384](https://github.com/open-webui/open-webui/pull/35384), [#35378](https://github.com/open-webui/open-webui/issues/35378), [#35379](https://github.com/open-webui/open-webui/issues/35379)
> - **Faster chat tabs in Safari.** Folder chats appear sooner in Safari when you already have several tabs open. In testing, the first frame of the third through eighth chat appeared in 0.6–0.8 seconds, down from 1.1–2.0. With eight tabs open, putting the cursor in the message box took 1–4 milliseconds, down from 227–410. [#35696](https://github.com/open-webui/open-webui/pull/35696), [#35703](https://github.com/open-webui/open-webui/pull/35703), [#35689](https://github.com/open-webui/open-webui/pull/35689), [#35205](https://github.com/open-webui/open-webui/pull/35205), [#35688](https://github.com/open-webui/open-webui/issues/35688), [#35188](https://github.com/open-webui/open-webui/issues/35188), [#35695](https://github.com/open-webui/open-webui/issues/35695), [#35702](https://github.com/open-webui/open-webui/issues/35702)
> - **Activity on new chats.** When the selected model has no suggested prompts, the new-chat page can show recent activity in places you can open. Jump to a reply or automation run, with chats waiting for your approval listed first. Filter by Teams to see who added a member, or choose You to include activity in chats and automations you own. [#35830](https://github.com/open-webui/open-webui/pull/35830), [#35827](https://github.com/open-webui/open-webui/pull/35827), [#35826](https://github.com/open-webui/open-webui/pull/35826), [#35823](https://github.com/open-webui/open-webui/issues/35823), [#35822](https://github.com/open-webui/open-webui/issues/35822), [#35809](https://github.com/open-webui/open-webui/issues/35809)
> - **Two-way calendar sync.** Move a meeting in Open WebUI and see the new time in your usual calendar app. Connect your iCloud, Fastmail or Nextcloud account using CalDAV and select which calendars to sync. Changes go both ways on calendars you can edit. [#24079](https://github.com/open-webui/open-webui/issues/24079)
> …

### [v0.13.5](https://github.com/open-webui/open-webui/releases/tag/v0.13.5)
<sub>2026-11-25 · 1mo ago</sub>

> **Added**
> - **Folder workspaces.** Run your project’s tests in a terminal and try the app in a browser while your chat stays open beside them. Choose the computer and project directory once for the folder. Even in a shared folder, everyone can return to their own tabs and layout. If you used the standalone Open WebUI Computer (cptr) app, that workflow is now built into Open WebUI. [#34804](https://github.com/open-webui/open-webui/pull/34804), [#34805](https://github.com/open-webui/open-webui/pull/34805), [#34800](https://github.com/open-webui/open-webui/issues/34800), [#34803](https://github.com/open-webui/open-webui/issues/34803)
> - **Project instructions and skills.** Tell the assistant how your project works once in an `AGENTS.md` or `CLAUDE.md` file. Every new chat in that project folder reads those instructions. Connect the project machine with Open Terminal 0.18.0 or later and the assistant can also follow reusable project instructions called skills, run checks in your terminal and inspect the result in your browser tab.
> - **Long chat performance.** Sending a message was 34× faster in our 130 MB PostgreSQL test chat. The server accepted it in 0.32 seconds, down from 10.9, because it now saves just the messages that changed. Database writes fell from 533 MB to 2 KB per message. [#34689](https://github.com/open-webui/open-webui/pull/34689), [#34671](https://github.com/open-webui/open-webui/pull/34671), [#34688](https://github.com/open-webui/open-webui/issues/34688), [#34672](https://github.com/open-webui/open-webui/issues/34672), [#34674](https://github.com/open-webui/open-webui/issues/34674), [#34670](https://github.com/open-webui/open-webui/issues/34670), [#34646](https://github.com/open-webui/open-webui/issues/34646)
> - **Automatic model selection.** Put one router in the chat’s model picker and it can send coding questions to one model and writing requests to another. Admins choose text patterns or describe the kind of question each model should handle. If nothing matches, the router uses the first model on its list or picks one at random. [#34900](https://github.com/open-webui/open-webui/pull/34900), [#34895](https://github.com/open-webui/open-webui/pull/34895), [#34791](https://github.com/open-webui/open-webui/pull/34791), [#34796](https://github.com/open-webui/open-webui/pull/34796), [#34908](https://github.com/open-webui/open-webui/pull/34908), [#34662](https://github.com/open-webui/open-webui/pull/34662), [#34956](https://github.com/open-webui/open-webui/pull/34956), [#34957](https://github.com/open-webui/open-webui/pull/34957), [#34887](https://github.com/open-webui/open-webui/issues/34887), [#34786](https://github.com/open-webui/open-webui/issues/34786), [#34793](https://github.com/open-webui/open-webui/issues/34793), [#34897](https://github.com/open-webui/open-webui/issues/34897), [#34898](https://github.com/open-webui/open-webui/issues/34898), [#34466](https://github.com/open-webui/open-webui/discussions/34466), [#15996](https://github.com/open-webui/open-webui/discussions/15996)
> - **Citations beside the chat.** Hover over a source number for a quick excerpt, or click it to read the evidence beside the answer. You can compare passages from the same document, see how closely they match your question and jump to the cited PDF page when page information is available. [#34923](https://github.com/open-webui/open-webui/pull/34923), [#34836](https://github.com/open-webui/open-webui/pull/34836), [#34921](https://github.com/open-webui/open-webui/issues/34921), [#34828](https://github.com/open-webui/open-webui/issues/34828), [#34831](https://github.com/open-webui/open-webui/issues/34831), [#34832](https://github.com/open-webui/open-webui/issues/34832), [#34833](https://github.com/open-webui/open-webui/issues/34833), [#34913](https://github.com/open-webui/open-webui/issues/34913), [#34834](https://github.com/open-webui/open-webui/issues/34834), [#34829](https://github.com/open-webui/open-webui/issues/34829), [#20829](https://github.com/open-webui/open-webui/discussions/20829)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [refac](https://github.com/open-webui/open-webui/commit/8f8ff29b4c6e869049ccc915b2d73ab5ff3f03d4) | tjbck |
| 2026-12-18 | [Merge pull request #36765 from open-webui/dev](https://github.com/open-webui/open-webui/commit/dd63cdd5ee1124ca10ac73bdea8fae7744dc5be5) | tjbck |
| 2026-12-18 | [fix: citation preview marks the wrong text, or nothing, for Chinese a…](https://github.com/open-webui/open-webui/commit/c1314f8247e6caad88665c808bd231852283565f) | Classic298 |
| 2026-12-18 | [fix: thought blocks stay hidden and re-animate when opened during str…](https://github.com/open-webui/open-webui/commit/e2691ada3d314c05d3aebc8fdec2bea192873eba) | Classic298 |
| 2026-12-18 | [perf: avoid repeated style recalculations while replies stream (#36762)](https://github.com/open-webui/open-webui/commit/959dad63b4695f94ce424b4747d9dc56519a8018) | Classic298 |
| 2026-12-18 | [refac](https://github.com/open-webui/open-webui/commit/72bf58b315409457fe76b0421082728bba0e4622) | tjbck |
| 2026-12-18 | [fix: published calendar link downloads the full calendar on every ref…](https://github.com/open-webui/open-webui/commit/35a28216a4103812b0c8cb7649ee28ba90bce843) | Classic298 |
| 2026-12-18 | [fix: leave user and date variables in chat text as written (#36757)](https://github.com/open-webui/open-webui/commit/a782f1d7f77d1ad151c3c5ce84c4a3707369a40e) | Classic298 |
| 2026-12-18 | [fix: SSO identity confirmation gets stuck after a failed sign-in (#36…](https://github.com/open-webui/open-webui/commit/1c1b91a595d8f7e50de2dc5d19bb5dc32a8a64d9) | Classic298 |
| 2026-12-18 | [refac: limit canvas tool edits (#36759)](https://github.com/open-webui/open-webui/commit/b377d7296f59b17e84f6fe0850982a74175d2a7c) | Classic298 |

[See all commits ↗](https://github.com/open-webui/open-webui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/open-webui/open-webui.git
```
