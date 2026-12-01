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
| ⭐ **Stars** | 14.6k |
| 🍴 **Forks** | 816 |
| 🐞 **Open issues + PRs** | [155](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 97% · Rust 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/testmu@0.0.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.8) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 138.2 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/testmu@0.0.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.8)
<sub>2026-11-30 · yesterday</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/revyl@0.0.3](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/revyl%400.0.3)
<sub>2026-11-30 · yesterday</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2417](https://github.com/e2e-inc/e2e/pull/2417) [`8562ea1`](https://github.com/e2e-inc/e2e/commit/8562ea1ea283c0d1389f40a5885f4832c3704352) Thanks [@KayaanT](https://github.com/KayaanT)! - `revylBrowsers()` now stops, when the run ends, the Revyl session of any worker that died before it could stop it, instead of leaving it open until `idleTimeoutSeconds` runs out. The default session size is documented as 1280 by 800.
> - [#1948](https://github.com/e2e-inc/e2e/pull/1948) [`dd5e8d0`](https://github.com/e2e-inc/e2e/commit/dd5e8d0d3b2d577e6c2c7ae7d7c1e1860cf18c50) Thanks [@KayaanT](https://github.com/KayaanT)! - Adds `revylBrowsers()` from `@e2e-dev/revyl/web`, a browser provider for `@e2e-dev/web` that runs each test attempt in a Revyl web session's Chrome over CDP, and saves Revyl's recording of the session as the attempt's video. `@e2e-dev/mobile` and `@e2e-dev/web` are now optional peers, so a project installs only the engine it uses.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/limrun@0.2.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.8)
<sub>2026-11-30 · yesterday</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/eas@0.3.7](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/eas%400.3.7)
<sub>2026-11-30 · yesterday</sub>

> **Patch Changes**
> - [#2509](https://github.com/e2e-inc/e2e/pull/2509) [`dcfa0b5`](https://github.com/e2e-inc/e2e/commit/dcfa0b503717879865ee532a345357fbde2132b6) Thanks [@leninworld](https://github.com/leninworld)! - Device providers now get the installed agent-device version in `agentDeviceVersion`, including one forced by a package-manager override. With TestMu or Revyl, the provider plugin must then match that installed version.

### [@e2e-dev/e2b@0.0.4](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.4)
<sub>2026-11-30 · yesterday</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [docs(core): add the e2e core video to the automation scripts page (GT…](https://github.com/e2e-inc/e2e/commit/a962a5bfc6bea716194f7362b0a516b8639540be) | kacperkapusciak |
| 2026-12-01 | [docs(ci): rewrite the Codemagic page around a tested sample (#2581)](https://github.com/e2e-inc/e2e/commit/6f81a32a8c1f216df0201fcd2d21f170ee8867be) | todah-zg |
| 2026-12-01 | [test(electron): hide the menu bar in the dense-display capture test (…](https://github.com/e2e-inc/e2e/commit/19ab1b3ff968135d4da9513db291bebe42d3a721) | KrzysztofMoch |
| 2026-12-01 | [fix(desktop): end the processes an app started when it quits (ENG-153…](https://github.com/e2e-inc/e2e/commit/432e7df07f466d302a8e203b37b03a488f0191e4) | kdy1 |
| 2026-12-01 | [ci(spec): cut the eight-minute test jobs into two-minute shards (#2570)](https://github.com/e2e-inc/e2e/commit/c6a710758aa8e21c339995de7fd893fb3e1efc5c) | michal-e2e |
| 2026-12-01 | [fix(cache): replay unique() params whose paths contain pipes, closing…](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) | michal-e2e |
| 2026-12-01 | [fix(desktop): keep working after an app's last window closes (ENG-153…](https://github.com/e2e-inc/e2e/commit/fe8e9bce98340c48db2ddafb9b69681132aec169) | kdy1 |
| 2026-12-01 | [test(web): read an empty loader pid file as no loader (ENG-1571) (#2578)](https://github.com/e2e-inc/e2e/commit/dd5d409ec6f03745b4a3b86785541245ab92f91c) | KrzysztofMoch |
| 2026-12-01 | [feat(examples): run with-swiftui on macOS too (ENG-1601) (#2579)](https://github.com/e2e-inc/e2e/commit/e77eea2e695558b4e769d443d9e1f8cadb81980d) | kacperkapusciak |
| 2026-12-01 | [docs(examples): list the Codemagic partner example (GTM-1227) (#2580)](https://github.com/e2e-inc/e2e/commit/b024e6c2a83c710516b359fc4310f37c15ebbe7d) | kacperkapusciak |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
