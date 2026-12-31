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
| 🍴 **Forks** | 261 |
| 🐞 **Open issues + PRs** | [132](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 10.6 MB |

## 📦 Recent releases

### [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0)
<sub>2026-12-30 · yesterday</sub>

> **🚀 Highlights**
> - **Setup no longer times out in the browser.** Slow setups show a progress screen, then the real result, instead of "Unknown error occurred". (#1339, for #742, #1302)
> - **Unreachable appliances show as unavailable.** One that's on the network but refuses to connect no longer keeps its old values. Thanks to @DavidGao520! (#1299, fixes #1298)
> - **Refused commands raise an error.** An appliance that accepts a command but doesn't apply it no longer looks like it worked. Thanks to @javiermatv! (#1310)
> - **Refrigerator repairs.** LocalThings notices a misread freezer door, or power that reads 10 to 20 times too high, and offers a fix. Not yet confirmed on hardware. (#1341, for #1322, #1156)
> - **Washer Extra care.** Extra care select and Keep laundry tumbling switch. Thanks to @cddu33! (#1359)
> …

### [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0)
<sub>2026-12-28 · 3d ago</sub>

> **🚀 Highlights**
> - **Dishwashers keep your settings.** Changing one option no longer turns off drying or Storm Wash. (#1318, for #1317)
> - **Family Hub setpoints.** Fridge and freezer temperature changes work on `25K_REF_LCD_FHUB10.0`. Thanks to @4alvit! (#1114, fixes #1113)
> - **Smart Monitors turn on.** They wake over Wake-on-LAN, including from standby. Thanks to @sa3eedo12! (#1293)
> - **Appliances switched on after a rest.** Found within about a minute, instead of up to 30. (#1316, for #1315)
> - **More 8888 appliances.** 2015 RF28HMELBSR fridges, thanks to @wester911! (#1270) And POWERbot robot vacuums, with commands not yet confirmed on hardware. (#1281, #1294, for #1209, #1289)
> …

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · 8d ago</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 14d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

### [v0.41.0](https://github.com/mbillow/localthings/releases/tag/v0.41.0)
<sub>2026-12-06 · 24d ago</sub>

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
| 2026-12-31 | [Choose which cycle a dishwasher's Download Cycle runs (#1394)](https://github.com/mbillow/localthings/commit/32dc65b52008195c0e909ed4df906e331516e2e5) | mbillow |
| 2026-12-31 | [Fix triaged issues: FlexWash, dishwasher settings, soundbar, energy t…](https://github.com/mbillow/localthings/commit/3ae5a46a59f5635214f0f5f589d4c504f51c0f61) | mbillow |
| 2026-12-31 | [Fix what the merged TV and credential changes missed together](https://github.com/mbillow/localthings/commit/09704e434c1cbda568282c0c955574129d356b6e) | mbillow |
| 2026-12-31 | [Use a second source port after a TV handshake is cut (#1370)](https://github.com/mbillow/localthings/commit/4a2a43ab03ba0bab1479a44093afd65f7c9410ff) | luiseduardonaves |
| 2026-12-31 | [Show a TV on from its switch read after a restart (#1371)](https://github.com/mbillow/localthings/commit/4ed8626cf85bb4da4f4dadc902c9374c53005d5e) | luiseduardonaves |
| 2026-12-31 | [docs(credential-acquisition): add Android 15 emulator + relay and vir…](https://github.com/mbillow/localthings/commit/4195677554642c587190d2802accb5882b4c0ade) | rammium |
| 2026-12-31 | [Add QE65Q6FNA (2018 Tizen 4.0) support via /oic/res metadata backfill…](https://github.com/mbillow/localthings/commit/79e6aa6849072bec67ba1026a35087d757b1a75c) | olaskjeldal |
| 2026-12-31 | [Read a soundbar's state one href per session-lock hold (#1368)](https://github.com/mbillow/localthings/commit/8aecf747bec3443b6ae17c77077114b89eb6dd47) | Schnillonski |
| 2026-12-31 | [Keep the cycle select on the course the course-table resource reports…](https://github.com/mbillow/localthings/commit/c17024d50a0afb775dfbdf9019600a57102ac196) | DavidGao520 |
| 2026-12-31 | [Send another Wake-on-LAN packet when a TV is turned on again (#1369)](https://github.com/mbillow/localthings/commit/21393ebbcc989ed1fb5e330c107b9bfa0e02504c) | luiseduardonaves |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
