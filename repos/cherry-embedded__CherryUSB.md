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
| 🕒 **Last activity** | 2026-12-13 (today) |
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
| 2026-12-13 | [feat(ci): add phytium test](https://github.com/cherry-embedded/CherryUSB/commit/fa8c77e7ac0bcec6b67f13bc10c8698a5b8ba0ee) | sakumisu |
| 2026-12-13 | [refactor(port/musb): refactor musb reg structure, make standard with …](https://github.com/cherry-embedded/CherryUSB/commit/c098cfcc33a41d211e96a1f45b752978b441d887) | sakumisu |
| 2026-12-13 | [update(demo): update msc speed test](https://github.com/cherry-embedded/CherryUSB/commit/a7910d2f1dfb3bc68a025b8e52db8ced42f23e06) | sakumisu |
| 2026-12-13 | [feat(host): add usb payload api for usb3](https://github.com/cherry-embedded/CherryUSB/commit/6e4bda28d09a0af086b8909eff5d31d47528846f) | sakumisu |
| 2026-12-13 | [chore(kconfig): update more macros](https://github.com/cherry-embedded/CherryUSB/commit/58d7c4f1f9fccf14d7bf883a16da176d40242cec) | sakumisu |
| 2026-12-13 | [chore: adjust nxp, phytium, xhci, cdns2 dir structure](https://github.com/cherry-embedded/CherryUSB/commit/3e8b2e94c48784a635afc1d352e9614bfe16a09b) | sakumisu |
| 2026-12-11 | [chore: add cherryusb.mk](https://github.com/cherry-embedded/CherryUSB/commit/e48afc3028ea553fae133b15fb090d7bc406813d) | sakumisu |
| 2026-12-11 | [update(port/ehci): use union for ehci desc align](https://github.com/cherry-embedded/CherryUSB/commit/e4180f3bae9e68696ed87d0af6c80792939ff497) | sakumisu |
| 2026-12-11 | [docs: update rst & md](https://github.com/cherry-embedded/CherryUSB/commit/187036cbc73a7f7840320ec6dc2d8a11f730ae99) | sakumisu |
| 2026-12-10 | [update(port/ehci): do not assert qtd alloc, alloc all qtds before con…](https://github.com/cherry-embedded/CherryUSB/commit/35634bcc9e93420cebf3b6f519d452b6afdbf6af) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
