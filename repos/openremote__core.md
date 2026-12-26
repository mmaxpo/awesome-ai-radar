# openremote/core

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openremote/core)

> 100% open-source IoT Platform - Integrate your devices, add intelligence, build custom apps

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Open-source IoT platform |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 2.2k |
| 🍴 **Forks** | 550 |
| 🐞 **Open issues + PRs** | [511](https://github.com/openremote/core/issues) |
| 💻 **Languages** | Java 47% · TypeScript 25% · Groovy 20% · Shell 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `iot-platform` `iot` `energy` `building` `mqtt` `smartcity` `dashboard` `asset-management` `mqtt-broker` `dataplatform` `rules-engine` `fleet-management` `energy-monitor` `energy-management` `fleet-telematics` `device-management` `edge-computing` `iot-application` `modbus` `ota-update` |
| 🕒 **Last activity** | 2026-12-24 (yesterday) |
| 📅 **Created** | 2016-02-03 |
| 📦 **Latest release** | [1.36.0](https://github.com/openremote/core/releases/tag/1.36.0) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 306.1 MB |
| 🌐 **Website** | https://openremote.io |

## 📦 Recent releases

### [1.36.0](https://github.com/openremote/core/releases/tag/1.36.0)
<sub>2026-12-14 · 11d ago</sub>

> > [!NOTE]
> > We have also published a new `openremote/keycloak` release, version 26.8.2.1.
> > It contains a fix that keeps master admin access tokens compact no matter how many realms you add.
> > The Manager still works with older Keycloak images too, but deploy it to activate the fix; the Manager picks it up on its next start.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **New gateway registrations use V2 asset IDs** ([#3547](https://github.com/openremote/core/pull/3547)).
> …

### [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1)
<sub>2026-12-01 · 24d ago</sub>

> **What's Changed**
> **🔒 Security updates**
> * [CVE pending](https://github.com/openremote/core/security/advisories/GHSA-976w-636w-jp76) on Stored XSS via dashboard screen preset `displayName` rendered with `unsafeHTML` allows a tenant user to hijack admin/superuser sessions and create Groovy rulesets
> **🛠 Breaking Changes**
> * Bugfix for dashboards in the database being altered on every GET request by @MartinaeyNL in https://github.com/openremote/core/pull/3614
> * Compress datapoint chunks after 1 day and make the chunk interval configurable by @richturner in https://github.com/openremote/core/pull/3620
> …

### [1.35.0](https://github.com/openremote/core/releases/tag/1.35.0)
<sub>2026-11-24 · 1mo ago</sub>

> > [!IMPORTANT]
> > We have addressed the CVE-2026-114938 Java4Shell vulnerability in this latest Docker image, with an OpenJDK upgrade in #3592.
> > Unless manually resolved, it's recommended to upgrade OpenRemote to this version, to prevent misuse of an exploit.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **`sendAttributeEvent` now fails fast when event processing is unavailable** ([#3593](https://github.com/openremote/core/pull/3593)).
>   `AssetProcessingService.sendAttributeEvent(...)` throws `AttributeEventProcessorUnavailableException` (an `IllegalStateException`) on the calling thread if Camel or the attribute-processing route is unavailable; previously the event was silently dropped. Move startup attribute writes from `ContainerService.start()` to `startProducers()`, and handle the exception at submission in tasks that must keep running across a route outage.
> …

### [1.34.1](https://github.com/openremote/core/releases/tag/1.34.1)
<sub>2026-11-17 · 1mo ago</sub>

> **What's Changed**
> **🐞 Bug fixes**
> * Fix blank page when a startup request fails by @Ekhorn in https://github.com/openremote/core/pull/3549
> * Fix event subscriptions stopping after a reconnect by @Ekhorn in https://github.com/openremote/core/pull/3548
> **Other changes**
> * Bump the vaadin group with 24 updates by @dependabot[bot] in https://github.com/openremote/core/pull/3555
> …

### [1.34.0](https://github.com/openremote/core/releases/tag/1.34.0)
<sub>2026-11-06 · 1mo ago</sub>

> > [!NOTE]
> > We have also recently published a new `openremote/keycloak` release, version `26.7.5.0`, that introduces a new UI design!
> > It now automatically applies your custom realm styling and images, alongside many stability improvements.
> > You can view the releases [here](https://github.com/openremote/keycloak/releases).
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **MQTT X.509 auto-provisioning now requires proof of the private key** ([ef497cc](https://github.com/openremote/core/commit/ef497cc)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Bump aws-actions/configure-aws-credentials from 6.3.2 to 6.3.3 (#3737)](https://github.com/openremote/core/commit/111b8927f1444a8e901e7d3de68e338929bc9859) | dependabot[bot] |
| 2026-12-18 | [Fix route table ID references in monitoring peering templates (#3731)](https://github.com/openremote/core/commit/e37f778e6aa2b2cabe9ee13b8304970f0eddf91f) | ebariaux |
| 2026-12-18 | [Add tests around keycloak token content before doing modifications (#…](https://github.com/openremote/core/commit/a44f26e972f2aafc3a39083fa4eae47c2f0c76d1) | ebariaux |
| 2026-12-18 | [Restore dependency bumps reverted in #3545 (#3733)](https://github.com/openremote/core/commit/4283fc487805685a3ec0388e0087b7efaa04a6db) | Ekhorn |
| 2026-12-18 | [Bump github/codeql-action/upload-sarif from 4.39.6 to 4.39.7 (#3732)](https://github.com/openremote/core/commit/569b81b681468bfc996051914e954d3a4baff14e) | dependabot[bot] |
| 2026-12-17 | [Detect changes to JSON entity columns in one place (#3677)](https://github.com/openremote/core/commit/86b4ce53f375816643204b6912ca0d6bd5f32826) | Ekhorn |
| 2026-12-17 | [Align Gradle lifecycle tasks and use Yarn-managed UI tooling (#3545)](https://github.com/openremote/core/commit/f589ff3b679ff8b5442210de729741bd3418b086) | wborn |
| 2026-12-17 | [Improve memory calculations (#3715)](https://github.com/openremote/core/commit/aca2f8eb5b809b3a19f5c4d722973e9d27063632) | denniskuijs |
| 2026-12-17 | [Add disposable monitoring network preview validation (#3701)](https://github.com/openremote/core/commit/04646aad8fb84bf1e5c0a2a187b682ba5b897c1d) | ebariaux |
| 2026-12-17 | [Add Apply to the monitoring VPC peering workflow (#3708)](https://github.com/openremote/core/commit/31b0331f98be59c917a001a6c3c48561ab2517e7) | ebariaux |

[See all commits ↗](https://github.com/openremote/core/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openremote/core.git
```
