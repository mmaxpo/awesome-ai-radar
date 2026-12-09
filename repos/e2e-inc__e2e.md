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
| ⭐ **Stars** | 14.9k |
| 🍴 **Forks** | 850 |
| 🐞 **Open issues + PRs** | [155](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 96% · Rust 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 154.6 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1)
<sub>2026-12-02 · 7d ago</sub>

> **Patch Changes**
> - [#2471](https://github.com/e2e-inc/e2e/pull/2471) [`e914d16`](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) Thanks [@michal-e2e](https://github.com/michal-e2e)! - Replay now fills a `unique()` parameter from the correct path even when the path contains pipes, closing braces, or line breaks. Steps whose marked paths contain `|` or `}}`, or end in `}`, get a new cache key. Run once in `read-write` mode to record them again. Until then, `--strict-cache` runs those steps live.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `@e2e-dev/core/engine` exports `isE2EError`, which recognises a runner error from any copy of `@e2e-dev/core`, so an engine carries no copy of the check.
> - [#2587](https://github.com/e2e-inc/e2e/pull/2587) [`1a484a7`](https://github.com/e2e-inc/e2e/commit/1a484a706dfd1485ba5c66d8cb70ce98184fc17b) Thanks [@madhusudanpatnaik](https://github.com/madhusudanpatnaik)! - A folder whose name starts with two dots, such as `..cache` or `..reports`, counts as inside its parent when the run checks `output` and `cache.dir`. A `cache.dir` under `<output>/results/..cache` is refused instead of accepted and then deleted with the results, and an `output` of `..reports` is accepted.
> - [#2563](https://github.com/e2e-inc/e2e/pull/2563) [`d1860bf`](https://github.com/e2e-inc/e2e/commit/d1860bf6098e38fbdd5c6416593d03fabef30497) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A test whose timeout arrives while a step waits on the app, a `waitFor` for example, is reported as `timed-out` with the step cancelled. The engine call under the step ends at the test deadline too, and when it ended a moment ahead of the timeout the test was reported as `failed` with `operation timed out` instead. A `beforeAll` or `afterEach` hook and a fixture teardown report their own timeout the same way.

### [@e2e-dev/limrun@0.2.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.9)
<sub>2026-12-02 · 7d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/e2b@0.0.5](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.5)
<sub>2026-12-02 · 7d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/mobile@0.13.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/mobile%400.13.1)
<sub>2026-12-02 · 7d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A device provider whose `acquire` or `release` throws a `ConfigurationError` now fails the run with that error's code (for example `INVALID_CONFIG`, exit code 2) instead of `ENGINE_FAILURE` (exit code 3). The message still names the provider.

### [@e2e-dev/testmu@0.0.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.9)
<sub>2026-12-02 · 7d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [docs(examples): add the e2e-software-factory example (#2860)](https://github.com/e2e-inc/e2e/commit/b6cd5ce57b6b28ab4221176b57515936b4a84791) | kacperkapusciak |
| 2026-12-09 | [fix(web): judge file app frames by the document read (ENG-1509) (#2746)](https://github.com/e2e-inc/e2e/commit/9dbe1d536536d3f7e2728f219c13764127567d2e) | KrzysztofMoch |
| 2026-12-09 | [fix(desktop): refuse input to a window a dialog has disabled on windo…](https://github.com/e2e-inc/e2e/commit/3ffe92b89fa0492392386babb9faa90c5f627e32) | kunalgoesbyken |
| 2026-12-09 | [docs(config): clarify when app operations need a base URL (#2710)](https://github.com/e2e-inc/e2e/commit/a658d583633c4b54114dd609e8cf948da2fa7d6c) | Cynnamoroll |
| 2026-12-09 | [fix(smol): require an attempt ID before booting a machine (#2847)](https://github.com/e2e-inc/e2e/commit/3e473277842a24928ff8700261d5867ecda3fc44) | okwasniewski |
| 2026-12-09 | [fix(bidi): register the shared reader init scripts (#2840)](https://github.com/e2e-inc/e2e/commit/ac06727631edca98184bd40e3add49a4cd73b76e) | okwasniewski |
| 2026-12-09 | [feat(cache): replay read-only project tools by output digest (#2659)](https://github.com/e2e-inc/e2e/commit/571968038c43ec83f5ae6bbfff29fff544569d3e) | satya164 |
| 2026-12-09 | [refactor(bidi): trim DisposableStack polyfill to defer and dispose (#…](https://github.com/e2e-inc/e2e/commit/e0ef8b609b6e47c2e9084baaa866fc8481290113) | okwasniewski |
| 2026-12-09 | [refactor(e2e): drop dead branches in MCP test handoff and OAuth SSE (…](https://github.com/e2e-inc/e2e/commit/b5f50bae8bcc9130a016a8b556e1b1d6c016c301) | okwasniewski |
| 2026-12-09 | [refactor(core): drop pre-0.8 act arity check and type-only brand symb…](https://github.com/e2e-inc/e2e/commit/aa979dfaaeeeb14288f9a500a1963ff346378fdf) | okwasniewski |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
