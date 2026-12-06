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
| 🐞 **Open issues + PRs** | [481](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 122.6 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 3d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 15d ago</sub>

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
| 2026-12-04 | [[PartitionStore] Stop reporting the v2 delete-journal perf metrics tw…](https://github.com/restatedev/restate/commit/2741e36bbfaf51dccc223990214843ede59d672f) | MohamedBassem |
| 2026-12-04 | [[UI] Updating Restate UI to v1.1.13 published at https://github.com/r…](https://github.com/restatedev/restate/commit/112e372bc0516ea8bb6ac83854fa5a0f486ed1b3) | restatedev-web-ui[bot] |
| 2026-12-04 | [[storage-query] List the partition stores' blobs in sys_blob](https://github.com/restatedev/restate/commit/70ad1ee7456e75c6d4aaea5d853f5e8ce5413f58) | AhmedSoliman |
| 2026-12-04 | [[storage-query] Name the blob holding a journal entry's content](https://github.com/restatedev/restate/commit/3722f0ebd1eecffc48b6f3c8b7744f4bf20dd6d5) | AhmedSoliman |
| 2026-12-04 | [[Memory] Grow a local pool by the deficit within its upper bound (#6172)](https://github.com/restatedev/restate/commit/dbfc3e36cee5d3c03be5d3f6417f513c47b358d8) | pcholakov |
| 2026-12-04 | [[PartitionStore] Store the blob ref count little-endian](https://github.com/restatedev/restate/commit/ce3c48b69604e120fcb9c287c37502dc0563b9e1) | AhmedSoliman |
| 2026-12-04 | [[Blob] Compact, sortable 27-byte BlobId with canonical journal identi…](https://github.com/restatedev/restate/commit/1f0276b8ea28c496ab61ad61e6dd9bc2de636fe7) | AhmedSoliman |
| 2026-12-04 | [[Types] Add an order-preserving fixed-width base62 codec](https://github.com/restatedev/restate/commit/368dfecabf8a758ce2373e5ba0a2384b63f3b464) | AhmedSoliman |
| 2026-12-04 | [[Blob] Write journal entry blobs only on partitions fully migrated to…](https://github.com/restatedev/restate/commit/5858fd9536c29a40a0cefea5754cefdfff389219) | AhmedSoliman |
| 2026-12-04 | [[UI] Updating Restate UI to v1.1.12 published at https://github.com/r…](https://github.com/restatedev/restate/commit/9c42f8310c48ea71e6c45ea63815079f092cb29c) | restatedev-web-ui[bot] |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
