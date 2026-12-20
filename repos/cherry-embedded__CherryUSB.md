# cherry-embedded/CherryUSB

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cherry-embedded/CherryUSB)

> CherryUSB is a tiny and beautiful, high performance and portable USB host and device stack for embedded system with USB IP

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | USB host/device stack for microcontrollers |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 2.1k |
| 🍴 **Forks** | 470 |
| 🐞 **Open issues + PRs** | [6](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 97% · Python 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 104.1 MB |
| 🌐 **Website** | https://cherryusb.readthedocs.io |

## 📦 Recent releases

### [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — CherryUSB v1.6.1
<sub>2026-04-27 · 7mo ago</sub>

> **Hi, there, this version is a freeze version, the next release time we planned is 2026-12-31, thank you for supporting cherryusb!**
> **Common**
> - update(xbox): Xbox USB host driver support into build(#407)
> - refactor: move cherryrb and cherrymp into common dir, rename with usb_ringbuffer and usb_mempool
> - update(demo): format mouse report comment
> - update(demo): change string index max to sizeof(string_descriptors) / sizeof(char *))
> …

### [v1.6.0](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.0) — CherryUSB v1.6.0
<sub>2026-01-27 · 10mo ago</sub>

> **Common**
> - update(demo): remove all old desc api
> **Device**
> - feat(class/gamepad): add gamepad device #392
> **Host**
> - feat:  host add event callback mechanism similar to device @Egahp
> …

### [v1.5.3.99](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.5.3.99) — CherryUSB v1.5.3.99
<sub>2026-01-22 · 11mo ago</sub>

> This is the last version for release/v1.5.
> **Common**
> - refactor(osal): replace NuttX internal APIs with POSIX APIs @SunJun8
> - fix(demo): fix cdc ecm string check
> **Device**
> **Host**
> …

### [v1.5.3](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.5.3) — CherryUSB v1.5.3
<sub>2025-12-12 · 1y ago</sub>

> **Common**
> - feat(demo): add mongoose rndis demo
> - update(demo/cdc_acm_rttchardev): add finsh & console switch with usb
> - update: remove old bl616 wifi driver, add new api
> - update(demo): format uac demos with macros
> - update(demo): add more descriptor init macros
> …

### [v1.5.2](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.5.2) — CherryUSB v1.5.2
<sub>2025-08-07 · 1y ago</sub>

> **Common**
> - update(common/usb_hc): change interval u8 to u32 for us
> - update(usb_config): change CONFIG_USBHOST_MAX_INTF_ALTSETTINGS to 2 as default for less memory usage
> - update(osal/idf): change freertos timer to esp_timer, change xtaskcreate to xTaskCreatePinnedToCore
> - fix(common/usb_util): fix missing __ICCARM_V8 define
> - style: remove some logs, fix log typo, format log
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [update(port/dwc2): assert if dwc2 reset timeout because of phy incorr…](https://github.com/cherry-embedded/CherryUSB/commit/a46a265e5113cad3117eb141c16fb222154da7a3) | sakumisu |
| 2026-12-20 | [update(port): always check align 4 for dwc2 and musb](https://github.com/cherry-embedded/CherryUSB/commit/345ea3134535d55f97731513704d48a3cf297756) | sakumisu |
| 2026-12-20 | [feat(port/musb): support dma mode for standard musb ip, get epinfo,ra…](https://github.com/cherry-embedded/CherryUSB/commit/76b44cd364596553ef5564c644e157e47dd96423) | sakumisu |
| 2026-12-19 | [update(desc): ignore mps=0 for iso, do not make error](https://github.com/cherry-embedded/CherryUSB/commit/5a7fb98182ac3cf0c8496de374e24f6ce893ca3a) | sakumisu |
| 2026-12-19 | [feat(class/audio/usbh_audio): add uac2.0 support](https://github.com/cherry-embedded/CherryUSB/commit/ac77ed8c025d8322f3f0e5b14b4f593fa2a97a50) | sakumisu |
| 2026-12-19 | [chore(scons): update path](https://github.com/cherry-embedded/CherryUSB/commit/15b65f2497afd52d213960921755609a5c0c1fd9) | sakumisu |
| 2026-12-19 | [update(port): update cdns2,cdns3 reg](https://github.com/cherry-embedded/CherryUSB/commit/f4faaf53dc83a5631220c886f18c83dac03bbf18) | sakumisu |
| 2026-12-18 | [fix(security): fix many security vulnerabilities](https://github.com/cherry-embedded/CherryUSB/commit/15d43192da78f7373ec63ced54c3e7d9942f2100) | sakumisu |
| 2026-12-17 | [docs: update version rst](https://github.com/cherry-embedded/CherryUSB/commit/1ae18c455d96e693350d02087983ec2e8ad83e75) | sakumisu |
| 2026-12-17 | [fix(class/aoa): fix aoa info to pointer](https://github.com/cherry-embedded/CherryUSB/commit/ca9680f250f53a12a699c8c1c270e66f89f9117c) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
