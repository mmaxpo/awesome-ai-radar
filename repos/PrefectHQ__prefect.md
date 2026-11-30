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
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.5) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 251.3 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.6.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev3) — 3.9.6.dev3: Nightly Development Release _(pre-release)_
<sub>2026-11-28 · 2d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add KubernetesApiKeyCredentials and BaseKubernetesCredentials to prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24123
> * docs: document KubernetesApiKeyCredentials block in prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24124
> * Bump redis to 8.2.0 to fix docket worker spin/OOM after silent Redis connection loss by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24110
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6.dev2...3.9.6.dev3

### [3.9.6.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev2) — 3.9.6.dev2: Nightly Development Release _(pre-release)_
<sub>2026-11-26 · 4d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Require environment approval for Docker image releases by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24096
> **Uncategorized**
> * docs: clarify run and trigger for shell operations by @Himanshuagrawal4 in https://github.com/PrefectHQ/prefect/pull/24098
> * Parse `Retry-After` in concurrency slot acquisition services by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24086
> …

### [3.9.6.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev1) — 3.9.6.dev1: Nightly Development Release _(pre-release)_
<sub>2026-11-25 · 5d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Document the 422 response bodies the API sends in the OpenAPI schema by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23880
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.5...3.9.6.dev1

### [3.9.5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.5) — 3.9.5 - Let sleeping schedules lie
<sub>2026-11-24 · 5d ago</sub>

> **Enhancements ➕➕**
> * Speed up event trigger matching by indexing exact related-resource names by [@chuqCTC](https://github.com/chuqCTC) in [#23323](https://github.com/PrefectHQ/prefect/pull/23323)
> * Edit all parameters as JSON when copying a run to a new run by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#23861](https://github.com/PrefectHQ/prefect/pull/23861)
> * Add `prefect.runtime.get_logger()` for logging inside and outside Prefect runs by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24019](https://github.com/PrefectHQ/prefect/pull/24019)
> * Support non-root users in the official Docker image by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24027](https://github.com/PrefectHQ/prefect/pull/24027)
> * Edit `RRULE` schedules in the V2 schedule dialog by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24012](https://github.com/PrefectHQ/prefect/pull/24012)
> …

### [3.9.5.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.5.dev4) — 3.9.5.dev4: Nightly Development Release _(pre-release)_
<sub>2026-11-24 · 6d ago</sub>

> **What's Changed**
> **Enhancements ➕➕**
> * Document virtual network configuration for ACI flow containers by @himanshuchawla0807-gif in https://github.com/PrefectHQ/prefect/pull/23620
> * Read V2 state colors from body so color modes apply by @zzstoatzz in https://github.com/PrefectHQ/prefect/pull/23804
> **Bug Fixes 🐞**
> * Keep the client transition id on states substituted by rejecting rules by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23977
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [docs: Add release notes for `prefect-dbt==0.8.1` (#24142)](https://github.com/PrefectHQ/prefect/commit/766cbb5f237f25a3175d897c03390b599806acac) | devin-ai-integration[bot] |
| 2026-11-30 | [Fix `SnowflakeCredentials.get_client` for loaded blocks with snowflak…](https://github.com/PrefectHQ/prefect/commit/4fc8a5ed374e5816efe769e29321368fe5bd992b) | devin-ai-integration[bot] |
| 2026-11-30 | [Keep polling ephemeral server health when the connection is dropped d…](https://github.com/PrefectHQ/prefect/commit/f6e844a7778d3573d806383e7fbd8ec2c9db5df0) | devin-ai-integration[bot] |
| 2026-11-30 | [chore(deps): Update docker images (#24135)](https://github.com/PrefectHQ/prefect/commit/324ad1914787bc220fe6f5dafe2505053317e3dc) | prefect-renovate[bot] |
| 2026-11-30 | [chore(deps): Update npm dependencies (#24137)](https://github.com/PrefectHQ/prefect/commit/7cde120d596641a71f838b101781da7163a2b478) | prefect-renovate[bot] |
| 2026-11-30 | [chore(deps): Update python dependencies (#24138)](https://github.com/PrefectHQ/prefect/commit/4d8870b36b5dc3e2c98eab59bde386671fba75bb) | prefect-renovate[bot] |
| 2026-11-30 | [docs: Add release notes for `prefect-gcp==0.7.0` (#24141)](https://github.com/PrefectHQ/prefect/commit/7f037baf54e8b8a20f9425fc23c24e5612d95029) | devin-ai-integration[bot] |
| 2026-11-30 | [chore(deps): Update github actions (#24136)](https://github.com/PrefectHQ/prefect/commit/953281251dcc94a1851b99ee28bb89f3b1c91841) | prefect-renovate[bot] |
| 2026-11-30 | [chore(deps): Update dependency @testing-library/jest-dom to v8 (#24139)](https://github.com/PrefectHQ/prefect/commit/d7013b27987cefe51ae79ca770640263a834a485) | prefect-renovate[bot] |
| 2026-11-30 | [chore(deps): Update dependency ruff to v0.17.6 (#24134)](https://github.com/PrefectHQ/prefect/commit/306cecdffe1e67b4b608e1627c07347b07c1aea6) | prefect-renovate[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
