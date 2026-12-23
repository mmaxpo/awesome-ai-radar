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
| ⭐ **Stars** | 24.4k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [848](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 80% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 255.0 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.10.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev1) — 3.9.10.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-23 · today</sub>

> **What's Changed**
> **Uncategorized**
> * Sign all published Prefect container images by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24573
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.9...3.9.10.dev1

### [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 3.9.9 - Put the rest on my Tab
<sub>2026-12-22 · today</sub>

> **New Features 🎉**
> * Add a command to install shell completion for the Prefect CLI by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24463](https://github.com/PrefectHQ/prefect/pull/24463)
> **Enhancements ➕➕**
> * Explain the scheduled-run lookahead in the Upcoming tab by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24457](https://github.com/PrefectHQ/prefect/pull/24457)
> * Warn when deployment pull steps run for more than one minute without canceling them; narrow the storage path when pulls are slow by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24456](https://github.com/PrefectHQ/prefect/pull/24456)
> * Show all logs from `prefect task-run logs` by default; use `--num-logs` to limit output by [@parabol123654](https://github.com/parabol123654) in [#24406](https://github.com/PrefectHQ/prefect/pull/24406)
> …

### [3.9.9.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev6) — 3.9.9.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-22 · yesterday</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test-projects copytree race by ignoring __pycache__ by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24529
> * Fix `hosted_api_server` startup hang and `open_process` cleanup on exception by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24493
> * Fix flaky cache expiration tests in `tests/test_task_engine.py` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24531
> **Uncategorized**
> …

### [3.9.9.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev5) — 3.9.9.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-19 · 4d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Update prefect-aws integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24476
> * Reuse computed defaults and decorator context during flow loading by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24492
> * Keep local directory copies consistent with selected paths by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24496
> * Check profile and manifest file types in prefect-dbt by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24495
> …

### [3.9.9.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev4) — 3.9.9.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-18 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * docs: Add release notes for `prefect-aws==0.8.3` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24420
> * Update prefect-dbt integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24474
> * Update prefect-azure integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24475
> * Update seroval to 1.9.4 in ui-v2 by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24478
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Sign all published Prefect container images (#24573)](https://github.com/PrefectHQ/prefect/commit/ce92d65ccc3f6abea0b0893897134230913ddc20) | devin-ai-integration[bot] |
| 2026-12-22 | [Retry transient prefect-aws lookup failures in image builds (#24554)](https://github.com/PrefectHQ/prefect/commit/fcb26ef4c0e029b7f374c0099aa056c663e56e50) | devin-ai-integration[bot] |
| 2026-12-22 | [docs: Add release notes for 3.9.9 (#24564)](https://github.com/PrefectHQ/prefect/commit/3cb64736d2e0473b216ea7be56ea3b6910980f69) | devin-ai-integration[bot] |
| 2026-12-22 | [Scan published Docker images for vulnerabilities daily (#24464)](https://github.com/PrefectHQ/prefect/commit/de66e7b0b0e931fafe0984151ed32453519147b6) | devin-ai-integration[bot] |
| 2026-12-22 | [Recover flow run observers after transient API and websocket outages …](https://github.com/PrefectHQ/prefect/commit/8a7a0aac0fadd96521f93374c1eaa03db3303f1f) | devin-ai-integration[bot] |
| 2026-12-22 | [fix: preserve parameter order when *args precedes keyword-only parame…](https://github.com/PrefectHQ/prefect/commit/f2f1c4984db80643e8e4e22cb4be3d3d20beb030) | kingsley-123 |
| 2026-12-22 | [Send basic auth header on subscriber WebSocket upgrades (#24188)](https://github.com/PrefectHQ/prefect/commit/3e29e1248590d8317eec3449bbc6c219efc08609) | devin-ai-integration[bot] |
| 2026-12-22 | [docs: correct database migration paths in contributor guide (#24302)](https://github.com/PrefectHQ/prefect/commit/d24d2306bca3523a20a9b4adc677c3657280c844) | ft4k696bk6-prog |
| 2026-12-22 | [docs: make ad-hoc deployment CLI examples runnable (#24304)](https://github.com/PrefectHQ/prefect/commit/ca2416371fa3e92ee46c5074e22251fabd8ef032) | aahanaahir22 |
| 2026-12-22 | [Ignore empty items in comma-separated set settings (#24537)](https://github.com/PrefectHQ/prefect/commit/131133069c36c950506059d37a895ae6486aa489) | AHKSammich |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
