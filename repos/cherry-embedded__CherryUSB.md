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
| 🐞 **Open issues + PRs** | [8](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 97% · Python 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 104.0 MB |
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
<sub>2026-01-22 · 10mo ago</sub>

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
| 2026-12-17 | [docs: update version rst](https://github.com/cherry-embedded/CherryUSB/commit/1ae18c455d96e693350d02087983ec2e8ad83e75) | sakumisu |
| 2026-12-17 | [fix(class/aoa): fix aoa info to pointer](https://github.com/cherry-embedded/CherryUSB/commit/ca9680f250f53a12a699c8c1c270e66f89f9117c) | sakumisu |
| 2026-12-17 | [chore(cppcheck): add cppcheck with misra check](https://github.com/cherry-embedded/CherryUSB/commit/25f062d048d717be1738a9931f72a0d4e652fd08) | sakumisu |
| 2026-12-17 | [style: fix log format by cppcheck](https://github.com/cherry-embedded/CherryUSB/commit/1eabd8d4c89e7919dfdcf4b7688c7374b84a5cef) | sakumisu |
| 2026-12-17 | [update(ci): align uvc fps code](https://github.com/cherry-embedded/CherryUSB/commit/0654a1e2b4a2d810b7793930429c82739c52b5b6) | sakumisu |
| 2026-12-17 | [fix(platform/rtthread): free align buffer on msc read/write failure](https://github.com/cherry-embedded/CherryUSB/commit/660b8691c391971cde6b8e3298e7e7fa3763ee25) | rabbitsaviola |
| 2026-12-16 | [chore(ci): bind to sifli sdk v2.5.2](https://github.com/cherry-embedded/CherryUSB/commit/c81b990e8e5870a47738ebf40033249b8538177b) | sakumisu |
| 2026-12-16 | [feat(class/video/usbh_video): support more uvc format](https://github.com/cherry-embedded/CherryUSB/commit/abd6503a1e83feae0692571ea9a59a3b3c1b720d) | sakumisu |
| 2026-12-16 | [style: format log](https://github.com/cherry-embedded/CherryUSB/commit/ab4ab71363f37a1200071ac3a8f7f01d8648dd04) | sakumisu |
| 2026-12-16 | [fix(desc): fix Control and data interfaces check, no more use iad check](https://github.com/cherry-embedded/CherryUSB/commit/df8ece8760de18cb0443d8cb91ff24ab0ecb7f43) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
