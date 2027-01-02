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
| 🍴 **Forks** | 474 |
| 🐞 **Open issues + PRs** | [8](https://github.com/cherry-embedded/CherryUSB/issues) |
| 💻 **Languages** | C 97% · Python 1% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `usb-host` `usb-device` `usb` `cdc` `hid` `uvc` `uac` `dfu` `ehci` `hub` `rndis` `musb` `dwc2` `xhci` `cherryusb` `cdns2` `cdns3` `ohci` |
| 🕒 **Last activity** | 2027-01-01 (yesterday) |
| 📅 **Created** | 2021-07-10 |
| 📦 **Latest release** | [v1.7.0](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.7.0) — 2026-12-25 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 104.2 MB |
| 🌐 **Website** | https://cherryusb.readthedocs.io |

## 📦 Recent releases

### [v1.7.0](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.7.0) — CherryUSB v1.7.0
<sub>2026-12-25 · 8d ago</sub>

> **Common**
> - feat(demo): split config to fs & hs, add other speed desc
> - chore: add wch & sifli ci
> - feat(ci): add phytium test
> - docs: add security md
> - chore: add cherryusb.mk
> …

### [v1.6.1](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.1) — CherryUSB v1.6.1
<sub>2026-04-27 · 8mo ago</sub>

> **Hi, there, this version is a freeze version, the next release time we planned is 2026-12-31, thank you for supporting cherryusb!**
> **Common**
> - update(xbox): Xbox USB host driver support into build(#407)
> - refactor: move cherryrb and cherrymp into common dir, rename with usb_ringbuffer and usb_mempool
> - update(demo): format mouse report comment
> - update(demo): change string index max to sizeof(string_descriptors) / sizeof(char *))
> …

### [v1.6.0](https://github.com/cherry-embedded/CherryUSB/releases/tag/v1.6.0) — CherryUSB v1.6.0
<sub>2026-01-27 · 11mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(ci): bind hpm sdk to v1.13.0](https://github.com/cherry-embedded/CherryUSB/commit/bb0fcc4db623e399bbf104917b6d0cc70527e903) | sakumisu |
| 2027-01-01 | [fix(port/dwc2/usb_dc_dwc2): fix usbd_ep_close for out ep in slave mod…](https://github.com/cherry-embedded/CherryUSB/commit/58d270d48ae5809219f7ea97f2bd32c52f8ed0cc) | sakumisu |
| 2026-12-30 | [feat(port/sunxi): add sunxi port code](https://github.com/cherry-embedded/CherryUSB/commit/f50dee17c388abaaf791d8d4e75da59b39863995) | sakumisu |
| 2026-12-29 | [feat(class/hub): start enumeration again after a port reset when it f…](https://github.com/cherry-embedded/CherryUSB/commit/322063771ff48078089b2d9b2b6e332981c20eed) | IDC-Dragon |
| 2026-12-29 | [fix(cmake): keep freertos include dir private in esp-idf](https://github.com/cherry-embedded/CherryUSB/commit/2b886ac308cfc5048bbdcdd8e4a0bee073b6874d) | dobairoland |
| 2026-12-28 | [fix(core/usbh): remove the interface number assert from usbh_enumerate()](https://github.com/cherry-embedded/CherryUSB/commit/62df55134eacadf5b068f3c0b0efbae62aedcead) | IDC-Dragon |
| 2026-12-27 | [fix(port/dwc2/usb_dc_dwc2): fix ep idx max with & 0x0f not 0x07](https://github.com/cherry-embedded/CherryUSB/commit/05720b6cb0b645fba51bd600b3cb71619689cc0e) | sakumisu |
| 2026-12-27 | [feat: support cherryusb host run in wsl,linux,windows](https://github.com/cherry-embedded/CherryUSB/commit/0ab4df224d09c53b0479106950aef148c9db7aa4) | sakumisu |
| 2026-12-25 | [docs: release v1.7.0](https://github.com/cherry-embedded/CherryUSB/commit/b8558218b2b6477665c8c618917f16d0ad9d7dda) | sakumisu |
| 2026-12-25 | [update(desc): ignore intf num increments](https://github.com/cherry-embedded/CherryUSB/commit/1fe62fb34d9f4e1eaf0b628866b7fc45fd3f5202) | sakumisu |

[See all commits ↗](https://github.com/cherry-embedded/CherryUSB/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cherry-embedded/CherryUSB.git
```
