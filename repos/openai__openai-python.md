# openai/openai-python

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openai/openai-python)

> The official Python library for the OpenAI API

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Official OpenAI Python library |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 32.3k |
| 🍴 **Forks** | 5.8k |
| 🐞 **Open issues + PRs** | [53](https://github.com/openai/openai-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `openai` `python` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v3.67.0](https://github.com/openai/openai-python/releases/tag/v3.67.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 32.3 MB |
| 🌐 **Website** | https://pypi.org/project/openai/ |

## 📦 Recent releases

### [v3.67.0](https://github.com/openai/openai-python/releases/tag/v3.67.0)
<sub>2026-12-11 · today</sub>

> **[3.67.0](https://github.com/openai/openai-python/compare/v3.66.0...v3.67.0) (2026-12-11)**
> **Features**
> * **api:** add GPT-6.3 Astra to Responses and Chat Completions ([ecdc740](https://github.com/openai/openai-python/commit/ecdc740dbc468a3e85192e12d1655c3fa1aa3789))
> * **api:** add hosted and client-side video reads ([ecdc740](https://github.com/openai/openai-python/commit/ecdc740dbc468a3e85192e12d1655c3fa1aa3789))
> * **api:** add organization and project text watermarking settings ([#4398](https://github.com/openai/openai-python/issues/4398)) ([9a64cf7](https://github.com/openai/openai-python/commit/9a64cf702e6b0b450aacb4a4d203071830960248))
> * **api:** add persistent reasoning and clock tools to Responses ([ecdc740](https://github.com/openai/openai-python/commit/ecdc740dbc468a3e85192e12d1655c3fa1aa3789))
> …

### [v3.66.0](https://github.com/openai/openai-python/releases/tag/v3.66.0)
<sub>2026-12-07 · 4d ago</sub>

> **[3.66.0](https://github.com/openai/openai-python/compare/v3.65.0...v3.66.0) (2026-12-07)**
> **Features**
> * **api:** add moderation options to image edits ([#4380](https://github.com/openai/openai-python/issues/4380)) ([22bb481](https://github.com/openai/openai-python/commit/22bb48120f0835d23f049e198f95dcb29d982c2f))
> * **api:** add subagent token usage ([#4373](https://github.com/openai/openai-python/issues/4373)) ([1dc6f02](https://github.com/openai/openai-python/commit/1dc6f02f737e442ba0351fe71f1bb3a5c5c1b82a))
> * **api:** support cyber access programs on agent sessions ([#4378](https://github.com/openai/openai-python/issues/4378)) ([05bd7a3](https://github.com/openai/openai-python/commit/05bd7a3cf813353cb0f76355fea2cc346dcc6e6a))
> * **websockets:** add opt-in SDK errors on connect ([#4386](https://github.com/openai/openai-python/issues/4386)) ([5dd0459](https://github.com/openai/openai-python/commit/5dd04591037ecc036cdec7dafca4c2010996538f))
> …

### [v3.65.0](https://github.com/openai/openai-python/releases/tag/v3.65.0)
<sub>2026-12-05 · 6d ago</sub>

> **[3.65.0](https://github.com/openai/openai-python/compare/v3.64.0...v3.65.0) (2026-12-05)**
> **Features**
> * **api:** group Completions usage and costs by completion window ([#4376](https://github.com/openai/openai-python/issues/4376)) ([0a8da2d](https://github.com/openai/openai-python/commit/0a8da2d33b9139793c8b542f2034becacdc53deb))

### [v3.64.0](https://github.com/openai/openai-python/releases/tag/v3.64.0)
<sub>2026-12-05 · 6d ago</sub>

> **[3.64.0](https://github.com/openai/openai-python/compare/v3.63.0...v3.64.0) (2026-12-05)**
> **⚠ BREAKING CHANGES**
> * **api:** Type checkers can flag direct `provider.region` access even for bucket-only callers. At runtime, reading it on a custom endpoint raises `AttributeError`. Check `provider.type != "custom_endpoint"` first. ([#4374](https://github.com/openai/openai-python/issues/4374))
> **Features**
> * **api:** add memory and history to beta agents ([#4372](https://github.com/openai/openai-python/issues/4372)) ([cc52701](https://github.com/openai/openai-python/commit/cc52701034dd9843c84640415604e03a47b2a8d1))
> * **api:** add model and token category to organization costs ([#4365](https://github.com/openai/openai-python/issues/4365)) ([43b6ff6](https://github.com/openai/openai-python/commit/43b6ff60b2751dcb25167d6b010e603d31b9b5b0))
> …

### [v3.63.0](https://github.com/openai/openai-python/releases/tag/v3.63.0)
<sub>2026-12-03 · 8d ago</sub>

> **[3.63.0](https://github.com/openai/openai-python/compare/v3.62.2...v3.63.0) (2026-12-03)**
> **Features**
> * **api:** support monthly spend limits on project API keys ([#4366](https://github.com/openai/openai-python/issues/4366)) ([83f5849](https://github.com/openai/openai-python/commit/83f5849fc7948c9fd72a16de1f55b810780554d3))
> **Chores**
> * **api:** clarify blocking agent context compaction ([#4361](https://github.com/openai/openai-python/issues/4361)) ([f0ec4f9](https://github.com/openai/openai-python/commit/f0ec4f94f93a110a72b8c991fd1f3155322bf957))
> * **api:** clarify environment file uploads and model examples ([#4364](https://github.com/openai/openai-python/issues/4364)) ([ccc5732](https://github.com/openai/openai-python/commit/ccc573291d5830c1cb4a8991edf104a3ea171cf9))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [release: 3.67.0 (#4387)](https://github.com/openai/openai-python/commit/483af36fe85320b20a20b4d59710e2787c0ca488) | openai-sdks[bot] |
| 2026-12-11 | [feat(api): add GPT-6.3 Astra, media, persistent reasoning and Healthc…](https://github.com/openai/openai-python/commit/ecdc740dbc468a3e85192e12d1655c3fa1aa3789) | marcuswood-oai |
| 2026-12-11 | [feat(api): add organization and project text watermarking settings (#…](https://github.com/openai/openai-python/commit/9a64cf702e6b0b450aacb4a4d203071830960248) | jbeckwith-oai |
| 2026-12-11 | [chore(api): use native constants for more fixed schema values (#4396)](https://github.com/openai/openai-python/commit/cdf455a50c579c4a5ee279d627a138828e1db2b3) | dpiet-oai |
| 2026-12-09 | [feat(api): expose image model IDs in responses (#4391)](https://github.com/openai/openai-python/commit/5c20f8bd4d071acec2af5d793534944cd8c0b201) | dpiet-oai |
| 2026-12-08 | [chore(api): clarify invite roles and image context compression (#4390)](https://github.com/openai/openai-python/commit/2441cae4ec82c44782dfb392c57818489028784a) | dpiet-oai |
| 2026-12-08 | [chore(api): use native constants for fixed schema values (#4389)](https://github.com/openai/openai-python/commit/687d4edfbe0b5a433a562b3ab9e5a1a77e7509c2) | dpiet-oai |
| 2026-12-08 | [chore(api): fix the Ruby ChatKit thread deletion example (#4388)](https://github.com/openai/openai-python/commit/f808e42350113d7b83caec95d66f34b0c104656e) | dpiet-oai |
| 2026-12-07 | [chore(api): mask the signing secret in the external storage example (…](https://github.com/openai/openai-python/commit/606208213935df7e5c6cea1f23547fc78d42bb9f) | dpiet-oai |
| 2026-12-07 | [release: 3.66.0 (#4379)](https://github.com/openai/openai-python/commit/bad7d98b0ae4702a5ce4c7db48552fca25637095) | openai-sdks[bot] |

[See all commits ↗](https://github.com/openai/openai-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-python.git
```
