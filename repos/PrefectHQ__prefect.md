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
| 🐞 **Open issues + PRs** | [837](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.7.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev5) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 252.0 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev5) — 3.9.7.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-05 · yesterday</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky control channel E2E tests when negotiation exceeds 1s under CI load by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24150
> **Uncategorized**
> * test(prefect-gcp): avoid log worker noise in warning assertions by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24200
> * docs: document delete_stale_files option for S3 and GCS push steps by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24166
> …

### [3.9.7.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev4) — 3.9.7.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-04 · 2d ago</sub>

> **What's Changed**
> **Documentation 📓**
> * docs: Add release notes for `prefect-aws==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24198
> * docs: Add release notes for `prefect-gcp==0.7.1` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24199
> **Uncategorized**
> * Mask the Docket Redis URL in settings output by @snikch in https://github.com/PrefectHQ/prefect/pull/24164
> …

### [3.9.7.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev3) — 3.9.7.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-03 · 3d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24177
> * docs: Add release notes for `prefect-snowflake==0.29.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24179
> * docs: Add release notes for `prefect-redis==0.4.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24178
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7.dev2...3.9.7.dev3

### [3.9.7.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev2) — 3.9.7.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-02 · 4d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Keep deployment concurrency slot during a blocking pause by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23841
> * Skip lease renewal for inactive concurrency limits and stop logging non-strict renewal failures at ERROR by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23675
> **Development & Tidiness 🧹**
> * Fix order-dependent flakiness in run history tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24162
> …

### [3.9.7.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev1) — 3.9.7.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-01 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Parse JSON values in `prefect deploy --job-variable key=value` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24152
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.6...3.9.7.dev1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [docs(prefect-aws): document S3-compatible endpoints for S3Bucket (#24…](https://github.com/PrefectHQ/prefect/commit/42dc77457ad1f12b6bb55524c696ab8eda27be82) | goanpeca |
| 2026-12-04 | [Send plain text and HTML bodies as alternatives in email_send_message…](https://github.com/PrefectHQ/prefect/commit/f86c58941c854420621a2523cf06e48dda754529) | anishmehta24 |
| 2026-12-04 | [Fix flaky control channel E2E tests when negotiation exceeds 1s under…](https://github.com/PrefectHQ/prefect/commit/3a9de5dd57f8ed6408257eba22ae48de5a2186fd) | devin-ai-integration[bot] |
| 2026-12-04 | [docs: honor server limits in deployment pagination (#24185)](https://github.com/PrefectHQ/prefect/commit/dafb758d95f47b21c398df28bbf12656d5f246f4) | aahanaahir22 |
| 2026-12-04 | [Clarify password requirements for basic authentication (#24158)](https://github.com/PrefectHQ/prefect/commit/de5c3afe81c87a08adcbb2e6db633d81f435767b) | ColinMaudry |
| 2026-12-04 | [docs: document delete_stale_files option for S3 and GCS push steps (#…](https://github.com/PrefectHQ/prefect/commit/7680f0247ecab6b6119de64176fdf6850f7edd4c) | devin-ai-integration[bot] |
| 2026-12-04 | [test(prefect-gcp): avoid log worker noise in warning assertions (#24200)](https://github.com/PrefectHQ/prefect/commit/d4f7b4f7e7c52e4dde0344168243a467234f114a) | devin-ai-integration[bot] |
| 2026-12-04 | [Bump dompurify from 3.4.17 to 3.5.1 in /ui-v2 (#24208)](https://github.com/PrefectHQ/prefect/commit/e4162d9cd9b7935ab4950b25577fa162b6f5880d) | dependabot[bot] |
| 2026-12-04 | [Bump cross-spawn from 7.0.6 to 7.1.2 in /ui-v2 (#24207)](https://github.com/PrefectHQ/prefect/commit/c5ccb8b1028e96a4a8da86c8292e50a00ade46e9) | dependabot[bot] |
| 2026-12-03 | [docs: correct the IP allowlist entry limit to 250 (#24204)](https://github.com/PrefectHQ/prefect/commit/f51c1d5253a7ee5b3ce75dd78f152c88b71e6803) | bunchesofdonald |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
