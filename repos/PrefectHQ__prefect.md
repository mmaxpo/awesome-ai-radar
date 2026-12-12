# PrefectHQ/prefect

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/PrefectHQ/prefect)

> Prefect is a workflow orchestration framework for building resilient data pipelines in Python.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Python workflow orchestration with scheduling and retries |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 24.3k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [821](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.8) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 254.8 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.9.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev1) — 3.9.9.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-12 · today</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * fix(docker): add "504 Gateway Timeout" to transient build error patterns by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24370
> **Uncategorized**
> * Update axios and tinyexec in ui/ and ui-v2/ npm lockfiles by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24334
> * Deprecate `return_state` on `Task.submit` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24328
> …

### [3.9.8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.8) — 3.9.8 - Just JSON
<sub>2026-12-10 · yesterday</sub>

> **Integrations & Dependencies 🤝**
> * Remove `orjson` from `prefect` and `prefect-client`; upgrade notes: use the standard `json` serializer backend for new writes instead of `jsonlib="orjson"` (existing hook-free `orjson` results remain readable), add `orjson` explicitly if your code imports it, and note that `prefect[redis]` requires `prefect-redis>=0.5.0` — by [@desertaxle](https://github.com/desertaxle) in [#24318](https://github.com/PrefectHQ/prefect/pull/24318)
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7...3.9.8

### [3.9.7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7) — 3.9.7 - Now with improved digestion
<sub>2026-12-10 · 2d ago</sub>

> **3.9.7 - Now with improved digestion**
> *Released on December 10, 2026*
> **Enhancements ➕➕**
> * Parse JSON values in `prefect deploy --job-variable key=value`; valid JSON values are now decoded, so pass quotes within quotes (e.g. `key=\"value\"`) for literal strings — by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24152](https://github.com/PrefectHQ/prefect/pull/24152)
> * Mask the Docket Redis URL in settings output; `server.docket.url` is now a `SecretStr`, so Python callers reading `settings.server.docket.url` should call `.get_secret_value()` and CLI users can pass `--show-secrets` to `prefect config view` — by [@snikch](https://github.com/snikch) in [#24164](https://github.com/PrefectHQ/prefect/pull/24164)
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24177](https://github.com/PrefectHQ/prefect/pull/24177)
> …

### [3.9.7.dev8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev8) — 3.9.7.dev8: Nightly Development Release _(pre-release)_
<sub>2026-12-10 · 2d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Preserve deployment `paused` state when redeploying without `paused` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24192
> **Development & Tidiness 🧹**
> * Fix flaky `test_running_before_scheduled_start_time_is_delayed` timing assertion by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24297
> **Uncategorized**
> …

### [3.9.7.dev7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev7) — 3.9.7.dev7: Nightly Development Release _(pre-release)_
<sub>2026-12-09 · 3d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky circular schema ref tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24270
> **Uncategorized**
> * ui-v2: advance relative Event Feed date ranges while polling by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24264
> * fix(client): avoid sleeping after final failed retry by @Sudharsan-T in https://github.com/PrefectHQ/prefect/pull/24259
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [docs: Add release notes for `prefect-kubernetes==0.8.4` (#24349)](https://github.com/PrefectHQ/prefect/commit/d205e38bcb0603b0e3e78f6da060bacfd5d2aace) | devin-ai-integration[bot] |
| 2026-12-11 | [docs: Add release notes for `prefect-docker==0.8.1` (#24347)](https://github.com/PrefectHQ/prefect/commit/63c39021d73d02f2e0443fd204a326c9596c3403) | devin-ai-integration[bot] |
| 2026-12-11 | [docs: Add release notes for `prefect-bitbucket==0.4.0` (#24380)](https://github.com/PrefectHQ/prefect/commit/f8554c7c791ab330163466322e4f23fcf363c5b2) | devin-ai-integration[bot] |
| 2026-12-11 | [docs: Add release notes for `prefect-shell==0.4.0` (#24348)](https://github.com/PrefectHQ/prefect/commit/aa6fd21b9a36fb900a00a0478124b0a3965dad4e) | devin-ai-integration[bot] |
| 2026-12-11 | [ci: consolidate aws, azure, and gcp integration Docker workflows (#24…](https://github.com/PrefectHQ/prefect/commit/02a1fd9d51c0ef4311da42a02c6d44655e28f1d8) | devin-ai-integration[bot] |
| 2026-12-11 | [Tighten path validation, replace lease assert, and use OpenAPI client…](https://github.com/PrefectHQ/prefect/commit/04bcc7dd159ba53ab171398949f56b0c52a22ede) | devin-ai-integration[bot] |
| 2026-12-11 | [Use pathlib for Azure blob downloads and dbt compiled SQL reads (#24377)](https://github.com/PrefectHQ/prefect/commit/c0b6d423b07a3ae2edb0a95af26e3e43a7d3bf57) | devin-ai-integration[bot] |
| 2026-12-11 | [Raise prefect-bitbucket minimum Python to 3.11.5 (#24378)](https://github.com/PrefectHQ/prefect/commit/a15e8d4537075f90b8fdfcc8dca093a62e66e0a1) | devin-ai-integration[bot] |
| 2026-12-11 | [ci: reduce redundant GitHub Actions workflow runs (#24374)](https://github.com/PrefectHQ/prefect/commit/4c87b7df3299c16f55404e4f146c5867903ce5d2) | devin-ai-integration[bot] |
| 2026-12-11 | [ci: remove four unused GitHub Actions workflows (#24372)](https://github.com/PrefectHQ/prefect/commit/7835882c06a1cc8409a12712ed148cb329c231fd) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
