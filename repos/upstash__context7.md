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
| ⭐ **Stars** | 65.9k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [88](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.4](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.4) — 2026-12-04 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 51.8 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.4](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.4) — context7.mcpb 4.9.4
<sub>2026-12-04 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.4](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.4)

### [@upstash/context7-mcp@4.9.4](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.4)
<sub>2026-12-04 · yesterday</sub>

> **Patch Changes**
> - 67cc4fd: The hosted server sends instructions A/B test exposures as one batch a minute, with each caller and client once a day, instead of one request per initialize.
> - 7f55f9d: The code tools take a GitHub repository in a new `repo` parameter, as `owner/repo` or its URL, and read any public GitHub repository. `libraryId` still works as an alias.
> - 6053b95: Stdio and self-hosted servers now serve the current server instructions, and `resolve-library-id`, `query-docs` and `submit-docs-feedback` set `_meta["anthropic/alwaysLoad"]`, so Claude Code loads them up front. This was the treatment of the hosted instructions A/B test, where it doubled the share of Claude Code users who query docs. The previous instructions are removed. On the hosted server, the control arm of a future test gets this production text, and a test changes only the treatment arm.

### [mcpb-v4.9.3](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.3) — context7.mcpb 4.9.3
<sub>2026-12-03 · 2d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.3](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.3)

### [@upstash/context7-mcp@4.9.3](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.3)
<sub>2026-12-03 · 2d ago</sub>

> **Patch Changes**
> - 30a0391: A code tool task ends as soon as the Context7 API reports its final answer. Before, a task whose index failed kept the agent waiting for up to 30 minutes.
> - 750cd0e: The server instructions now tell the agent to call Context7 before it writes any answer with code, configuration, commands, or API details from a library, runtime, tool, or service. They list the cases that agents often answer from memory and name no specific libraries. They also say when not to call (routine commands and edits, docs already fetched), what to do when Context7 has no match or returns an error, and that user and project instructions come first. `resolve-library-id` and `query-docs` now set `_meta["anthropic/alwaysLoad"]`, so Claude Code loads them up front instead of deferring them behind tool search.
> - 16e5f28: The hosted server can run an A/B test of the server instructions. With `CONTEXT7_INSTRUCTIONS_EXPERIMENT=remote`, it reads the test's config (experiment ID and control share, kept in context7app's Redis) once at startup from `/api/v2/mcp/instructions-experiment`, so a change needs only a restart. The control share of callers gets the previous instructions without `alwaysLoad`; the rest get the current ones. Without the config, or when the app cannot be reached, everyone gets the previous instructions. An HMAC of the caller's own credential (the API key hash, or the user ID of an OAuth token or JWT) with `MCP_CLIENT_IP_ASSERTION_KEY` keeps each person in one arm across sessions and token refreshes. Anonymous callers get no arm. While the test runs, `tools/list` and `server/discover` are not shared across callers, API calls carry the arm as an encrypted `X-Context7-Instructions-Assertion`, and each instructions request is reported to context7app as an exposure. Stdio and self-hosted servers without the variable are not part of it. Until the rollout ends, they and every caller the test cannot place keep the previous instructions without `alwaysLoad`, so only the treatment arm of the hosted test gets the new instructions.

### [mcpb-v4.9.2](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.2) — context7.mcpb 4.9.2
<sub>2026-12-01 · 4d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.2](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.2)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [chore(release): version packages (#4026)](https://github.com/upstash/context7/commit/864b5aaa70c18658aa052de12e7d19ef9ba49cc4) | github-actions[bot] |
| 2026-12-04 | [CTX7-4304: Take any public GitHub repository in the code tools' repo …](https://github.com/upstash/context7/commit/7f55f9d0977adeeefbef094513374069ae3e1bb1) | fahreddinozcan |
| 2026-12-04 | [CTX7-4291: On-prem docs for key rotation and AWS ECS (#4019)](https://github.com/upstash/context7/commit/29163d1f46c574db82b167f8743042268c467fa1) | fahreddinozcan |
| 2026-12-04 | [CTX7-4280: Document the registry login the on-prem Helm chart needs (…](https://github.com/upstash/context7/commit/33f4aa137954ef690865aeb5ee2166f3f2d52cde) | fahreddinozcan |
| 2026-12-04 | [CTX7-4279: Say that MCP authorizations and API keys outlive IdP offbo…](https://github.com/upstash/context7/commit/769ecc3f10062d30d5a2a276cdd10a3b820e28a7) | fahreddinozcan |
| 2026-12-04 | [CTX7-4308: Serve the new MCP instructions and alwaysLoad to stdio and…](https://github.com/upstash/context7/commit/6053b952b5bf25f90018ddb502666c9ad9f68591) | fahreddinozcan |
| 2026-12-04 | [CTX7-4306: Batch and dedupe instructions A/B exposure reports in the …](https://github.com/upstash/context7/commit/67cc4fd7c08d1d9afd872c550458ee13048568e8) | fahreddinozcan |
| 2026-12-03 | [CTX7-4285: Add an ADFS SAML setup guide for Context7 On-Premise (#4018)](https://github.com/upstash/context7/commit/87db9cee348f295c711a792586430bc3861e228d) | fahreddinozcan |
| 2026-12-03 | [chore(release): version packages (#4013)](https://github.com/upstash/context7/commit/4ee27f090c0a94546438fc4d38555e882ec8c49f) | github-actions[bot] |
| 2026-12-03 | [CTX7-3712: A/B test the server instructions on the hosted MCP server …](https://github.com/upstash/context7/commit/16e5f285f162224a3defefc7bc4e4a8b2413d622) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
