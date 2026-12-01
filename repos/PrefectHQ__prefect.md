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
| 🐞 **Open issues + PRs** | [813](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 252.1 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev1) — 3.9.7.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-01 · today</sub>

> **What's Changed**
> **Uncategorized**
> * Parse JSON values in `prefect deploy --job-variable key=value` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24152
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6...3.9.7.dev1

### [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 3.9.6 - No, please, `Retry-After` you
<sub>2026-11-30 · yesterday</sub>

> **3.9.6 - No, please, `Retry-After` you**
> *Released on November 30, 2026*
> **Enhancements ➕➕**
> * Show Enum member names for Enum parameters by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24094](https://github.com/PrefectHQ/prefect/pull/24094)
> * Parse `Retry-After` in concurrency slot acquisition services by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24086](https://github.com/PrefectHQ/prefect/pull/24086)
> **Bug Fixes 🐞**
> …

### [3.9.6.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev3) — 3.9.6.dev3: Nightly Development Release _(pre-release)_
<sub>2026-11-28 · 3d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add KubernetesApiKeyCredentials and BaseKubernetesCredentials to prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24123
> * docs: document KubernetesApiKeyCredentials block in prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24124
> * Bump redis to 8.2.0 to fix docket worker spin/OOM after silent Redis connection loss by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24110
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6.dev2...3.9.6.dev3

### [3.9.6.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev2) — 3.9.6.dev2: Nightly Development Release _(pre-release)_
<sub>2026-11-26 · 5d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Require environment approval for Docker image releases by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24096
> **Uncategorized**
> * docs: clarify run and trigger for shell operations by @Himanshuagrawal4 in https://github.com/PrefectHQ/prefect/pull/24098
> * Parse `Retry-After` in concurrency slot acquisition services by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24086
> …

### [3.9.6.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev1) — 3.9.6.dev1: Nightly Development Release _(pre-release)_
<sub>2026-11-25 · 6d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Document the 422 response bodies the API sends in the OpenAPI schema by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23880
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.5...3.9.6.dev1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Add opt-in `delete_stale_files` to `push_to_s3` and `push_to_gcs` (#2…](https://github.com/PrefectHQ/prefect/commit/87b1210c62047aa630a41a582d0afbb0648b0ba0) | devin-ai-integration[bot] |
| 2026-12-01 | [Let clients list deployments and flows without deep offsets (#24161)](https://github.com/PrefectHQ/prefect/commit/4cc0c67a37b67a0768144cc9cc2cf1fd842eb0c7) | bunchesofdonald |
| 2026-12-01 | [Fix order-dependent flakiness in run history tests (#24162)](https://github.com/PrefectHQ/prefect/commit/711362a306c7af7869884c14ce780d558d6e608c) | devin-ai-integration[bot] |
| 2026-12-01 | [Skip lease renewal for inactive concurrency limits and stop logging n…](https://github.com/PrefectHQ/prefect/commit/6f9a073374631a7d80c9cbc5b652550660ea8a21) | devin-ai-integration[bot] |
| 2026-12-01 | [Send a close frame when an events or logs subscription filter is invalid](https://github.com/PrefectHQ/prefect/commit/323c010533ffb27f807cb8934f251f96d39c3819) | bunchesofdonald |
| 2026-12-01 | [Keep deployment concurrency slot during a blocking pause (#23841)](https://github.com/PrefectHQ/prefect/commit/12ddb3fedebb001ab11252f3f3a339e1fb8803b3) | devin-ai-integration[bot] |
| 2026-11-30 | [Parse JSON values in `prefect deploy --job-variable key=value` (#24152)](https://github.com/PrefectHQ/prefect/commit/8efb12f69b0cd25cb5e06d150daf435e9861d7c1) | devin-ai-integration[bot] |
| 2026-11-30 | [docs: Add release notes for 3.9.6 (#24151)](https://github.com/PrefectHQ/prefect/commit/42008fd5334c32780f760ac6fb83d0dd5d9f7272) | devin-ai-integration[bot] |
| 2026-11-30 | [Update prefect-dbt integration pin (#24147)](https://github.com/PrefectHQ/prefect/commit/471c38470a1a1a45683dff25c17e2929774908b3) | prefect-ci-bot-public[bot] |
| 2026-11-30 | [Update prefect-kubernetes integration pin (#24148)](https://github.com/PrefectHQ/prefect/commit/96f161f266d52f0fc9cab215fd9b4d3977f3ebc5) | prefect-ci-bot-public[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
