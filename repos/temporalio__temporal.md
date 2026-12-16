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
| ⭐ **Stars** | 25.1k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 183.1 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 8d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 8d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · 8d ago</sub>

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
| 2026-12-16 | [fix(batch): store execution count, not the list, in the batch memo (#…](https://github.com/temporalio/temporal/commit/6ceffa187201bf8deb31bd19c4d3ab9ac6b40425) | ks-temporal |
| 2026-12-15 | [Pool remote frontend gRPC connections for forwarded calls (#13932)](https://github.com/temporalio/temporal/commit/d79f955886cd59b4dd5591698141fff3e60eaff6) | michaely520 |
| 2026-12-15 | [Bump go.temporal.io/testx to f00aae4ed](https://github.com/temporalio/temporal/commit/59405d8c22e477dca4f252e1052f707a1c2fd319) | temporal-data |
| 2026-12-15 | [Use s.Rcv and s.Snd in suite tests (#13869)](https://github.com/temporalio/temporal/commit/f00aae4ed92e5200bf8d7259e56230637cbc9772) | stephanos |
| 2026-12-15 | [parallelsuitelint: flag bare channel operations in suite tests (#13868)](https://github.com/temporalio/temporal/commit/b2f02768703145b810d497b5eb0c196567a5c003) | stephanos |
| 2026-12-15 | [Exit non-zero from validate-dynamic-config when it finds errors (#13406)](https://github.com/temporalio/temporal/commit/f4484c9c6819075b858a20e47c6cebb83239735a) | tsurdilo |
| 2026-12-15 | [Make the JWT key fetch timeout configurable, cancel it on Close, keep…](https://github.com/temporalio/temporal/commit/ad8a86fc0889b5a1fda455e44f1253bc7cf603f0) | shinseongsu |
| 2026-12-15 | [Update test shard salt (#13936)](https://github.com/temporalio/temporal/commit/e9b03a9b4817f721872136ce72eebe5c1b1116fe) | temporal-cicd[bot] |
| 2026-12-14 | [Add a system critical caller type (#13820)](https://github.com/temporalio/temporal/commit/8375b9140584cf8c3d4fe6381f446cab89f7c2ba) | mthormati |
| 2026-12-14 | [Preventing writes after graceful failover for non-buffered events (#1…](https://github.com/temporalio/temporal/commit/94484641ba4bd70b8b0e6d8b32852151d23cb284) | stuart-wells |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
