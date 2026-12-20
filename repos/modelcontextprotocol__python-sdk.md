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
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [192](https://github.com/modelcontextprotocol/python-sdk/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `mcp` `mcp-server` `mcp-client` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2024-09-24 |
| 📦 **Latest release** | [v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 22.3 MB |
| 🌐 **Website** | https://py.sdk.modelcontextprotocol.io/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) — v2.4.0 - New OAuth client, Skills, extensions API, and middleware
<sub>2026-12-18 · yesterday</sub>

> **🔐 New OAuth client, Skills, extensions API, and middleware**
> `mcp` 2.4.0 introduces a batteries-included OAuth client (`mcp.client.oauth`), provisional Agent Skills support, public extension points for custom protocol methods and middleware, and Python 3.15 support while dropping Python 3.10.
> ```console
> pip install --upgrade mcp==2.4.0
> ```
> - **Batteries-included client OAuth in `mcp.client.oauth`** ([#4136](https://github.com/modelcontextprotocol/python-sdk/pull/4136)). Pass `auth=` to `Client` using `BrowserAuth` (CLIs and desktop apps), `OAuthApp` (multi-user web apps), `ClientCredentialsAuth` (services), or `BearerAuth` (existing tokens), with built-in token storage (`FileOAuthStore` or custom `OAuthStore`), browser login, token refresh, and scope step-up. `OAuthClientProvider` in `mcp.client.auth` is now deprecated. On Windows and macOS, use `truststore>=0.10.5`. ([Docs](https://py.sdk.modelcontextprotocol.io/client/oauth/))
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Decode modern Streamable HTTP bodies with pydantic_core.from_json() (…](https://github.com/modelcontextprotocol/python-sdk/commit/cd8cbdc11b0e4cde4e893850a42bc91c776c012b) | Kludex |
| 2026-12-19 | [Truncate formatted log messages and disable keyword highlighting in R…](https://github.com/modelcontextprotocol/python-sdk/commit/dfbc83bdece482377d09d7b2f9befaa16d6f3a2f) | Kludex |
| 2026-12-18 | [docs: refresh translations for recent English changes (#4165)](https://github.com/modelcontextprotocol/python-sdk/commit/4e6c17e5f16069c97778cdffe673e6fe2fafcaf7) | maxisbey |
| 2026-12-18 | [Split the extensions guide into using and writing pages (#4164)](https://github.com/modelcontextprotocol/python-sdk/commit/25242493a12dac902243ba99b89833d05301445e) | maxisbey |
| 2026-12-18 | [Rebuild Skills on the Extensions API, serve skills from disk and veri…](https://github.com/modelcontextprotocol/python-sdk/commit/82c5688109db0ebabc841158eee8b256ba0e488c) | maxisbey |
| 2026-12-18 | [Add mcp.client.oauth, a client OAuth API for scripts, services and mu…](https://github.com/modelcontextprotocol/python-sdk/commit/c1e6ce93ff112f12235538a381373565b9da1b98) | maxisbey |
| 2026-12-18 | [Reject duplicate Host and Origin headers in TransportSecurityMiddlewa…](https://github.com/modelcontextprotocol/python-sdk/commit/d58aaff898d43a5627b1b56cd162060488374039) | Kludex |
| 2026-12-18 | [Require a numeric port for wildcard Host and Origin entries (#3867)](https://github.com/modelcontextprotocol/python-sdk/commit/91bd7fcf1fe2e678104014b5704188204ceb5245) | Kludex |
| 2026-12-18 | [Escape rejected Host and Origin header values in warning logs (#4161)](https://github.com/modelcontextprotocol/python-sdk/commit/7f95c1988ac41f2708232d788513f69b9d09f46a) | Kludex |
| 2026-12-18 | [Ignore progress notifications whose integer values overflow float (#4…](https://github.com/modelcontextprotocol/python-sdk/commit/45b9a7b51909b72d5a201a16c7011960de0ac340) | Kludex |

[See all commits ↗](https://github.com/modelcontextprotocol/python-sdk/commits)

## ⬇️ Get it

```bash
git clone https://github.com/modelcontextprotocol/python-sdk.git
```
