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
| ⭐ **Stars** | 50.7k |
| 🍴 **Forks** | 8.8k |
| 🐞 **Open issues + PRs** | [861](https://github.com/HKUDS/nanobot/issues) |
| 💻 **Languages** | Python 58% · TypeScript 41% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-agents` `openclaw` `agent-framework` `chatbot` `chatops` `discord-bot` `llm-agents` `llms` `local-llm` `mcp` `model-context-protocol` `multi-agent` `openai-compatible` `personal-ai-assistant` `python` `self-hosted` `telegram-bot-ai-assistant` `webui` `workflow-automation` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-02-01 |
| 📦 **Latest release** | [v0.5.0](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 101.7 MB |
| 🌐 **Website** | https://nanobot.wiki |

## 📦 Recent releases

### [v0.5.0](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0) — nanobot 0.5.0: Brand New Day
<sub>2026-12-07 · 2d ago</sub>

> *Meanwhile, in your workspace…*
> Last night you left nanobot reviewing a patch and switched chats to plan a release. This morning the review is in. Open **Chats**: the reply is waiting, and neither conversation has moved. Pick up the thread.
> **Keep several conversations moving**
> - **Return to the right chat.** Chats tells you whether a reply is in progress or waiting to be read. Status changes don’t shuffle the list. On desktop, unpin the panel and hover over the count for a quick switcher; on mobile, tap it. Open a saved chat on your laptop and it also appears on your phone when both use the same gateway. Temporary chats stay local.
> - **Keep your place across panes.** Having two topics side by side doesn’t merge their histories: the composer follows the pane you select. Archive one topic and the other panes stay open. If you close the last pane by archiving its topic, nanobot looks for another active chat in the same project before taking you elsewhere.
> [Workbench guide](https://github.com/HKUDS/nanobot/blob/main/docs/webui.md#chats) · [Overview and panes (#6761)](https://github.com/HKUDS/nanobot/pull/6761) · [Cross-device chat order (#6950)](https://github.com/HKUDS/nanobot/pull/6950)
> …

### [v0.4.2](https://github.com/HKUDS/nanobot/releases/tag/v0.4.2)
<sub>2026-11-21 · 18d ago</sub>

> **Changes**
> - Connect over SSH to gateways that also advertise a public WebSocket URL. **Use existing SSH settings** now supports Windows hosts where Python 3 is available as `python`. The quick-pairing command remains Linux-only; gateway-native TLS and `trustedProxyAuth` are still unsupported over SSH. [#6682](https://github.com/HKUDS/nanobot/pull/6682)
> - See the latest activity when a turn is collapsed, and see which follow-up messages are still waiting for the agent. Reconnecting also preserves the state of running turns more reliably. [#6664](https://github.com/HKUDS/nanobot/pull/6664), [#6719](https://github.com/HKUDS/nanobot/pull/6719), [#6726](https://github.com/HKUDS/nanobot/pull/6726), [#6715](https://github.com/HKUDS/nanobot/pull/6715)
> - Find Tools, Skills, and Chat Platforms in one **Apps** catalog. Choose the reasoning effort for your next message from the composer, without changing the shared preset. [#6700](https://github.com/HKUDS/nanobot/pull/6700), [#6441](https://github.com/HKUDS/nanobot/pull/6441)
> - Long messages you send can collapse to keep the conversation easier to scan. Expand them with **Show more**, or copy the full text without expanding. [#6739](https://github.com/HKUDS/nanobot/pull/6739)
> - Align the footer controls in the settings sidebar, and keep the model picker open when you reopen it quickly after switching presets. [Settings sidebar fix](https://github.com/HKUDS/nanobot/commit/bc690f0394a00703d6f25a48c63ecb0170b2e091), [#6743](https://github.com/HKUDS/nanobot/pull/6743)
> …

### [v0.4.1](https://github.com/HKUDS/nanobot/releases/tag/v0.4.1)
<sub>2026-11-06 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [fix(webui): keep the Topics group when no projects are visible](https://github.com/HKUDS/nanobot/commit/acfc7bdc0186bd9c64f207a97fccf1d036cdf2f6) | Re-bin |
| 2026-12-09 | [docs(webui): include topic handles in active panel comparisons](https://github.com/HKUDS/nanobot/commit/6ffb40865a81d39b2bab41104fd8898236c79c7a) | Re-bin |
| 2026-12-09 | [feat(webui): show standalone active topics without a project drill-down](https://github.com/HKUDS/nanobot/commit/ef02a1e240a95155c217088b61703622bc8a047f) | Re-bin |
| 2026-12-09 | [feat(webui): elevate micro-interactions with Motion primitives and sp…](https://github.com/HKUDS/nanobot/commit/a0846d69666784a3c374f3067852670341b4a5cd) | chengyongru |
| 2026-12-09 | [fix(webui): show built-in icons for chat channels without logos](https://github.com/HKUDS/nanobot/commit/0616b285706558a11d5f3c1b4cfbac9dd33ca7a6) | Re-bin |
| 2026-12-09 | [fix(webui): keep IME confirmation Enter from sending the draft](https://github.com/HKUDS/nanobot/commit/40daf190606784509d9f2bc066c0f1f0638a226a) | Re-bin |
| 2026-12-09 | [test(webui): wait for the QR scan state before refreshing (#7097)](https://github.com/HKUDS/nanobot/commit/8a1f8879838dc7f05435c4c4f5b7771d55f68b4e) | chengyongru |
| 2026-12-09 | [fix(agent): preserve reasoning budgets and final tool findings (#7098)](https://github.com/HKUDS/nanobot/commit/ee3440f5db7f1028c3bb8fc93f62ecd7b37b7791) | chengyongru |
| 2026-12-09 | [refactor(automations): unify pending run queries for session automati…](https://github.com/HKUDS/nanobot/commit/9cb18b85bc3614e495275afbcb8c53ceb680a640) | chengyongru |
| 2026-12-09 | [fix(bus): normalize inbound message IDs before subagent creation (#7096)](https://github.com/HKUDS/nanobot/commit/71941ca8af6bf23048ee4c212fa373ecf2e6d141) | chengyongru |

[See all commits ↗](https://github.com/HKUDS/nanobot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/nanobot.git
```
