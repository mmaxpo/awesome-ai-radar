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
| 🐞 **Open issues + PRs** | [177](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.17](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.17) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 53.4 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.17](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.17) — context7.mcpb 4.9.17
<sub>2026-12-22 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.17](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.17)

### [@upstash/context7-mcp@4.9.17](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.17)
<sub>2026-12-22 · today</sub>

> **Patch Changes**
> - 6b5d6f7: Clients that support MCP Tasks get the result of a first source index sooner. The first call waits up to 25 seconds, as it does for other clients, and each task poll waits for the index at the API for up to 30 seconds instead of returning at once.

### [mcpb-v4.9.16](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.16) — context7.mcpb 4.9.16
<sub>2026-12-22 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.16](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.16)

### [@upstash/context7-tools-ai-sdk@1.0.5](https://github.com/upstash/context7/releases/tag/%40upstash/context7-tools-ai-sdk%401.0.5)
<sub>2026-12-22 · today</sub>

> **Patch Changes**
> - fe136e1: Raise the default Context7Agent limit from five to seven steps so it can answer after three calls to each built-in tool.
> - 637f2c3: Update the default Context7Agent prompt to use explicit library IDs directly and include the documentation question when resolving a library name.

### [@upstash/context7-mcp@4.9.16](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.16)
<sub>2026-12-22 · today</sub>

> **Patch Changes**
> - fd821b0: Gradually offer sign-in to supported clients when a hosted documentation lookup hits the monthly anonymous limit. Compatible clients can prompt for OAuth, and terminal users get instructions for their client.
> - 9d04126: Offer browser sign-in on supported local clients when a documentation lookup reaches the anonymous monthly limit. All local MCP clients sharing the saved teamspace key can reuse it for tool discovery and calls.
> - 5f04eb8: Code tool fixes: a code task whose final answer is a 404, such as a path that is not indexed, now returns that answer instead of "Unknown task". `head_limit` 0 returns the largest page instead of one result. The "being indexed" answer no longer says that every code tool call gives the same result. The CLI syntax in the API's hints is removed.
> - 6ec8a6d: Agents can identify the tool they rate in submit-docs-feedback.
> - 17923a3: Clarify when to narrow a short or symbol-only `grep-code` search and when to request the next page with `offset`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [chore(release): version packages (#4327)](https://github.com/upstash/context7/commit/41c6621985846985e49ba16f45538015a414644f) | github-actions[bot] |
| 2026-12-22 | [CTX7-4848: Revert upgrade guide coverage routing from #4299 (#4328)](https://github.com/upstash/context7/commit/b7dcc3f36e028adbc6a7f2bbdbcb398ae6e06dba) | fahreddinozcan |
| 2026-12-22 | [CTX7-4822: Give MCP task clients a first code index sooner (#4325)](https://github.com/upstash/context7/commit/6b5d6f7d4a6bcd51302874a6072824dce5c290d6) | fahreddinozcan |
| 2026-12-22 | [CTX7-4748: Route migrations to covered upgrade guides in experimental…](https://github.com/upstash/context7/commit/d12030bd4b38cf8e66d3fb85ab7a1ebfd860f5f6) | fahreddinozcan |
| 2026-12-22 | [chore(release): version packages (#4308)](https://github.com/upstash/context7/commit/525b0cca0d77ff317564467aa0a767f99f94b6e7) | github-actions[bot] |
| 2026-12-22 | [CTX7-4466: Browser sign-in for local MCP at the anonymous limit (#4137)](https://github.com/upstash/context7/commit/9d04126a8e43f4fd622372e3b40aa48e551f35db) | ytkimirti |
| 2026-12-22 | [CTX7-1886: Offer client-specific sign-in at the hosted MCP monthly li…](https://github.com/upstash/context7/commit/fd821b0074f8a9b5080ffbea69e4ddc1c6a3c2db) | ytkimirti |
| 2026-12-22 | [CTX7-4520: Admin MCP get_library_insights (#4133)](https://github.com/upstash/context7/commit/ec11df145d0062e7098b644b15124a7bb0b484cd) | ramazanoacar |
| 2026-12-22 | [CTX7-4775: Rank setup agents by usage and show when the list scrolls …](https://github.com/upstash/context7/commit/0f0951c775f5ef13ac32a419e14d581069170801) | fahreddinozcan |
| 2026-12-21 | [CTX7-4786: Forward large file list offsets through the CLI (#4317)](https://github.com/upstash/context7/commit/40454194c400cbd1b67711362ba0e756ce74aae4) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
