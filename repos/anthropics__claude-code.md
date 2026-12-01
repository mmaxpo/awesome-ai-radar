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
| ⭐ **Stars** | 157.8k |
| 🍴 **Forks** | 25.1k |
| 🐞 **Open issues + PRs** | [16.0k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 36.6 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
<sub>2026-12-01 · today</sub>

> **What's changed**
> - Added a search box to `/model` when the list has more than 25 models, matching names and model IDs; press ↓ for `s` and number keys (anthropics/claude-code#99239) (anthropics/claude-code#107237)
> - Windows: Added `/desktop` and `claude --desktop` on Arm computers
> - Added an Auto-compact window row to `/config` to see and change the size that `/autocompact` sets
> - Self-hosted runner: Added `--health-host 127.0.0.1` to the orchestrator, for its health and metrics pages
> - Added `placement: "full"` and `Client` `autoFocus` so a mod's pane can fill the terminal in fullscreen mode until you press Esc, with its `Client` taking keys from the start
> …

### [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)
<sub>2026-11-30 · yesterday</sub>

> **What's changed**
> - Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch
> - Added the ability for Claude to stop one running agent of a workflow while the others continue
> - Gateway: Added `error.details.error_code: spend_limit_reached` to the 429 for a user's reached spend limit
> - Added `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1` to stop a slow PowerShell parser before its retry starts, so the two don't run together
> - Added a notice when a held message from another session expires unanswered
> …

### [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332)
<sub>2026-11-25 · 6d ago</sub>

> **What's changed**
> - Added skills from MCP servers (beta). They show as `server:skill` in the `/` menu; other skills keep their names
> - Added a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell commands as it loads; on 2.1.331 and older, a settings file naming it opens a dialog at start
> - Added "Always deliver" to the prompt for held messages from other sessions
> - Added a footer line that stays while a flagged message has your session on a different model, until you pick one with `/model`
> - Added an OpenTelemetry `assistant_response` event for text Claude sends through SendUserMessage or Cowork's message tool, when response logging is on
> …

### [v2.1.331](https://github.com/anthropics/claude-code/releases/tag/v2.1.331)
<sub>2026-11-23 · 8d ago</sub>

> **What's changed**
> - Added Code Mode support in terminal sessions on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS
> - Added `oidc.groups_jsonpath` to the Claude apps gateway, to read groups from the matching entries of a list of objects with a small subset of JSONPath (RFC 9535)
> - Added an API connectivity section to `claude doctor` that reports whether the API can be reached, with the HTTP status or the error, or says why it wasn't tested
> - Added a notice when tap-mode voice dictation stops by itself, after 15 seconds without recognized speech or at its 2-minute limit
> - Added `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` to ask for uncompressed model responses behind a proxy that cuts compressed ones off; not advised yet for self-hosted runners or Remote Control
> …

### [v2.1.330](https://github.com/anthropics/claude-code/releases/tag/v2.1.330)
<sub>2026-11-20 · 11d ago</sub>

> **What's changed**
> - Added sign-in to organizations managed in Anthropic's Enterprise Admin Console: after `claude auth login`, Claude Code applies the organization's settings and uses its cloud provider or gateway
> - Added easel, a built-in mod that draws charts when asked and under MCP metrics results, on Pro, Max and, where available, Team and Enterprise on macOS and Linux; turn automatic charts off in `/config`
> - Added `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` to print the full sign-in link, if the short one shows an error or a script reads values from it
> - Self-hosted runner: Added `--start-dir` / `SELF_HOSTED_RUNNER_START_DIR` to have Claude start its work in a folder of a repository, while settings and hooks load as without it
> - Added a notice in cloud and self-hosted runner sessions when a plugin marketplace can't be fetched because its repository isn't one of the session's
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/9af047933f7e2bfa59a66fcee2ba85822ab9906e) | actions-user |
| 2026-12-01 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/7b7ce75d2c64d7ec3d4119baaefa92e85bb5b38e) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b21b755eeda9396389b73f343c44c0b1a01a8f13) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/11ad7778c1668ae8ec9355b2ce18a393f654ac29) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/e554e538e046016d458e77af9215ec31878a555b) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/73c7bd6fae369805f1298a1c590d9ce16a330850) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6ab526631f907883a56484995b477b43e86bc1c0) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/eb3b3d8cef0dc606a984bfbd456d12ca038406a0) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/28a61d355d33b012da4ffd52ca4ba3e2d24e8764) | actions-user |
| 2026-11-30 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b3b8f8301ce4e7031c189d95ec774c104c95791b) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
