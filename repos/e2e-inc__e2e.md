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
| ⭐ **Stars** | 15.2k |
| 🍴 **Forks** | 891 |
| 🐞 **Open issues + PRs** | [175](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 96% · Rust 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 166.4 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1)
<sub>2026-12-02 · 16d ago</sub>

> **Patch Changes**
> - [#2471](https://github.com/e2e-inc/e2e/pull/2471) [`e914d16`](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) Thanks [@michal-e2e](https://github.com/michal-e2e)! - Replay now fills a `unique()` parameter from the correct path even when the path contains pipes, closing braces, or line breaks. Steps whose marked paths contain `|` or `}}`, or end in `}`, get a new cache key. Run once in `read-write` mode to record them again. Until then, `--strict-cache` runs those steps live.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `@e2e-dev/core/engine` exports `isE2EError`, which recognises a runner error from any copy of `@e2e-dev/core`, so an engine carries no copy of the check.
> - [#2587](https://github.com/e2e-inc/e2e/pull/2587) [`1a484a7`](https://github.com/e2e-inc/e2e/commit/1a484a706dfd1485ba5c66d8cb70ce98184fc17b) Thanks [@madhusudanpatnaik](https://github.com/madhusudanpatnaik)! - A folder whose name starts with two dots, such as `..cache` or `..reports`, counts as inside its parent when the run checks `output` and `cache.dir`. A `cache.dir` under `<output>/results/..cache` is refused instead of accepted and then deleted with the results, and an `output` of `..reports` is accepted.
> - [#2563](https://github.com/e2e-inc/e2e/pull/2563) [`d1860bf`](https://github.com/e2e-inc/e2e/commit/d1860bf6098e38fbdd5c6416593d03fabef30497) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A test whose timeout arrives while a step waits on the app, a `waitFor` for example, is reported as `timed-out` with the step cancelled. The engine call under the step ends at the test deadline too, and when it ended a moment ahead of the timeout the test was reported as `failed` with `operation timed out` instead. A `beforeAll` or `afterEach` hook and a fixture teardown report their own timeout the same way.

### [@e2e-dev/limrun@0.2.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.9)
<sub>2026-12-02 · 16d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/e2b@0.0.5](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.5)
<sub>2026-12-02 · 16d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/mobile@0.13.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/mobile%400.13.1)
<sub>2026-12-02 · 16d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A device provider whose `acquire` or `release` throws a `ConfigurationError` now fails the run with that error's code (for example `INVALID_CONFIG`, exit code 2) instead of `ENGINE_FAILURE` (exit code 3). The message still names the provider.

### [@e2e-dev/testmu@0.0.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.9)
<sub>2026-12-02 · 16d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [ci: restore merge queue gates and allow low-risk agent self-merge (#3…](https://github.com/e2e-inc/e2e/commit/3dd4ad692bc211ddea598f618654289eeb97624f) | okwasniewski |
| 2026-12-19 | [feat(e2e)!: export AI traces through @e2e-dev/otel (#2802)](https://github.com/e2e-inc/e2e/commit/620d233fc69e55001113ebd5237407ffc89a4244) | okwasniewski |
| 2026-12-19 | [fix(core): warn when standalone artifact cleanup fails (#3083)](https://github.com/e2e-inc/e2e/commit/c62815482290774c2fd9153632f58941fe2b8423) | rajj28 |
| 2026-12-19 | [fix(e2e): reject unit-owned options on describes nested in serial gro…](https://github.com/e2e-inc/e2e/commit/25eb087150f5ecfa41bef7dd66df38ea7a73a311) | Unmesh100 |
| 2026-12-19 | [fix(cli): add up a repeated --reporter instead of keeping the last (#…](https://github.com/e2e-inc/e2e/commit/59f8e58d8d43f7b17f7d3643e197a45b684d37f6) | ardi-zanki |
| 2026-12-19 | [fix(core): observe again when screen.scrollTo finds a stale root (#3307)](https://github.com/e2e-inc/e2e/commit/0e7e2ab0b3f9f27697a926aaad71b4207b0885cd) | kunalgoesbyken |
| 2026-12-19 | [fix(mobile): confirm the checked state after check() and uncheck(), a…](https://github.com/e2e-inc/e2e/commit/eb0275765fb62ea386c1400f9828423c3fe9c2db) | karolkulesza |
| 2026-12-19 | [fix(mobile): read an iOS screen title from its top heading where the …](https://github.com/e2e-inc/e2e/commit/87ccc3c044c8999744022be0aebd7c24ba734ec2) | KayaanT |
| 2026-12-19 | [fix(dom): read shadow text through native getters on shadowed forms (…](https://github.com/e2e-inc/e2e/commit/0bb68dac791930bf05e955ba15948848a29b76b1) | okwasniewski |
| 2026-12-19 | [perf(web): skip CDP property lookup on frame-free document reads (#3412)](https://github.com/e2e-inc/e2e/commit/7ee04f5911870493ae1eaa01b8f5284280a35616) | Cynnamoroll |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
