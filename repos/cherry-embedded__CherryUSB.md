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
| 🍴 **Forks** | 468 |
| 🐞 **Open issues + PRs** | [9](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 100.7 MB |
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
<sub>2025-12-12 · 11mo ago</sub>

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
| 2026-12-06 | [update(port/dwc2/usb_hc_dwc2): adjust api position and add host desc …](https://github.com/cherry-embedded/CherryUSB/commit/324a48f15b2266e75a3e3ad8d3b553b330cab2fd) | sakumisu |
| 2026-12-06 | [update(port/dwc2/usb_dc_dwc2): update resubmit iso in process](https://github.com/cherry-embedded/CherryUSB/commit/41ea898e347fe5369796fdee4533f2ef9d7d1d6e) | sakumisu |
| 2026-12-06 | [docs: update md](https://github.com/cherry-embedded/CherryUSB/commit/2655eead1a04278328e7b9ffbe071d8866e67893) | sakumisu |
| 2026-12-05 | [update(list): add ep and change urb list to double](https://github.com/cherry-embedded/CherryUSB/commit/5255bc6b8379d6b35d256284675e30fb3fc8ea07) | sakumisu |
| 2026-12-05 | [update(ci): update prio](https://github.com/cherry-embedded/CherryUSB/commit/aee56670892c2bfef76fa5f6fcc5bdfa52fe712a) | sakumisu |
| 2026-12-05 | [refactor: change urb ep type from struct usb_endpoint_descriptor to s…](https://github.com/cherry-embedded/CherryUSB/commit/c22ccc4649e5f7b1f556fa8b656ab2840732cf92) | sakumisu |
| 2026-12-05 | [update(port/dwc2/usb_hc_dwc2): move intr & iso transfer into sof to s…](https://github.com/cherry-embedded/CherryUSB/commit/a3e6e5f6cd5ba87f2b5b7858d441c93594de07a0) | sakumisu |
| 2026-12-05 | [update(class): remove host class timer, poll with intr transfer by bi…](https://github.com/cherry-embedded/CherryUSB/commit/ba187315c7df7c0a4388d471b05e773f1eae22a4) | sakumisu |
| 2026-12-02 | [update(port/ehci): support more frame binterval](https://github.com/cherry-embedded/CherryUSB/commit/6a683fae2eb0f42b4f65174e9aae9bb1d5d42dce) | sakumisu |
| 2026-12-01 | [docs: update rst](https://github.com/cherry-embedded/CherryUSB/commit/b0c4569f29032a1e05e268d41155f79009c630b8) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
