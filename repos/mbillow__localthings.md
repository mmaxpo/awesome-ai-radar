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
| ⭐ **Stars** | 1.7k |
| 🍴 **Forks** | 187 |
| 🐞 **Open issues + PRs** | [97](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-13 (yesterday) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.4 MB |

## 📦 Recent releases

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 8d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 18d ago</sub>

> **🚀 Highlights**
> - **Powered-off appliances stay off after a restart.** A washer that drops off Wi-Fi once it turns itself off now shows off, not unavailable. Thanks to @vshijiav! (#845)
> - **TV Wake-on-LAN with a single network adapter.** The magic packet now also goes to the subnet broadcast. Confirmed on a The Frame QN75LS03B. Thanks to @eduardobittencourt! (#872)
> - **Devices on different subnets with the same last IP octet** (`10.0.0.99`, `10.0.1.99`) no longer break each other's connections. (#925, fixes #918)
> - **Cooking permissions.** `start_cooking` checks that a non-admin user may control that oven cavity. Thanks to @leejaew! (#778)
> **✨ Added**
> …

### [v0.39.0](https://github.com/mbillow/localthings/releases/tag/v0.39.0)
<sub>2026-11-15 · 29d ago</sub>

> **🚀 Highlights**
> - **Samsung TVs.** Media player (power, volume, input, sound mode, channel and now-showing), picture mode, Wake-on-LAN, remote, notifications, apps and casting. Not yet run on hardware as merged. Thanks to @benjaml4 and @vmonkey! (#755, #856, part of #388)
> - **Bespoke Jet Bot Combo.** State, battery, cleaning method, water level, auto empty, station status and more. Writes not yet confirmed on hardware. (#861, fixes #838)
> - **Samsung FlexDry over 8888.** Both dryers get cycle, Start, Pause and Stop. The lower one also gets dry level, dry time and temperature. Thanks to @NadinMerali! (#866, from #673, fixes #649)
> - **Range hoods.** Smart ventilate, Do Not Disturb and air quality sensors. Thanks to @sabaatworld! (#828, from #794)
> - **No more reload loops.** An appliance that answers with only part of its data no longer reloads every 30 s, and new entities appear without a reload. (#850, fixes #807)
> …

### [v0.38.0](https://github.com/mbillow/localthings/releases/tag/v0.38.0)
<sub>2026-11-11 · 1mo ago</sub>

> **⭐️🌟⭐️ One Thousand Stars ⭐️🌟⭐️**
> **LocalThings now has over 1,000 stars on GitHub!**
> Thank you to everyone who has contributed code, ideas, translations, device diagnostics, helped troubleshoot, verified changes, and reported bugs!
> **🚀 Highlights**
> - **Accurate finish time.** `finish_time` is now timed from when each remaining-time reading arrives. It shows seconds on boards that report them, and rounds to the nearest minute on the others. The deadband scales with the time left. Thanks to @WegnerDan! (#812, from #772, fixes #771)
> - **EHS heat pump data.** Cycle-log sensors (flow and return temperature, flow rate, pump speed, compressor frequency, outdoor temperature) and the installer's field settings (water-law curve, DHW limits, priorities, backup heater, zone control), plus each zone's water-law offset. Settings and diagnostics are disabled by default. Thanks to @pookey! (#678, #813, from #795, part of #697)
> …

### [v0.37.0](https://github.com/mbillow/localthings/releases/tag/v0.37.0)
<sub>2026-11-08 · 1mo ago</sub>

> **🚀 Highlights**
> - **Soundbar media player.** Power, volume, mute, source, sound mode, playback, seek, shuffle and track info. Confirmed on the HW-Q950T. Thanks to @vmonkey and @benjaml4! (#775, part of #388)
> - **First robot vacuum.** The POWERbot R7040 gets state, start, pause, return home, spot clean, fan speed, battery and more. Writes not yet confirmed on hardware. (#735, for #659)
> - **Two new languages.** Russian and Serbian (Cyrillic and Latin). Thanks to @maxios777 and @cpmarexel2f! (#773)
> - **More appliances over 8888.** The RF28K9380SR fridge, the DV45K6500EW dryer and WF45K6500AW washer, and the AX80M7580WFD air purifier now set up. Thanks to @jsmith432! (#758, #774, #746, fixes #608, fixes #761, fixes #762)
> **✨ Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Show a TV's sound output as a read-only sensor (#934)](https://github.com/mbillow/localthings/commit/c44de0240040f8b6063c03900f64ab16ae2cfa4d) | johnbuzz98 |
| 2026-12-13 | [Fixes for #1017, #1022, #1040 and #1048 (#1053)](https://github.com/mbillow/localthings/commit/d0240a49833d0b5b34cffe6f26ef55a41b23fd90) | mbillow |
| 2026-12-13 | [Offer max_fragment_length to appliances that drop off Wi-Fi in setup …](https://github.com/mbillow/localthings/commit/da001334e9a5d0394bd4587fe127d31ce56b14ca) | mbillow |
| 2026-12-13 | [Soundbar front trim and old-firmware rear speakers, refuse a query in…](https://github.com/mbillow/localthings/commit/807fb8a38761ff72968ffcfead7a4099f0db827a) | mbillow |
| 2026-12-13 | [Stop pinning translated strings in tests (#1052)](https://github.com/mbillow/localthings/commit/4109370d1d3fd916e6c28ac2cf9c053ef0f65fbd) | mbillow |
| 2026-12-13 | [Italian: rename washer cycle 1d to "Ecolavaggio rapido" (#1050)](https://github.com/mbillow/localthings/commit/e392c32af96eb5565bf344cbf1c0aa565229b428) | slv96 |
| 2026-12-08 | [Add download badges for latest and total releases](https://github.com/mbillow/localthings/commit/b573498b4c37026fc6c0d5e0a8d163dcca2a19e2) | mbillow |
| 2026-12-08 | [Cover new fridge resources and stop a restored /oic/p gap (#1004, #10…](https://github.com/mbillow/localthings/commit/25fbeca9d5b802080489221f0e1884ffbe190b37) | mbillow |
| 2026-12-08 | [Write the AC mode right after power-on, not after the confirming poll…](https://github.com/mbillow/localthings/commit/0076fb1e3f726dc820ea7545031fb7853465e5b2) | wagner |
| 2026-12-08 | [Ignore an alarm's triggeredTime when checking a sweep for missed noti…](https://github.com/mbillow/localthings/commit/bbcda7ad301c2deaf5fbeac47c012de7df2d42b1) | wagner |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
