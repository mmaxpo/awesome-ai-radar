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
| 🍴 **Forks** | 541 |
| 🐞 **Open issues + PRs** | [506](https://github.com/openremote/core/issues) |
| 💻 **Languages** | Java 48% · TypeScript 26% · Groovy 20% · Shell 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `iot-platform` `iot` `energy` `building` `mqtt` `smartcity` `dashboard` `asset-management` `mqtt-broker` `dataplatform` `rules-engine` `fleet-management` `energy-monitor` `energy-management` `fleet-telematics` `device-management` `edge-computing` `iot-application` `modbus` `ota-update` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2016-02-03 |
| 📦 **Latest release** | [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 304.7 MB |
| 🌐 **Website** | https://openremote.io |

## 📦 Recent releases

### [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1)
<sub>2026-12-01 · 5d ago</sub>

> **What's Changed**
> **🔒 Security updates**
> * [CVE pending](https://github.com/openremote/core/security/advisories/GHSA-976w-636w-jp76) on Stored XSS via dashboard screen preset `displayName` rendered with `unsafeHTML` allows a tenant user to hijack admin/superuser sessions and create Groovy rulesets
> **🛠 Breaking Changes**
> * Bugfix for dashboards in the database being altered on every GET request by @MartinaeyNL in https://github.com/openremote/core/pull/3614
> * Compress datapoint chunks after 1 day and make the chunk interval configurable by @richturner in https://github.com/openremote/core/pull/3620
> …

### [1.35.0](https://github.com/openremote/core/releases/tag/1.35.0)
<sub>2026-11-24 · 11d ago</sub>

> > [!IMPORTANT]
> > We have addressed the CVE-2026-114938 Java4Shell vulnerability in this latest Docker image, with an OpenJDK upgrade in #3592.
> > Unless manually resolved, it's recommended to upgrade OpenRemote to this version, to prevent misuse of an exploit.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **`sendAttributeEvent` now fails fast when event processing is unavailable** ([#3593](https://github.com/openremote/core/pull/3593)).
>   `AssetProcessingService.sendAttributeEvent(...)` throws `AttributeEventProcessorUnavailableException` (an `IllegalStateException`) on the calling thread if Camel or the attribute-processing route is unavailable; previously the event was silently dropped. Move startup attribute writes from `ContainerService.start()` to `startProducers()`, and handle the exception at submission in tasks that must keep running across a route outage.
> …

### [1.34.1](https://github.com/openremote/core/releases/tag/1.34.1)
<sub>2026-11-17 · 19d ago</sub>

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
| 2026-12-05 | [Fix truncated 32- and 64-bit Modbus holding register writes (#3649)](https://github.com/openremote/core/commit/add643a54b8efc7d35140d1e93e6b216d4c1d5cf) | litoxe |
| 2026-12-05 | [Bump aws-actions/configure-aws-credentials from 6.3.1 to 6.3.2 (#3672)](https://github.com/openremote/core/commit/fca94a4d982ca16bd5a93e56747242a1b99eab47) | dependabot[bot] |
| 2026-12-04 | [Include OpenTelemetry trace and span IDs in manager logs (#3665)](https://github.com/openremote/core/commit/d89f0d036d130b77e9160eb910a2a0f5f28d76bf) | ebariaux |
| 2026-12-04 | [Allow MQTTHandlers to replace other MQTTHandlers (#3656)](https://github.com/openremote/core/commit/1d4b1963378a832b515dcce1bda1034d5bed069a) | richturner |
| 2026-12-02 | [Reduce AttributeEventAlarm flapping after event rate changes (#3655)](https://github.com/openremote/core/commit/6e05016808752a2356a3147841497812fdacf8df) | richturner |
| 2026-12-02 | [Fix gateway asset restoration and migration order (#3657)](https://github.com/openremote/core/commit/58a619bd98446347ee468e40e61b4a214271ad0e) | wborn |
| 2026-12-02 | [Remove deprecated `ci_cd.yml` (#3647)](https://github.com/openremote/core/commit/86cb604537773a33e1c33e1ff319b1183624dd55) | denniskuijs |
| 2026-12-02 | [Bump terser from 5.51.2 to 5.51.4 (#3652)](https://github.com/openremote/core/commit/1d61deaf0bcda90187018f54cfecf1614c9f3421) | dependabot[bot] |
| 2026-12-01 | [Improve Gateway descendant asset ID mapping to prevent collisions (#3…](https://github.com/openremote/core/commit/0af5ffef842ee4b5b3be6cacaf1d32e0f3cb04eb) | wborn |
| 2026-12-01 | [Configure NPM Trusted Publisher (#3650)](https://github.com/openremote/core/commit/6a6090f85d9e2830e9627f76349b538af954fedf) | denniskuijs |

[See all commits ↗](https://github.com/openremote/core/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openremote/core.git
```
