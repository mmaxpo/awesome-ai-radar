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
| ⭐ **Stars** | 15.4k |
| 🍴 **Forks** | 912 |
| 🐞 **Open issues + PRs** | [205](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 90% · Rust 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 175.1 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1)
<sub>2026-12-02 · 24d ago</sub>

> **Patch Changes**
> - [#2471](https://github.com/e2e-inc/e2e/pull/2471) [`e914d16`](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) Thanks [@michal-e2e](https://github.com/michal-e2e)! - Replay now fills a `unique()` parameter from the correct path even when the path contains pipes, closing braces, or line breaks. Steps whose marked paths contain `|` or `}}`, or end in `}`, get a new cache key. Run once in `read-write` mode to record them again. Until then, `--strict-cache` runs those steps live.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `@e2e-dev/core/engine` exports `isE2EError`, which recognises a runner error from any copy of `@e2e-dev/core`, so an engine carries no copy of the check.
> - [#2587](https://github.com/e2e-inc/e2e/pull/2587) [`1a484a7`](https://github.com/e2e-inc/e2e/commit/1a484a706dfd1485ba5c66d8cb70ce98184fc17b) Thanks [@madhusudanpatnaik](https://github.com/madhusudanpatnaik)! - A folder whose name starts with two dots, such as `..cache` or `..reports`, counts as inside its parent when the run checks `output` and `cache.dir`. A `cache.dir` under `<output>/results/..cache` is refused instead of accepted and then deleted with the results, and an `output` of `..reports` is accepted.
> - [#2563](https://github.com/e2e-inc/e2e/pull/2563) [`d1860bf`](https://github.com/e2e-inc/e2e/commit/d1860bf6098e38fbdd5c6416593d03fabef30497) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A test whose timeout arrives while a step waits on the app, a `waitFor` for example, is reported as `timed-out` with the step cancelled. The engine call under the step ends at the test deadline too, and when it ended a moment ahead of the timeout the test was reported as `failed` with `operation timed out` instead. A `beforeAll` or `afterEach` hook and a fixture teardown report their own timeout the same way.

### [@e2e-dev/limrun@0.2.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.9)
<sub>2026-12-02 · 24d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/e2b@0.0.5](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.5)
<sub>2026-12-02 · 24d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/mobile@0.13.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/mobile%400.13.1)
<sub>2026-12-02 · 24d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A device provider whose `acquire` or `release` throws a `ConfigurationError` now fails the run with that error's code (for example `INVALID_CONFIG`, exit code 2) instead of `ENGINE_FAILURE` (exit code 3). The message still names the provider.

### [@e2e-dev/testmu@0.0.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.9)
<sub>2026-12-02 · 24d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [perf(e2e): flush telemetry in a detached background process (#4364)](https://github.com/e2e-inc/e2e/commit/c2ed77b58b8955b449e2123ea1331cc5408a4a35) | okwasniewski |
| 2026-12-27 | [perf(desktop): read macOS snapshots with fewer accessibility requests…](https://github.com/e2e-inc/e2e/commit/633e6ff088597a7e5915a1b850c20834cc1dd5cd) | kblok |
| 2026-12-27 | [fix(mobile-experimental): fix gaps found by porting real app suites (…](https://github.com/e2e-inc/e2e/commit/54d353146fc88ca9e09619912b538e9b60849b80) | okwasniewski |
| 2026-12-26 | [fix(mobile-experimental): harden mobile input and recording cleanup (…](https://github.com/e2e-inc/e2e/commit/b5f24844c46c2bf780be88797c8df2babd24fc25) | okwasniewski |
| 2026-12-26 | [fix(mobile-experimental): hold a run's devices until it ends (#4358)](https://github.com/e2e-inc/e2e/commit/bb9268cb7225248f318d2070ddcca672306d9432) | okwasniewski |
| 2026-12-26 | [fix(mobile): clean up devices and report driver failures accurately (…](https://github.com/e2e-inc/e2e/commit/dd11c428463ca6a542f8d95bc428e65afcd62dbd) | okwasniewski |
| 2026-12-26 | [refactor(mobile-experimental): simplify the TypeScript layer (#4341)](https://github.com/e2e-inc/e2e/commit/793a898ee8c3fb6868397785fe5cb8e42057ec01) | okwasniewski |
| 2026-12-26 | [fix(core): keep billed usage on invalid judgment outputs (#4284)](https://github.com/e2e-inc/e2e/commit/9e9079935f3a5ad91b3570b93bda858c958125c1) | okwasniewski |
| 2026-12-26 | [fix(mobile): block taps covered by the iOS keyboard and dock (#3350)](https://github.com/e2e-inc/e2e/commit/8929d40a49455ed243f4bd7b99525f4a4a3b1682) | okwasniewski |
| 2026-12-26 | [ci: speed up spec, benchmark, and mobile workflows (#4281)](https://github.com/e2e-inc/e2e/commit/cb6cb051dde02c7790462e76f4995e1fae578ad5) | okwasniewski |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
