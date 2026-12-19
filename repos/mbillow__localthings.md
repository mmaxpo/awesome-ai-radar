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
| ⭐ **Stars** | 1.9k |
| 🍴 **Forks** | 208 |
| 🐞 **Open issues + PRs** | [100](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.8 MB |

## 📦 Recent releases

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 2d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 12d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 23d ago</sub>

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
| 2026-12-19 | [Time a delayed laundry finish from delayEndTime](https://github.com/mbillow/localthings/commit/5f08680f61e30f4eba42e0fa535a50e56959c95d) | mbillow |
| 2026-12-19 | [docs(credential-acquisition): note Samsung-phone opt-in patches for M…](https://github.com/mbillow/localthings/commit/e45d4f9c22c34addcc893dd9d3a3b151793b832d) | helgek |
| 2026-12-19 | [Ignore the edge-client record on TVs](https://github.com/mbillow/localthings/commit/acbe05f6e668aed4dd82a12f4283a51910438a23) | mbillow |
| 2026-12-19 | [Ignore the EHS micom telemetry blob for now](https://github.com/mbillow/localthings/commit/4ab3680cd87c926e6f25e7fc7690931cbd387a7b) | mbillow |
| 2026-12-19 | [Cover the MIM-E03FN option hrefs](https://github.com/mbillow/localthings/commit/b3e56044c0a98555d9463f86cb3b30a93ebc438f) | mbillow |
| 2026-12-19 | [Read a wrapped ARTIK051 energy counter as unsigned](https://github.com/mbillow/localthings/commit/c44f46a41fd7bda56a43d1556dcbdeb0939d2b0b) | mbillow |
| 2026-12-19 | [Name the Polish dust sensors by the particle size they measure](https://github.com/mbillow/localthings/commit/c12f72b84a4667a32a7438626bd262d5242a01d7) | mbillow |
| 2026-12-19 | [Show a Samsung TV as on sooner after it comes back (#1019)](https://github.com/mbillow/localthings/commit/2483f8433175c7b16f8a0e6b6aec35b708c31efc) | alaraun |
| 2026-12-19 | [Start each sub-poll pass on its slot, not a step after the last one (…](https://github.com/mbillow/localthings/commit/a759e0895b1ac3f5ff5af1bc02ae4b0bcee9ae58) | jharris4 |
| 2026-12-19 | [Fall back to L/min and bar when the EHS overview omits its units](https://github.com/mbillow/localthings/commit/6281bc1090f79f622966570256679e51135b8281) | mbillow |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
