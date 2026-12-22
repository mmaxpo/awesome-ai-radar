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
| ⭐ **Stars** | 2.0k |
| 🍴 **Forks** | 218 |
| 🐞 **Open issues + PRs** | [124](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.1 MB |

## 📦 Recent releases

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 5d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 15d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 26d ago</sub>

> **🚀 Highlights**
> - **Powered-off appliances stay off after a restart.** A washer that drops off Wi-Fi once it turns itself off now shows off, not unavailable. Thanks to @vshijiav! (#845)
> - **TV Wake-on-LAN with a single network adapter.** The magic packet now also goes to the subnet broadcast. Confirmed on a The Frame QN75LS03B. Thanks to @eduardobittencourt! (#872)
> - **Devices on different subnets with the same last IP octet** (`10.0.0.99`, `10.0.1.99`) no longer break each other's connections. (#925, fixes #918)
> - **Cooking permissions.** `start_cooking` checks that a non-admin user may control that oven cavity. Thanks to @leejaew! (#778)
> **✨ Added**
> …

### [v0.39.0](https://github.com/mbillow/localthings/releases/tag/v0.39.0)
<sub>2026-11-15 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Fix triaged issues: TV wake and setup, AC setpoint and motion wind, N…](https://github.com/mbillow/localthings/commit/da8f18655d3902e1c0c2b4d06a778661384d2098) | mbillow |
| 2026-12-22 | [Turn a TV off with a power key sent while it is on (#1208)](https://github.com/mbillow/localthings/commit/5df46eccd31199aaf0ee7ba33fdf0fd628bede1a) | javiermatv |
| 2026-12-22 | [Send a TV's OK as KEY_OK (#1207)](https://github.com/mbillow/localthings/commit/871d7eef4d1c67c295a01312ca2bb0a0f480aea5) | javiermatv |
| 2026-12-22 | [Let a TV's keys go ahead of its sub-polls (#1206)](https://github.com/mbillow/localthings/commit/b1dedb0072313add19fbaa05514df727e034ec05) | javiermatv |
| 2026-12-22 | [Cover the Samsung NSI6DG9900SR range and bind its sound mode, tone an…](https://github.com/mbillow/localthings/commit/4db137ff4bd379eeba1e749bd58ee9064bf989e7) | parro75 |
| 2026-12-22 | [Keep Wh precision in energy sensors (#1188)](https://github.com/mbillow/localthings/commit/5949abddfa2ba83a927d012a80a48da22faa7e46) | rezendeneto |
| 2026-12-22 | [fix(power): expose read-only state for non-writable power interfaces …](https://github.com/mbillow/localthings/commit/b2777d6d7e0c378cf0c6339550d3ff27a41b45d5) | figorr |
| 2026-12-22 | [Add a rinse aid dose select for dishwashers (#1204)](https://github.com/mbillow/localthings/commit/1fb69f34ea21ba0a726c7d5728bc03f538181590) | parro75 |
| 2026-12-22 | [Add Freeze Wash start button for Samsung air conditioners (#1179)](https://github.com/mbillow/localthings/commit/79944bfb046d978e10d15034c8f5ed91d097ae5e) | AntonioJCosta |
| 2026-12-22 | [Fix Korean washer cycle names, add DV8000CK dryer variant and DW8000F…](https://github.com/mbillow/localthings/commit/3f10f923501aca008cc9ebc53703203253f223bf) | wll1234 |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
