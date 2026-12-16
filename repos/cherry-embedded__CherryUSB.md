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
| 🐞 **Open issues + PRs** | [7](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 103.9 MB |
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
| 2026-12-15 | [fix(core/usbd_core): only reset endpoint when bNumEndpoints=0](https://github.com/cherry-embedded/CherryUSB/commit/6ea9cb012fa24b5cc624e5e6653b73b7d95f431f) | sakumisu |
| 2026-12-15 | [chore: remove scons multi src & path and fix rtt kconfig](https://github.com/cherry-embedded/CherryUSB/commit/b2715386c5844251916144d3ce2c9f17a3d4b487) | sakumisu |
| 2026-12-15 | [docs: update rst](https://github.com/cherry-embedded/CherryUSB/commit/e482689d932f000caf488e7e99b35d6837965521) | sakumisu |
| 2026-12-15 | [update: format usb config template for usb ip configuration](https://github.com/cherry-embedded/CherryUSB/commit/3a8e2a00884b377c991561e4e7c08ffec143e6eb) | sakumisu |
| 2026-12-15 | [update(port): remove ununsed code](https://github.com/cherry-embedded/CherryUSB/commit/fbe205a827036f4f3d8c9cb0f78c7b26b374d1e7) | sakumisu |
| 2026-12-15 | [update(port/bouffalolab): split usb_glue to hc + glue](https://github.com/cherry-embedded/CherryUSB/commit/39e2045a1f8a3327d10d29171395943febac92ee) | sakumisu |
| 2026-12-15 | [refactor(port/dwc2/usb_hc_dwc2): move channel irq handling into a sin…](https://github.com/cherry-embedded/CherryUSB/commit/1a62d7dc6e643fe156a5f1d1440a283ea37a192c) | sakumisu |
| 2026-12-14 | [feat(usb_hc): add xhci special functions](https://github.com/cherry-embedded/CherryUSB/commit/41894d30cf489ee300d7e1bc575ca41eefbbd4b9) | sakumisu |
| 2026-12-13 | [feat(ci): add phytium test](https://github.com/cherry-embedded/CherryUSB/commit/fa8c77e7ac0bcec6b67f13bc10c8698a5b8ba0ee) | sakumisu |
| 2026-12-13 | [refactor(port/musb): refactor musb reg structure, make standard with …](https://github.com/cherry-embedded/CherryUSB/commit/c098cfcc33a41d211e96a1f45b752978b441d887) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
