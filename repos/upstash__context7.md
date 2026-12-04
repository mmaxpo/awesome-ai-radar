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
| 🐞 **Open issues + PRs** | [84](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.3](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.3) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 51.8 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.3](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.3) — context7.mcpb 4.9.3
<sub>2026-12-03 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.3](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.3)

### [@upstash/context7-mcp@4.9.3](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.3)
<sub>2026-12-03 · today</sub>

> **Patch Changes**
> - 30a0391: A code tool task ends as soon as the Context7 API reports its final answer. Before, a task whose index failed kept the agent waiting for up to 30 minutes.
> - 750cd0e: The server instructions now tell the agent to call Context7 before it writes any answer with code, configuration, commands, or API details from a library, runtime, tool, or service. They list the cases that agents often answer from memory and name no specific libraries. They also say when not to call (routine commands and edits, docs already fetched), what to do when Context7 has no match or returns an error, and that user and project instructions come first. `resolve-library-id` and `query-docs` now set `_meta["anthropic/alwaysLoad"]`, so Claude Code loads them up front instead of deferring them behind tool search.
> - 16e5f28: The hosted server can run an A/B test of the server instructions. With `CONTEXT7_INSTRUCTIONS_EXPERIMENT=remote`, it reads the test's config (experiment ID and control share, kept in context7app's Redis) once at startup from `/api/v2/mcp/instructions-experiment`, so a change needs only a restart. The control share of callers gets the previous instructions without `alwaysLoad`; the rest get the current ones. Without the config, or when the app cannot be reached, everyone gets the previous instructions. An HMAC of the caller's own credential (the API key hash, or the user ID of an OAuth token or JWT) with `MCP_CLIENT_IP_ASSERTION_KEY` keeps each person in one arm across sessions and token refreshes. Anonymous callers get no arm. While the test runs, `tools/list` and `server/discover` are not shared across callers, API calls carry the arm as an encrypted `X-Context7-Instructions-Assertion`, and each instructions request is reported to context7app as an exposure. Stdio and self-hosted servers without the variable are not part of it. Until the rollout ends, they and every caller the test cannot place keep the previous instructions without `alwaysLoad`, so only the treatment arm of the hosted test gets the new instructions.

### [mcpb-v4.9.2](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.2) — context7.mcpb 4.9.2
<sub>2026-12-01 · 2d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.2](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.2)

### [@upstash/context7-mcp@4.9.2](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.2)
<sub>2026-12-01 · 2d ago</sub>

> **Patch Changes**
> - 1783909: While a library's source is being indexed, the code tools answer with an MCP task for clients that declare the Tasks extension (`io.modelcontextprotocol/tasks`). The client waits for the index and the agent gets the real result. The Context7 API keeps the task, so the server needs no new setup. Other clients get the same answer as before.
> - 91bd0aa: The hosted HTTP server reports team skill calls (skills/list, skills/get and file reads) to the Context7 app once a minute and at shutdown, with pseudonymous caller IDs, for the Skills over MCP admin page.

### [mcpb-v4.9.1](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.1) — context7.mcpb 4.9.1
<sub>2026-11-27 · 6d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.1](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.1)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [CTX7-4285: Add an ADFS SAML setup guide for Context7 On-Premise (#4018)](https://github.com/upstash/context7/commit/87db9cee348f295c711a792586430bc3861e228d) | fahreddinozcan |
| 2026-12-03 | [chore(release): version packages (#4013)](https://github.com/upstash/context7/commit/4ee27f090c0a94546438fc4d38555e882ec8c49f) | github-actions[bot] |
| 2026-12-03 | [CTX7-3712: A/B test the server instructions on the hosted MCP server …](https://github.com/upstash/context7/commit/16e5f285f162224a3defefc7bc4e4a8b2413d622) | fahreddinozcan |
| 2026-12-03 | [CTX7-3596: Make the MCP server instructions direct so agents call Con…](https://github.com/upstash/context7/commit/750cd0ec14c133925c9dd49fad7e21e1a871baf1) | fahreddinozcan |
| 2026-12-03 | [CTX7-4268: Make Entra ID SSO the default Entra docs page (#4005)](https://github.com/upstash/context7/commit/050b49ca8e4adc1193c551fd71a94bf5ce1f69dd) | fahreddinozcan |
| 2026-12-03 | [CTX7-4271: End a code tool task on its stored final answer (#4007)](https://github.com/upstash/context7/commit/30a0391fc6141e715ee45b4f139a8b1d38da9274) | fahreddinozcan |
| 2026-12-03 | [CTX7-4270: Document adding SSO members through the management API (#4…](https://github.com/upstash/context7/commit/510ff1be3db44d2f1bb293b1ab87a2ee009ed90d) | fahreddinozcan |
| 2026-12-02 | [docs: experimental tools can be turned on from the dashboard Tools ta…](https://github.com/upstash/context7/commit/41dfa8dd375c206810eefdfd5e06f235a729de19) | enesakar |
| 2026-12-01 | [chore(release): version packages (#3957)](https://github.com/upstash/context7/commit/51ccead2e791f5276438e7483903351785074cec) | github-actions[bot] |
| 2026-12-01 | [CTX7-4168: Report team skill calls to the app for the Skills over MCP…](https://github.com/upstash/context7/commit/91bd0aa35a051e7d8859ec46b7481494fcad681f) | enesakar |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
