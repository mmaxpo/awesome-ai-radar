# e2e-inc/e2e

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/e2e-inc/e2e)

> Next generation e2e testing framework for web and mobile apps.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | End-to-end testing for agent-written code |
| **Added** | 2026-11-14 |

↪️ **Moved** — was `tester-army/e2e` · 🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 14.5k |
| 🍴 **Forks** | 809 |
| 🐞 **Open issues + PRs** | [140](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 97% · Rust 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/testmu@0.0.7](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.7) — 2026-11-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 136.0 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/testmu@0.0.7](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.7)
<sub>2026-11-25 · 2d ago</sub>

> **Patch Changes**
> - [#1975](https://github.com/e2e-inc/e2e/pull/1975) [`1676981`](https://github.com/e2e-inc/e2e/commit/1676981ab76fd7a8b7262057a74b320545b0e3bb) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Update agent-device to 0.21.42. On iOS, `device.dismissKeyboard()` no longer presses the keyboard's Hide Keyboard or Done key: an iPad keyboard now goes away by the same short drag as an iPhone one. Pressing Enter sends one Return to the focused input, a fill reaches only the input a tap at that point reaches, and a command on a session whose simulator was deleted fails at once instead of waiting about 20 seconds. A fill on iOS is also a little faster.

### [@e2e-dev/revyl@0.0.2](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/revyl%400.0.2)
<sub>2026-11-25 · 2d ago</sub>

> **Patch Changes**
> - [#1975](https://github.com/e2e-inc/e2e/pull/1975) [`1676981`](https://github.com/e2e-inc/e2e/commit/1676981ab76fd7a8b7262057a74b320545b0e3bb) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Update agent-device to 0.21.42. On iOS, `device.dismissKeyboard()` no longer presses the keyboard's Hide Keyboard or Done key: an iPad keyboard now goes away by the same short drag as an iPhone one. Pressing Enter sends one Return to the focused input, a fill reaches only the input a tap at that point reaches, and a command on a session whose simulator was deleted fails at once instead of waiting about 20 seconds. A fill on iOS is also a little faster.
> - [#1947](https://github.com/e2e-inc/e2e/pull/1947) [`8255089`](https://github.com/e2e-inc/e2e/commit/82550897f47469272d464fa92c3580033442af02) Thanks [@KayaanT](https://github.com/KayaanT)! - Tests a local build on Revyl: with `app` left out of `revyl()`, each device starts with no app and the target's `app.appPath` is uploaded to it and installed there.

### [@e2e-dev/limrun@0.2.7](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.7)
<sub>2026-11-25 · 2d ago</sub>

> **Patch Changes**
> - [#1975](https://github.com/e2e-inc/e2e/pull/1975) [`1676981`](https://github.com/e2e-inc/e2e/commit/1676981ab76fd7a8b7262057a74b320545b0e3bb) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Update agent-device to 0.21.42. On iOS, `device.dismissKeyboard()` no longer presses the keyboard's Hide Keyboard or Done key: an iPad keyboard now goes away by the same short drag as an iPhone one. Pressing Enter sends one Return to the focused input, a fill reaches only the input a tap at that point reaches, and a command on a session whose simulator was deleted fails at once instead of waiting about 20 seconds. A fill on iOS is also a little faster.

### [@e2e-dev/kernel@0.2.4](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/kernel%400.2.4)
<sub>2026-11-25 · 2d ago</sub>

> **Patch Changes**
> - [#2122](https://github.com/e2e-inc/e2e/pull/2122) [`13b5450`](https://github.com/e2e-inc/e2e/commit/13b5450384eb7aad4c44f9d2f95dc1821a47ec2e) Thanks [@DeryFerd](https://github.com/DeryFerd)! - The Kernel provider no longer prints the browser's live view URL into the run log; it logs `browser <id>` alone. The view URL carries tokens that act on the session, and a run's log is often public CI output. The browser keeps its `e2e_run`, `e2e_target`, and `e2e_slot` tags, so Kernel's dashboard still finds it.

### [@e2e-dev/eas@0.3.6](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/eas%400.3.6)
<sub>2026-11-25 · 2d ago</sub>

> **Patch Changes**
> - [#2184](https://github.com/e2e-inc/e2e/pull/2184) [`a560224`](https://github.com/e2e-inc/e2e/commit/a5602240c9e37ecf60310b68fb508a0225676524) Thanks [@DeryFerd](https://github.com/DeryFerd)! - The install command now lists `e2e` and `@e2e-dev/mobile`. Installing `@e2e-dev/eas` alone left them out of `package.json`, and with pnpm `e2e.config.ts` could not import them.
> - [#2224](https://github.com/e2e-inc/e2e/pull/2224) [`06aa108`](https://github.com/e2e-inc/e2e/commit/06aa108bb858e9acacd06099a38fe7633cee2060) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `expoSimulators()` installs a local build itself: with no `buildId` or `applicationArchiveUrl`, the target's `app.appPath` is uploaded to each simulator and installed there, before the first test. Remove a fixture that calls `device.installApp()` for that build, since it now uploads the build a second time. A session whose build does not install is stopped. Needs `@e2e-dev/mobile` 0.12.9 or later.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [docs(electron): say which queries find an inert element (#2447)](https://github.com/e2e-inc/e2e/commit/8bad3fc5b56e9a9d6e8f273ad2205eb5b5b8db0b) | okwasniewski |
| 2026-11-28 | [docs: restructure navigation, merge pages, trim reference (#2448)](https://github.com/e2e-inc/e2e/commit/f67aebcbbcb7e88601c3b494537cdbf15fd05b89) | okwasniewski |
| 2026-11-28 | [fix(electron): capture and record a window the app hid on Windows and…](https://github.com/e2e-inc/e2e/commit/5a2adf15f23715044959de5f37263f21c157eb0b) | okwasniewski |
| 2026-11-28 | [feat(acp): run waitFor, extract and explore on an executor (#2441)](https://github.com/e2e-inc/e2e/commit/3834ab7ca6975f95330e257b327a113993c626df) | okwasniewski |
| 2026-11-28 | [fix(electron): fail a test on its last step's dialog, and keep app.re…](https://github.com/e2e-inc/e2e/commit/375f6ad9e24d99c989e8b9c2c79664f5b6e412cd) | kdy1 |
| 2026-11-28 | [fix(electron): bound a main-script app by its package, and keep no sc…](https://github.com/e2e-inc/e2e/commit/7b17c4638b8237e4e849f3fab586b35120d2fc72) | kdy1 |
| 2026-11-28 | [fix(electron): number a download whose name is taken, and place downl…](https://github.com/e2e-inc/e2e/commit/0bb3e7f20d7df09d605791ad90d943b2e03e0ffd) | kdy1 |
| 2026-11-28 | [feat(e2e): add an Electron engine to e2e init (#2440)](https://github.com/e2e-inc/e2e/commit/fd3d39d617bd8caee5eb7cf1805c21955e6ab897) | okwasniewski |
| 2026-11-28 | [fix(electron): read progress values, empty-for labels, and text under…](https://github.com/e2e-inc/e2e/commit/52c73bf2c43ace09ce3468e39fc9bd8105bb1a3f) | kdy1 |
| 2026-11-28 | [fix(electron): treat controls behind a modal or in an inert slot as i…](https://github.com/e2e-inc/e2e/commit/0ffb1d13c22f50c4c87f42f21e74aed50c14f017) | kdy1 |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
