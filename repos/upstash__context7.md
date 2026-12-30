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
| ⭐ **Stars** | 67.2k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [107](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.21](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.21) — 2026-12-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 53.3 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.21](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.21) — context7.mcpb 4.9.21
<sub>2026-12-29 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.21](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.21)

### [@upstash/context7-mcp@4.9.21](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.21)
<sub>2026-12-29 · yesterday</sub>

> **Patch Changes**
> - 0140d29: Add `query` to `get-upgrade-guide`: the tool returns only the changes that match it, or a short overview of the whole upgrade, instead of long pages.
> - 0787f1a: The hosted instructions A/B test leaves out callers with experimental tools: they keep the instructions of those tools.
> - b7915d6: The hosted server can give an experimental tool to a percentage of the callers who did not turn on any. Each tool's percentage starts at 0.

### [mcpb-v4.9.20](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.20) — context7.mcpb 4.9.20
<sub>2026-12-25 · 5d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.20](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.20)

### [@upstash/context7-mcp@4.9.20](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.20)
<sub>2026-12-25 · 5d ago</sub>

> **Patch Changes**
> - bcba361: Show the native sign-in prompt in the Claude Code CLI (2.1.349 and later) when an anonymous caller reaches the hosted monthly limit.
> - 6bbb0fa: Start sign-in in GitHub Copilot CLI when an anonymous caller reaches the hosted monthly limit.
> - abd1e4b: The experimental `grep-code` tool accepts up to 100 lines for `-A`, `-B` and `-C`, and `ctx7 code -C` accepts up to 100 for a grep, instead of 10. The API must accept more than 10 lines first: Context7 Cloud and any custom `CONTEXT7_API_URL`.
> - 767eb78: The experimental `grep-code` tool takes `-o` (only the matching text) and `-v` (the lines that do not match), and accepts a list of up to 4 paths, as ripgrep does.
> - f7c1049: Match the file lists of ripgrep 15.1 for every `type` of `grep-code`, add the types `sh`, `toml`, `html`, `css` and `vue`, and accept the argument names of other agents' grep tools, flags sent as text, and lists of globs.
> …

### [ctx7@0.13.9](https://github.com/upstash/context7/releases/tag/ctx7%400.13.9)
<sub>2026-12-25 · 5d ago</sub>

> **Patch Changes**
> - d7181a5: The find-docs and context7-cli skills and the CLI rule run a `ctx7` installed outside the project first, then the project's package manager (`pnpm dlx`, `bunx` or `npx`), so lookups also work in projects that do not allow npm.
>   In Codex, only a `ctx7` installed outside the project runs outside the sandbox, because the default sandbox blocks the network for `pnpm dlx`, `bunx` and `npx`. `ctx7 setup --cli --codex` offers to install or update it. With `--yes` or without a terminal, it prints the command instead.
> - abd1e4b: The experimental `grep-code` tool accepts up to 100 lines for `-A`, `-B` and `-C`, and `ctx7 code -C` accepts up to 100 for a grep, instead of 10. The API must accept more than 10 lines first: Context7 Cloud and any custom `CONTEXT7_API_URL`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [CTX7-4994: Send several grep-code paths as paths (#4406)](https://github.com/upstash/context7/commit/69838ce7a8023cc72c07cfdaba2e37d7923e6b9b) | fahreddinozcan |
| 2026-12-29 | [CTX7-4998: Resolve link targets the way the system does in ctx7 setup…](https://github.com/upstash/context7/commit/65ac339ddf799c02914a36870121e204a86fdd76) | fahreddinozcan |
| 2026-12-29 | [chore(release): version packages (#4403)](https://github.com/upstash/context7/commit/f6b109dc223da7d823931ae3fb04895f54cffdbd) | github-actions[bot] |
| 2026-12-28 | [CTX7-4983: Give an experimental tool to a percentage of callers (#4405)](https://github.com/upstash/context7/commit/b7915d6cb5a7862d889c4b28b25bc2051ad3ea83) | ramazanoacar |
| 2026-12-28 | [CTX7-4972: Search inside an upgrade guide with a query (#4376)](https://github.com/upstash/context7/commit/0140d29aa7781ecb6ba773d0cd99d470c9b625ef) | ramazanoacar |
| 2026-12-28 | [CTX7-4967: Document the page price of private repositories (#4375)](https://github.com/upstash/context7/commit/121183e550f76b9ae8dce9cf7b7fbce8a8a6a441) | ramazanoacar |
| 2026-12-28 | [CTX7-4937: Keep experimental-tool users out of the MCP instructions A…](https://github.com/upstash/context7/commit/0787f1a2a0c266cbfe28732cd242aeec6cbc6688) | fahreddinozcan |
| 2026-12-25 | [chore(release): version packages (#4344)](https://github.com/upstash/context7/commit/3925157a3b3e931f5e8fc8538d2c6ba73568f2b8) | github-actions[bot] |
| 2026-12-25 | [CTX7-4374: Read client names with spaces from the MCP user agent (#4057)](https://github.com/upstash/context7/commit/65169f9a5c27a3c06b63140202c36fc8a159012c) | fahreddinozcan |
| 2026-12-25 | [CTX7-4926: Remove Fix from the Improve docs and the Admin MCP texts (…](https://github.com/upstash/context7/commit/935487b371f923a38f02b6b468d42b5ff4c46e4d) | ramazanoacar |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
