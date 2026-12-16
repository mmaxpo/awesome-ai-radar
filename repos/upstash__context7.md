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
| ⭐ **Stars** | 66.5k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [135](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.11](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.11) — 2026-12-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 52.4 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.11](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.11) — context7.mcpb 4.9.11
<sub>2026-12-15 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.11](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.11)

### [@upstash/context7-mcp@4.9.11](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.11)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - 770b7bc: Remove `antigravity/alwaysLoad` from tool `_meta`. When Antigravity's prompt budget is tight it evicts alwaysLoad tools from both `Eager:` and `Lazy:` instead of falling back, so `resolve-library-id` and `query-docs` become uncallable. `anthropic/alwaysLoad` is unchanged.

### [mcpb-v4.9.10](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.10) — context7.mcpb 4.9.10
<sub>2026-12-15 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.10](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.10)

### [@upstash/context7-mcp@4.9.10](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.10)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - eced010: While a repository's source is being indexed, the code tools keep the server's note on how long indexing has run, and say when to call again and for how long, instead of asking for exactly one more call.
> - 6c38baf: Add call navigation, impact analysis, behavior search and module maps to the experimental tools. Enable Code navigation in the dashboard or use the existing experimental flag. Documentation defaults stay unchanged.
> - 9ff8295: Add the experimental `diff-code` MCP tool and the `ctx7 diff` command: compare a library's source code between two git tags (changed exported symbols, changed files or the unified diff).

### [ctx7@0.13.4](https://github.com/upstash/context7/releases/tag/ctx7%400.13.4)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - 9ff8295: Add the experimental `diff-code` MCP tool and the `ctx7 diff` command: compare a library's source code between two git tags (changed exported symbols, changed files or the unified diff).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [chore(release): version packages (#4195)](https://github.com/upstash/context7/commit/703318e2fdcfb5329c0478df587f077a78353841) | github-actions[bot] |
| 2026-12-15 | [CTX7-4410: stop advertising antigravity/alwaysLoad on tool metadata (…](https://github.com/upstash/context7/commit/770b7bc378a0599d0493af431b4652127bc57b4f) | lorenzozanee |
| 2026-12-15 | [chore(release): version packages (#4164)](https://github.com/upstash/context7/commit/9f2004b9112780c68719544b7459ee228a238f0d) | github-actions[bot] |
| 2026-12-15 | [CTX7-4590: Add six opt-in experimental code intelligence tools to MCP…](https://github.com/upstash/context7/commit/6c38baf7d2bccbcbdd88c0da58e60c7fdd67c5f2) | fahreddinozcan |
| 2026-12-15 | [CTX7-4566: Retire the Docs7 feature requests guide (#4184)](https://github.com/upstash/context7/commit/984d5013fe4aa06ba294718336ce03455527aa09) | ramazanoacar |
| 2026-12-14 | [CTX7-4557: Add diff-code MCP tool and ctx7 diff command (#4161)](https://github.com/upstash/context7/commit/9ff8295b8bb4a2be626396ad502943d98c291dad) | fahreddinozcan |
| 2026-12-14 | [CTX7-4556: Tell agents when to retry while a library is indexed (#4160)](https://github.com/upstash/context7/commit/eced010c55efc7079b4ce6ddfb5a64ba25ff19ce) | fahreddinozcan |
| 2026-12-14 | [CTX7-4559: Keep the npm publish token away from install and build in …](https://github.com/upstash/context7/commit/ff64aad56a5f14c64ba04f118d67955387015dab) | ramazanoacar |
| 2026-12-14 | [CTX7-4518: Keep the npm publish token away from install and build in …](https://github.com/upstash/context7/commit/a8fcc1ba72463e10e6576ee01093664dad0aad7f) | ramazanoacar |
| 2026-12-11 | [CTX7-4488: Rename the Library Owners MCP feedback tab to Insights in …](https://github.com/upstash/context7/commit/bd79dd99ee929d0dacd0265d69255c8955529b11) | ramazanoacar |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
