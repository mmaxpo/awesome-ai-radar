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
| 🐞 **Open issues + PRs** | [41](https://github.com/fastapi/fastapi/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `json` `openapi` `api` `framework` `async` `pydantic` `json-schema` `fastapi` `rest` `web` `sse` `streaming` `websockets` |
| 🕒 **Last activity** | 2026-12-25 (yesterday) |
| 📅 **Created** | 2018-12-08 |
| 📦 **Latest release** | [0.168.5](https://github.com/fastapi/fastapi/releases/tag/0.168.5) — 2026-12-25 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 60.9 MB |
| 🌐 **Website** | https://fastapi.tiangolo.com/ |

## 📦 Recent releases

### [0.168.5](https://github.com/fastapi/fastapi/releases/tag/0.168.5)
<sub>2026-12-25 · yesterday</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> This release includes significant **performance improvements** for applications with many routes. ⚡
> In our local benchmarks with 600 routes, FastAPI handled warm requests **2x to 9x faster** than version 0.168.4, depending on how the routers were organized.
> And in some cases, the first request after creating the app was up to **100x faster**. 🚀
> These benchmarks use minimal path operation functions. The improvement in your application will depend on how much time it spends routing requests compared to running your own code, accessing databases, etc.
> You don't need to change anything in your code to benefit from these improvements.
> …

### [0.168.4](https://github.com/fastapi/fastapi/releases/tag/0.168.4)
<sub>2026-12-21 · 5d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Fixes**
> * 🐛 Exclude route caches from `repr()` and equality for included routers. PR [#16990](https://github.com/fastapi/fastapi/pull/16990) by [@tiangolo](https://github.com/tiangolo).
> **Internal**
> * ✅ Fix telemetry tests with OpenTelemetry 1.46. PR [#16991](https://github.com/fastapi/fastapi/pull/16991) by [@tiangolo](https://github.com/tiangolo).
> * 🔨 Get rid of `pull_request_target` trigger in GH workflows. PR [#16895](https://github.com/fastapi/fastapi/pull/16895) by [@YuriiMotov](https://github.com/YuriiMotov).

### [0.168.3](https://github.com/fastapi/fastapi/releases/tag/0.168.3)
<sub>2026-12-17 · 9d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Fixes**
> * 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations. PR [#16974](https://github.com/fastapi/fastapi/pull/16974) by [@tiangolo](https://github.com/tiangolo).
> **Internal**
> * 🔧 Remove MicroAuth from FastAPI sponsors. PR [#16973](https://github.com/fastapi/fastapi/pull/16973) by [@tiangolo](https://github.com/tiangolo).

### [0.168.2](https://github.com/fastapi/fastapi/releases/tag/0.168.2)
<sub>2026-12-17 · 9d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Features**
> * ✨ Include FastAPI Cloud and Pydantic skills when available. PR [#16968](https://github.com/fastapi/fastapi/pull/16968) by [@tiangolo](https://github.com/tiangolo).
> **Docs**
> * 📝 Document how to upgrade an existing app with the FastAPI skill. PR [#16970](https://github.com/fastapi/fastapi/pull/16970) by [@tiangolo](https://github.com/tiangolo).
> * 📝 Update installation and app factory guidance in the FastAPI skill. PR [#16967](https://github.com/fastapi/fastapi/pull/16967) by [@tiangolo](https://github.com/tiangolo).
> …

### [0.168.1](https://github.com/fastapi/fastapi/releases/tag/0.168.1)
<sub>2026-12-14 · 12d ago</sub>

> > FastAPI includes an official skill that helps coding agents use new features and recommended patterns for your installed version. Install it with `uvx library-skills` in your project. See [Develop with AI](https://fastapi.tiangolo.com/ai-development/).
> **Docs**
> * 📝 Add an upgrade guide to the FastAPI skill. PR [#16915](https://github.com/fastapi/fastapi/pull/16915) by [@tiangolo](https://github.com/tiangolo).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [🔖 Release version 0.168.5 (#17022)](https://github.com/fastapi/fastapi/commit/a2041abbd9a840b67d3e0567852ac548303bbdde) | pr-submit[bot] |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/242dc302c21cd1ac2577008ef1c9bd7b301eae7d) | latest-changes[bot] |
| 2026-12-25 | [📝 Add `rel="sponsored"` to paid links in the docs (#17020)](https://github.com/fastapi/fastapi/commit/aed033b1367da970c60194cf6eb90367c76378fa) | tiangolo |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/f787b365ff1d86d3112d6acb124e46b2e1ba9997) | latest-changes[bot] |
| 2026-12-25 | [👷 Run routing benchmarks in CodSpeed memory mode (#17019)](https://github.com/fastapi/fastapi/commit/553533a31df9874ec7ac9b5e4c2a65df44d568cb) | tiangolo |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/45338c43afa54da0955e9522251b4e15c7a54bb8) | latest-changes[bot] |
| 2026-12-25 | [👷 Exclude allocation time from CodSpeed CPU Simulation (#17017)](https://github.com/fastapi/fastapi/commit/38c26fb20810e69b32be9fe70eb672b4a1a8cf31) | tiangolo |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/6231c7820da3d954171c3a9642239257a4787b31) | latest-changes[bot] |
| 2026-12-25 | [👷 Add routing benchmarks for 404s within matching prefixes (#17016)](https://github.com/fastapi/fastapi/commit/def051ef7a584b621b0c6eae29154e00ad739af7) | tiangolo |
| 2026-12-25 | [📝 Update release notes](https://github.com/fastapi/fastapi/commit/c30d4e4a2a8d7f984551016fb21e733d821ce88b) | latest-changes[bot] |

[See all commits ↗](https://github.com/fastapi/fastapi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fastapi/fastapi.git
```
