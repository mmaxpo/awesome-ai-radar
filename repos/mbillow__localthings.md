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
| 🍴 **Forks** | 267 |
| 🐞 **Open issues + PRs** | [100](https://github.com/mbillow/localthings/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `custom-component` `hacs` `hacs-integration` `home-assistant` `home-automation` `samsung` `smartthings` `coap-protocol` `coap-server` `dtls` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-06-30 |
| 📦 **Latest release** | [2027.1.0](https://github.com/mbillow/localthings/releases/tag/2027.1.0) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 12.6 MB |

## 📦 Recent releases

### [2027.1.0](https://github.com/mbillow/localthings/releases/tag/2027.1.0)
<sub>2027-01-02 · today</sub>

> **🎉 Happy New Year!**
> LocalThings is less than six months old, and you've already given it:
> - ⭐ **2,400+ stars**
> - 📦 **140,000+ downloads** since mid-November, and 20,000+ for each recent release
> - 🤝 **250+ merged pull requests** from the community, and 130+ contributors
> - 🌍 **20 languages**
> …

### [v0.45.0](https://github.com/mbillow/localthings/releases/tag/v0.45.0)
<sub>2026-12-30 · 3d ago</sub>

> **🚀 Highlights**
> - **Setup no longer times out in the browser.** Slow setups show a progress screen, then the real result, instead of "Unknown error occurred". (#1339, for #742, #1302)
> - **Unreachable appliances show as unavailable.** One that's on the network but refuses to connect no longer keeps its old values. Thanks to @DavidGao520! (#1299, fixes #1298)
> - **Refused commands raise an error.** An appliance that accepts a command but doesn't apply it no longer looks like it worked. Thanks to @javiermatv! (#1310)
> - **Refrigerator repairs.** LocalThings notices a misread freezer door, or power that reads 10 to 20 times too high, and offers a fix. Not yet confirmed on hardware. (#1341, for #1322, #1156)
> - **Washer Extra care.** Extra care select and Keep laundry tumbling switch. Thanks to @cddu33! (#1359)
> …

### [v0.44.0](https://github.com/mbillow/localthings/releases/tag/v0.44.0)
<sub>2026-12-28 · 5d ago</sub>

> **🚀 Highlights**
> - **Dishwashers keep your settings.** Changing one option no longer turns off drying or Storm Wash. (#1318, for #1317)
> - **Family Hub setpoints.** Fridge and freezer temperature changes work on `25K_REF_LCD_FHUB10.0`. Thanks to @4alvit! (#1114, fixes #1113)
> - **Smart Monitors turn on.** They wake over Wake-on-LAN, including from standby. Thanks to @sa3eedo12! (#1293)
> - **Appliances switched on after a rest.** Found within about a minute, instead of up to 30. (#1316, for #1315)
> - **More 8888 appliances.** 2015 RF28HMELBSR fridges, thanks to @wester911! (#1270) And POWERbot robot vacuums, with commands not yet confirmed on hardware. (#1281, #1294, for #1209, #1289)
> …

### [v0.43.0](https://github.com/mbillow/localthings/releases/tag/v0.43.0)
<sub>2026-12-23 · 10d ago</sub>

> **🚀 Highlights**
> - **Safer diagnostics.** Downloads now redact Wi-Fi passwords, remote-management PINs and other credentials, including inside embedded JSON. See the upgrade notes. Thanks to @Supremumguru! (#1235, #1153, for #1117)
> - **Samsung TVs.** They show on sooner after turning on, and keys respond faster. OK and power off now work from remote cards. Thanks to @alaraun and @javiermatv! (#1019, #1206, #1207, #1208)
> - **Instant input changes.** A TV option that shows an input switch within about a second. Off by default, because the SmartThings app stops getting input changes while it's on. Thanks to @alaraun! (#1018)
> - **EHS live overview.** Read-only compressor, pump, heater, water flow, pressure and temperature sensors. Thanks to @olivervolkel! (#965)
> - **AC cleaning.** Start buttons for Freeze Wash and auto clean, while the AC is off. Thanks to @AntonioJCosta and @parro75! (#1179, #1205)
> …

### [v0.42.0](https://github.com/mbillow/localthings/releases/tag/v0.42.0)
<sub>2026-12-17 · 16d ago</sub>

> **🚀 Highlights**
> - **Family Hub fridges.** The `25K_REF_LCD_FHUB10.0` sets up over Owner-PSK, with an ephemeral source port and per-href reads. Thanks to @Supremumguru and @davewilliamson! (#900, #1081)
> - **Appliances that drop off Wi-Fi in setup.** Setup offers `max_fragment_length` when a plain handshake times out, and reads per href when `/device/0` won't fit. (#1051, fixes #504, #1025)
> - **The Premiere projector.** Media player, picture mode, apps and Wake-on-LAN, using the TV's capabilities. (#1055, fixes #1054)
> - **DAWIT combi microwaves.** Vent fan, lamp and front vent are now controllable. Thanks to @Doridian! (#1042, for #433)
> - **ARTIK051 cooktops' paired hood.** Fan and light, with an assumed state since the hood never reports back. Thanks to @lim3ra! (#1044)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Number releases like Home Assistant, and require 2026.1 (#1425)](https://github.com/mbillow/localthings/commit/978c1a498c3852515bf2a4884da77e892844a999) | mbillow |
| 2027-01-02 | [Fix triaged issues: EHS discharge temperature, Stay connected, 360 ca…](https://github.com/mbillow/localthings/commit/8e1e96116012f1e4e8a1df44e4527ca45b285c39) | mbillow |
| 2027-01-01 | [Keep the max_fragment_length choice through a scan, and translate it …](https://github.com/mbillow/localthings/commit/ba3de6df2f28370e90b1d1e6224a522bab1f120e) | mbillow |
| 2027-01-01 | [Scan the network for appliances when no address is entered](https://github.com/mbillow/localthings/commit/6a2dd9928ff8fd87a217b422bec4124c72f36cb7) | adonispd |
| 2027-01-01 | [Fix what the Portuguese and DHCP discovery changes missed together](https://github.com/mbillow/localthings/commit/3f9799011f1c42f3f54d8a0eb4ba41852c97fe7e) | mbillow |
| 2027-01-01 | [Add European Portuguese (pt) translation (#1399)](https://github.com/mbillow/localthings/commit/82f0bf80025dd9019a4c4fd267eb6fe959a59c37) | adonispd |
| 2027-01-01 | [Offer new appliances from DHCP sightings of Samsung hostnames (#1405)](https://github.com/mbillow/localthings/commit/8c931a6ed79ce5b10c81b71337243e7a9394b258) | adonispd |
| 2027-01-01 | [Leave a microwave's setpoint unset while it is idle (#1421)](https://github.com/mbillow/localthings/commit/923125ba28df7c486fcc524f8e96502d54feab27) | HaseebUllahButt |
| 2027-01-01 | [Send the oven temperature the control offers while a cook is running …](https://github.com/mbillow/localthings/commit/37a27e7411252123cf8b93e7228e902cc457ab1e) | HaseebUllahButt |
| 2027-01-01 | [Fix a floor-standing AC's display schedule and progress after Start (…](https://github.com/mbillow/localthings/commit/3b9a89bc7c266254ea2e5738b5dc5cb5c451cb18) | mbillow |

[See all commits ↗](https://github.com/mbillow/localthings/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mbillow/localthings.git
```
