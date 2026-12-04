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
| 🐞 **Open issues + PRs** | [831](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 252.7 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev3) — 3.9.7.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-03 · today</sub>

> **What's Changed**
> **Uncategorized**
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24177
> * docs: Add release notes for `prefect-snowflake==0.29.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24179
> * docs: Add release notes for `prefect-redis==0.4.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24178
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7.dev2...3.9.7.dev3

### [3.9.7.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev2) — 3.9.7.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Keep deployment concurrency slot during a blocking pause by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23841
> * Skip lease renewal for inactive concurrency limits and stop logging non-strict renewal failures at ERROR by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23675
> **Development & Tidiness 🧹**
> * Fix order-dependent flakiness in run history tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24162
> …

### [3.9.7.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev1) — 3.9.7.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-01 · 2d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Parse JSON values in `prefect deploy --job-variable key=value` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24152
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6...3.9.7.dev1

### [3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) — 3.9.6 - No, please, `Retry-After` you
<sub>2026-11-30 · 3d ago</sub>

> **3.9.6 - No, please, `Retry-After` you**
> *Released on November 30, 2026*
> **Enhancements ➕➕**
> * Show Enum member names for Enum parameters by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24094](https://github.com/PrefectHQ/prefect/pull/24094)
> * Parse `Retry-After` in concurrency slot acquisition services by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24086](https://github.com/PrefectHQ/prefect/pull/24086)
> **Bug Fixes 🐞**
> …

### [3.9.6.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6.dev3) — 3.9.6.dev3: Nightly Development Release _(pre-release)_
<sub>2026-11-28 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add KubernetesApiKeyCredentials and BaseKubernetesCredentials to prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24123
> * docs: document KubernetesApiKeyCredentials block in prefect-kubernetes by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24124
> * Bump redis to 8.2.0 to fix docket worker spin/OOM after silent Redis connection loss by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24110
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6.dev2...3.9.6.dev3

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Bump dompurify from 3.4.17 to 3.5.1 in /ui-v2 (#24208)](https://github.com/PrefectHQ/prefect/commit/e4162d9cd9b7935ab4950b25577fa162b6f5880d) | dependabot[bot] |
| 2026-12-04 | [Bump cross-spawn from 7.0.6 to 7.1.2 in /ui-v2 (#24207)](https://github.com/PrefectHQ/prefect/commit/c5ccb8b1028e96a4a8da86c8292e50a00ade46e9) | dependabot[bot] |
| 2026-12-03 | [docs: correct the IP allowlist entry limit to 250 (#24204)](https://github.com/PrefectHQ/prefect/commit/f51c1d5253a7ee5b3ce75dd78f152c88b71e6803) | bunchesofdonald |
| 2026-12-03 | [docs: Add release notes for `prefect-gcp==0.7.1` (#24199)](https://github.com/PrefectHQ/prefect/commit/76ae90d9f9203af62aee14b74e1b17f60df578f5) | devin-ai-integration[bot] |
| 2026-12-03 | [docs: Add release notes for `prefect-aws==0.8.2` (#24198)](https://github.com/PrefectHQ/prefect/commit/aef04f9b194dd95486fc15712120499ed74c3b7a) | devin-ai-integration[bot] |
| 2026-12-03 | [Update prefect-redis integration pin (#24182)](https://github.com/PrefectHQ/prefect/commit/d5020dbde182e5eee2e2575213f6cf614ee6a995) | prefect-ci-bot-public[bot] |
| 2026-12-03 | [Update prefect-snowflake integration pin (#24181)](https://github.com/PrefectHQ/prefect/commit/119cf6bd1a29bfda6ced77023f2b5e0fd1138fb3) | prefect-ci-bot-public[bot] |
| 2026-12-03 | [docs: fix broken bot and external links (#24195)](https://github.com/PrefectHQ/prefect/commit/d7ccb157023e340afd682bd9c6c7f19496f8441b) | madureira-gabriel |
| 2026-12-03 | [Reconnect a shared events client only once after its connection drops…](https://github.com/PrefectHQ/prefect/commit/d1c0e0e1a6dd2863435b41e85b7a4cc266f83fc8) | chuqCTC |
| 2026-12-03 | [fix(prefect-aws, prefect-gcp): require boolean `delete_stale_files` (…](https://github.com/PrefectHQ/prefect/commit/376d2cda78efd58df743643720b458315ed38228) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
