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
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.7.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev6) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 253.2 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev6) — 3.9.7.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-08 · today</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test_increment_active_slots_denied_slots_decay_over_time by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23926
> * Clear RouteErrorState retry reset timeout on unmount by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24253
> **Uncategorized**
> * Bump filelock from 4.2.4 to 4.3.0 by @dependabot[bot] in https://github.com/PrefectHQ/prefect/pull/24236
> …

### [3.9.7.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev5) — 3.9.7.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-05 · 3d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky control channel E2E tests when negotiation exceeds 1s under CI load by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24150
> **Uncategorized**
> * test(prefect-gcp): avoid log worker noise in warning assertions by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24200
> * docs: document delete_stale_files option for S3 and GCS push steps by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24166
> …

### [3.9.7.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev4) — 3.9.7.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-04 · 4d ago</sub>

> **What's Changed**
> **Documentation 📓**
> * docs: Add release notes for `prefect-aws==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24198
> * docs: Add release notes for `prefect-gcp==0.7.1` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24199
> **Uncategorized**
> * Mask the Docket Redis URL in settings output by @snikch in https://github.com/PrefectHQ/prefect/pull/24164
> …

### [3.9.7.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev3) — 3.9.7.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-03 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24177
> * docs: Add release notes for `prefect-snowflake==0.29.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24179
> * docs: Add release notes for `prefect-redis==0.4.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24178
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7.dev2...3.9.7.dev3

### [3.9.7.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev2) — 3.9.7.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-02 · 6d ago</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Keep deployment concurrency slot during a blocking pause by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23841
> * Skip lease renewal for inactive concurrency limits and stop logging non-strict renewal failures at ERROR by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23675
> **Development & Tidiness 🧹**
> * Fix order-dependent flakiness in run history tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24162
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(server): handle non-dict $ref values in _resolve_default_referenc…](https://github.com/PrefectHQ/prefect/commit/fafaef18bb22171312edbbf1b1d0252b14fad615) | Sudharsan-T |
| 2026-12-08 | [Fix flaky circular schema ref tests (#24270)](https://github.com/PrefectHQ/prefect/commit/2a08664d975edae30e3022597d3f75eb2814c1dc) | devin-ai-integration[bot] |
| 2026-12-08 | [fix(ui-v2): show an error when the runs page fails to load flow runs …](https://github.com/PrefectHQ/prefect/commit/4a4ae5f9e60defc487c6b64113619ab52ae3f1fc) | chuqCTC |
| 2026-12-08 | [Return 422 instead of 500 for wrongly-typed request values (#24233)](https://github.com/PrefectHQ/prefect/commit/336faffdc24b86367655aa92c81b4178913dacb5) | Ajitsharmas |
| 2026-12-08 | [Keep image digests in DockerImage references (#24262)](https://github.com/PrefectHQ/prefect/commit/802261dddec31bca48fa0b1b72c08e4216a89a22) | VISHNU0906 |
| 2026-12-08 | [fix(client): avoid sleeping after final failed retry (#24259)](https://github.com/PrefectHQ/prefect/commit/cec0ba7b0861508c81ce21e4c93f05e86c023569) | Sudharsan-T |
| 2026-12-08 | [ui-v2: advance relative Event Feed date ranges while polling (#24264)](https://github.com/PrefectHQ/prefect/commit/bf5788b4e6edccc35630ff2cff2195fe7b245eda) | devin-ai-integration[bot] |
| 2026-12-08 | [Clarify the account roles needed to transfer a workspace (#24257)](https://github.com/PrefectHQ/prefect/commit/aed3e1c496cb2f68aad1c94f20202aede9e83842) | masonmenges |
| 2026-12-08 | [Add collapsible tracebacks to ui-v2 run logs (#24265)](https://github.com/PrefectHQ/prefect/commit/3c431bc5c3de3b840cfe988e0931c1677ff28a31) | devin-ai-integration[bot] |
| 2026-12-07 | [fix(prefect-redis): keep recent stream entries and reconnect event cl…](https://github.com/PrefectHQ/prefect/commit/5c25b5d533436613bf7d63b41f7738aafa26c58a) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
