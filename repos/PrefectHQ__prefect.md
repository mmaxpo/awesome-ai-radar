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
| 🐞 **Open issues + PRs** | [885](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 80% · TypeScript 19% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.10.0](https://github.com/PrefectHQ/prefect/releases/tag/3.10.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 256.3 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.10.1.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.10.1.dev2) — 3.10.1.dev2: Nightly Development Release _(pre-release)_
<sub>2027-01-01 · today</sub>

> **What's Changed**
> **Uncategorized**
> * docs: Add release notes for `prefect-gcp==0.7.3` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24787
> * docs: Add release notes for `prefect-azure==0.5.3` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24789
> * fix(ui-v2): batch flows table requests and deduplicate recent runs by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24793
> * Fix ui-v2 deployments table cell remounts and repeated activity chart requests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24794
> …

### [3.10.1.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.10.1.dev1) — 3.10.1.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-31 · yesterday</sub>

> **What's Changed**
> **Uncategorized**
> * docs: Correct prefect-shell 0.4.1 release date by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24781
> * fix(cli): paginate `prefect block type ls` across all pages by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24745
> * Update prefect-shell integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24779
> * docs: update PREFECT_UI_STATIC_DIRECTORY docs after V1 UI removal by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24777
> …

### [3.10.0](https://github.com/PrefectHQ/prefect/releases/tag/3.10.0) — 3.10.0: A room without a Vue
<sub>2026-12-30 · yesterday</sub>

> The new Prefect UI is now the only Prefect UI. It has been the default since 3.8, and this release completes the move by removing the V1 UI. Your old bookmarks still work: they redirect to the same page in the new UI, and the main list pages keep your filters. If you set `PREFECT_SERVER_UI_V2_ENABLED=false` to stay on V1, that setting no longer has any effect.
> **New Features 🎉**
> * Sign published Prefect container image digests with Cosign v3 or later; verify newly published images with the documented `cosign verify` command by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24573](https://github.com/PrefectHQ/prefect/pull/24573)
> * Render a UI URL for `DeploymentResponse` values in automation templates by [@parabol123654](https://github.com/parabol123654) in [#24558](https://github.com/PrefectHQ/prefect/pull/24558)
> **Enhancements ➕➕**
> * Complete the move to the new UI by removing the V1 UI and redirecting old links by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24776](https://github.com/PrefectHQ/prefect/pull/24776)
> …

### [3.9.10.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev4) — 3.9.10.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-30 · 2d ago</sub>

> **What's Changed**
> **Enhancements ➕➕**
> * Warn when blocks receive unexpected fields by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/22772
> **Development & Tidiness 🧹**
> * Fix flaky `test_concurrency_context_releases_slots_async` and `wait_for_server` tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24692
> * Fix flaky `test_initial_connection_backoff_timing` by scoping `asyncio.sleep` patch by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24696
> …

### [3.9.10.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev3) — 3.9.10.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-29 · 3d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Fix default_factory handling for task and flow parameter defaults by @kingsley-123 in https://github.com/PrefectHQ/prefect/pull/23811
> **Uncategorized**
> * Render a UI URL for `DeploymentResponse` in automation templates by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24558
> * Match multi-word state names in `prefect task-run ls --state` by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24560
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [Fix ui-v2 deployments table cell remounts and repeated activity chart…](https://github.com/PrefectHQ/prefect/commit/5415af5af2a916faf8cec1514e42f95af41a7dd2) | devin-ai-integration[bot] |
| 2026-12-31 | [fix(ui-v2): batch flows table requests and deduplicate recent runs (#…](https://github.com/PrefectHQ/prefect/commit/96aa741b755ee08c4511c470500d5562728a1267) | devin-ai-integration[bot] |
| 2026-12-31 | [docs: Add release notes for `prefect-azure==0.5.3` (#24789)](https://github.com/PrefectHQ/prefect/commit/71085e463e790f70a8fec60b2aaad23aa19d63f4) | devin-ai-integration[bot] |
| 2026-12-31 | [docs: Add release notes for `prefect-gcp==0.7.3` (#24787)](https://github.com/PrefectHQ/prefect/commit/0acfd379553c9c3891211b1a821d092752bd6b64) | devin-ai-integration[bot] |
| 2026-12-31 | [docs: update PREFECT_UI_STATIC_DIRECTORY docs after V1 UI removal (#2…](https://github.com/PrefectHQ/prefect/commit/f79da9f8dd76a53a5b2a96132bb63789357e399b) | devin-ai-integration[bot] |
| 2026-12-31 | [Update prefect-shell integration pin (#24779)](https://github.com/PrefectHQ/prefect/commit/4fd52567a0258c4b5dc85ea8700ebe8d80fdc5b5) | prefect-ci-bot-public[bot] |
| 2026-12-31 | [fix(cli): paginate `prefect block type ls` across all pages (#24745)](https://github.com/PrefectHQ/prefect/commit/551a60b8498eea779fbb8ae50a2c5ca11576b6f0) | devin-ai-integration[bot] |
| 2026-12-31 | [docs: Correct prefect-shell 0.4.1 release date (#24781)](https://github.com/PrefectHQ/prefect/commit/5f4055e863dbbb40678b7245a2b007262f731319) | devin-ai-integration[bot] |
| 2026-12-30 | [Preserve testing API refs during docs generation (#24780)](https://github.com/PrefectHQ/prefect/commit/2ca39f28cb27796077ccbe27ff6e99322848674e) | devin-ai-integration[bot] |
| 2026-12-30 | [docs: Add release notes for Prefect 3.10.0 (#24737)](https://github.com/PrefectHQ/prefect/commit/8950dcc565809c2db9ab9c6c4b197be14635d1c5) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
