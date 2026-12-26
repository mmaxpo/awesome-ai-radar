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
| ⭐ **Stars** | 67.0k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [101](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.20](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.20) — 2026-12-25 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 53.3 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.20](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.20) — context7.mcpb 4.9.20
<sub>2026-12-25 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.20](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.20)

### [@upstash/context7-mcp@4.9.20](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.20)
<sub>2026-12-25 · yesterday</sub>

> **Patch Changes**
> - bcba361: Show the native sign-in prompt in the Claude Code CLI (2.1.349 and later) when an anonymous caller reaches the hosted monthly limit.
> - 6bbb0fa: Start sign-in in GitHub Copilot CLI when an anonymous caller reaches the hosted monthly limit.
> - abd1e4b: The experimental `grep-code` tool accepts up to 100 lines for `-A`, `-B` and `-C`, and `ctx7 code -C` accepts up to 100 for a grep, instead of 10. The API must accept more than 10 lines first: Context7 Cloud and any custom `CONTEXT7_API_URL`.
> - 767eb78: The experimental `grep-code` tool takes `-o` (only the matching text) and `-v` (the lines that do not match), and accepts a list of up to 4 paths, as ripgrep does.
> - f7c1049: Match the file lists of ripgrep 15.1 for every `type` of `grep-code`, add the types `sh`, `toml`, `html`, `css` and `vue`, and accept the argument names of other agents' grep tools, flags sent as text, and lists of globs.
> …

### [ctx7@0.13.9](https://github.com/upstash/context7/releases/tag/ctx7%400.13.9)
<sub>2026-12-25 · yesterday</sub>

> **Patch Changes**
> - d7181a5: The find-docs and context7-cli skills and the CLI rule run a `ctx7` installed outside the project first, then the project's package manager (`pnpm dlx`, `bunx` or `npx`), so lookups also work in projects that do not allow npm.
>   In Codex, only a `ctx7` installed outside the project runs outside the sandbox, because the default sandbox blocks the network for `pnpm dlx`, `bunx` and `npx`. `ctx7 setup --cli --codex` offers to install or update it. With `--yes` or without a terminal, it prints the command instead.
> - abd1e4b: The experimental `grep-code` tool accepts up to 100 lines for `-A`, `-B` and `-C`, and `ctx7 code -C` accepts up to 100 for a grep, instead of 10. The API must accept more than 10 lines first: Context7 Cloud and any custom `CONTEXT7_API_URL`.

### [mcpb-v4.9.19](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.19) — context7.mcpb 4.9.19
<sub>2026-12-22 · 3d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.19](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.19)

### [@upstash/context7-mcp@4.9.19](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.19)
<sub>2026-12-22 · 3d ago</sub>

> **Patch Changes**
> - abb51f9: Show the native sign-in button in Claude Code Desktop when an anonymous caller reaches the monthly limit.
> - 1fbc427: The experimental `submit-docs-feedback` tool now asks agents to describe the result in their own words and avoid quoting the user.
> - 4dd5c28: Start native sign-in in OpenCode 2 and Oh My Pi when an anonymous caller reaches the monthly limit.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [chore(release): version packages (#4344)](https://github.com/upstash/context7/commit/3925157a3b3e931f5e8fc8538d2c6ba73568f2b8) | github-actions[bot] |
| 2026-12-25 | [CTX7-4374: Read client names with spaces from the MCP user agent (#4057)](https://github.com/upstash/context7/commit/65169f9a5c27a3c06b63140202c36fc8a159012c) | fahreddinozcan |
| 2026-12-25 | [CTX7-4926: Remove Fix from the Improve docs and the Admin MCP texts (…](https://github.com/upstash/context7/commit/935487b371f923a38f02b6b468d42b5ff4c46e4d) | ramazanoacar |
| 2026-12-25 | [CTX7-4931: Add -o, -v and a list of paths to grep-code (#4364)](https://github.com/upstash/context7/commit/767eb78dad1392bf97e66311027252fc1df9b33b) | fahreddinozcan |
| 2026-12-24 | [CTX7-4933: Show native sign-in in GitHub Copilot CLI at the monthly l…](https://github.com/upstash/context7/commit/6bbb0fa974fa42a943b330eb97de208eff56473f) | fahreddinozcan |
| 2026-12-24 | [CTX7-4930: Show native sign-in in the Claude Code CLI at the monthly …](https://github.com/upstash/context7/commit/bcba3612c73d68c1253ece2e3b263404152a8a91) | fahreddinozcan |
| 2026-12-24 | [docs: document public-address requirement for self-hosted repo URLs (…](https://github.com/upstash/context7/commit/c9cc986c605bf67f9a0ea71b7fcb594462861062) | context7[bot] |
| 2026-12-24 | [docs: document the llms.txt fallback for JavaScript-only websites (#4…](https://github.com/upstash/context7/commit/cb41a3ff2d937e2def864b8afa9371160234f1e9) | context7[bot] |
| 2026-12-24 | [docs: document the unclaimed libraries card on Library Owners (#4118)](https://github.com/upstash/context7/commit/610e85db060572a05f8f610425bcad76e431c1ff) | context7[bot] |
| 2026-12-24 | [docs: note private source refusal for public repositories (#4119)](https://github.com/upstash/context7/commit/29826ad39bc48b0ecffd97c557abeacb808c87c0) | context7[bot] |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
