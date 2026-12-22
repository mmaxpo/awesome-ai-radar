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
| 🐞 **Open issues + PRs** | [202](https://github.com/modelcontextprotocol/python-sdk/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `mcp` `mcp-server` `mcp-client` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2024-09-24 |
| 📦 **Latest release** | [v1.30.1](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v1.30.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 22.7 MB |
| 🌐 **Website** | https://py.sdk.modelcontextprotocol.io/ |

## 📦 Recent releases

### [v1.30.1](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v1.30.1) — v1.30.1 - Validation, OAuth, logging, and error handling fixes
<sub>2026-12-21 · today</sub>

> **⚡ Maintenance fixes for validation, OAuth, logging, and error handling**
> `mcp` 1.30.1 is a maintenance release of the `1.x` line (`2.x` is the current stable line; `1.x` docs live at https://py.sdk.modelcontextprotocol.io/v1/). It speeds up Pydantic and OAuth scope validation, binds stored OAuth tokens to their issuing authorization server, avoids leaking unhandled server exception messages on the wire, and hardens FastMCP logging.
> ```console
> pip install --upgrade mcp==1.30.1
> ```
> - **Fail-fast collection validation and bounded elicitation lists** ([#4188](https://github.com/modelcontextprotocol/python-sdk/pull/4188)). Protocol models, OAuth metadata models, and generated FastMCP tool argument models now stop at the first invalid collection element instead of accumulating one Pydantic error per item, and `ElicitResult.content` caps multi-select string lists at 1,000 items at wire validation.
> …

### [v2.4.1](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1) — v2.4.1 - Bounded JSON decoding, elicitation lists, and Rich logging
<sub>2026-12-21 · today</sub>

> **⚡ Bounded JSON decoding, elicitation lists, and Rich logging**
> `mcp` 2.4.1 tightens request parsing and logging bounds on the `2.x` line and refreshes the getting-started documentation.
> ```console
> pip install --upgrade mcp==2.4.1
> ```
> - **Decode `2026-07-28` Streamable HTTP bodies with `pydantic_core.from_json()`** ([#4170](https://github.com/modelcontextprotocol/python-sdk/pull/4170)). Modern Streamable HTTP request decoding now matches the legacy transport by using `pydantic_core.from_json()` instead of `json.loads()`, rejecting overly nested JSON before Pydantic model validation runs while preserving `recover_request_id()` on `PARSE_ERROR`.
> …

### [v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) — v2.4.0 - New OAuth client, Skills, extensions API, and middleware
<sub>2026-12-18 · 3d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Bound ElicitResult.content multi-select list length at wire validatio…](https://github.com/modelcontextprotocol/python-sdk/commit/8472c8a24364fe3015cae5948de5f58904edd708) | Kludex |
| 2026-12-20 | [docs: explain how MCPServer relates to FastMCP (#4177)](https://github.com/modelcontextprotocol/python-sdk/commit/159edd355ced5c9be0ae6f3b8a51981e71af9a8e) | maxisbey |
| 2026-12-20 | [docs: rewrite the README and home page introductions (#4168)](https://github.com/modelcontextprotocol/python-sdk/commit/89ff8c4a74f92c051c4ba769f76ed64f7bf76efc) | maxisbey |
| 2026-12-20 | [docs: add a FastAPI example, the fastmcp import error and missing cla…](https://github.com/modelcontextprotocol/python-sdk/commit/73dee24e3e3fed5bb860c1c8e7eb2a0f06274c05) | maxisbey |
| 2026-12-19 | [Decode modern Streamable HTTP bodies with pydantic_core.from_json() (…](https://github.com/modelcontextprotocol/python-sdk/commit/cd8cbdc11b0e4cde4e893850a42bc91c776c012b) | Kludex |
| 2026-12-19 | [Truncate formatted log messages and disable keyword highlighting in R…](https://github.com/modelcontextprotocol/python-sdk/commit/dfbc83bdece482377d09d7b2f9befaa16d6f3a2f) | Kludex |
| 2026-12-18 | [docs: refresh translations for recent English changes (#4165)](https://github.com/modelcontextprotocol/python-sdk/commit/4e6c17e5f16069c97778cdffe673e6fe2fafcaf7) | maxisbey |
| 2026-12-18 | [Split the extensions guide into using and writing pages (#4164)](https://github.com/modelcontextprotocol/python-sdk/commit/25242493a12dac902243ba99b89833d05301445e) | maxisbey |
| 2026-12-18 | [Rebuild Skills on the Extensions API, serve skills from disk and veri…](https://github.com/modelcontextprotocol/python-sdk/commit/82c5688109db0ebabc841158eee8b256ba0e488c) | maxisbey |
| 2026-12-18 | [Add mcp.client.oauth, a client OAuth API for scripts, services and mu…](https://github.com/modelcontextprotocol/python-sdk/commit/c1e6ce93ff112f12235538a381373565b9da1b98) | maxisbey |

[See all commits ↗](https://github.com/modelcontextprotocol/python-sdk/commits)

## ⬇️ Get it

```bash
git clone https://github.com/modelcontextprotocol/python-sdk.git
```
