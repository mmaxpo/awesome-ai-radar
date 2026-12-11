# modelcontextprotocol/python-sdk

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/modelcontextprotocol/python-sdk)

> The official Python SDK for Model Context Protocol servers and clients

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Official Python SDK to build MCP servers/clients |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.1k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [209](https://github.com/modelcontextprotocol/python-sdk/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `mcp` `mcp-server` `mcp-client` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2024-09-24 |
| 📦 **Latest release** | [v2.3.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.3.0) — 2026-10-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 18.8 MB |
| 🌐 **Website** | https://py.sdk.modelcontextprotocol.io/ |

## 📦 Recent releases

### [v2.3.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.3.0)
<sub>2026-10-02 · 2mo ago</sub>

> `pip install -U mcp`. Docs: https://py.sdk.modelcontextprotocol.io/
> Mostly fixes, plus three new options. A few things behave differently, so skim these first:
> **Behaviour changes**
> **`httpx2>=2.10.0` is now required** (#3600)
> - It was `>=2.5.0`. The new `max_sse_event_size` option needs it.
> - Nothing to do unless you pin `httpx2` below 2.10.
> …

### [v2.2.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.2.0)
<sub>2026-09-07 · 3mo ago</sub>

> `pip install -U mcp`. Docs: https://py.sdk.modelcontextprotocol.io/
> A few defaults changed in this release. If you run a server or client on 2.x, skim these first:
> **Behaviour changes**
> **HTTP client redirects are only followed within the endpoint's origin** (#3397)
> - `Client("https://...")`, `streamable_http_client` and `sse_client` follow a redirect only if it stays on the same scheme, host and port (or upgrades `http` to `https` on the same host).
> - A redirect anywhere else is not followed: the call fails with `MCPError` and the session stays usable (an SSE connect fails with `httpx2.HTTPStatusError`). If that other URL is the server you meant, use it as the endpoint URL.
> …

### [v1.30.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v1.30.0)
<sub>2026-09-07 · 3mo ago</sub>

> Maintenance release of the 1.x line. 2.x is the current line; 1.x docs are at https://py.sdk.modelcontextprotocol.io/v1/.
> A few defaults changed in this release. If you run a server or client on 1.x, skim these first:
> **Behaviour changes**
> **HTTP client redirects are only followed within the endpoint's origin** (#3448)
> - `streamable_http_client` and `sse_client` follow a redirect only if it stays on the same scheme, host and port (or upgrades `http` to `https` on the same host).
> - A redirect anywhere else now fails the request with `httpx.HTTPStatusError`. If that other URL is the server you meant, use it as the endpoint URL.
> …

### [v2.0.1](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.0.1)
<sub>2026-08-26 · 3mo ago</sub>

> One off backport of the FastMCP import warning for `2.0.x`, this is due to a lot of people running into this error and making issues on other repos about it. Ideally either pin `mcp<2` or upgrade to 2.
> **What's Changed**
> * [v2.0.x] Point imports of mcp.server.fastmcp at the migration guide by @maxisbey in https://github.com/modelcontextprotocol/python-sdk/pull/3393
> **Full Changelog**: https://github.com/modelcontextprotocol/python-sdk/compare/v2.0.0...v2.0.1

### [v2.1.1](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.1.1)
<sub>2026-08-25 · 3mo ago</sub>

> **What's Changed**
> * Point imports of mcp.server.fastmcp at the migration guide by @maxisbey in https://github.com/modelcontextprotocol/python-sdk/pull/3388
> **Full Changelog**: https://github.com/modelcontextprotocol/python-sdk/compare/v2.1.0...v2.1.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Document that a bytes tool result must be UTF-8 (#4058)](https://github.com/modelcontextprotocol/python-sdk/commit/643f5e9242b1f6012ba713f0e820bca44cacb15e) | maxisbey |
| 2026-12-11 | [Raise MCPError subclasses for timeouts, closed connections and lost s…](https://github.com/modelcontextprotocol/python-sdk/commit/ff22577a8613d8993fcf85a4b7a92516bdb3cab3) | maxisbey |
| 2026-12-11 | [Let a client declare which elicitation modes it supports (#4052)](https://github.com/modelcontextprotocol/python-sdk/commit/b9019e4fefeeb1a842c574c6778f129de5f8717c) | maxisbey |
| 2026-12-11 | [Add AuthSettings.scopes_supported to advertise scopes without requiri…](https://github.com/modelcontextprotocol/python-sdk/commit/5f68d2c96b240e3badae92ca76588552c24899b5) | maxisbey |
| 2026-12-11 | [Mark the client span as failed when a tool result has isError (#4046)](https://github.com/modelcontextprotocol/python-sdk/commit/3f1499f9ec0d89a6c4c9fbab9de3ebea43f14a75) | maxisbey |
| 2026-12-11 | [Ignore case when matching Host and Origin allowlists (#4045)](https://github.com/modelcontextprotocol/python-sdk/commit/91f8ed5c303e6c0d2867642b0fea1d65442c7e37) | maxisbey |
| 2026-12-11 | [Explain the cancel scope errors from closing a client (#4049)](https://github.com/modelcontextprotocol/python-sdk/commit/f985956eef39666c2f6cbdc4e23e21adfdd9196e) | maxisbey |
| 2026-12-11 | [Check elicitation modes and tasks in check_client_capability() (#4039)](https://github.com/modelcontextprotocol/python-sdk/commit/36f9419783eafa401ed7a7ec3a454443f8e05739) | maxisbey |
| 2026-12-11 | [Say when a request arrives before initialize (#4050)](https://github.com/modelcontextprotocol/python-sdk/commit/b0a06123875af2e49a024dba9fa18fb5a410fa53) | maxisbey |
| 2026-12-11 | [Accept string Enums and one-value Literals in elicitation forms (#4048)](https://github.com/modelcontextprotocol/python-sdk/commit/2633286e14aa2512b060a45bd78a1e0622c4bff6) | maxisbey |

[See all commits ↗](https://github.com/modelcontextprotocol/python-sdk/commits)

## ⬇️ Get it

```bash
git clone https://github.com/modelcontextprotocol/python-sdk.git
```
