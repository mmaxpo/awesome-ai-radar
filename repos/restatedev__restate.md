# restatedev/restate

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/restatedev/restate)

> Restate is the platform for building resilient applications that tolerate all infrastructure faults w/o the need for a PhD.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Durable execution platform for resilient apps/workflows |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.8k |
| 🍴 **Forks** | 252 |
| 🐞 **Open issues + PRs** | [470](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 121.5 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · yesterday</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 13d ago</sub>

> **Restate v1.8.1-hotfix.3**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.1-hotfix.3
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.1-hotfix.3
> …

### [v1.8.1-hotfix.2](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.2)
<sub>2026-11-02 · 1mo ago</sub>

> **Restate v1.8.1-hotfix.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.1-hotfix.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.1-hotfix.2
> …

### [v1.7.14](https://github.com/restatedev/restate/releases/tag/v1.7.14)
<sub>2026-10-22 · 1mo ago</sub>

> **Restate v1.7.14**
> Restate v1.7.14 is a security release. Restate now rejects TLS certificates issued through compromised emSign intermediate CAs. The release also updates the bundled TLS library to fix several recently disclosed vulnerabilities, and refreshes the OS trust store shipped in the Docker image.
> **🔒 Reject Certificates from Compromised emSign Intermediates**
> The private keys of several emSign (eMudhra) intermediate certificate authorities are publicly known, so anyone can use them to issue certificates that impersonate any server.
> Restate now rejects any certificate chain that passes through these intermediates, including their cross-signed variants. This applies to all outgoing TLS connections, such as calls to service deployments, AWS Lambda, and object stores.
> **Upgrade guidance:** No action is required. A server presenting a certificate from one of these intermediates will now fail the TLS handshake. Replace such certificates with ones from a trusted CA.
> …

### [v1.8.1](https://github.com/restatedev/restate/releases/tag/v1.8.1)
<sub>2026-10-21 · 1mo ago</sub>

> **Restate v1.8.1**
> v1.8.1 is a drop-in upgrade from v1.8.0, and you can roll back to v1.8.0 unless you enable signal recording. If you are still on v1.7.x, follow the [v1.8.0 upgrade requirements](https://github.com/restatedev/restate/blob/main/release-notes/v1.8.0.md#upgrade--rollback-guidance).
> **✨ Highlights**
> **🌊 Smoother Hand-Over When Migrating to the Kafka Ingress Integration**
> When you delete a Kafka subscription, Restate now finishes ingesting the records it has already read before it stops. It then logs the last ingested offset of every topic partition. When you [migrate a topic to the Kafka ingress integration](https://docs.restate.dev/services/integrations/kafka#migrating-from-the-old-kafka-support), you can use these offsets to start the integration exactly where Restate stopped. That way no record is processed twice and none is skipped.
> **🗑️ Bulk Deployment Removal**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [[ci] Move the e2e main pin to the enabled preemption tests (#6159)](https://github.com/restatedev/restate/commit/8630d7a521dac2e09385e16b03820603b785f821) | MohamedBassem |
| 2026-12-03 | [[Invoker] Remember the eager suspensions that blocked queues need (#6…](https://github.com/restatedev/restate/commit/e57a86c92fbbd94713813d3d67dbd2b4ed61e6c7) | MohamedBassem |
| 2026-12-03 | [[QueryEngineV2] Read an ordered index when a condition names a stage …](https://github.com/restatedev/restate/commit/29502a905b1de227aa8da55ff211b4abfaa00203) | AhmedSoliman |
| 2026-12-03 | [[QueryEngineV2] Merge a partition's layouts in key order, and let a T…](https://github.com/restatedev/restate/commit/1a7038f99da80ac75606088c1dbfeae96db0aee0) | AhmedSoliman |
| 2026-12-03 | [[QueryEngineV2] Serve a plain ORDER BY on never-NULL key columns in k…](https://github.com/restatedev/restate/commit/3f94a8150cb526631d60cff07168f5a277fd0966) | AhmedSoliman |
| 2026-12-03 | [[QueryEngineV2] Push a stage's dynamic filters again once its plan is…](https://github.com/restatedev/restate/commit/b99dd35878260fca20502382aea2867220ab5c7a) | AhmedSoliman |
| 2026-12-03 | [[QueryEngineV2] Read all of a lane's partitions at once, keeping thei…](https://github.com/restatedev/restate/commit/bdb8dd0a257ba3caa696870f561d7c74901ba116) | AhmedSoliman |
| 2026-12-03 | [[Worker] Turn byte offsets on once a partition requires v1.8.2 anyway](https://github.com/restatedev/restate/commit/37929c7855d6dc9ad79e2a97f5f3495d0f4ab2ec) | AhmedSoliman |
| 2026-12-03 | [Auto-enable preflight termination retention at compatible version bar…](https://github.com/restatedev/restate/commit/b124bf1e21f55c8423fadfae20f7b71fec672f9e) | AhmedSoliman |
| 2026-12-03 | [Prefer post-quantum key exchange explicitly (#6150)](https://github.com/restatedev/restate/commit/46126df731afa93b73aeb52c972d995052704ac2) | pcholakov |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
