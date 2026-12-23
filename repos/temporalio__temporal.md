# temporalio/temporal

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/temporalio/temporal)

> Temporal service

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Durable workflow execution engine (Temporal server) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.2k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.32.4](https://github.com/temporalio/temporal/releases/tag/v1.32.4) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 186.5 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.32.4](https://github.com/temporalio/temporal/releases/tag/v1.32.4)
<sub>2026-12-18 · 4d ago</sub>

> **What's Changed**
> * Use internode TLS for internal frontend HTTP (#13567) by @veeral-patel in https://github.com/temporalio/temporal/pull/13643
> * [v1.32.x] Make CreateSchedule cross-path retries recover from their own sentinels (#13293, #13702) by @davidporter-id-au in https://github.com/temporalio/temporal/pull/13735
> * Bump ServerVersion to 1.32.4 by @chanric in https://github.com/temporalio/temporal/pull/13796
> * [v1.32.x] Bump default admin-tools CLI to 1.10.2 by @chanric in https://github.com/temporalio/temporal/pull/13840
> * [v1.32.x] Update Go and x/net for security fixes by @chanric in https://github.com/temporalio/temporal/pull/14006
> …

### [v1.31.7](https://github.com/temporalio/temporal/releases/tag/v1.31.7)
<sub>2026-12-18 · 4d ago</sub>

> **What's Changed**
> * Use internode TLS for internal frontend HTTP (#13567) by @veeral-patel in https://github.com/temporalio/temporal/pull/13642
> * Enable standalone activities in Ruby feature tests on 1.31.x by @chanric in https://github.com/temporalio/temporal/pull/13808
> * Update Go to `1.26.12` and `golang.org/x/net` to `v0.64.0` for security fixes. [#14005](https://github.com/temporalio/temporal/pull/14005)
> **Potential Breaking Change**
> If you configure `httpPort` on the internal frontend, check your clients before upgrading. The port now follows the cluster's internode TLS settings. With internode TLS enabled, callers may need to switch to HTTPS and present a trusted client certificate if mutual TLS is required. If TLS is enabled only on the public frontend, callers to the internal port may need to switch from HTTPS to HTTP.
> …

### [v1.33.0](https://github.com/temporalio/temporal/releases/tag/v1.33.0)
<sub>2026-12-17 · 5d ago</sub>

> **Schema changes**
> > [!WARNING]
> > Before upgrading to Temporal Server v1.33.0, update your Visibility schema.
> - MySQL and PostgreSQL Visibility schema **v1.15**
> - Elasticsearch Visibility mapping **v15**
> These updates add the built-in `TemporalPriorityKey` and `TemporalFairnessKey` Search Attributes. See the [self-hosted upgrade guide](https://docs.temporal.io/self-hosted-guide/upgrade-server).
> …

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 15d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 15d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Update test shard salt (#14103)](https://github.com/temporalio/temporal/commit/6f1263af4e13f70502187053004d4680d582e043) | temporal-cicd[bot] |
| 2026-12-23 | [Skip matching when no pollers are waiting (#14079)](https://github.com/temporalio/temporal/commit/10bd54ec43161baaa736c25b5101f021b6fd14e1) | rkannan82 |
| 2026-12-22 | [Bump go.temporal.io/testx to b56f78e9b](https://github.com/temporalio/temporal/commit/001b33ddbf712e44f202da62e36a0733a65b8eef) | temporal-data |
| 2026-12-22 | [Add failpointcontrol, the transport-free control of a failpoint regis…](https://github.com/temporalio/temporal/commit/b56f78e9bffeb450b66f47ff0edfbffa9fe052fe) | stephanos |
| 2026-12-22 | [Document testonlyfailpoint and failpointlint (#14042)](https://github.com/temporalio/temporal/commit/7589b5c20ac5222f01882f4b8c3c0020f75c7775) | stephanos |
| 2026-12-22 | [Add testonlyfailpoint.Call and rename the legacy Call to CallLegacy (…](https://github.com/temporalio/temporal/commit/20bbd9cb88a58145beaae2a985248f9169173446) | stephanos |
| 2026-12-22 | [Lint the guarded calls and the declarations of testonlyfailpoint (#14…](https://github.com/temporalio/temporal/commit/c5024f654fafda75ac88f7de618d2b22c263539f) | stephanos |
| 2026-12-22 | [Give testonlyfailpoint the API of the failpoint package (#14009)](https://github.com/temporalio/temporal/commit/45f20de5233d488cd2673b9bb7c53e7e60eb6e61) | stephanos |
| 2026-12-22 | [Add failpointtest.NewRegistry and clean up the registries of the fail…](https://github.com/temporalio/temporal/commit/5c0c138f698f993cca4eb5a6514336c53b61b57a) | stephanos |
| 2026-12-22 | [Require lowercase failpoint key names (#14034)](https://github.com/temporalio/temporal/commit/e227462aab84817f28692c37da0ccfc14487b812) | stephanos |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
