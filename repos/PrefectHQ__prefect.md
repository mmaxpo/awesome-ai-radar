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
| 🐞 **Open issues + PRs** | [819](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 252.3 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev2) — 3.9.7.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-02 · today</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Keep deployment concurrency slot during a blocking pause by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23841
> * Skip lease renewal for inactive concurrency limits and stop logging non-strict renewal failures at ERROR by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23675
> **Development & Tidiness 🧹**
> * Fix order-dependent flakiness in run history tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24162
> …

### [3.9.7.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev1) — 3.9.7.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-01 · yesterday</sub>

> **What's Changed**
> **Uncategorized**
> * Parse JSON values in `prefect deploy --job-variable key=value` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24152
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6...3.9.7.dev1

### [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 3.9.6 - No, please, `Retry-After` you
<sub>2026-11-30 · 2d ago</sub>

> **3.9.6 - No, please, `Retry-After` you**
> *Released on November 30, 2026*
> **Enhancements ➕➕**
> * Show Enum member names for Enum parameters by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24094](https://github.com/PrefectHQ/prefect/pull/24094)
> * Parse `Retry-After` in concurrency slot acquisition services by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24086](https://github.com/PrefectHQ/prefect/pull/24086)
> **Bug Fixes 🐞**
> …

### [3.9.6.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev3) — 3.9.6.dev3: Nightly Development Release _(pre-release)_
<sub>2026-11-28 · 4d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add KubernetesApiKeyCredentials and BaseKubernetesCredentials to prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24123
> * docs: document KubernetesApiKeyCredentials block in prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24124
> * Bump redis to 8.2.0 to fix docket worker spin/OOM after silent Redis connection loss by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24110
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6.dev2...3.9.6.dev3

### [3.9.6.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev2) — 3.9.6.dev2: Nightly Development Release _(pre-release)_
<sub>2026-11-26 · 6d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Require environment approval for Docker image releases by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24096
> **Uncategorized**
> * docs: clarify run and trigger for shell operations by @Himanshuagrawal4 in https://github.com/PrefectHQ/prefect/pull/24098
> * Parse `Retry-After` in concurrency slot acquisition services by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24086
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [docs: Add release notes for `prefect-redis==0.4.0` (#24178)](https://github.com/PrefectHQ/prefect/commit/4c6a2852a597853e12d2ad473b9fda9e0ab244b1) | devin-ai-integration[bot] |
| 2026-12-02 | [docs: Add release notes for `prefect-snowflake==0.29.0` (#24179)](https://github.com/PrefectHQ/prefect/commit/16fac472b9f839e1014babafd46566d7a61ea143) | devin-ai-integration[bot] |
| 2026-12-02 | [Add opt-in Rich tracebacks to `PrefectConsoleHandler` (#24177)](https://github.com/PrefectHQ/prefect/commit/c94e8fd6c0cab8f92d0baac3d23793e66543bfa9) | devin-ai-integration[bot] |
| 2026-12-02 | [Upgrade ty to 1.0.0 in the lockfile (#24168)](https://github.com/PrefectHQ/prefect/commit/b12f0a0e080af7f869d07e6e3605dff426785ca3) | zzstoatzz |
| 2026-12-02 | [Bump cross-spawn from 7.0.6 to 7.1.2 in /ui (#24170)](https://github.com/PrefectHQ/prefect/commit/b00f79485d92c783acae8f56b8cd6020b856df50) | dependabot[bot] |
| 2026-12-01 | [Add opt-in `delete_stale_files` to `push_to_s3` and `push_to_gcs` (#2…](https://github.com/PrefectHQ/prefect/commit/87b1210c62047aa630a41a582d0afbb0648b0ba0) | devin-ai-integration[bot] |
| 2026-12-01 | [Let clients list deployments and flows without deep offsets (#24161)](https://github.com/PrefectHQ/prefect/commit/4cc0c67a37b67a0768144cc9cc2cf1fd842eb0c7) | bunchesofdonald |
| 2026-12-01 | [Fix order-dependent flakiness in run history tests (#24162)](https://github.com/PrefectHQ/prefect/commit/711362a306c7af7869884c14ce780d558d6e608c) | devin-ai-integration[bot] |
| 2026-12-01 | [Skip lease renewal for inactive concurrency limits and stop logging n…](https://github.com/PrefectHQ/prefect/commit/6f9a073374631a7d80c9cbc5b652550660ea8a21) | devin-ai-integration[bot] |
| 2026-12-01 | [Send a close frame when an events or logs subscription filter is invalid](https://github.com/PrefectHQ/prefect/commit/323c010533ffb27f807cb8934f251f96d39c3819) | bunchesofdonald |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
