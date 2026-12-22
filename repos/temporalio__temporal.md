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
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.32.4](https://github.com/temporalio/temporal/releases/tag/v1.32.4) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 185.9 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.32.4](https://github.com/temporalio/temporal/releases/tag/v1.32.4)
<sub>2026-12-18 · 3d ago</sub>

> **What's Changed**
> * Use internode TLS for internal frontend HTTP (#13567) by @veeral-patel in https://github.com/temporalio/temporal/pull/13643
> * [v1.32.x] Make CreateSchedule cross-path retries recover from their own sentinels (#13293, #13702) by @davidporter-id-au in https://github.com/temporalio/temporal/pull/13735
> * Bump ServerVersion to 1.32.4 by @chanric in https://github.com/temporalio/temporal/pull/13796
> * [v1.32.x] Bump default admin-tools CLI to 1.10.2 by @chanric in https://github.com/temporalio/temporal/pull/13840
> * [v1.32.x] Update Go and x/net for security fixes by @chanric in https://github.com/temporalio/temporal/pull/14006
> …

### [v1.31.7](https://github.com/temporalio/temporal/releases/tag/v1.31.7)
<sub>2026-12-18 · 3d ago</sub>

> **What's Changed**
> * Use internode TLS for internal frontend HTTP (#13567) by @veeral-patel in https://github.com/temporalio/temporal/pull/13642
> * Enable standalone activities in Ruby feature tests on 1.31.x by @chanric in https://github.com/temporalio/temporal/pull/13808
> * Update Go to `1.26.12` and `golang.org/x/net` to `v0.64.0` for security fixes. [#14005](https://github.com/temporalio/temporal/pull/14005)
> **Potential Breaking Change**
> If you configure `httpPort` on the internal frontend, check your clients before upgrading. The port now follows the cluster's internode TLS settings. With internode TLS enabled, callers may need to switch to HTTPS and present a trusted client certificate if mutual TLS is required. If TLS is enabled only on the public frontend, callers to the internal port may need to switch from HTTPS to HTTP.
> …

### [v1.33.0](https://github.com/temporalio/temporal/releases/tag/v1.33.0)
<sub>2026-12-17 · 4d ago</sub>

> **Schema changes**
> > [!WARNING]
> > Before upgrading to Temporal Server v1.33.0, update your Visibility schema.
> - MySQL and PostgreSQL Visibility schema **v1.15**
> - Elasticsearch Visibility mapping **v15**
> These updates add the built-in `TemporalPriorityKey` and `TemporalFairnessKey` Search Attributes. See the [self-hosted upgrade guide](https://docs.temporal.io/self-hosted-guide/upgrade-server).
> …

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 14d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 14d ago</sub>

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
| 2026-12-21 | [Apply pending Worker Deployment signals before Continue-As-New (#13750)](https://github.com/temporalio/temporal/commit/bfe4c2477330620d88e02345543117d6bd0757bf) | gurdasnijor |
| 2026-12-21 | [let shared cluster logging in tests run concurrently (#14068)](https://github.com/temporalio/temporal/commit/8e93fea2dcac3b517f0bd1d3522f85d745e81b05) | stephanos |
| 2026-12-18 | [Remove all guards from carryTaskStatus in chasm applyUpdates (#14058)](https://github.com/temporalio/temporal/commit/498fe258b86612f1001b8aebc0567997ab634265) | awln-temporal |
| 2026-12-18 | [Fix CHASM placeholder task recovery and component lookup (#14007)](https://github.com/temporalio/temporal/commit/c9c5a290e02153f38bfab824a20acf2ddff4f5e7) | wenlong-gu |
| 2026-12-18 | [Bump Go SDK to v1.51.0 and Fix Tests (#14048)](https://github.com/temporalio/temporal/commit/30ea4af11076a73f269cb9f443808708f67d2c5d) | feiyang3cat |
| 2026-12-18 | [Preserve pending Updates when an in-flight limit is reached (#14049)](https://github.com/temporalio/temporal/commit/9eb4fbc7740b9c5df3ed8c2158034e9e1dd9e8fd) | prathyushpv |
| 2026-12-18 | [Align worker command metric labels (#14012)](https://github.com/temporalio/temporal/commit/1716fcc9d491c751c39867233d2b82237818418d) | rkannan82 |
| 2026-12-18 | [Upgrade all Alpine packages in Docker images (#13987)](https://github.com/temporalio/temporal/commit/24a8eecf0c541a870afcd113a9f0832ae3f83c74) | chanric |
| 2026-12-18 | [Catch a released api-go pin on main when a PR changes it (#13826)](https://github.com/temporalio/temporal/commit/e9dfffd609ade0c12c8131d059e665e3edd53447) | stpierre |
| 2026-12-18 | [Revert "Enable AI review agent with automatic reviews" (#14031)](https://github.com/temporalio/temporal/commit/345c168a3361390114c2de136413eeffeca37fec) | yiminc |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
