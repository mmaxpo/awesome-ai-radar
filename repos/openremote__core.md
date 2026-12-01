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
| 🍴 **Forks** | 539 |
| 🐞 **Open issues + PRs** | [501](https://github.com/openremote/core/issues) |
| 💻 **Languages** | Java 48% · TypeScript 26% · Groovy 19% · Shell 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `iot-platform` `iot` `energy` `building` `mqtt` `smartcity` `dashboard` `asset-management` `mqtt-broker` `dataplatform` `rules-engine` `fleet-management` `energy-monitor` `energy-management` `fleet-telematics` `device-management` `edge-computing` `iot-application` `modbus` `ota-update` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2016-02-03 |
| 📦 **Latest release** | [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.0 MB |
| 🌐 **Website** | https://openremote.io |

## 📦 Recent releases

### [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1)
<sub>2026-12-01 · today</sub>

> **What's Changed**
> **🛠 Breaking Changes**
> * Bugfix for dashboards in the database being altered on every GET request by @MartinaeyNL in https://github.com/openremote/core/pull/3614
> * Compress datapoint chunks after 1 day and make the chunk interval configurable by @richturner in https://github.com/openremote/core/pull/3620
> **⭐ Enhancements**
> * Show sortable gateway asset links in the tunnels table by @wborn in https://github.com/openremote/core/pull/3618
> …

### [1.35.0](https://github.com/openremote/core/releases/tag/1.35.0)
<sub>2026-11-24 · 7d ago</sub>

> > [!IMPORTANT]
> > We have addressed the CVE-2026-114938 Java4Shell vulnerability in this latest Docker image, with an OpenJDK upgrade in #3592.
> > Unless manually resolved, it's recommended to upgrade OpenRemote to this version, to prevent misuse of an exploit.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **`sendAttributeEvent` now fails fast when event processing is unavailable** ([#3593](https://github.com/openremote/core/pull/3593)).
>   `AssetProcessingService.sendAttributeEvent(...)` throws `AttributeEventProcessorUnavailableException` (an `IllegalStateException`) on the calling thread if Camel or the attribute-processing route is unavailable; previously the event was silently dropped. Move startup attribute writes from `ContainerService.start()` to `startProducers()`, and handle the exception at submission in tasks that must keep running across a route outage.
> …

### [1.34.1](https://github.com/openremote/core/releases/tag/1.34.1)
<sub>2026-11-17 · 14d ago</sub>

> **What's Changed**
> **🐞 Bug fixes**
> * Fix blank page when a startup request fails by @Ekhorn in https://github.com/openremote/core/pull/3549
> * Fix event subscriptions stopping after a reconnect by @Ekhorn in https://github.com/openremote/core/pull/3548
> **Other changes**
> * Bump the vaadin group with 24 updates by @dependabot[bot] in https://github.com/openremote/core/pull/3555
> …

### [1.34.0](https://github.com/openremote/core/releases/tag/1.34.0)
<sub>2026-11-06 · 25d ago</sub>

> > [!NOTE]
> > We have also recently published a new `openremote/keycloak` release, version `26.7.5.0`, that introduces a new UI design!
> > It now automatically applies your custom realm styling and images, alongside many stability improvements.
> > You can view the releases [here](https://github.com/openremote/keycloak/releases).
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **MQTT X.509 auto-provisioning now requires proof of the private key** ([ef497cc](https://github.com/openremote/core/commit/ef497cc)).
> …

### [1.33.0](https://github.com/openremote/core/releases/tag/1.33.0)
<sub>2026-10-27 · 1mo ago</sub>

> **⚠️  Important notes / Before you upgrade ⚠️**
> - **Minor behavior changes in datapoint query requests.**
> We've introduced bugfixes for querying datapoints with `NULL` values in #3447, so the behavior has altered slightly.
> Be aware that graphs, data exports, and every other system that makes use of datapoints might be affected.
> However, **no database migration or rewrite of stored datapoints is required.**
>   * With gap filling enabled, `DIFFERENCE` now returns an unavailable delta for the first available reading after a leading empty bucket, rather than returning that reading's absolute value. Charts may show a gap where they previously showed an artificial spike.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Improve Gateway descendant asset ID mapping to prevent collisions (#3…](https://github.com/openremote/core/commit/0af5ffef842ee4b5b3be6cacaf1d32e0f3cb04eb) | wborn |
| 2026-12-01 | [Configure NPM Trusted Publisher (#3650)](https://github.com/openremote/core/commit/6a6090f85d9e2830e9627f76349b538af954fedf) | denniskuijs |
| 2026-12-01 | [Move Auto-provisioning to a new `provisioningv2` topic (#3590)](https://github.com/openremote/core/commit/aacc96c124becd40dc8c5d7454e4ba546a90a7a0) | richturner |
| 2026-12-01 | [Fix spotless issue (#3648)](https://github.com/openremote/core/commit/4e61b2be0105ddeee93c94af6b2f5ffe5870be1d) | Ekhorn |
| 2026-12-01 | [Render the dashboard scaling preset name as text](https://github.com/openremote/core/commit/81ab0eef970c85935365f01f1d6673a0d7de5bf1) | Ekhorn |
| 2026-12-01 | [Bump aws-actions/configure-aws-credentials from 6.3.0 to 6.3.1 (#3644)](https://github.com/openremote/core/commit/d8e185b29bc85dd5b879338091a58c239f429dda) | dependabot[bot] |
| 2026-12-01 | [Bump engine.io from 6.6.11 to 6.6.13 (#3645)](https://github.com/openremote/core/commit/698cf7989661aaf4e05ea1ee5b9eff8bdb6ef833) | dependabot[bot] |
| 2026-12-01 | [Bump glob from 13.0.1 to 13.0.7 (#3641)](https://github.com/openremote/core/commit/e06ae05487a0b78ef6c25428d32895e938e1e161) | dependabot[bot] |
| 2026-11-30 | [Compress datapoint chunks after 1 day and make the chunk interval con…](https://github.com/openremote/core/commit/94e679f889da47bbd0606b71febb61c5aa26c2af) | richturner |
| 2026-11-30 | [Bump ubi10/openjdk-21-runtime in /manager (#3633)](https://github.com/openremote/core/commit/da0e4c29ae753f60cf6346b14c040dc9faeb8452) | dependabot[bot] |

[See all commits ↗](https://github.com/openremote/core/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openremote/core.git
```
