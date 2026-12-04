# HKUDS/nanobot

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/HKUDS/nanobot)

> Your lightweight open-source personal agent.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Lightweight open-source personal agent |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 50.5k |
| 🍴 **Forks** | 8.8k |
| 🐞 **Open issues + PRs** | [863](https://github.com/HKUDS/nanobot/issues) |
| 💻 **Languages** | Python 60% · TypeScript 39% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-agents` `openclaw` `agent-framework` `chatbot` `chatops` `discord-bot` `llm-agents` `llms` `local-llm` `mcp` `model-context-protocol` `multi-agent` `openai-compatible` `personal-ai-assistant` `python` `self-hosted` `telegram-bot-ai-assistant` `webui` `workflow-automation` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-02-01 |
| 📦 **Latest release** | [v0.4.2](https://github.com/HKUDS/nanobot/releases/tag/v0.4.2) — 2026-11-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 92.9 MB |
| 🌐 **Website** | https://nanobot.wiki |

## 📦 Recent releases

### [v0.4.2](https://github.com/HKUDS/nanobot/releases/tag/v0.4.2)
<sub>2026-11-21 · 12d ago</sub>

> **Changes**
> - Connect over SSH to gateways that also advertise a public WebSocket URL. **Use existing SSH settings** now supports Windows hosts where Python 3 is available as `python`. The quick-pairing command remains Linux-only; gateway-native TLS and `trustedProxyAuth` are still unsupported over SSH. [#6682](https://github.com/HKUDS/nanobot/pull/6682)
> - See the latest activity when a turn is collapsed, and see which follow-up messages are still waiting for the agent. Reconnecting also preserves the state of running turns more reliably. [#6664](https://github.com/HKUDS/nanobot/pull/6664), [#6719](https://github.com/HKUDS/nanobot/pull/6719), [#6726](https://github.com/HKUDS/nanobot/pull/6726), [#6715](https://github.com/HKUDS/nanobot/pull/6715)
> - Find Tools, Skills, and Chat Platforms in one **Apps** catalog. Choose the reasoning effort for your next message from the composer, without changing the shared preset. [#6700](https://github.com/HKUDS/nanobot/pull/6700), [#6441](https://github.com/HKUDS/nanobot/pull/6441)
> - Long messages you send can collapse to keep the conversation easier to scan. Expand them with **Show more**, or copy the full text without expanding. [#6739](https://github.com/HKUDS/nanobot/pull/6739)
> - Align the footer controls in the settings sidebar, and keep the model picker open when you reopen it quickly after switching presets. [Settings sidebar fix](https://github.com/HKUDS/nanobot/commit/bc690f0394a00703d6f25a48c63ecb0170b2e091), [#6743](https://github.com/HKUDS/nanobot/pull/6743)
> …

### [v0.4.1](https://github.com/HKUDS/nanobot/releases/tag/v0.4.1)
<sub>2026-11-06 · 27d ago</sub>

> **Changes**
> - Fix TLS certificate verification, sandboxed shell execution and workspace permissions for queued inputs.
> - Keep idle maintenance from blocking active work or incorrectly refusing an update. Improve retry, reconnection and recovery behavior, and preserve native provider state through compaction.
> - Add a file-context graph with file previews, local Markdown links and recent context snapshots. Switching topics keeps each conversation's context separate.
> - Share syntax highlighting across code, source previews and read-only diffs, with complete source copying and plain-text fallbacks.
> - Reduce unnecessary memory copies in file reads, session history and provider requests. Improve navigation, context-usage display, history loading and skill-source identification.
> …

### [v0.4.0](https://github.com/HKUDS/nanobot/releases/tag/v0.4.0)
<sub>2026-10-28 · 1mo ago</sub>

> 🐈 **nanobot `v0.4.0`** makes everyday work easier to continue — with durable conversation history, a more capable workbench, and a clearer path to the next update.
> **Keep moving.** The gateway now stores model history and browser transcripts in SQLite, imports existing conversations, and coordinates updates around saved state. Stable and opt-in Preview releases share one update flow, with explicit confirmation before installation and restart.
> The browser workbench is easier to navigate and connect: complete prompt-history navigation, remote instances, clearer delegated-task details, richer attachments, and more consistent mobile controls. The terminal gains Mermaid diagram viewing and target-specific native bundles. Both clients continue to use the same Python gateway.
> This release also makes installation ownership explicit. Supported managed installations can update and recover the program through the app; other installations receive instructions for their original package manager or deployment. Recovery does not mean restoring an old copy of your chats. Please read the upgrade notes before replacing an existing installation.
> **Highlights**
> - **One update flow, with your confirmation** — Check releases in Settings → About, choose whether to receive Preview updates, review the exact version, and confirm installation and restart. Supported official-installer and POSIX uv environments can use the in-app flow once the public release has verified approval proof.
> …

### [v0.3.5](https://github.com/HKUDS/nanobot/releases/tag/v0.3.5)
<sub>2026-09-15 · 2mo ago</sub>

> 🐈 **nanobot `v0.3.5`** brings the workbench to the terminal — and makes conversations easier to continue across the browser, terminal, and chat apps.
> The headline is **one agent, more places to work**. Run `nanobot` for the native terminal client or `nanobot webui` for the browser. Both use the same gateway and saved WebSocket conversations. Terminal sessions can be resumed, forked, inspected, and detached without building a separate agent runtime.
> The browser workbench has grown around real multitasking: grouped conversation panes, temporary chats, persistent sidebar ordering, session mentions, a skills marketplace, portable Agent Plugins, and browser OAuth for remote MCP servers. Automations now have task and calendar views, clearer scheduling controls, and per-run replies. Mobile composition, settings, context charts, app logos, and branded mentions received another round of focused polish.
> The other story is **continuity you can inspect**. Context usage and compaction are visible, interrupted work has clearer recovery controls, and session history is more durable across pagination, reconnects, and upgrades. This release also tightens attachment, process, workspace, and email-authentication boundaries. Please read the upgrade notes before replacing an existing installation.
> **Highlights**
> - **A native terminal workbench** — Start with `nanobot`, switch sessions, paste supported clipboard images, complete app and skill references, inspect context and file diffs, queue follow-ups, and use `/detach` to leave the gateway running.
> …

### [v0.3.0](https://github.com/HKUDS/nanobot/releases/tag/v0.3.0)
<sub>2026-07-25 · 4mo ago</sub>

> 🐈 **nanobot `v0.3.0`** is here: **260 PRs merged and 38 new contributors**. The agent gained agency.
> The fastest way to experience the release is one command:
> ```bash
> nanobot webui
> ```
> It prepares the local WebUI, starts the gateway, and opens the browser workbench. On a fresh install, guided setup helps you choose a provider and configure access without beginning in a JSON file. The published package already includes the WebUI, so there is no separate frontend build.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(webui): offer recovery actions when remote connections fail to lo…](https://github.com/HKUDS/nanobot/commit/765742ff7d7ff8e10f47f948b076ee325e99cec1) | chengyongru |
| 2026-12-04 | [refactor(agent): enforce repository rules and prune duplicate guidanc…](https://github.com/HKUDS/nanobot/commit/b5951badd1b5cd736677ae65983f04dafcf0ebdd) | chengyongru |
| 2026-12-04 | [fix(providers): preserve replies with inconsistent prompt usage (#6964)](https://github.com/HKUDS/nanobot/commit/04ba306321894affa1bb337ee9ddd55975ae1666) | chengyongru |
| 2026-12-04 | [fix(webui): remove the restart notice from interrupted subtask detail…](https://github.com/HKUDS/nanobot/commit/82d67b4fec0b0514e325abd8c250df4ae7463ae4) | chengyongru |
| 2026-12-03 | [fix(webui): keep select menus aligned in glass dialogs (#6963)](https://github.com/HKUDS/nanobot/commit/45ea16e0265600a358611e1689496949383120ec) | chengyongru |
| 2026-12-03 | [refactor(webui): pair project and session menus with their names (#6962)](https://github.com/HKUDS/nanobot/commit/3ebbd16012678ff5b89e72c0b8348d60a4f8c4bf) | chengyongru |
| 2026-12-03 | [fix(webui): show successful CLI retries in chat activity (#6961)](https://github.com/HKUDS/nanobot/commit/60c5a6876b88eea7e96091c10430b3ea4ee3dcf4) | chengyongru |
| 2026-12-03 | [feat(session): compress archived history during gateway idle time (#6…](https://github.com/HKUDS/nanobot/commit/fa77e10f93042958dc4e3450bb9053069e91bffe) | chengyongru |
| 2026-12-03 | [refactor(webui): share repeated chat, settings and request paths (#6959)](https://github.com/HKUDS/nanobot/commit/1b4249923a23c375c109f61b0586aed61636f42e) | chengyongru |
| 2026-12-03 | [fix(webui): prevent accidental text selection in token usage charts (…](https://github.com/HKUDS/nanobot/commit/be50a320ef27aa467492627c74f65efcee6c5534) | chengyongru |

[See all commits ↗](https://github.com/HKUDS/nanobot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/nanobot.git
```
