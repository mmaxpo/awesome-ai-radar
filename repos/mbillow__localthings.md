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
| ⭐ **Stars** | 2.4k |
| 🍴 **Forks** | 254 |
| 🐞 **Open issues + PRs** | [133](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.8 MB |

## 📦 Recent releases

### [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0)
<sub>2026-12-30 · today</sub>

> **🚀 Highlights**
> - **Setup no longer times out in the browser.** Slow setups show a progress screen, then the real result, instead of "Unknown error occurred". (#1339, for #742, #1302)
> - **Unreachable appliances show as unavailable.** One that's on the network but refuses to connect no longer keeps its old values. Thanks to @DavidGao520! (#1299, fixes #1298)
> - **Refused commands raise an error.** An appliance that accepts a command but doesn't apply it no longer looks like it worked. Thanks to @javiermatv! (#1310)
> - **Refrigerator repairs.** LocalThings notices a misread freezer door, or power that reads 10 to 20 times too high, and offers a fix. Not yet confirmed on hardware. (#1341, for #1322, #1156)
> - **Washer Extra care.** Extra care select and Keep laundry tumbling switch. Thanks to @cddu33! (#1359)
> …

### [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0)
<sub>2026-12-28 · 2d ago</sub>

> **🚀 Highlights**
> - **Dishwashers keep your settings.** Changing one option no longer turns off drying or Storm Wash. (#1318, for #1317)
> - **Family Hub setpoints.** Fridge and freezer temperature changes work on `25K_REF_LCD_FHUB10.0`. Thanks to @4alvit! (#1114, fixes #1113)
> - **Smart Monitors turn on.** They wake over Wake-on-LAN, including from standby. Thanks to @sa3eedo12! (#1293)
> - **Appliances switched on after a rest.** Found within about a minute, instead of up to 30. (#1316, for #1315)
> - **More 8888 appliances.** 2015 RF28HMELBSR fridges, thanks to @wester911! (#1270) And POWERbot robot vacuums, with commands not yet confirmed on hardware. (#1281, #1294, for #1209, #1289)
> …

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · 7d ago</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 13d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 23d ago</sub>

> **🚀 Highlights**
> - **Soundbar announcements.** `tts.speak`, `media_player.play_media` and announcements play on the soundbar, without the cloud. Samsung's chime always plays first, and clips stop at about 41 s. Thanks to @vmonkey! (#912)
> - **Samsung TVs in network standby.** A TV that's off no longer flaps on and off, logs errors, or ignores turn-on. Reads no longer hold up keys and writes, and keys fail at once while the TV is off. Thanks to @alaraun! (#914, #973, #974)
> - **EHS behind a MIM-H04EN.** Zone and hot water setpoints now apply instead of reverting. Thanks to @karlmartink! (#966)
> - **Faster multi-split commands.** A command reaches the indoor unit at once instead of up to 14 s later. Thanks to @wagner! (#932)
> - **Smart Monitors.** Media player (power, volume, input, sound mode, cast), remote, open app and screen off. Thanks to @joinwind! (#937, fixes #936)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Bump version to 0.45.0](https://github.com/mbillow/localthings/commit/8ca98a3518336f1c8dab885ad0d2b7a755ef499b) | mbillow |
| 2026-12-30 | [Fix triaged issues: shared download slots, POWERbot pause, TV pop-ups…](https://github.com/mbillow/localthings/commit/aa3e64cf1f5bd551441ec4552b77a6c896438e91) | mbillow |
| 2026-12-30 | [Keep a dryer's Stay connected when its reminder changes](https://github.com/mbillow/localthings/commit/e3a20d97fd5188235054778f941a39dfa2e590bc) | mbillow |
| 2026-12-30 | [Gate a port search on the host being up and its endpoint gone (#977) …](https://github.com/mbillow/localthings/commit/1a6e3d06b5bd817d62ef2129dc37889daff3f8b5) | sir-Unknown |
| 2026-12-30 | [Add SmartThings' Extra care settings to washers (#1359)](https://github.com/mbillow/localthings/commit/2478b562c649c21244da602c6a341a3227e12bcb) | cddu33 |
| 2026-12-29 | [Enhance README with installation and setup instructions](https://github.com/mbillow/localthings/commit/4ccd64f18665f638c549cd6eec57bdeecec9b2c3) | mbillow |
| 2026-12-29 | [docs: note reading encrypted iPhone backups on Windows (#1343)](https://github.com/mbillow/localthings/commit/4949192dce848500bae1b2905f2eb39b793822ad) | Crooklar |
| 2026-12-29 | [Offer repairs for a refrigerator's freezer door and power readings (#…](https://github.com/mbillow/localthings/commit/f28dd1db381f808a11b87aaa54a32e66dd84a35f) | mbillow |
| 2026-12-29 | [docs(troubleshooting): Say why some older TVs refuse a correct key (#…](https://github.com/mbillow/localthings/commit/f6ce8ed9395007877cbb3ec52264b5c2cfe5cb4d) | mbillow |
| 2026-12-29 | [Fix triaged issues: refrigerator self-check copy, soundbar keys in th…](https://github.com/mbillow/localthings/commit/c6b100b3ce1ac2b619422329a919ba320190c9c9) | mbillow |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
