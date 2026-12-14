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
| ⭐ **Stars** | 25.2k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [179](https://github.com/modelcontextprotocol/python-sdk/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `mcp` `mcp-server` `mcp-client` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2024-09-24 |
| 📦 **Latest release** | [v2.3.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.3.0) — 2026-10-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 20.2 MB |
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
| 2026-12-14 | [Fix the Starlette and Uvicorn links on the installation page (#4107)](https://github.com/modelcontextprotocol/python-sdk/commit/9d18f6cc55b52ee062d6b653d4c3eb3209cc95ab) | maxisbey |
| 2026-12-14 | [docs(ko): add advanced/ review terms and rules to the Korean glossary…](https://github.com/modelcontextprotocol/python-sdk/commit/f9d48ef46f0791dba27830d15e282c5f36876cc8) | naturalflavo |
| 2026-12-14 | [Accept an explicit default port in the OAuth server URL (#4100)](https://github.com/modelcontextprotocol/python-sdk/commit/e9a0f373560ce2c01c62ad2e10c9665b0c8affe9) | maxisbey |
| 2026-12-14 | [Stop HttpResource corrupting binary responses (#4105)](https://github.com/modelcontextprotocol/python-sdk/commit/5b6653f4329c638a773daafcadbf939701e4a5cb) | maxisbey |
| 2026-12-14 | [Warn when a resource template is registered twice (#4095)](https://github.com/modelcontextprotocol/python-sdk/commit/823b6e26bccbc2bb3d5418203c0bef03551e90ba) | maxisbey |
| 2026-12-14 | [Match the percent-encoded form of resource URIs and templates (#4104)](https://github.com/modelcontextprotocol/python-sdk/commit/f4f41f94758de18e87631ee7dd491a7bea6bb62f) | maxisbey |
| 2026-12-14 | [Wrap non-object RootModel tool output for legacy clients (#4102)](https://github.com/modelcontextprotocol/python-sdk/commit/0d4ee08105205e90aabc4975c5788dfa1e737cce) | maxisbey |
| 2026-12-14 | [Warn about handler parameters that cannot be passed by name (#4099)](https://github.com/modelcontextprotocol/python-sdk/commit/36974549c1bc695ced71011f918ae5b837a9ced2) | maxisbey |
| 2026-12-14 | [Make tools with aliased parameters callable (#4098)](https://github.com/modelcontextprotocol/python-sdk/commit/b5414b10d91f9da3186df61c6a9395be5b9ad719) | maxisbey |
| 2026-12-14 | [Deprecate `MCPServer(dependencies=...)` and fix `mcp dev --with` (#4103)](https://github.com/modelcontextprotocol/python-sdk/commit/b9e4e26a08d926c814d9223b082d503b7245b98d) | maxisbey |

[See all commits ↗](https://github.com/modelcontextprotocol/python-sdk/commits)

## ⬇️ Get it

```bash
git clone https://github.com/modelcontextprotocol/python-sdk.git
```
