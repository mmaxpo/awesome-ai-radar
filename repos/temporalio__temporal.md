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
| ⭐ **Stars** | 25.0k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 179.6 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · today</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · today</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · today</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.31.x by @tekkaya in https://github.com/temporalio/temporal/pull/13079
> * [v1.31.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13126
> * Backport #13144 to release/v1.31.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13146
> * Fix security vulnerabilities for 1.31 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13528
> * Bump ServerVersion to 1.31.6 by @timl3136 in https://github.com/temporalio/temporal/pull/13533
> …

### [v1.32.2](https://github.com/temporalio/temporal/releases/tag/v1.32.2)
<sub>2026-11-02 · 1mo ago</sub>

> **What's Changed**
> * Fix security vulnerabilities for 1.32 minor release by @yycptt in https://github.com/temporalio/temporal/pull/12831
> * [release/v1.32.x] Bump auto-scaled-workers to v0.2.1-1.32.0.158.0 by @gcristea-temporal in https://github.com/temporalio/temporal/pull/12849
> * Fix sticky queue stats zeroed out by @rkannan82 in https://github.com/temporalio/temporal/pull/11527
> * Fix a race condition that can leave a poll to not get cancelled during shutdown by @rkannan82 in https://github.com/temporalio/temporal/pull/11841
> * Fix priority backlog acknowledgement after expired tasks by @cbsandeep10 in https://github.com/temporalio/temporal/pull/12595
> …

### [v1.31.5](https://github.com/temporalio/temporal/releases/tag/v1.31.5)
<sub>2026-11-02 · 1mo ago</sub>

> **What's Changed**
> * Fix security vulnerabilities for 1.31 minor release by @yycptt in https://github.com/temporalio/temporal/pull/12829
> * [release/v1.31.x] Bump auto-scaled-workers to v0.0.1-1.31.2 by @gcristea-temporal in https://github.com/temporalio/temporal/pull/12850
> **Potential Breaking Change**
> - `ValidateWorkerDeploymentVersionComputeConfig` now requires Write access to the namespace. The API has persistent side-effects inconsistent with read-only access, so this requirement is aligned with the API bahavior. Please refer to https://github.com/temporalio/temporal/pull/12843 for details.
> **Full Changelog**: https://github.com/temporalio/temporal/compare/v1.31.4...v1.31.5

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Fix tdbg membership list-db ignoring --heartbeated-within (#12757)](https://github.com/temporalio/temporal/commit/b20f1a9e9ce8f3ec5a6e3689783b162b5f12e3b8) | hmdsefi |
| 2026-12-08 | [WHN impl 3: unify and store clock of WT (key change) to help send WHN…](https://github.com/temporalio/temporal/commit/181fa15ccb3bffce6d5a9bb5bc7f3fb1098c9f99) | feiyang3cat |
| 2026-12-07 | [Stop a hung JWKS endpoint from blocking server startup (#12635)](https://github.com/temporalio/temporal/commit/fb7a4a1f6902508eeba943283e902e988c0de454) | geraldw-ai |
| 2026-12-07 | [Bump go.temporal.io/testx to 45e748ba9](https://github.com/temporalio/temporal/commit/5e2f9b63c732c2698aeb5105c8acbcff2774b052) | temporal-data |
| 2026-12-07 | [rename the WaitGroup await helpers to Join (#13576)](https://github.com/temporalio/temporal/commit/45e748ba9e2fb668238875c365336d1874ad4dc6) | stephanos |
| 2026-12-06 | [Update test shard salt (#13583)](https://github.com/temporalio/temporal/commit/c973d3f23eacddea94d872aad63335fc4008d59c) | temporal-cicd[bot] |
| 2026-12-05 | [Enable time skipping for CHASM Nexus retry backoff (#13251)](https://github.com/temporalio/temporal/commit/d9be6bb79636fe8bf7d42ad7b396776679732a79) | tekkaya |
| 2026-12-05 | [Use internode TLS for internal frontend HTTP (#13567)](https://github.com/temporalio/temporal/commit/20a637ed2e0974926d54e8b04b29fbfa615fe443) | veeral-patel |
| 2026-12-04 | [Fail oversized NexusHandler callback requests instead of retrying (#1…](https://github.com/temporalio/temporal/commit/c28f411ad693e00e03c5bc83904103faed10c285) | chrsmith |
| 2026-12-04 | [Bound the activity schedule-to-close test wait (#13508)](https://github.com/temporalio/temporal/commit/e9f21f22ebf45e2d30efb017c649c2c1513bbce9) | stephanos |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
