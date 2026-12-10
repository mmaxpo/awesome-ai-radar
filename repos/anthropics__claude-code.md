# anthropics/claude-code

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/anthropics/claude-code)

> Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Anthropic's official agentic coding tool for the terminal |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 158.8k |
| 🍴 **Forks** | 25.3k |
| 🐞 **Open issues + PRs** | [13.6k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.5 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)
<sub>2026-12-09 · yesterday</sub>

> **What's changed**
> - Added `customHeadersHelper`, a setting for a command that adds HTTP headers to model requests, for gateways that need a short-lived token
> - Fixed sessions starting in auto mode when `"defaultMode": "default"` is at the top level of your managed or user settings; they now start in manual mode
> - Fixed plugins and skills from your claude.ai account not syncing when `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is set, or when your editor's telemetry is off in VS Code
> - Fixed remote MCP servers asking you to sign in again after several sessions used them at once, and your answer to a server's question sometimes being lost
> - Fixed images sometimes being dropped from the conversation
> …

### [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
<sub>2026-12-08 · yesterday</sub>

> **What's changed**
> - Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
> - Added Google sign-in in `/login` for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials
> - Added warnings when a plugin that your organization set up can't be installed, and when `claude -p` can't save its transcript
> - Gateway: Added `managed.require_loaded_settings`, which refuses requests from people whose Claude Code hasn't loaded your organization's settings
> - Gateway: Added sign-ins, and each request's IP address and user agent, to the audit events
> …

### [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
<sub>2026-12-07 · 2d ago</sub>

> **What's changed**
> - Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
> - Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
> - Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
> - Added Remote Control, `/background` and `/fork` to Code Mode
> - Added View live output to running commands in Remote Control sessions
> …

### [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
<sub>2026-12-04 · 6d ago</sub>

> **What's changed**
> - Added `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, and clickable file paths in a mod's Markdown
> - Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away
> - Added picture cards for mods: in the terminal, a `Button` can hold `Box` and `Image` elements as one control
> - Added `built_in` to the MCP server details that hooks receive: Claude Desktop sets it on its own servers, some of which run commands or control the computer
> - Added "Run in background" for a running skill in Desktop, cloud and Remote Control sessions, except on third-party providers; `background: false` in its frontmatter keeps it in the conversation
> …

### [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
<sub>2026-12-03 · 7d ago</sub>

> **What's changed**
> - Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console
> - Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections in organizations managed in Anthropic's Enterprise Admin Console
> - Added identity provider sign-in for an Amazon Bedrock proxy in Enterprise Admin Console organizations: run `/login`, once an admin has registered the `/gateway-sign-in/callback` address
> - Added rows to `/status` for organizations managed in Anthropic's Enterprise Admin Console: the AWS profile they chose, and how their sign-in relates to your own `ANTHROPIC_BASE_URL`
> - Added answering an in-process agent teammate's permission prompt from Remote Control
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c726d7b6091b61f6424cfaecb6117b704c7b7f6c) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/0793614b5b8a704d59a9c0c9d02ae88beee70ac7) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7703c54addc3c37dfb8b83b594ab2e15a486b41b) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/27989b194550a1c31a718ac70ddcda19f860602b) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/54cb7f329d907dd5bd95bb81550009f0c435b0e6) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/1f40e7335f45a434ae776bda3c8234d432e8ccdd) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/4b1d6d2175039c9271f45084c4c2c1a853ecde3e) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7fa609f70a2768aad3dd00e41c55f38dff2593e1) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/de0b6c4363eca22369c472f9bab55342958697d1) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f22c11b67e7ab33cc4efbfb4e9703e0802508e9e) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
