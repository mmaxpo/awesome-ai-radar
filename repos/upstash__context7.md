# upstash/context7

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/upstash/context7)

> Context7 Platform -- Up-to-date docs for AI agents

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Up-to-date library docs for coding agents (MCP) |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 66.1k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [111](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.8](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.8) — 2026-12-08 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 51.9 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.8](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.8) — context7.mcpb 4.9.8
<sub>2026-12-08 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.8](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.8)

### [@upstash/context7-mcp@4.9.8](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.8)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - f190b6a: Set `antigravity/alwaysLoad` on the tools that already set `anthropic/alwaysLoad`, so Antigravity loads them up front instead of showing the model only their names.

### [ctx7@0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - 952ef37: `ctx7 setup --project` and `ctx7 remove --project` no longer follow a symbolic link that leads out of the project. A step whose path resolves outside the current folder is skipped and reported as failed; links that stay inside the project work as before. Reported by Sunny Raghvendra Singh.

### [mcpb-v4.9.7](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.7) — context7.mcpb 4.9.7
<sub>2026-12-07 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.7](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.7)

### [@upstash/context7-mcp@4.9.7](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.7)
<sub>2026-12-07 · yesterday</sub>

> **Patch Changes**
> - 605fce7: Make the directive first line and the "when to call" tool descriptions the default for every server, including stdio and self-hosted installs, so Codex and other agents call Context7 more often before they write library code.
> - 54d76b9: The hosted server can take the instructions A/B treatment text from the experiment config at startup, so a new prompt can be tested without a release. Stdio and self-hosted servers are not affected.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [CTX7-3411: Credit the reporter of the --project symlink fix (#4082)](https://github.com/upstash/context7/commit/4180710c5ee88ef56a31a09eb4bfa0292f16c935) | ramazanoacar |
| 2026-12-08 | [chore(release): version packages (#4074)](https://github.com/upstash/context7/commit/f20fcd0abc4e0baa5e3202d05c704162115c4bc0) | github-actions[bot] |
| 2026-12-08 | [CTX7-4410: load Context7 tools up front in Antigravity (#4078)](https://github.com/upstash/context7/commit/f190b6a8cfb15df66fa8e7417d7b92f506afbc37) | fahreddinozcan |
| 2026-12-08 | [CTX7-3411: Writes and deletes in setup and remove take a checked path…](https://github.com/upstash/context7/commit/a90dc73279205eb00ba4812df011802a9ec28ba3) | ramazanoacar |
| 2026-12-08 | [CTX7-3411: Keep ctx7 setup and remove --project inside the project (#…](https://github.com/upstash/context7/commit/952ef378a79cdc6ed7bd8ccfbb2da94c25c3c832) | ramazanoacar |
| 2026-12-07 | [chore(release): version packages (#4054)](https://github.com/upstash/context7/commit/fc8cf8b2331e83072a0562f3a4854ba57a027170) | github-actions[bot] |
| 2026-12-07 | [CTX7-4348: Read the A/B treatment prompt text from the experiment con…](https://github.com/upstash/context7/commit/54d76b97590877eebfee7c46e0c5acfbd15aff68) | fahreddinozcan |
| 2026-12-07 | [CTX7-4343: Make the directive first line and when-to-call tool descri…](https://github.com/upstash/context7/commit/605fce723887bae226af1b15d4284aca0d4e001b) | fahreddinozcan |
| 2026-12-06 | [chore(release): version packages (#4046)](https://github.com/upstash/context7/commit/1a77754d9e40ecf82849bd55bd5917dc2116cf1c) | github-actions[bot] |
| 2026-12-06 | [CTX7-4333: Directive first line for the treatment MCP instructions (#…](https://github.com/upstash/context7/commit/25091db19fec20e1e266559552812e090239cd7b) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
