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
| ⭐ **Stars** | 66.0k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [88](https://github.com/upstash/context7/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `mcp` `mcp-server` `vibe-coding` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2025-03-26 |
| 📦 **Latest release** | [mcpb-v4.9.6](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.6) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 51.8 MB |
| 🌐 **Website** | https://context7.com |

## 📦 Recent releases

### [mcpb-v4.9.6](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.6) — context7.mcpb 4.9.6
<sub>2026-12-06 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.6](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.6)

### [@upstash/context7-mcp@4.9.6](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.6)
<sub>2026-12-06 · today</sub>

> **Patch Changes**
> - 25091db: The instructions A/B test's treatment arm now starts with a first line that says when to call Context7 and when to skip it, which Codex shows for deferred tools.

### [mcpb-v4.9.5](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.5) — context7.mcpb 4.9.5
<sub>2026-12-05 · today</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.5](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.5)

### [@upstash/context7-mcp@4.9.5](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.5)
<sub>2026-12-05 · today</sub>

> **Patch Changes**
> - 67e9334: The hosted HTTP server counts a team skill as loaded (`load`) when an agent reads its `SKILL.md`, which is how hosts load a listed skill. Reads of the skill's other files are still file reads (`read`), and `skills/get` calls are still counted as `get`.
> - 12a2f20: The treatment arm of the hosted instructions A/B test also gets new first sentences in the `resolve-library-id` and `query-docs` descriptions. They say when to call the tool and when to skip it, so clients that hide the server instructions (Copilot CLI, Cursor, Antigravity) still see when to call. The control arm, stdio and self-hosted servers keep the current descriptions.

### [mcpb-v4.9.4](https://github.com/upstash/context7/releases/tag/mcpb-v4.9.4) — context7.mcpb 4.9.4
<sub>2026-12-04 · 2d ago</sub>

> MCP Bundle for [@upstash/context7-mcp@4.9.4](https://github.com/upstash/context7/releases/tag/%40upstash%2Fcontext7-mcp%404.9.4)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [chore(release): version packages (#4046)](https://github.com/upstash/context7/commit/1a77754d9e40ecf82849bd55bd5917dc2116cf1c) | github-actions[bot] |
| 2026-12-06 | [CTX7-4333: Directive first line for the treatment MCP instructions (#…](https://github.com/upstash/context7/commit/25091db19fec20e1e266559552812e090239cd7b) | fahreddinozcan |
| 2026-12-05 | [chore(release): version packages (#4042)](https://github.com/upstash/context7/commit/a62040300196a8b07b3533a3fe6bdce906451c61) | github-actions[bot] |
| 2026-12-05 | [CTX7-4337: Count a team skill as loaded when its SKILL.md is read (#4…](https://github.com/upstash/context7/commit/67e9334354a0c2730a4ba03bbedd8d6c6bc9b507) | enesakar |
| 2026-12-05 | [CTX7-4300: Give the instructions A/B treatment arm tool descriptions …](https://github.com/upstash/context7/commit/12a2f201cd3d4218078163619fa3f36b667def3b) | fahreddinozcan |
| 2026-12-04 | [chore(release): version packages (#4026)](https://github.com/upstash/context7/commit/864b5aaa70c18658aa052de12e7d19ef9ba49cc4) | github-actions[bot] |
| 2026-12-04 | [CTX7-4304: Take any public GitHub repository in the code tools' repo …](https://github.com/upstash/context7/commit/7f55f9d0977adeeefbef094513374069ae3e1bb1) | fahreddinozcan |
| 2026-12-04 | [CTX7-4291: On-prem docs for key rotation and AWS ECS (#4019)](https://github.com/upstash/context7/commit/29163d1f46c574db82b167f8743042268c467fa1) | fahreddinozcan |
| 2026-12-04 | [CTX7-4280: Document the registry login the on-prem Helm chart needs (…](https://github.com/upstash/context7/commit/33f4aa137954ef690865aeb5ee2166f3f2d52cde) | fahreddinozcan |
| 2026-12-04 | [CTX7-4279: Say that MCP authorizations and API keys outlive IdP offbo…](https://github.com/upstash/context7/commit/769ecc3f10062d30d5a2a276cdd10a3b820e28a7) | fahreddinozcan |

[See all commits ↗](https://github.com/upstash/context7/commits)

## ⬇️ Get it

```bash
git clone https://github.com/upstash/context7.git
```
