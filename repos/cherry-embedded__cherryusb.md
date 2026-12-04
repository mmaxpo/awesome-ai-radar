# cherry-embedded/cherryusb

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cherry-embedded/cherryusb)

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
| 🐞 **Open issues + PRs** | [9](https://github.com/cherry-embedded/cherryusb/issues) |
| 💻 **Languages** | C 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cdc` `cdns2` `cdns3` `cherryusb` `dfu` `dwc2` `ehci` `hid` `hub` `musb` `ohci` `rndis` `uac` `usb` `usb-device` `usb-host` `uvc` `xhci` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — 2026-04-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 101.0 MB |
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
| 2026-12-03 | [update(port/dwc2/usb_hc_dwc2): rename intr to sof for common](https://github.com/cherry-embedded/CherryUSB/commit/5c866ffa739aff98d60910037480baf20a84853c) | sakumisu |
| 2026-12-03 | [update(urb): change urb list to double](https://github.com/cherry-embedded/CherryUSB/commit/f1b2dcc49f137eb354005665392c71a1c4ab8741) | sakumisu |
| 2026-12-02 | [update(class): remove host class timer, poll with intr transfer by binterval internal](https://github.com/cherry-embedded/CherryUSB/commit/ec565d44acf9dcfaae74a801ad27ca179bbc05ba) | sakumisu |
| 2026-12-02 | [update(port/dwc2/usb_hc_dwc2): move intr & iso transfer into sof, support more frame binterval](https://github.com/cherry-embedded/CherryUSB/commit/dc59af7914f877c833cd6a662f05a5e842e622fa) | sakumisu |
| 2026-12-02 | [update(port/ehci): support more frame binterval](https://github.com/cherry-embedded/CherryUSB/commit/6a683fae2eb0f42b4f65174e9aae9bb1d5d42dce) | sakumisu |
| 2026-12-01 | [docs: update rst](https://github.com/cherry-embedded/CherryUSB/commit/b0c4569f29032a1e05e268d41155f79009c630b8) | sakumisu |
| 2026-12-01 | [fix(class/msc/usbh_msc): only send cbw for modeswitch](https://github.com/cherry-embedded/CherryUSB/commit/dc4fabf0b3eead5a102f7a7a6b9bd265ad1d8933) | sakumisu |
| 2026-11-29 | [update(ci): increase usage](https://github.com/cherry-embedded/CherryUSB/commit/6beaf7863416aeaecb6b3c24360a377cbe018f8a) | sakumisu |
| 2026-11-28 | [fix(port/ehci): fix incorrect qh clean invalid size](https://github.com/cherry-embedded/CherryUSB/commit/658c519a6101e0b0b4b78583306ba891eaa73600) | sakumisu |
| 2026-11-28 | [refactor(port): merge host timeout handling into usbh_kill_urb](https://github.com/cherry-embedded/CherryUSB/commit/82c4b29759e4c67aa83ccbd604a7e8d0171f6c92) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/cherryusb/commits)

## 👥 Top contributors

[sakumisu](https://github.com/sakumisu) (1633) · [chenzhihong007](https://github.com/chenzhihong007) (54) · [HaiMianBBao](https://github.com/HaiMianBBao) (20) · [MDLZCOOL](https://github.com/MDLZCOOL) (14) · [Links0617](https://github.com/Links0617) (13)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/cherryusb.git
```
