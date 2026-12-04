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
| ⭐ **Stars** | 1.5k |
| 🍴 **Forks** | 170 |
| 🐞 **Open issues + PRs** | [127](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `coap-protocol` `coap-server` `custom-component` `dtls` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` |
| 🕒 **Last activity** | 2026-12-03 (yesterday) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.0 MB |

## 📦 Recent releases

### [v0.40.0](https://github.com/mbillow/localthings/releases/tag/v0.40.0)
<sub>2026-11-26 · 8d ago</sub>

> **🚀 Highlights**
> - **Powered-off appliances stay off after a restart.** A washer that drops off Wi-Fi once it turns itself off now shows off, not unavailable. Thanks to @vshijiav! (#845)
> - **TV Wake-on-LAN with a single network adapter.** The magic packet now also goes to the subnet broadcast. Confirmed on a The Frame QN75LS03B. Thanks to @eduardobittencourt! (#872)
> - **Devices on different subnets with the same last IP octet** (`10.0.0.99`, `10.0.1.99`) no longer break each other's connections. (#925, fixes #918)
> - **Cooking permissions.** `start_cooking` checks that a non-admin user may control that oven cavity. Thanks to @leejaew! (#778)
> **✨ Added**
> …

### [v0.39.0](https://github.com/mbillow/localthings/releases/tag/v0.39.0)
<sub>2026-11-15 · 18d ago</sub>

> **🚀 Highlights**
> - **Samsung TVs.** Media player (power, volume, input, sound mode, channel and now-showing), picture mode, Wake-on-LAN, remote, notifications, apps and casting. Not yet run on hardware as merged. Thanks to @benjaml4 and @vmonkey! (#755, #856, part of #388)
> - **Bespoke Jet Bot Combo.** State, battery, cleaning method, water level, auto empty, station status and more. Writes not yet confirmed on hardware. (#861, fixes #838)
> - **Samsung FlexDry over 8888.** Both dryers get cycle, Start, Pause and Stop. The lower one also gets dry level, dry time and temperature. Thanks to @NadinMerali! (#866, from #673, fixes #649)
> - **Range hoods.** Smart ventilate, Do Not Disturb and air quality sensors. Thanks to @sabaatworld! (#828, from #794)
> - **No more reload loops.** An appliance that answers with only part of its data no longer reloads every 30 s, and new entities appear without a reload. (#850, fixes #807)
> …

### [v0.38.0](https://github.com/mbillow/localthings/releases/tag/v0.38.0)
<sub>2026-11-11 · 23d ago</sub>

> **⭐️🌟⭐️ One Thousand Stars ⭐️🌟⭐️**
> **LocalThings now has over 1,000 stars on GitHub!**
> Thank you to everyone who has contributed code, ideas, translations, device diagnostics, helped troubleshoot, verified changes, and reported bugs!
> **🚀 Highlights**
> - **Accurate finish time.** `finish_time` is now timed from when each remaining-time reading arrives. It shows seconds on boards that report them, and rounds to the nearest minute on the others. The deadband scales with the time left. Thanks to @WegnerDan! (#812, from #772, fixes #771)
> - **EHS heat pump data.** Cycle-log sensors (flow and return temperature, flow rate, pump speed, compressor frequency, outdoor temperature) and the installer's field settings (water-law curve, DHW limits, priorities, backup heater, zone control), plus each zone's water-law offset. Settings and diagnostics are disabled by default. Thanks to @pookey! (#678, #813, from #795, part of #697)
> …

### [v0.37.0](https://github.com/mbillow/localthings/releases/tag/v0.37.0)
<sub>2026-11-08 · 26d ago</sub>

> **🚀 Highlights**
> - **Soundbar media player.** Power, volume, mute, source, sound mode, playback, seek, shuffle and track info. Confirmed on the HW-Q950T. Thanks to @vmonkey and @benjaml4! (#775, part of #388)
> - **First robot vacuum.** The POWERbot R7040 gets state, start, pause, return home, spot clean, fan speed, battery and more. Writes not yet confirmed on hardware. (#735, for #659)
> - **Two new languages.** Russian and Serbian (Cyrillic and Latin). Thanks to @maxios777 and @cpmarexel2f! (#773)
> - **More appliances over 8888.** The RF28K9380SR fridge, the DV45K6500EW dryer and WF45K6500AW washer, and the AX80M7580WFD air purifier now set up. Thanks to @jsmith432! (#758, #774, #746, fixes #608, fixes #761, fixes #762)
> **✨ Added**
> …

### [v0.36.0](https://github.com/mbillow/localthings/releases/tag/v0.36.0)
<sub>2026-11-02 · 1mo ago</sub>

> **🚀 Highlights**
> - **Soundbars.** Boards without `/device/0` now set up, starting with the HW-S61B (sensors, selects, switches, numbers, buttons). Media player and TV come later. Thanks to @vmonkey! (#606, part of #388)
> - **Faster startup.** Known appliances load from their snapshot and poll in the background, so one that's switched off no longer delays startup or logs an error. Thanks to @jjprz! (#711)
> - **Home Assistant 2026.11.** No more temperature deprecation warnings, and older versions still work. Thanks to @hmmbob! (#720, fixes #705)
> - **DONGLE_0281 fridge over 8888.** Temperature, door, setpoint, Rapid fridge and Vacation mode. Controls not yet confirmed on hardware. (#724, for #698)
> **✨ Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Cover unbound resources from new device dumps (#971)](https://github.com/mbillow/localthings/commit/e22a21e603c1cf21a9f29b5b52f5f79176abf0d1) | mbillow |
| 2026-12-03 | [Expect a monitor to skip the TV's unanswered hrefs](https://github.com/mbillow/localthings/commit/8f516b28af67854bf9dc0b0bd125442b17e150f8) | mbillow |
| 2026-12-03 | [Add Hi-Temp Wash, Zone Booster and sound switches to dishwashers (#920)](https://github.com/mbillow/localthings/commit/9346e8f020de9c5f51ba4bd5b59c157334e4005f) | cDurham |
| 2026-12-03 | [Read the dryer course table from /st/washercourse when /st/dryercourse has none (#926)](https://github.com/mbillow/localthings/commit/f3b5d13f4a29ff824f83e9f94677de7e113a37a6) | workedbeforepush |
| 2026-12-03 | [Stop commands on a multi-split kit waiting out long poll and sub-poll passes (#932)](https://github.com/mbillow/localthings/commit/43772f30257406b2478960181df1453cbf7dd207) | wagner |
| 2026-12-03 | [Bind the TV media surface for Smart Monitors (#936) (#937)](https://github.com/mbillow/localthings/commit/d2740368c30e0581ce8a3b393cd91c8b7d953a85) | joinwind |
| 2026-12-03 | [Handle a Samsung TV's network standby: no flapping, faster turn-on, quieter logs (#914)](https://github.com/mbillow/localthings/commit/8f262d705f2cc9a27f9dda3a5d0cf7d18849c465) | alaraun |
| 2026-12-03 | [Add system AC outdoor temperature sensor and whole-kit fixture (#816)](https://github.com/mbillow/localthings/commit/52d1312a2965e346cc4eaaa0aeb9a53bd248d99c) | inganyoyo |
| 2026-11-30 | [Fixes for #927, #928, #929, #935, #945, #946, #947, #948 and #903's setup message (#949)](https://github.com/mbillow/localthings/commit/6795aea3cfa2e2b1415a1cfa2f373c1ad8c9b9e9) | mbillow |
| 2026-11-30 | [Play audio notifications on soundbars (#912)](https://github.com/mbillow/localthings/commit/376f6aa6b0d5dc3d2d6eb05cbcffea4f6ddd3b73) | vmonkey |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## 👥 Top contributors

[mbillow](https://github.com/mbillow) (954) · [perseus177](https://github.com/perseus177) (30) · [roweboat123](https://github.com/roweboat123) (26) · [antiremy](https://github.com/antiremy) (22) · [Metal-Eagle](https://github.com/Metal-Eagle) (20)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
