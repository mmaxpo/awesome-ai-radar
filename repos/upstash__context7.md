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
| ⭐ **Stars** | 66.8k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [182](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.15](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.15) — 2026-12-18 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 53.0 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.15](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.15) — context7.mcpb 4.9.15
<sub>2026-12-18 · 2d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.15](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.15)

### [@upstash/context7-mcp@4.9.15](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.15)
<sub>2026-12-18 · 2d ago</sub>

> **Patch Changes**
> - b7ede8a: Allow experimental `grep-code` users to set `include_owner` to show enclosing declarations for matching lines when available.
> - bc644c3: Keep experimental source tools on the requested repository, revision and file. Report conflicting selectors and unsupported grep options. Preserve full read ranges so the API can suggest the next page after 200 lines.
> - 4bdf23e: Remove the experimental code navigation tools: `find-calls`, `find-callers`, `find-callees`, `trace-call-path`, `search-code`, `analyze-impact` and `get-repo-map`. The source code tools `grep-code`, `glob-code`, `read-code` and `find-symbol` stay. The `behavior` search of `grep-code` and the `implementations` operation of `find-symbol` came only with code navigation, so they go too. A saved `code-navigation` choice now turns on these source code tools.
> - 368e827: Describe a bare major or major.minor `fromVersion` and `toVersion` of the upgrade guide as the newest release of that line, as the API reads them
> - 5d81787: Reject invalid repository selectors and conflicting revisions before a code lookup. The experimental `grep-code` tool now rejects line ranges in `path` and directs callers to `read-code`.

### [ctx7@0.13.6](https://github.com/upstash/context7/releases/tag/ctx7%400.13.6)
<sub>2026-12-18 · 2d ago</sub>

> **Patch Changes**
> - 368e827: Describe a bare major or major.minor `fromVersion` and `toVersion` of the upgrade guide as the newest release of that line, as the API reads them

### [mcpb-v4.9.14](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.14) — context7.mcpb 4.9.14
<sub>2026-12-17 · 4d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.14](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.14)

### [@upstash/context7-mcp@4.9.14](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.14)
<sub>2026-12-17 · 4d ago</sub>

> **Patch Changes**
> - 42c2d12: Measure MCP code request latency with finer Prometheus buckets between 50 ms and 2.5 seconds.
> - c2b859d: Guide agents to the right tool for each question when the full experimental catalog is enabled.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [CTX7-4755: Document the optional version parameter for query-docs in …](https://github.com/upstash/context7/commit/45f3232c272710e2b08d75e4686464f4f2e6a031) | ramazanoacar |
| 2026-12-21 | [CTX7-4747: Let Context7Agent answer after six tool calls (#4297)](https://github.com/upstash/context7/commit/fe136e1ac9ea7a8376089128ec5c627861f2fdd8) | fahreddinozcan |
| 2026-12-21 | [CTX7-4739: Fix code tool replies for final 404 answers, head_limit 0,…](https://github.com/upstash/context7/commit/5f04eb8aa04804db08f0a4b5c6e79811cfbdc05c) | fahreddinozcan |
| 2026-12-21 | [CTX7-4746: Align Context7Agent library resolution with its tools (#4298)](https://github.com/upstash/context7/commit/637f2c34d237965e101d1e171c703eb26a2854be) | fahreddinozcan |
| 2026-12-18 | [chore(release): version packages (#4267)](https://github.com/upstash/context7/commit/c06841ef69327d3007203e249266ce7597d96f79) | github-actions[bot] |
| 2026-12-18 | [CTX7-4713: Remove the code navigation tools from the experimental MCP…](https://github.com/upstash/context7/commit/4bdf23e63a2fe80b58e71b47015bd4f2653434b4) | fahreddinozcan |
| 2026-12-18 | [CTX7-4700: Preserve MCP search scopes and reconcile equivalent select…](https://github.com/upstash/context7/commit/5d817877126db177c628b4f7afca2ea29ea3ee31) | fahreddinozcan |
| 2026-12-18 | [CTX7-4715: Describe a bare major fromVersion as the newest release of…](https://github.com/upstash/context7/commit/368e827b0f4139c29df595defb5c55847a8e58a2) | ramazanoacar |
| 2026-12-18 | [CTX7-4696: Expose optional enclosing declarations in MCP grep (#4246)](https://github.com/upstash/context7/commit/b7ede8a93ab8c623eabf5cd73061d099fbf36445) | fahreddinozcan |
| 2026-12-18 | [CTX7-4691: Validate MCP source selectors and preserve read continuati…](https://github.com/upstash/context7/commit/bc644c3ce89540f47615f866c88b87a1b685c401) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
