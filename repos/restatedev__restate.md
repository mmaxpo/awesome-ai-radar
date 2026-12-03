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
| 💾 **Size** | 121.9 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · today</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 12d ago</sub>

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
| 2026-12-02 | [[QueryEngineV2] Read an index for a LIMIT without checking its span o…](https://github.com/restatedev/restate/commit/161e3c87ad367a321ac35345fdb92a6e61183a71) | AhmedSoliman |
| 2026-12-02 | [[QueryEngineV2] Seek and check LIKE prefixes in invocation index reads](https://github.com/restatedev/restate/commit/42aca28dfb464f6ee3d7efb5bc4c0dd691452b85) | AhmedSoliman |
| 2026-12-02 | [[QueryEngineV2] Plan uncorrelated scalar subqueries as joins](https://github.com/restatedev/restate/commit/467764684f4afb46ea9642585544f2bc9b28f67b) | AhmedSoliman |
| 2026-12-02 | [[storage-query] Name the walk running each migration job](https://github.com/restatedev/restate/commit/2aedb358adc4097828fda83345f7f502aaab0ff8) | AhmedSoliman |
| 2026-12-02 | [[restatectl] Show the progress of the partition stores' migrations (p…](https://github.com/restatedev/restate/commit/f66137f7791fc9513c70360d5d59a782ef2f2077) | AhmedSoliman |
| 2026-12-02 | [[QueryEngineV2] Fetch an index read's rows in key order, and configur…](https://github.com/restatedev/restate/commit/7401b7d38a399d51fab260290ef1dc690fdd09fb) | AhmedSoliman |
| 2026-12-02 | [Prepare v1.8.2-preview.1 release](https://github.com/restatedev/restate/commit/c48758d777a886eadfc688161652059faa2129f5) | tillrohrmann |
| 2026-12-02 | [[UI] Updating Restate UI to v1.1.11 published at https://github.com/r…](https://github.com/restatedev/restate/commit/d5efcb9a8e2dc20e1972f493c37f6e11d2acb396) | restatedev-web-ui[bot] |
| 2026-12-02 | [[Worker] Enable self-proposer congestion control by default (#6142)](https://github.com/restatedev/restate/commit/874386c862dbe7efdc0f5b5af27f9d87b02833a8) | MohamedBassem |
| 2026-12-02 | [Bump pin-project-lite to 0.2.19 (0.2.17 was yanked) (#6143)](https://github.com/restatedev/restate/commit/e41860e573681e244380a0cb73b9df9ff1ea7b42) | claude[bot] |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
