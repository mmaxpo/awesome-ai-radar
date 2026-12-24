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
| 🍴 **Forks** | 224 |
| 🐞 **Open issues + PRs** | [105](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 10.2 MB |

## 📦 Recent releases

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · yesterday</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 7d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 17d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 28d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Fix triaged issues: TV standby address and wake MAC, 8888 washer ener…](https://github.com/mbillow/localthings/commit/03f3605c759e36ea54888fc45825fafdfddbfb17) | mbillow |
| 2026-12-24 | [Update ruff to 0.17.8 and ty to 1.5.0 (#1259)](https://github.com/mbillow/localthings/commit/04b75f25886ac70581cdda1f2448592466f2f34d) | mbillow |
| 2026-12-24 | [Stop a loop variable shadowing dataclasses.field (#1258)](https://github.com/mbillow/localthings/commit/def0db7874dfdc854cb9a9502aa1f63a7d47d61d) | mbillow |
| 2026-12-24 | [Say one other owner recovered a WD90F53AVSUS key](https://github.com/mbillow/localthings/commit/bcd3ae478b74b45c07f31fefc74cf322cdae1745) | mbillow |
| 2026-12-24 | [Test the Samsung The Freestyle 2nd Gen projector (SP-LFF3CLA)](https://github.com/mbillow/localthings/commit/0d41a06d5f08508457ae0ec4d38f326af3927c28) | parro75 |
| 2026-12-24 | [docs: Bespoke built-in-hub laundry units don't persist OwnerPSK to th…](https://github.com/mbillow/localthings/commit/b3514b718ccacc1f219465eb5820717d4dec564d) | jason-a-alexander |
| 2026-12-24 | [fix(tv): re-register the notification service on a new session (#1251)](https://github.com/mbillow/localthings/commit/053fcbeab9f0668b67933ec1fb4f7dc3a92fb315) | DavidGao520 |
| 2026-12-24 | [Give device fixtures one format and add a dump triage script (#1255)](https://github.com/mbillow/localthings/commit/b1eae3661ba97f26b1c75e76fdd8bec605e74d11) | mbillow |
| 2026-12-23 | [Lock dev dependencies and test the oldest supported core (#1252)](https://github.com/mbillow/localthings/commit/9e1657284f5c761826eba989cf6ccbf4562387f4) | mbillow |
| 2026-12-23 | [Rule out gating behavior on a model number (#1250)](https://github.com/mbillow/localthings/commit/c81506271d2ccf39853ab2d18eebc45565681293) | mbillow |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
