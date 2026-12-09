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
| ⭐ **Stars** | 66.2k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [94](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [ctx7@0.13.3](https://github.com/upstash/context7/releases/tag/ctx7%400.13.3) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 52.6 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [ctx7@0.13.3](https://github.com/upstash/context7/releases/tag/ctx7%400.13.3)
<sub>2026-12-09 · today</sub>

> **Patch Changes**
> - fb60a54: Send CLI requests through the proxy in `HTTPS_PROXY` or `HTTP_PROXY`, and honor `NO_PROXY`. Login, setup and documentation commands now work behind a corporate proxy on every supported Node version. Loopback hosts always connect directly; if you use `--base-url` with an internal deployment that your proxy cannot reach, add its host to `NO_PROXY`.

### [mcpb-v4.9.8](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.8) — context7.mcpb 4.9.8
<sub>2026-12-08 · yesterday</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.8](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.8)

### [@upstash/context7-mcp@4.9.8](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.8)
<sub>2026-12-08 · yesterday</sub>

> **Patch Changes**
> - f190b6a: Set `antigravity/alwaysLoad` on the tools that already set `anthropic/alwaysLoad`, so Antigravity loads them up front instead of showing the model only their names.

### [ctx7@0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2)
<sub>2026-12-08 · yesterday</sub>

> **Patch Changes**
> - 952ef37: `ctx7 setup --project` and `ctx7 remove --project` no longer follow a symbolic link that leads out of the project. A step whose path resolves outside the current folder is skipped and reported as failed; links that stay inside the project work as before. Reported by Sunny Raghvendra Singh.

### [mcpb-v4.9.7](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.7) — context7.mcpb 4.9.7
<sub>2026-12-07 · 2d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.7](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.7)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [CTX7-4449: Document the on-prem usage export endpoint (#4098)](https://github.com/upstash/context7/commit/1d1ee6edbfc4654057a3dfee0bcf35d07d0c45ee) | fahreddinozcan |
| 2026-12-09 | [CTX7-4437: Document usage retention on offline licenses (#4095)](https://github.com/upstash/context7/commit/3229453f8d230040e4fa90bbaea11bd1e81fffe8) | fahreddinozcan |
| 2026-12-09 | [CTX7-4436: Document read-only members (#4094)](https://github.com/upstash/context7/commit/f57136219b9226ba0036b032e0ebb1d2d597a694) | fahreddinozcan |
| 2026-12-09 | [CTX7-4435: Document OIDC public clients (#4093)](https://github.com/upstash/context7/commit/4d818221e04aaf8098b7f711498adbdbabd92d38) | fahreddinozcan |
| 2026-12-09 | [CTX7-4434: Document MCP gateway resource aliases for on-prem (#4088)](https://github.com/upstash/context7/commit/e952d6c0c28adeaa53ab730a45fde4c510f58941) | fahreddinozcan |
| 2026-12-09 | [CTX7-4450: Document on-prem OpenTelemetry metrics (#4099)](https://github.com/upstash/context7/commit/91e968856d756a61d7853dc04ab24ffe36ddcaf2) | fahreddinozcan |
| 2026-12-09 | [docs: add openSUSE pgvector package to scaling guide (#4011)](https://github.com/upstash/context7/commit/cc7bcf2d7ee322384051cd0d4f99c3946fd73da2) | Avinesh |
| 2026-12-09 | [Fix translation links in the MCP package README (#3890)](https://github.com/upstash/context7/commit/9e3cda68fce7302979db8a0fcff2e9c0fa54718e) | matthewxkong |
| 2026-12-09 | [docs: document grep-code bare file name hint (#4033)](https://github.com/upstash/context7/commit/a5b4c8d38e74a698eedf5f34c386caca48ddc2b6) | context7[bot] |
| 2026-12-09 | [docs: say a first index usually takes less than a minute (#4034)](https://github.com/upstash/context7/commit/e43e29c05a2c2e93120eacbda97e8ea100c33a6c) | context7[bot] |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
