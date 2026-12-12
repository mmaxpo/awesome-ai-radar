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
| ⭐ **Stars** | 159.1k |
| 🍴 **Forks** | 25.1k |
| 🐞 **Open issues + PRs** | [12.7k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.3 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
<sub>2026-12-11 · yesterday</sub>

> **What's changed**
> - Added `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project
> - Added a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, with what to do next
> - Added `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default
> - Added `error.type`, request settings and tool names to OpenTelemetry spans. Failed turns now have the status error, so check dashboards and alerts that count it
> - Added `cc_entrypoint`, the name of the Claude Code app in use, to `metadata.user_id` in requests through an LLM gateway; `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out
> …

### [v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
<sub>2026-12-10 · yesterday</sub>

> **What's changed**
> - Added a way to resume workflows that failed or that you stopped: press `p` in `/workflows`. Agents that had finished don't run again
> - Added Shift-click to select text in fullscreen mode without dragging. Click the start, then Shift-click the end. Works in terminals that pass Shift-clicks to Claude Code
> - Added a notice for subscribers that fast mode draws from usage credits: at startup when it's on, and in `/fast`
> - Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5
> - Added Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in to `/login`, for organizations managed in Anthropic's Enterprise Admin Console; it replaces gcloud or az
> …

### [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)
<sub>2026-12-09 · 3d ago</sub>

> **What's changed**
> - Added `customHeadersHelper`, a setting for a command that adds HTTP headers to model requests, for gateways that need a short-lived token
> - Fixed sessions starting in auto mode when `"defaultMode": "default"` is at the top level of your managed or user settings; they now start in manual mode
> - Fixed plugins and skills from your claude.ai account not syncing when `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is set, or when your editor's telemetry is off in VS Code
> - Fixed remote MCP servers asking you to sign in again after several sessions used them at once, and your answer to a server's question sometimes being lost
> - Fixed images sometimes being dropped from the conversation
> …

### [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
<sub>2026-12-08 · 3d ago</sub>

> **What's changed**
> - Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
> - Added Google sign-in in `/login` for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials
> - Added warnings when a plugin that your organization set up can't be installed, and when `claude -p` can't save its transcript
> - Gateway: Added `managed.require_loaded_settings`, which refuses requests from people whose Claude Code hasn't loaded your organization's settings
> - Gateway: Added sign-ins, and each request's IP address and user agent, to the audit events
> …

### [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
<sub>2026-12-07 · 4d ago</sub>

> **What's changed**
> - Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
> - Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
> - Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
> - Added Remote Control, `/background` and `/fork` to Code Mode
> - Added View live output to running commands in Remote Control sessions
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ec74d79ab9a5dac3a50308dcb56ba69edcea78f1) | actions-user |
| 2026-12-11 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/893f3ddb7d81e4f69d56404760e73ce9845cf182) | actions-user |
| 2026-12-11 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7efff441ffdd7edfda6423c4ca0e7b3c0c751c75) | actions-user |
| 2026-12-11 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/06f442e9ebf1cea901a420b6ea7b09e4fb34073c) | actions-user |
| 2026-12-11 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/60c5be488794b0b88473ba56ddf8653690572753) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/2f0faaf191e0939a83dc7c89550f03ea8e79409f) | actions-user |
| 2026-12-10 | [Add a workflow that hides malware comments (#115627)](https://github.com/anthropics/claude-code/commit/5efafcb7de1a3075ecef3e21e3097e7e9831417a) | poteat |
| 2026-12-10 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/649016455e36bc66c33e9654452081e2d0d28a43) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c726d7b6091b61f6424cfaecb6117b704c7b7f6c) | actions-user |
| 2026-12-10 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/0793614b5b8a704d59a9c0c9d02ae88beee70ac7) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
