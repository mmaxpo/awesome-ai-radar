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
| 🍴 **Forks** | 812 |
| 🐞 **Open issues + PRs** | [147](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 97% · Rust 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/testmu@0.0.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.8) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 136.7 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/testmu@0.0.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.8)
<sub>2026-11-30 · today</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/revyl@0.0.3](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/revyl%400.0.3)
<sub>2026-11-30 · today</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2417](https://github.com/e2e-inc/e2e/pull/2417) [`8562ea1`](https://github.com/e2e-inc/e2e/commit/8562ea1ea283c0d1389f40a5885f4832c3704352) Thanks [@KayaanT](https://github.com/KayaanT)! - `revylBrowsers()` now stops, when the run ends, the Revyl session of any worker that died before it could stop it, instead of leaving it open until `idleTimeoutSeconds` runs out. The default session size is documented as 1280 by 800.
> - [#1948](https://github.com/e2e-inc/e2e/pull/1948) [`dd5e8d0`](https://github.com/e2e-inc/e2e/commit/dd5e8d0d3b2d577e6c2c7ae7d7c1e1860cf18c50) Thanks [@KayaanT](https://github.com/KayaanT)! - Adds `revylBrowsers()` from `@e2e-dev/revyl/web`, a browser provider for `@e2e-dev/web` that runs each test attempt in a Revyl web session's Chrome over CDP, and saves Revyl's recording of the session as the attempt's video. `@e2e-dev/mobile` and `@e2e-dev/web` are now optional peers, so a project installs only the engine it uses.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/limrun@0.2.8](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.8)
<sub>2026-11-30 · today</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2299](https://github.com/e2e-inc/e2e/pull/2299) [`62f97e0`](https://github.com/e2e-inc/e2e/commit/62f97e04bc2c3aaf1d3992bd7dc166a0420e062d) Thanks [@kdy1](https://github.com/kdy1)! - `@e2e-dev/revyl`, `@e2e-dev/testmu`, and `@e2e-dev/limrun` check that their agent-device matches the engine's, and they now pin agent-device 0.21.44, so they need `@e2e-dev/mobile` 0.12.10 or newer, the first release that runs it.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

### [@e2e-dev/eas@0.3.7](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/eas%400.3.7)
<sub>2026-11-30 · today</sub>

> **Patch Changes**
> - [#2509](https://github.com/e2e-inc/e2e/pull/2509) [`dcfa0b5`](https://github.com/e2e-inc/e2e/commit/dcfa0b503717879865ee532a345357fbde2132b6) Thanks [@leninworld](https://github.com/leninworld)! - Device providers now get the installed agent-device version in `agentDeviceVersion`, including one forced by a package-manager override. With TestMu or Revyl, the provider plugin must then match that installed version.

### [@e2e-dev/e2b@0.0.4](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.4)
<sub>2026-11-30 · today</sub>

> **Patch Changes**
> - [#2304](https://github.com/e2e-inc/e2e/pull/2304) [`342e95a`](https://github.com/e2e-inc/e2e/commit/342e95abebc188d7ee553b16643c9dac5cdcae50) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump `agent-device`, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.43, `@vitest/expect` to 5.1.2, and `@agentclientprotocol/sdk` to 2.12.0.
> - [#2319](https://github.com/e2e-inc/e2e/pull/2319) [`5cb53be`](https://github.com/e2e-inc/e2e/commit/5cb53be2dfae7fb1d068c06b205cf3b7bce749b3) Thanks [@thymikee](https://github.com/thymikee)! - Use agent-device 0.21.44's ref formatter when pinning snapshot targets so interactions follow the installed SDK's live-ref grammar. Keep the hosted providers' SDKs and plugins on that version. E2B requires mobile 0.12.10 or newer so its client and the SDK installed in its sandbox match.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [fix(mobile): keep a provider's configuration error as INVALID_CONFIG …](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) | okwasniewski |
| 2026-11-30 | [chore: version packages (#2298)](https://github.com/e2e-inc/e2e/commit/c0ba2b45d849acfbcb2321ea6cfcb005ed044dfe) | github-actions[bot] |
| 2026-11-30 | [docs(electron): shorten the guide and drop the engine lessons section…](https://github.com/e2e-inc/e2e/commit/424a7c8e041265529cc4a5ebc27b3f578b63c56e) | okwasniewski |
| 2026-11-30 | [docs(examples): add the e2e-electron example (ENG-1586) (#2551)](https://github.com/e2e-inc/e2e/commit/2b4ec2f474f293c8e4988469ad1d92fed4b4485a) | kacperkapusciak |
| 2026-11-30 | [fix(electron): report why a launch failed, and launch past macOS's re…](https://github.com/e2e-inc/e2e/commit/8b379ebacae60754aea7e0bb67ddb00e0c1b088e) | kdy1 |
| 2026-11-30 | [chore(electron): release the Electron engine as 0.1.0 (#2552)](https://github.com/e2e-inc/e2e/commit/10ab7c970f70784b10b4f7276f5e85d3f012e4fb) | okwasniewski |
| 2026-11-30 | [fix(electron): read a hidden control's disabled, checked, and selecte…](https://github.com/e2e-inc/e2e/commit/04bfd4143bdf5a4a4ec598daf175cc74ba80d5fc) | kdy1 |
| 2026-11-30 | [feat(examples): add with-electron (ENG-1585) (#2547)](https://github.com/e2e-inc/e2e/commit/1ff6915f8a9cd8d87839bc792d56e462370ce378) | kacperkapusciak |
| 2026-11-30 | [fix(electron): download the Electron binary one process at a time (#2…](https://github.com/e2e-inc/e2e/commit/3f81c69f925b327e18188ed0f0fb4c88fbab9c48) | michal-e2e |
| 2026-11-30 | [fix(mobile): report the installed agent-device version to device prov…](https://github.com/e2e-inc/e2e/commit/dcfa0b503717879865ee532a345357fbde2132b6) | leninworld |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
