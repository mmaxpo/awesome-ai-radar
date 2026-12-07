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
| 🍴 **Forks** | 255 |
| 🐞 **Open issues + PRs** | [478](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.0 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 4d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 16d ago</sub>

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
| 2026-12-07 | [[storage-query] Skip journal entries on their headers before building…](https://github.com/restatedev/restate/commit/b699aef6d2705a5b7f90716358182706669ae1a4) | AhmedSoliman |
| 2026-12-07 | [config: remove obsolete deprecated options](https://github.com/restatedev/restate/commit/ff6895bf52647d942801f053d9d2c398386035f2) | lsytj0413 |
| 2026-12-07 | [[UI] Updating Restate UI to v1.1.14 published at https://github.com/r…](https://github.com/restatedev/restate/commit/fe56638265740bb1c79758d026815d96d4d483c2) | restatedev-web-ui[bot] |
| 2026-12-07 | [[PartitionStore] Budget journal entries by their stored size (#6196)](https://github.com/restatedev/restate/commit/574f96c22488e6a30f784d48263666dce960734d) | MohamedBassem |
| 2026-12-07 | [[PartitionStore] Keep background compactions out of job record tests](https://github.com/restatedev/restate/commit/0ec0205d073508b1380359e77d603b70adcbc4f4) | AhmedSoliman |
| 2026-12-07 | [[worker] Read the journal once when purging with pending timers (#6194)](https://github.com/restatedev/restate/commit/88bffcf5c6cec413ab600407dcc02b0716ead27d) | MohamedBassem |
| 2026-12-07 | [[Dependencies] Use upstream datafusion-functions-json 0.56](https://github.com/restatedev/restate/commit/fab0786a48402167ef696cd1cf0af22df4a6b9e6) | AhmedSoliman |
| 2026-12-07 | [[storage-query] Read a journal entry found by its blob by its partiti…](https://github.com/restatedev/restate/commit/d4f6d8f3458ff89658b0c550bb58e4308f0f9f59) | AhmedSoliman |
| 2026-12-07 | [[storage-query] Find idempotent invocations by the IDs their keys derive](https://github.com/restatedev/restate/commit/1faf5b4552f953291243da9727104769f6f74f97) | AhmedSoliman |
| 2026-12-07 | [[storage-query] Show blob-stored journal content in query engine V2](https://github.com/restatedev/restate/commit/d017742a228f2b270430144c55b878da32470470) | AhmedSoliman |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
