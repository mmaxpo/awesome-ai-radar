# e2e-inc/e2e

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/e2e-inc/e2e)

> e2e (e2e.com) is an open source testing framework for web, mobile and desktop. Use precise locators, plain-language steps, or mix both in one test.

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
| ⭐ **Stars** | 15.5k |
| 🍴 **Forks** | 923 |
| 🐞 **Open issues + PRs** | [250](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 85% · Rust 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 187.0 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1)
<sub>2026-12-02 · 1mo ago</sub>

> **Patch Changes**
> - [#2471](https://github.com/e2e-inc/e2e/pull/2471) [`e914d16`](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) Thanks [@michal-e2e](https://github.com/michal-e2e)! - Replay now fills a `unique()` parameter from the correct path even when the path contains pipes, closing braces, or line breaks. Steps whose marked paths contain `|` or `}}`, or end in `}`, get a new cache key. Run once in `read-write` mode to record them again. Until then, `--strict-cache` runs those steps live.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `@e2e-dev/core/engine` exports `isE2EError`, which recognises a runner error from any copy of `@e2e-dev/core`, so an engine carries no copy of the check.
> - [#2587](https://github.com/e2e-inc/e2e/pull/2587) [`1a484a7`](https://github.com/e2e-inc/e2e/commit/1a484a706dfd1485ba5c66d8cb70ce98184fc17b) Thanks [@madhusudanpatnaik](https://github.com/madhusudanpatnaik)! - A folder whose name starts with two dots, such as `..cache` or `..reports`, counts as inside its parent when the run checks `output` and `cache.dir`. A `cache.dir` under `<output>/results/..cache` is refused instead of accepted and then deleted with the results, and an `output` of `..reports` is accepted.
> - [#2563](https://github.com/e2e-inc/e2e/pull/2563) [`d1860bf`](https://github.com/e2e-inc/e2e/commit/d1860bf6098e38fbdd5c6416593d03fabef30497) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A test whose timeout arrives while a step waits on the app, a `waitFor` for example, is reported as `timed-out` with the step cancelled. The engine call under the step ends at the test deadline too, and when it ended a moment ahead of the timeout the test was reported as `failed` with `operation timed out` instead. A `beforeAll` or `afterEach` hook and a fixture teardown report their own timeout the same way.

### [@e2e-dev/limrun@0.2.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.9)
<sub>2026-12-02 · 1mo ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/e2b@0.0.5](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.5)
<sub>2026-12-02 · 1mo ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/mobile@0.13.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/mobile%400.13.1)
<sub>2026-12-02 · 1mo ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A device provider whose `acquire` or `release` throws a `ConfigurationError` now fails the run with that error's code (for example `INVALID_CONFIG`, exit code 2) instead of `ENGINE_FAILURE` (exit code 3). The message still names the provider.

### [@e2e-dev/testmu@0.0.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.9)
<sub>2026-12-02 · 1mo ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [perf(mobile-experimental): speed up iPhone session opens and prune ru…](https://github.com/e2e-inc/e2e/commit/33bcd3d478f5c19c9d12d4b53ed0b3959968e5b3) | okwasniewski |
| 2027-01-02 | [fix(mobile-experimental): read Android model and legacy qemu props (#…](https://github.com/e2e-inc/e2e/commit/073107f282602708f2c585fabc9381be55ea9269) | okwasniewski |
| 2027-01-02 | [fix(mobile-experimental): map closed sessions to INVALID_STATE (#5013)](https://github.com/e2e-inc/e2e/commit/c804e69787c958ab83b77eae46435ef9496580f3) | okwasniewski |
| 2027-01-02 | [fix(mobile-experimental): treat custom-action bottom sheets as covers…](https://github.com/e2e-inc/e2e/commit/449e0d029ab193cc162bff974cb8d46b3f4b0534) | okwasniewski |
| 2027-01-02 | [fix(mobile-experimental): accept foreign top activity in app's own ta…](https://github.com/e2e-inc/e2e/commit/c2bc32a255c9d2cea0c7490a5394b996a825cedd) | okwasniewski |
| 2027-01-02 | [perf(mobile-experimental): capture iPhone video frames directly from …](https://github.com/e2e-inc/e2e/commit/8ca668b52cfe465ca57e278e0bf14ff623eb4036) | okwasniewski |
| 2027-01-02 | [fix(expect): show buffer, search param, header, and form data content…](https://github.com/e2e-inc/e2e/commit/d0bc4272ca6ff47b97aee4861c9d0c925f71a4b9) | privanindivan |
| 2027-01-02 | [docs(pt): sync upgrading and 4 more pages with English (#4894)](https://github.com/e2e-inc/e2e/commit/ec4c091e572fdb094c203117e83f8399203a9242) | eriveltonelias |
| 2027-01-02 | [feat!: report busy mobile devices with DEVICE_BUSY error code (#5014)](https://github.com/e2e-inc/e2e/commit/6af4ab371cb839540207508f630de89f6cb4ef2a) | okwasniewski |
| 2027-01-02 | [refactor(mobile-experimental)!: remove unused wire and masking fields…](https://github.com/e2e-inc/e2e/commit/0f670b3ba92025977ed2e7db7e4a548c733f6f90) | okwasniewski |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
