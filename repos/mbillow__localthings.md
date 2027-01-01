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
| 🍴 **Forks** | 264 |
| 🐞 **Open issues + PRs** | [97](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 12.0 MB |

## 📦 Recent releases

### [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0)
<sub>2026-12-30 · 2d ago</sub>

> **🚀 Highlights**
> - **Setup no longer times out in the browser.** Slow setups show a progress screen, then the real result, instead of "Unknown error occurred". (#1339, for #742, #1302)
> - **Unreachable appliances show as unavailable.** One that's on the network but refuses to connect no longer keeps its old values. Thanks to @DavidGao520! (#1299, fixes #1298)
> - **Refused commands raise an error.** An appliance that accepts a command but doesn't apply it no longer looks like it worked. Thanks to @javiermatv! (#1310)
> - **Refrigerator repairs.** LocalThings notices a misread freezer door, or power that reads 10 to 20 times too high, and offers a fix. Not yet confirmed on hardware. (#1341, for #1322, #1156)
> - **Washer Extra care.** Extra care select and Keep laundry tumbling switch. Thanks to @cddu33! (#1359)
> …

### [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0)
<sub>2026-12-28 · 4d ago</sub>

> **🚀 Highlights**
> - **Dishwashers keep your settings.** Changing one option no longer turns off drying or Storm Wash. (#1318, for #1317)
> - **Family Hub setpoints.** Fridge and freezer temperature changes work on `25K_REF_LCD_FHUB10.0`. Thanks to @4alvit! (#1114, fixes #1113)
> - **Smart Monitors turn on.** They wake over Wake-on-LAN, including from standby. Thanks to @sa3eedo12! (#1293)
> - **Appliances switched on after a rest.** Found within about a minute, instead of up to 30. (#1316, for #1315)
> - **More 8888 appliances.** 2015 RF28HMELBSR fridges, thanks to @wester911! (#1270) And POWERbot robot vacuums, with commands not yet confirmed on hardware. (#1281, #1294, for #1209, #1289)
> …

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · 9d ago</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 15d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 25d ago</sub>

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
| 2027-01-01 | [Fix a floor-standing AC's display schedule and progress after Start (…](https://github.com/mbillow/localthings/commit/3b9a89bc7c266254ea2e5738b5dc5cb5c451cb18) | mbillow |
| 2027-01-01 | [Fix triaged issues: pre-shared key menu, rear speaker switches, S90D,…](https://github.com/mbillow/localthings/commit/eb3a32a9e70361e609653befc5e2168b184f34ad) | mbillow |
| 2027-01-01 | [Back off from an appliance that keeps refusing the handshake (#1398)](https://github.com/mbillow/localthings/commit/65d39c2ab0cea536c92d1a55f90b6e42d1a1995b) | QuiteYellow |
| 2027-01-01 | [Search for the appliance's plaintext port when the gate allows it (#1…](https://github.com/mbillow/localthings/commit/a71b1466e85200f1606c6cf1ad5cbeabcf7b3c7e) | sir-Unknown |
| 2027-01-01 | [Remember a resource's interface across a restart (#1409)](https://github.com/mbillow/localthings/commit/92374a7e3c320fd02bb4459564adcfc86556f5d5) | jharris4 |
| 2027-01-01 | [Pin checkout and the HACS action to release SHAs (#1401)](https://github.com/mbillow/localthings/commit/e44e8d556329ce775a887cd4e616a57748061a12) | adonispd |
| 2026-12-31 | [Choose which cycle a dishwasher's Download Cycle runs (#1394)](https://github.com/mbillow/localthings/commit/32dc65b52008195c0e909ed4df906e331516e2e5) | mbillow |
| 2026-12-31 | [Fix triaged issues: FlexWash, dishwasher settings, soundbar, energy t…](https://github.com/mbillow/localthings/commit/3ae5a46a59f5635214f0f5f589d4c504f51c0f61) | mbillow |
| 2026-12-31 | [Fix what the merged TV and credential changes missed together](https://github.com/mbillow/localthings/commit/09704e434c1cbda568282c0c955574129d356b6e) | mbillow |
| 2026-12-31 | [Use a second source port after a TV handshake is cut (#1370)](https://github.com/mbillow/localthings/commit/4a2a43ab03ba0bab1479a44093afd65f7c9410ff) | luiseduardonaves |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
