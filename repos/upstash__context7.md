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
| 🐞 **Open issues + PRs** | [137](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.13](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.13) — 2026-12-16 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 52.6 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.13](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.13) — context7.mcpb 4.9.13
<sub>2026-12-16 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.13](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.13)

### [@upstash/context7-mcp@4.9.13](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.13)
<sub>2026-12-16 · today</sub>

> **Patch Changes**
> - 902ba20: Report successful tool listings and the known tools they contain in Prometheus.
> - 699edbf: Use `view: "sites"` on experimental `analyze-impact` to inspect individual calls. Set `include_targets: true` on `search-code` to follow graph links from lexical results.
> - c224571: Attribute MCP requests on /mcp/oauth to the OAuth route in telemetry.
> - 5b93b67: Validate find-symbol options and let agents select a reference target independently of the files they search.

### [mcpb-v4.9.12](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.12) — context7.mcpb 4.9.12
<sub>2026-12-16 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.12](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.12)

### [@upstash/context7-mcp@4.9.12](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.12)
<sub>2026-12-16 · today</sub>

> **Patch Changes**
> - 8982579: Report stale navigation targets, expired pages and unavailable operations with guidance for the next request.
> - 3593c09: Report code requests by operation and result in Prometheus. Separate empty searches, index waits, live polls and stored task results.
> - 3c1078e: Use the experimental `find-calls` tool to get direct callers and callees in one request when the server enables it.
> - e20a7cf: Log the User-Agent product name and version with each rejected HTTP request
> - 11c5d6b: Find implementations and overrides reported by SCIP with the experimental `find-symbol` operation `implementations` and `ctx7 code --op implementations`.
> …

### [ctx7@0.13.5](https://github.com/upstash/context7/releases/tag/ctx7%400.13.5)
<sub>2026-12-16 · today</sub>

> **Patch Changes**
> - 11c5d6b: Find implementations and overrides reported by SCIP with the experimental `find-symbol` operation `implementations` and `ctx7 code --op implementations`.
> - 11c5d6b: Find ranked source excerpts for a question with `behavior: true` on experimental `grep-code` or `ctx7 code --op behavior`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [CTX7-4648: Guide agents by intent with the full experimental MCP cata…](https://github.com/upstash/context7/commit/c2b859dde4cb3b207dd6bfda261bddc07e279226) | fahreddinozcan |
| 2026-12-16 | [chore(release): version packages (#4218)](https://github.com/upstash/context7/commit/4f72856aac955a603ad6d902f80eaf728b4d3e33) | github-actions[bot] |
| 2026-12-16 | [CTX7-4634: Expose impact sites and lexical search links in experiment…](https://github.com/upstash/context7/commit/699edbf9988292cdedf8ac2aa8f5456c9582e94c) | fahreddinozcan |
| 2026-12-16 | [CTX7-4643: Fix OAuth route labels in MCP telemetry and verify catalog…](https://github.com/upstash/context7/commit/c224571d71cb15a0051a94eb17c2a8bec82e2e42) | fahreddinozcan |
| 2026-12-16 | [CTX7-4639: Count known tools advertised in successful MCP listings (#…](https://github.com/upstash/context7/commit/902ba20cb71fe24b81101558d964df38908370d4) | fahreddinozcan |
| 2026-12-16 | [CTX7-4585: Validate find-symbol requests and expose reference targets…](https://github.com/upstash/context7/commit/5b93b67ba45d8c9c9c836c1c53ca63eeb1f1983b) | fahreddinozcan |
| 2026-12-16 | [fix(deps): bump cross-spawn, ws and tar (#4200)](https://github.com/upstash/context7/commit/6965b6bf2802693b2cb26a7bb3e75c251f468f5c) | burak-upstash |
| 2026-12-16 | [chore(release): version packages (#4197)](https://github.com/upstash/context7/commit/ab32ce1290c7f7c8f169395621f8899348acae21) | github-actions[bot] |
| 2026-12-16 | [CTX7-4629: Offer find-calls when paired navigation is enabled (#4209)](https://github.com/upstash/context7/commit/3c1078e6cce37b6e74f2066a30893eae605b6171) | fahreddinozcan |
| 2026-12-16 | [CTX7-4625: Measure MCP code operations and task waits in Prometheus (…](https://github.com/upstash/context7/commit/3593c0925f0d354f5546104082f74d15ecaa4760) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
