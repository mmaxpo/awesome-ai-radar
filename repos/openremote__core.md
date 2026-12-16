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
| 🍴 **Forks** | 546 |
| 🐞 **Open issues + PRs** | [504](https://github.com/openremote/core/issues) |
| 💻 **Languages** | Java 48% · TypeScript 25% · Groovy 20% · Shell 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `iot-platform` `iot` `energy` `building` `mqtt` `smartcity` `dashboard` `asset-management` `mqtt-broker` `dataplatform` `rules-engine` `fleet-management` `energy-monitor` `energy-management` `fleet-telematics` `device-management` `edge-computing` `iot-application` `modbus` `ota-update` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2016-02-03 |
| 📦 **Latest release** | [1.36.0](https://github.com/openremote/core/releases/tag/1.36.0) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.3 MB |
| 🌐 **Website** | https://openremote.io |

## 📦 Recent releases

### [1.36.0](https://github.com/openremote/core/releases/tag/1.36.0)
<sub>2026-12-14 · yesterday</sub>

> > [!NOTE]
> > We have also published a new `openremote/keycloak` release, version 26.8.2.1.
> > It contains a fix that keeps master admin access tokens compact no matter how many realms you add.
> > The Manager still works with older Keycloak images too, but deploy it to activate the fix; the Manager picks it up on its next start.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **New gateway registrations use V2 asset IDs** ([#3547](https://github.com/openremote/core/pull/3547)).
> …

### [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1)
<sub>2026-12-01 · 14d ago</sub>

> **What's Changed**
> **🔒 Security updates**
> * [CVE pending](https://github.com/openremote/core/security/advisories/GHSA-976w-636w-jp76) on Stored XSS via dashboard screen preset `displayName` rendered with `unsafeHTML` allows a tenant user to hijack admin/superuser sessions and create Groovy rulesets
> **🛠 Breaking Changes**
> * Bugfix for dashboards in the database being altered on every GET request by @MartinaeyNL in https://github.com/openremote/core/pull/3614
> * Compress datapoint chunks after 1 day and make the chunk interval configurable by @richturner in https://github.com/openremote/core/pull/3620
> …

### [1.35.0](https://github.com/openremote/core/releases/tag/1.35.0)
<sub>2026-11-24 · 21d ago</sub>

> > [!IMPORTANT]
> > We have addressed the CVE-2026-114938 Java4Shell vulnerability in this latest Docker image, with an OpenJDK upgrade in #3592.
> > Unless manually resolved, it's recommended to upgrade OpenRemote to this version, to prevent misuse of an exploit.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **`sendAttributeEvent` now fails fast when event processing is unavailable** ([#3593](https://github.com/openremote/core/pull/3593)).
>   `AssetProcessingService.sendAttributeEvent(...)` throws `AttributeEventProcessorUnavailableException` (an `IllegalStateException`) on the calling thread if Camel or the attribute-processing route is unavailable; previously the event was silently dropped. Move startup attribute writes from `ContainerService.start()` to `startProducers()`, and handle the exception at submission in tasks that must keep running across a route outage.
> …

### [1.34.1](https://github.com/openremote/core/releases/tag/1.34.1)
<sub>2026-11-17 · 28d ago</sub>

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
| 2026-12-15 | [Remove the unused Docker Swarm Dockerfile (#3716)](https://github.com/openremote/core/commit/6d4b4ecc426e7cbe38e193487ffddcb2e8b71bb6) | wborn |
| 2026-12-15 | [Bump aws-actions/amazon-ecr-login from 2.2.0 to 2.2.1 (#3712)](https://github.com/openremote/core/commit/4ad60b3cc674268336bb5c4b6f7ba2bd2ad9601c) | dependabot[bot] |
| 2026-12-15 | [Bump github/codeql-action/upload-sarif from 4.39.5 to 4.39.6 (#3711)](https://github.com/openremote/core/commit/8e0e60145853ad6876b37a0dd2dfdf2789943b28) | dependabot[bot] |
| 2026-12-15 | [Ignore late last will messages in MQTT client protocol test (#3683)](https://github.com/openremote/core/commit/46056df07358eb3fb76a05654baf7dd783a0048f) | wborn |
| 2026-12-14 | [UI: bump tar, cross-spawn and css-what dependencies (#3709)](https://github.com/openremote/core/commit/34ef18bd800b6b1bddf8bd193b375bd074e0dcfe) | MartinaeyNL |
| 2026-12-14 | [UI fix for widget title not allowing empty strings (#3703)](https://github.com/openremote/core/commit/de22461cc74597fc800e163b339d46d9e7a0dbd7) | MartinaeyNL |
| 2026-12-14 | [Fix flaky gateway ownership test caused by V1 asset ID collisions (#3…](https://github.com/openremote/core/commit/3e108f5cb43f281a3231592711a4134fe686c411) | wborn |
| 2026-12-14 | [Bump ubi10/openjdk-21-runtime in /manager (#3707)](https://github.com/openremote/core/commit/85012fc3e344ca8a7a89ccb3ea84cceb77eb8437) | dependabot[bot] |
| 2026-12-11 | [Migrate map asset card to Vaadin (#3678)](https://github.com/openremote/core/commit/a5859e553c299de90b1841b6498d8a7ee0411cbe) | Ekhorn |
| 2026-12-11 | [Deliver alarm events to non-superuser subscribers (#3698)](https://github.com/openremote/core/commit/8bad17775be3fd1136bcbd391f99dcda6fcc4937) | quatrecentdouze |

[See all commits ↗](https://github.com/openremote/core/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openremote/core.git
```
