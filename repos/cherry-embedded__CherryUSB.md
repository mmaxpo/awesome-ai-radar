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
| 🐞 **Open issues + PRs** | [5](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 102.5 MB |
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
<sub>2025-12-12 · 12mo ago</sub>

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
| 2026-12-08 | [docs: update rst & md](https://github.com/cherry-embedded/CherryUSB/commit/8de1d6a62735cb9e830162a7a019993a3602a6d1) | sakumisu |
| 2026-12-08 | [feat: add usbip support](https://github.com/cherry-embedded/CherryUSB/commit/b79a668f96fbf0449a8098e4ddef9564b8b66387) | sakumisu |
| 2026-12-08 | [update(core/usbh_core): do not assert in list hubport](https://github.com/cherry-embedded/CherryUSB/commit/967bcb4fa4df5dfda35511bd7ea50dde35cf5177) | sakumisu |
| 2026-12-07 | [update: rename NET_THREAD to NET, rename CONFIG_USB_DWC2_DMA_ENABLE t…](https://github.com/cherry-embedded/CherryUSB/commit/1614e599fa35dfc3f2aa6415f39cdead1cf3af03) | sakumisu |
| 2026-12-07 | [feat(platform): add libusb support](https://github.com/cherry-embedded/CherryUSB/commit/0e8867ed2c62dca1890ef94e341c23dcbf742725) | sakumisu |
| 2026-12-07 | [refactor: move urb data_toggle to struct usbh_endpoint](https://github.com/cherry-embedded/CherryUSB/commit/9cee5177d9a96c6d0c72bc3c519f3497050fc9ec) | sakumisu |
| 2026-12-07 | [feat(core/usbh_core): add set & clear feature api](https://github.com/cherry-embedded/CherryUSB/commit/5cc975e070a90651fc44294ffbf86a7659af1114) | sakumisu |
| 2026-12-06 | [update(port/dwc2/usb_hc_dwc2): adjust api position and add host desc …](https://github.com/cherry-embedded/CherryUSB/commit/324a48f15b2266e75a3e3ad8d3b553b330cab2fd) | sakumisu |
| 2026-12-06 | [update(port/dwc2/usb_dc_dwc2): update resubmit iso in process](https://github.com/cherry-embedded/CherryUSB/commit/41ea898e347fe5369796fdee4533f2ef9d7d1d6e) | sakumisu |
| 2026-12-06 | [docs: update md](https://github.com/cherry-embedded/CherryUSB/commit/2655eead1a04278328e7b9ffbe071d8866e67893) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
