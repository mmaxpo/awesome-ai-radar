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
| ⭐ **Stars** | 50.8k |
| 🍴 **Forks** | 8.8k |
| 🐞 **Open issues + PRs** | [641](https://github.com/HKUDS/nanobot/issues) |
| 💻 **Languages** | Python 56% · TypeScript 42% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-agents` `openclaw` `agent-framework` `chatbot` `chatops` `discord-bot` `llm-agents` `llms` `local-llm` `mcp` `model-context-protocol` `multi-agent` `openai-compatible` `personal-ai-assistant` `python` `self-hosted` `telegram-bot-ai-assistant` `webui` `workflow-automation` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-02-01 |
| 📦 **Latest release** | [v0.5.1](https://github.com/HKUDS/nanobot/releases/tag/v0.5.1) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 112.1 MB |
| 🌐 **Website** | https://nanobot.wiki |

## 📦 Recent releases

### [v0.5.1](https://github.com/HKUDS/nanobot/releases/tag/v0.5.1)
<sub>2026-12-14 · yesterday</sub>

> This patch reduces repeated work in long conversations and improves recovery when a connection drops.
> - **Sessions and tools.** nanobot reuses stable prompt content between tool calls and writes less data at recovery checkpoints. The token counter now includes the `cl100k_base` vocabulary for offline use.
> - **WebUI.** Reconnecting to a chat restores in-progress replies. Streaming code shows line numbers as it arrives, and the mobile layout handles narrow screens and rotation more consistently.
> - **Terminal and integrations.** The TUI avoids unnecessary redraws while idle and checks the selected provider settings when testing a connection. MCP no longer reconnects just because a tool returned invalid output.
> **Before upgrading**
> If your conversations are already in SQLite and you do not rely on legacy per-feature proxy URLs, upgrade with your existing installation method. For a manual upgrade, stop nanobot and back up each instance's configuration, data and workspaces first. Restart and check the running version, an existing chat and your connection settings.
> …

### [v0.5.0](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0) — v0.5.0: Brand New Day
<sub>2026-12-07 · 8d ago</sub>

> *Meanwhile, in your workspace…*
> Last night you left nanobot reviewing a patch and switched chats to plan a release. This morning the review is in. Open **Chats**: the reply is waiting, and neither conversation has moved. Pick up the thread.
> **Keep several conversations moving**
> - **Return to the right chat.** Chats tells you whether a reply is in progress or waiting to be read. Status changes don’t shuffle the list. On desktop, unpin the panel and hover over the count for a quick switcher; on mobile, tap it. Open a saved chat on your laptop and it also appears on your phone when both use the same gateway. Temporary chats stay local.
> - **Keep your place across panes.** Having two topics side by side doesn’t merge their histories: the composer follows the pane you select. Archive one topic and the other panes stay open. If you close the last pane by archiving its topic, nanobot looks for another active chat in the same project before taking you elsewhere.
> [Workbench guide](https://github.com/HKUDS/nanobot/blob/main/docs/webui.md#chats) · [Overview and panes (#6761)](https://github.com/HKUDS/nanobot/pull/6761) · [Cross-device chat order (#6950)](https://github.com/HKUDS/nanobot/pull/6950)
> …

### [v0.4.2](https://github.com/HKUDS/nanobot/releases/tag/v0.4.2)
<sub>2026-11-21 · 24d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [feat(webui): hand local document tickets to WebView2 and WebKit deskt…](https://github.com/HKUDS/nanobot/commit/f7577ae631d4c73ebf2fe3683673fd87b2e41348) | Re-bin |
| 2026-12-16 | [fix(webui): bind original document actions to the project and attachm…](https://github.com/HKUDS/nanobot/commit/e493b5acff5c735d9936d23e0ccac702c65cb29c) | Re-bin |
| 2026-12-16 | [fix(webui): reject malformed document credentials and preserve mainte…](https://github.com/HKUDS/nanobot/commit/98728a3f8e685fa59270f6d124d49ffe68163a62) | Re-bin |
| 2026-12-16 | [feat(webui): let the local desktop resolve original project documents](https://github.com/HKUDS/nanobot/commit/0bdfbbc802cf391644c24c4a1e613882b5f097ad) | Re-bin |
| 2026-12-16 | [fix(webui): align the full toolbar below native window controls](https://github.com/HKUDS/nanobot/commit/b836cb46a5542926dda6ac3e25266efdac712f93) | Re-bin |
| 2026-12-16 | [feat(webui): let desktop hosts place toolbar actions below window con…](https://github.com/HKUDS/nanobot/commit/eb542356574d5bf008cf33e9f9f69961d1dc1794) | Re-bin |
| 2026-12-15 | [refactor(webui): share live reply and history replay in client core (…](https://github.com/HKUDS/nanobot/commit/f1b84f9d6b4dc662584f08f61be20702c59f6075) | chengyongru |
| 2026-12-15 | [fix(images): use Markdown-safe paths for generated image replies (#7349)](https://github.com/HKUDS/nanobot/commit/09f47c5688a094e66cb598c70fbbc820c0cc4c92) | chengyongru |
| 2026-12-15 | [fix(channels): render Markdown images and keep replies after progress…](https://github.com/HKUDS/nanobot/commit/e4b08d941842428209e6efc335bacb0f3b07f6bf) | chengyongru |
| 2026-12-15 | [docs: refresh the WeChat group 2 invite for December 15 (#7348)](https://github.com/HKUDS/nanobot/commit/7c1d1b77c1b57dcad0d2ca893cd49500dddbd280) | chengyongru |

[See all commits ↗](https://github.com/HKUDS/nanobot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/nanobot.git
```
