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
| ⭐ **Stars** | 65.8k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [73](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.2](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.2) — 2026-12-01 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 52.2 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.2](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.2) — context7.mcpb 4.9.2
<sub>2026-12-01 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.2](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.2)

### [@upstash/context7-mcp@4.9.2](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.2)
<sub>2026-12-01 · yesterday</sub>

> **Patch Changes**
> - 1783909: While a library's source is being indexed, the code tools answer with an MCP task for clients that declare the Tasks extension (`io.modelcontextprotocol/tasks`). The client waits for the index and the agent gets the real result. The Context7 API keeps the task, so the server needs no new setup. Other clients get the same answer as before.
> - 91bd0aa: The hosted HTTP server reports team skill calls (skills/list, skills/get and file reads) to the Context7 app once a minute and at shutdown, with pseudonymous caller IDs, for the Skills over MCP admin page.

### [mcpb-v4.9.1](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.1) — context7.mcpb 4.9.1
<sub>2026-11-27 · 5d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.1](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.1)

### [@upstash/context7-mcp@4.9.1](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.1)
<sub>2026-11-27 · 5d ago</sub>

> **Patch Changes**
> - 41f84a1: The hosted HTTP server sends the version of the snapshots it holds in `X-Context7-Snapshot-Version`, so polls without a change skip the download again.

### [mcpb-v4.9.0](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.0) — context7.mcpb 4.9.0
<sub>2026-11-26 · 6d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.0](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.0)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [docs: experimental tools can be turned on from the dashboard Tools ta…](https://github.com/upstash/context7/commit/41dfa8dd375c206810eefdfd5e06f235a729de19) | enesakar |
| 2026-12-01 | [chore(release): version packages (#3957)](https://github.com/upstash/context7/commit/51ccead2e791f5276438e7483903351785074cec) | github-actions[bot] |
| 2026-12-01 | [CTX7-4168: Report team skill calls to the app for the Skills over MCP…](https://github.com/upstash/context7/commit/91bd0aa35a051e7d8859ec46b7481494fcad681f) | enesakar |
| 2026-11-30 | [CTX7-4202: List every outbound connection of Context7 On-Premise (#3973)](https://github.com/upstash/context7/commit/4bd22b292aa48f37fb5789a36b4575bbc5cedf48) | fahreddinozcan |
| 2026-11-28 | [CTX7-4135: Document Skills over MCP and remove the Ask docs (#3960)](https://github.com/upstash/context7/commit/dd443f807fb8d4d54ed05ffde176b21c159530ae) | enesakar |
| 2026-11-28 | [CTX7-4031: Match the automatic refresh and GitOps docs to the new das…](https://github.com/upstash/context7/commit/e8d84b8ebcc82866703f7ea86a61c7261dbc07d4) | ramazanoacar |
| 2026-11-28 | [CTX7-4031: Document GitOps for cloud teamspaces (#3959)](https://github.com/upstash/context7/commit/2c58674c313d45194ec7333f8ee3c6e811d742fa) | ramazanoacar |
| 2026-11-27 | [CTX7-4100: Return an MCP task from the code tools while a code index …](https://github.com/upstash/context7/commit/17839096a0efe61b4b8a88cc20a8147784234cfa) | fahreddinozcan |
| 2026-11-27 | [CTX7-4030: Document automatic refresh of private GitHub libraries (#3…](https://github.com/upstash/context7/commit/aa4831d8313ffc1c58786fd33be811b8d215ad31) | ramazanoacar |
| 2026-11-27 | [docs: document the query-docs version input (#3887)](https://github.com/upstash/context7/commit/873a535eb61744b87474129eafd7317a2cb429be) | context7[bot] |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
