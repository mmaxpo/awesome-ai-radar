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
| 🍴 **Forks** | 247 |
| 🐞 **Open issues + PRs** | [477](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 119.8 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 8d ago</sub>

> **Restate v1.8.1-hotfix.3**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.1-hotfix.3
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.1-hotfix.3
> …

### [v1.8.1-hotfix.2](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.2)
<sub>2026-11-02 · 27d ago</sub>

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

### [v1.8.0](https://github.com/restatedev/restate/releases/tag/v1.8.0)
<sub>2026-10-14 · 1mo ago</sub>

> **Restate v1.8.0 🎉**
> **✨ Release Highlights**
> **🚦 VQueues On by Default**
> Virtual Queues, the new invocation scheduler powering Restate's [flow control features](https://docs.restate.dev/services/flow-control), are now on for every cluster, no opt-in required. Scopes, limit keys and scoped Virtual Object targets work out of the box.
> > ⚠️ **Read before upgrading**: all nodes must run **v1.7.3 or newer** first, and each partition runs a one-time migration during which it is unavailable. See [Upgrade & Rollback Guidance →](https://github.com/restatedev/restate/blob/main/release-notes/v1.8.0.md#upgrade--rollback-guidance)
> **🤖 A CLI Built for Scripts, CI and AI Agents**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [[PartitionStore] Drop finished indexes' tokens from the entries a bac…](https://github.com/restatedev/restate/commit/734e8c3281ea2b495d3239f4c44b08da444e814b) | AhmedSoliman |
| 2026-11-28 | [[PartitionStore] Stop deleting the legacy status gauges at every open](https://github.com/restatedev/restate/commit/df1212b2d5094a59cc651d8be33ce17d998e2b99) | AhmedSoliman |
| 2026-11-28 | [[QueryEngineV2] Read invocations from the entry indexes' keys alone w…](https://github.com/restatedev/restate/commit/2b121d10c20c67d3ed10d081d51c4dea248d8ebc) | AhmedSoliman |
| 2026-11-28 | [[QueryEngineV2] Read the transition index for a LIMIT without ORDER B…](https://github.com/restatedev/restate/commit/1b052357288818a207f9b1f4f1af5d677d4f1c61) | AhmedSoliman |
| 2026-11-28 | [[QueryEngineV2] Narrow the invocations' status index by completed](https://github.com/restatedev/restate/commit/25bbb66436ff29b04bc985930290173c1dc45e41) | AhmedSoliman |
| 2026-11-28 | [[QueryEngineV2] Choose index reads from the index declarations](https://github.com/restatedev/restate/commit/b63822a1019bb2ec86ab3036804445910fb0165b) | AhmedSoliman |
| 2026-11-28 | [[PartitionStore] Declare indexes and their views in one place](https://github.com/restatedev/restate/commit/2a4e78ba294135ce1d0643af60545a0da5942625) | AhmedSoliman |
| 2026-11-28 | [[QueryEngineV2] Pin how index reads are chosen and the bytes indexes …](https://github.com/restatedev/restate/commit/2fa6991ff8b56bfd9b972fc77efd695af2207123) | AhmedSoliman |
| 2026-11-27 | [Pre-empt suspendable handlers upon concurrency exhaustion (#5931)](https://github.com/restatedev/restate/commit/85c633357c22800d7e689e7506c19fdfb4c01a66) | StephanEwen |
| 2026-11-27 | [[Docs] Describe how to retire partition processor logic](https://github.com/restatedev/restate/commit/5fb156a12983b0e7e02308ff6d59e5c5c5c1e866) | tillrohrmann |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
