# mbillow/localthings

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/mbillow/localthings)

> Control your Samsung appliances from Home Assistant over your home network, with no cloud account.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Local Samsung SmartThings control for Home Assistant |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 2.3k |
| 🍴 **Forks** | 242 |
| 🐞 **Open issues + PRs** | [119](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.4 MB |

## 📦 Recent releases

### [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0)
<sub>2026-12-28 · today</sub>

> **🚀 Highlights**
> - **Dishwashers keep your settings.** Changing one option no longer turns off drying or Storm Wash. (#1318, for #1317)
> - **Family Hub setpoints.** Fridge and freezer temperature changes work on `25K_REF_LCD_FHUB10.0`. Thanks to @4alvit! (#1114, fixes #1113)
> - **Smart Monitors turn on.** They wake over Wake-on-LAN, including from standby. Thanks to @sa3eedo12! (#1293)
> - **Appliances switched on after a rest.** Found within about a minute, instead of up to 30. (#1316, for #1315)
> - **More 8888 appliances.** 2015 RF28HMELBSR fridges, thanks to @wester911! (#1270) And POWERbot robot vacuums, with commands not yet confirmed on hardware. (#1281, #1294, for #1209, #1289)
> …

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · 5d ago</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 11d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 21d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 1mo ago</sub>

> **🚀 Highlights**
> - **Powered-off appliances stay off after a restart.** A washer that drops off Wi-Fi once it turns itself off now shows off, not unavailable. Thanks to @vshijiav! (#845)
> - **TV Wake-on-LAN with a single network adapter.** The magic packet now also goes to the subnet broadcast. Confirmed on a The Frame QN75LS03B. Thanks to @eduardobittencourt! (#872)
> - **Devices on different subnets with the same last IP octet** (`10.0.0.99`, `10.0.1.99`) no longer break each other's connections. (#925, fixes #918)
> - **Cooking permissions.** `start_cooking` checks that a non-admin user may control that oven cavity. Thanks to @leejaew! (#778)
> **✨ Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Bump version to 0.44.0](https://github.com/mbillow/localthings/commit/e36e1ab786f4f3a7889abab818c8d989ea317128) | mbillow |
| 2026-12-28 | [Keep a dishwasher's drying and Storm Wash settings, and hide boosters…](https://github.com/mbillow/localthings/commit/40647c3114d0b3276f5681c43371d735ce98900c) | mbillow |
| 2026-12-28 | [Fix triaged issues: cooktop burner timers, late port lookup after an …](https://github.com/mbillow/localthings/commit/1479a473314f003745cd2aeb7611d641ec93387f) | mbillow |
| 2026-12-28 | [Stop sub-polls racing the monitor wake tests](https://github.com/mbillow/localthings/commit/72e4b8a5860686614704c35d718ce5ba04c2d1df) | mbillow |
| 2026-12-28 | [Fix two Bulgarian names](https://github.com/mbillow/localthings/commit/24bdfe054671cc66dc821238fdbf425d59938233) | mbillow |
| 2026-12-28 | [Add the paused state to the water purifier's golden](https://github.com/mbillow/localthings/commit/c95ace9a529cd0d10709215664cd9b1ce5ed2d8e) | mbillow |
| 2026-12-28 | [Bind the water purifier's diagnosis status (#1296)](https://github.com/mbillow/localthings/commit/4ef8635d24e80ff70f7f7bf5bd6d43ad6af8fc4b) | fli-ck |
| 2026-12-28 | [Add a Bulgarian translation (#1301)](https://github.com/mbillow/localthings/commit/8a6a7a7d870afc9cdad6e4f0a33548d385479d49) | lachezar-gizdov |
| 2026-12-28 | [Wake Samsung Smart Monitors from silent and network standby (#1293)](https://github.com/mbillow/localthings/commit/9f61bdb4a336e51e3770f82a1e962e27e3d190fc) | sa3eedo12 |
| 2026-12-28 | [Turn a TV on with KEY_POWER right after it was turned off (#1309)](https://github.com/mbillow/localthings/commit/799ff1d99ddaa05422c5f404ac2df1616721f025) | javiermatv |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
