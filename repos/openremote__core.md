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
| 🍴 **Forks** | 543 |
| 🐞 **Open issues + PRs** | [499](https://github.com/openremote/core/issues) |
| 💻 **Languages** | Java 48% · TypeScript 25% · Groovy 20% · Shell 5% |
| 📜 **License** | Other |
| 🏷 **Topics** | `iot-platform` `iot` `energy` `building` `mqtt` `smartcity` `dashboard` `asset-management` `mqtt-broker` `dataplatform` `rules-engine` `fleet-management` `energy-monitor` `energy-management` `fleet-telematics` `device-management` `edge-computing` `iot-application` `modbus` `ota-update` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2016-02-03 |
| 📦 **Latest release** | [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 304.8 MB |
| 🌐 **Website** | https://openremote.io |

## 📦 Recent releases

### [1.35.1](https://github.com/openremote/core/releases/tag/1.35.1)
<sub>2026-12-01 · 8d ago</sub>

> **What's Changed**
> **🔒 Security updates**
> * [CVE pending](https://github.com/openremote/core/security/advisories/GHSA-976w-636w-jp76) on Stored XSS via dashboard screen preset `displayName` rendered with `unsafeHTML` allows a tenant user to hijack admin/superuser sessions and create Groovy rulesets
> **🛠 Breaking Changes**
> * Bugfix for dashboards in the database being altered on every GET request by @MartinaeyNL in https://github.com/openremote/core/pull/3614
> * Compress datapoint chunks after 1 day and make the chunk interval configurable by @richturner in https://github.com/openremote/core/pull/3620
> …

### [1.35.0](https://github.com/openremote/core/releases/tag/1.35.0)
<sub>2026-11-24 · 15d ago</sub>

> > [!IMPORTANT]
> > We have addressed the CVE-2026-114938 Java4Shell vulnerability in this latest Docker image, with an OpenJDK upgrade in #3592.
> > Unless manually resolved, it's recommended to upgrade OpenRemote to this version, to prevent misuse of an exploit.
> **⚠️ Important notes / Before you upgrade ⚠️**
> - **`sendAttributeEvent` now fails fast when event processing is unavailable** ([#3593](https://github.com/openremote/core/pull/3593)).
>   `AssetProcessingService.sendAttributeEvent(...)` throws `AttributeEventProcessorUnavailableException` (an `IllegalStateException`) on the calling thread if Camel or the attribute-processing route is unavailable; previously the event was silently dropped. Move startup attribute writes from `ContainerService.start()` to `startProducers()`, and handle the exception at submission in tasks that must keep running across a route outage.
> …

### [1.34.1](https://github.com/openremote/core/releases/tag/1.34.1)
<sub>2026-11-17 · 22d ago</sub>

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
| 2026-12-09 | [Add script for calculating DB memory settings (#3541)](https://github.com/openremote/core/commit/cc730136ecd7720cc2580cae0c8dbe07d30d35cf) | denniskuijs |
| 2026-12-09 | [Update fileTree exclusions in settings.gradle (#3688)](https://github.com/openremote/core/commit/7f575eeb443409869b42356ed4e4e9ed372a567c) | richturner |
| 2026-12-09 | [Filter datapoint exports with literals so TimescaleDB can exclude chu…](https://github.com/openremote/core/commit/0c0d09270cff628dcfcdbe254b08431b97bcc7d0) | costajohnt |
| 2026-12-09 | [CloudWatch Metric improvements (#3660)](https://github.com/openremote/core/commit/08b018f2b314964e53ae6481c8d28f49ae8810c0) | denniskuijs |
| 2026-12-09 | [Add monitoring network change-set previews (#3687)](https://github.com/openremote/core/commit/149ca8d24a1513b643b668d8717fadfb1356118d) | ebariaux |
| 2026-12-09 | [Bump aws-actions/configure-aws-credentials from 6.3.0 to 6.3.2 (#3686)](https://github.com/openremote/core/commit/0af8c4247fd81f897fbf1df37603df1fd9cde835) | dependabot[bot] |
| 2026-12-08 | [Add read-only monitoring network inspection (#3684)](https://github.com/openremote/core/commit/752c4bded06e1e7fca5ae7232716c441028422e7) | ebariaux |
| 2026-12-08 | [Bump aws-actions/configure-aws-credentials from 6.3.0 to 6.3.2 (#3685)](https://github.com/openremote/core/commit/c44815c8390d61efe3f767fe709756474150216c) | dependabot[bot] |
| 2026-12-07 | [Check out core before detecting repository in monitoring workflow (#3…](https://github.com/openremote/core/commit/dd18b4fa6ab9227582ce82c35d0c80a31654ad90) | ebariaux |
| 2026-12-07 | [Reduce Maven Central release file count by a third (#3681)](https://github.com/openremote/core/commit/d116039250dffefe9ad9fd6c27a56f4aeef27012) | Ekhorn |

[See all commits ↗](https://github.com/openremote/core/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openremote/core.git
```
