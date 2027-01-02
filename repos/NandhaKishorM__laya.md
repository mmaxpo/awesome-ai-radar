# NandhaKishorM/laya

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NandhaKishorM/laya)

> Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router that picks the right checkpoint per request.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Fast one-pass decision engine: yes/no, choice and score over any text, 100+ languages |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 36.6k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [115](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 47% · Java 12% · Rust 11% · C# 10% · TypeScript 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.7.2](https://github.com/NandhaKishorM/laya/releases/tag/v0.7.2) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 29.0 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.7.2](https://github.com/NandhaKishorM/laya/releases/tag/v0.7.2)
<sub>2027-01-02 · today</sub>

> **If you calibrated with `option_order`, calibrate again after upgrading.** Before 0.7.2 a score could be recorded against the wrong option (#1812).
> **What's Changed**
> * fix(ci): distinguish a single optional audit finding from a failed scan by @bujishx in https://github.com/NandhaKishorM/laya/pull/1815
> * docs(readme): link vegaml.ai and state vision at top of README by @NandhaKishorM in https://github.com/NandhaKishorM/laya/pull/1820
> * fix(laya-ts): apply decideBatch confidence thresholds before end hooks by @GoldArowana in https://github.com/NandhaKishorM/laya/pull/1801
> * perf(ts): avoid quadratic question grouping in Router.predictBatch by @xinpingzh in https://github.com/NandhaKishorM/laya/pull/1803
> …

### [v0.7.1](https://github.com/NandhaKishorM/laya/releases/tag/v0.7.1)
<sub>2026-12-29 · 4d ago</sub>

> **What's Changed**
> * fix(agno): forward task and lang_guess to remote decisions by @xqnode in https://github.com/NandhaKishorM/laya/pull/1685
> * feat(dotnet): language detection diagnostics and the batch sort report by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1634
> * feat(rust): language detection diagnostics and the batch sort report by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1635
> * feat(dotnet): prediction hooks on the engine by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1636
> * feat(rust): prediction hooks on the engine by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1637
> …

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 23d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 25d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 1mo ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [chore(release): laya 0.7.2](https://github.com/NandhaKishorM/laya/commit/15546aa3ef325fce31a319b7169f49b3bfb6047e) | NandhaKishorM |
| 2027-01-01 | [feat(dotnet,rust,ts): load calibration on a built engine (#1791)](https://github.com/NandhaKishorM/laya/commit/8d230a817dfd164c258ce392f9c9c75dff4528e6) | kevin-gatimu |
| 2027-01-01 | [fix(java): ignore lang_temperatures in the checkpoint config, as Pyth…](https://github.com/NandhaKishorM/laya/commit/4267b16e767044a3291cfa914e449f5cebae32c7) | kevin-gatimu |
| 2027-01-01 | [feat(java): per-call token budgets, routing block, lang_temperatures …](https://github.com/NandhaKishorM/laya/commit/6abe0513a42573adc5b05eecf61623daaa6c7630) | kevin-gatimu |
| 2027-01-01 | [feat(java): match Python's Router hooks and run hooks on predictLong …](https://github.com/NandhaKishorM/laya/commit/180c2594c66a51fefefebf7aacd4a9bc28679c7e) | kevin-gatimu |
| 2027-01-01 | [feat(java): SHA-256 digest checks, route_batch and explain (#1788)](https://github.com/NandhaKishorM/laya/commit/3159e03d35c66e1234f9f51841563385f22b025b) | kevin-gatimu |
| 2027-01-01 | [feat(java): per-call hooks and register/unregister on the Router (#1787)](https://github.com/NandhaKishorM/laya/commit/f07fa4e8626773e9ecd60a922463198d1474a367) | kevin-gatimu |
| 2027-01-01 | [feat(java): add min_confidence to predict and predictBatch (#1785)](https://github.com/NandhaKishorM/laya/commit/a0583899df1580d747e4a0ea09b287aae9553691) | kevin-gatimu |
| 2027-01-01 | [ci(dotnet): hold one test engine at a time in the parity cells (#1800)](https://github.com/NandhaKishorM/laya/commit/0dc745553a54bd090ac1c1e5742c091b27682a0b) | kevin-gatimu |
| 2027-01-01 | [fix(ts): reject incomplete encoder vectors before shortlist pooling (…](https://github.com/NandhaKishorM/laya/commit/553f8182d3edc3e00d0d9042b5a453dd100859b1) | bujishx |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
