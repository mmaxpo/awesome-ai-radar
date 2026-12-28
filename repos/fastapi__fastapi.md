# fastapi/fastapi

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/fastapi/fastapi)

> FastAPI framework, high performance, easy to learn, fast to code, ready for production

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | Fast, typed Python web framework for APIs |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 105.8k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [39](https://github.com/fastapi/fastapi/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `json` `openapi` `api` `framework` `async` `pydantic` `json-schema` `fastapi` `rest` `web` `sse` `streaming` `websockets` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2018-12-08 |
| 📦 **Latest release** | [0.169.1](https://github.com/fastapi/fastapi/releases/tag/0.169.1) — 2026-12-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 59.6 MB |
| 🌐 **Website** | https://fastapi.tiangolo.com/ |

## 📦 Recent releases

### [0.169.1](https://github.com/fastapi/fastapi/releases/tag/0.169.1)
<sub>2026-12-27 · today</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Fixes**
> * 🐛 Validate individual request parameters using Pydantic's string mode. PR [#17043](https://github.com/fastapi/fastapi/pull/17043) by [@tiangolo](https://github.com/tiangolo).

### [0.169.0](https://github.com/fastapi/fastapi/releases/tag/0.169.0)
<sub>2026-12-27 · yesterday</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Features**
> * ✨ Add MCP support with `app.mcp()` and FastMCP. PR [#17036](https://github.com/fastapi/fastapi/pull/17036) by [@tiangolo](https://github.com/tiangolo).

### [0.168.5](https://github.com/fastapi/fastapi/releases/tag/0.168.5)
<sub>2026-12-25 · 2d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> This release includes significant **performance improvements** for applications with many routes. ⚡
> In our local benchmarks with 600 routes, FastAPI handled warm requests **2x to 9x faster** than version 0.168.4, depending on how the routers were organized.
> And in some cases, the first request after creating the app was up to **100x faster**. 🚀
> These benchmarks use minimal path operation functions. The improvement in your application will depend on how much time it spends routing requests compared to running your own code, accessing databases, etc.
> You don't need to change anything in your code to benefit from these improvements.
> …

### [0.168.4](https://github.com/fastapi/fastapi/releases/tag/0.168.4)
<sub>2026-12-21 · 6d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Fixes**
> * 🐛 Exclude route caches from `repr()` and equality for included routers. PR [#16990](https://github.com/fastapi/fastapi/pull/16990) by [@tiangolo](https://github.com/tiangolo).
> **Internal**
> * ✅ Fix telemetry tests with OpenTelemetry 1.46. PR [#16991](https://github.com/fastapi/fastapi/pull/16991) by [@tiangolo](https://github.com/tiangolo).
> * 🔨 Get rid of `pull_request_target` trigger in GH workflows. PR [#16895](https://github.com/fastapi/fastapi/pull/16895) by [@YuriiMotov](https://github.com/YuriiMotov).

### [0.168.3](https://github.com/fastapi/fastapi/releases/tag/0.168.3)
<sub>2026-12-17 · 10d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Fixes**
> * 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations. PR [#16974](https://github.com/fastapi/fastapi/pull/16974) by [@tiangolo](https://github.com/tiangolo).
> **Internal**
> * 🔧 Remove MicroAuth from FastAPI sponsors. PR [#16973](https://github.com/fastapi/fastapi/pull/16973) by [@tiangolo](https://github.com/tiangolo).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [🔖 Release version 0.169.1 (#17044)](https://github.com/fastapi/fastapi/commit/daed8bb9bb6b89cfff877aa7014fe82d6352add1) | pr-submit[bot] |
| 2026-12-27 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/8a9b36d23329f5996e2a6022bad7c2cebfae1ba8) | latest-changes[bot] |
| 2026-12-27 | [🐛 Validate individual request parameters using Pydantic's string mode…](https://github.com/fastapi/fastapi/commit/23a267adf70cb81d31e1002636b0b8ae149faea7) | tiangolo |
| 2026-12-27 | [🔖 Release version 0.169.0 (#17037)](https://github.com/fastapi/fastapi/commit/0ec2409769f0e71e6e25d930ef9bd58bce56dd5c) | pr-submit[bot] |
| 2026-12-27 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/2dfcfbb7f6dde3768ee7c1a541e03ab7d072ee0d) | latest-changes[bot] |
| 2026-12-27 | [✨ Add MCP support with `app.mcp()` and FastMCP (#17036)](https://github.com/fastapi/fastapi/commit/c17677c7fc1313d45349d60ac2bb9c6b269d0186) | tiangolo |
| 2026-12-25 | [🔖 Release version 0.168.5 (#17022)](https://github.com/fastapi/fastapi/commit/a2041abbd9a840b67d3e0567852ac548303bbdde) | pr-submit[bot] |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/242dc302c21cd1ac2577008ef1c9bd7b301eae7d) | latest-changes[bot] |
| 2026-12-25 | [📝 Add `rel="sponsored"` to paid links in the docs (#17020)](https://github.com/fastapi/fastapi/commit/aed033b1367da970c60194cf6eb90367c76378fa) | tiangolo |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/f787b365ff1d86d3112d6acb124e46b2e1ba9997) | latest-changes[bot] |

[See all commits ↗](https://github.com/fastapi/fastapi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fastapi/fastapi.git
```
