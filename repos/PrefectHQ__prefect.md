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
| 🐞 **Open issues + PRs** | [808](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 253.5 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7) — 3.9.7 - Now with improved digestion
<sub>2026-12-10 · today</sub>

> **3.9.7 - Now with improved digestion**
> *Released on December 10, 2026*
> **Enhancements ➕➕**
> * Parse JSON values in `prefect deploy --job-variable key=value`; valid JSON values are now decoded, so pass quotes within quotes (e.g. `key=\"value\"`) for literal strings — by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24152](https://github.com/PrefectHQ/prefect/pull/24152)
> * Mask the Docket Redis URL in settings output; `server.docket.url` is now a `SecretStr`, so Python callers reading `settings.server.docket.url` should call `.get_secret_value()` and CLI users can pass `--show-secrets` to `prefect config view` — by [@snikch](https://github.com/snikch) in [#24164](https://github.com/PrefectHQ/prefect/pull/24164)
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24177](https://github.com/PrefectHQ/prefect/pull/24177)
> …

### [3.9.7.dev8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev8) — 3.9.7.dev8: Nightly Development Release _(pre-release)_
<sub>2026-12-10 · today</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Preserve deployment `paused` state when redeploying without `paused` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24192
> **Development & Tidiness 🧹**
> * Fix flaky `test_running_before_scheduled_start_time_is_delayed` timing assertion by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24297
> **Uncategorized**
> …

### [3.9.7.dev7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev7) — 3.9.7.dev7: Nightly Development Release _(pre-release)_
<sub>2026-12-09 · yesterday</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky circular schema ref tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24270
> **Uncategorized**
> * ui-v2: advance relative Event Feed date ranges while polling by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24264
> * fix(client): avoid sleeping after final failed retry by @Sudharsan-T in https://github.com/PrefectHQ/prefect/pull/24259
> …

### [3.9.7.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev6) — 3.9.7.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-08 · 2d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test_increment_active_slots_denied_slots_decay_over_time by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23926
> * Clear RouteErrorState retry reset timeout on unmount by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24253
> **Uncategorized**
> * Bump filelock from 4.2.4 to 4.3.0 by @dependabot[bot] in https://github.com/PrefectHQ/prefect/pull/24236
> …

### [3.9.7.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev5) — 3.9.7.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-05 · 5d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky control channel E2E tests when negotiation exceeds 1s under CI load by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24150
> **Uncategorized**
> * test(prefect-gcp): avoid log worker noise in warning assertions by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24200
> * docs: document delete_stale_files option for S3 and GCS push steps by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24166
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Replace orjson in Prefect and prefect-client (#24318)](https://github.com/PrefectHQ/prefect/commit/99d1502c8cf25d9d420dfc0557e8813f5604bda4) | desertaxle |
| 2026-12-10 | [Update prefect-redis integration pin (#24327)](https://github.com/PrefectHQ/prefect/commit/fd37ce9b34c4c65fb688da996e4100a7e7f54f11) | prefect-ci-bot-public[bot] |
| 2026-12-10 | [Update prefect-gitlab integration pin (#24326)](https://github.com/PrefectHQ/prefect/commit/81bd2d520f9e25a27599d3cf76a5ab78b3067199) | prefect-ci-bot-public[bot] |
| 2026-12-10 | [docs: Add release notes for `prefect-redis==0.5.0` (#24322)](https://github.com/PrefectHQ/prefect/commit/90392b1fc57bcb31b038ee1ae8165f67e7af15ce) | devin-ai-integration[bot] |
| 2026-12-10 | [docs: Add release notes for `prefect-gitlab==0.4.0` (#24323)](https://github.com/PrefectHQ/prefect/commit/cd3db62ff2326fd9ed56463c01ed4ec9b7d5d0cc) | devin-ai-integration[bot] |
| 2026-12-10 | [Remove orjson from prefect-redis messaging (#24319)](https://github.com/PrefectHQ/prefect/commit/0faf81cba874b900f742dd21fabf460f97fe3373) | desertaxle |
| 2026-12-10 | [docs: Add release notes for 3.9.7 (#24314)](https://github.com/PrefectHQ/prefect/commit/65e4da14389816b65e39d61cf96ae15f745b8d4a) | devin-ai-integration[bot] |
| 2026-12-10 | [Fix PATCH /deployments/{id} returning 500 for non-existent work pool …](https://github.com/PrefectHQ/prefect/commit/c4ffd96f150090481acda3207ed5bd8c31f567af) | nv08-8 |
| 2026-12-09 | [Render infinite values in table artifacts in the UI (#24129)](https://github.com/PrefectHQ/prefect/commit/09b723949458f28d1100cab117ed8bbb6cb0089d) | anishmehta24 |
| 2026-12-09 | [Read `shell_run_command` stderr while the command runs so large stder…](https://github.com/PrefectHQ/prefect/commit/8a96c77cae6587da5ee8462501e749fc750cc04c) | dayan02dev |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
