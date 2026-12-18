# cline/cline

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cline/cline)

> Autonomous coding agent as an SDK, IDE extension, or CLI assistant.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Autonomous coding agent inside VS Code |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 72.3k |
| 🍴 **Forks** | 8.2k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/cline/cline/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-16 (yesterday) |
| 📅 **Created** | 2024-07-06 |
| 📦 **Latest release** | [v4.1.30](https://github.com/cline/cline/releases/tag/v4.1.30) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 625.9 MB |
| 🌐 **Website** | https://cline.bot |

## 📦 Recent releases

### [v4.1.30](https://github.com/cline/cline/releases/tag/v4.1.30)
<sub>2026-12-16 · yesterday</sub>

> **Fixed**
> - Tidied the notice about Cline credits and ClinePass ending. The popup has a smaller title and even spacing, and the refund policy link is now a sentence in the body. The banner is one clickable strip that links to the announcement.
> **Full Changelog**: https://github.com/cline/cline/compare/v4.1.29...v4.1.30

### [v4.1.29](https://github.com/cline/cline/releases/tag/v4.1.29)
<sub>2026-12-16 · yesterday</sub>

> **Added**
> - Settings has a **Local Models** tab for running models on this machine with Ollama or LM Studio. It shows your hardware, which runtimes are installed and running, your downloaded models, and recommended models with how well each fits. From there you can start the runtime, download, load, unload or delete a model, and switch Cline to it.
> - Local Models: each downloaded model has a context length slider, any model can be downloaded by name or by pasting a Hugging Face link, and the runtime's server URL and API key can be set from the tab.
> - Onboarding has a **Run local model** option.
> - Cline now asks before starting in a folder you haven't trusted, since a folder's rules, skills, hooks and plugins load automatically. In a multi-root window it asks about each folder, and hooks from an untrusted folder are not loaded.
> **Changed**
> …

### [desktop-v0.0.52](https://github.com/cline/cline/releases/tag/desktop-v0.0.52) — Desktop v0.0.52
<sub>2026-12-16 · yesterday</sub>

> - Local Models: downloaded models now come first and run from there. Each has a context length slider. You can download any model by name or by pasting a Hugging Face link, and catalog models link to their page
> - Local Models: set a runtime's server URL and API key from the page, under the runtime picker
> - Switching to a local model unloads the previous one first. On Ollama, the app now says when a model didn't load for lack of memory
> - Onboarding has a **Run local model** card that finishes setup and opens the Local Models page
> - Cline now asks before starting in a folder you haven't trusted, since a folder's rules, skills, hooks and plugins load automatically. The app's launch folder only becomes the default workspace if it is already trusted
> - Switching from a reasoning model to one without reasoning support now clears the thinking level. Before, Ollama rejected the run with `"<model>" does not support thinking` until the page was reloaded
> …

### [cli-v3.0.77](https://github.com/cline/cline/releases/tag/cli-v3.0.77) — CLI v3.0.77
<sub>2026-12-16 · yesterday</sub>

> - New `cline local` command for running models on this machine with Ollama or LM Studio. It shows your hardware, which runtimes are installed and running, your downloaded models, and recommended models with how well each fits. From there you can start the runtime, download, load, unload or delete a model, and switch Cline to it. `--json` or a non-terminal prints the same information
> - The same screen opens from `/settings` → Local models, and from Run local model in the first-run welcome menu
> - Cline now asks before starting in a folder you haven't trusted, since a folder's rules, skills, hooks and plugins load automatically. Non-interactive runs in an untrusted folder exit 1. Set `CLINE_TRUST_WORKSPACE=1` to allow them in CI and scripts
> - Skills: the model now sees each skill's description, and can resolve files a skill refers to relative to the skill's folder
> - Compaction summaries keep the output of `run_commands` and `read_files`. Before, the summarizer saw those results as empty
> - Anthropic and Bedrock: prompt caching now advances through tool loops, so long tool runs no longer re-send every turn uncached
> …

### [sdk/sdk/v0.2.3](https://github.com/cline/cline/releases/tag/sdk/sdk/v0.2.3) — SDK v0.2.3
<sub>2026-12-16 · yesterday</sub>

> - Local model management moved into the SDK. `@cline/core` exports `getLocalModelsStatus`, `LOCAL_RUNTIME_BACKENDS`, `startLocalModelPull` and `cancelLocalModelPull` for Ollama and LM Studio. `@cline/shared` exports `LOCAL_MODEL_CATALOG`, `evaluateLocalModelFit` and `getRecommendedLocalModel`. `@cline/core` now depends on `ollama`
> - `@cline/shared/storage` adds a trusted-folder allow list: `isWorkspaceTrusted`, `trustWorkspace` and `resolveTrustedWorkspacesPath`. Trust applies to the exact folder, not its children. Folders inside Cline's own directories are always trusted
> - The skills tool now lists each skill's description, and every skill's instructions start with a `<skill-root>` tag so the model can resolve the skill's relative paths. Before, only agent-plugin skills had it. Derived session titles skip the tag
> - Compaction summaries keep structured tool results such as `run_commands` and `read_files` output. Before, the summarizer saw them as empty. Nested image payloads are left out
> - Anthropic: the prompt cache now advances through tool loops. Before, every tool-result turn after the last user message was re-sent uncached
> - Bedrock: the prompt-cache checkpoint now advances through tool results
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [chore(vscode): release v4.1.30](https://github.com/cline/cline/commit/9989d14323e87ca176c90916100e9437751b9129) | saoudrizwan |
| 2026-12-16 | [fix(vscode): polish the Cline wind-down popup and banner (#16121)](https://github.com/cline/cline/commit/ef719ffd2d99624d31fd5fb00746731dc5d6b8e4) | saoudrizwan |
| 2026-12-16 | [chore(vscode): release v4.1.29](https://github.com/cline/cline/commit/6afebc6079f43c6b6454f28cdd1f5300a6d3556b) | saoudrizwan |
| 2026-12-16 | [chore(desktop): release v0.0.52](https://github.com/cline/cline/commit/353e68ab17fc0ef39b2921fa30707c00c5e52990) | saoudrizwan |
| 2026-12-16 | [chore(cli): release v3.0.77](https://github.com/cline/cline/commit/04dc845136b7f7fdaed5b094bd50f876ae677545) | saoudrizwan |
| 2026-12-16 | [chore(sdk): release v0.2.3](https://github.com/cline/cline/commit/e8c8aa2433fb94afbdb8924c483ed6f9bd8cd021) | saoudrizwan |
| 2026-12-16 | [docs: add the "Cline is joining Replit" page and make it the docs lan…](https://github.com/cline/cline/commit/1e51b34ce8fda462373f6fff013e188382dea1be) | saoudrizwan |
| 2026-12-16 | [Cline provider stages: pause sign-ups, purchases and Cloud; warn; rem…](https://github.com/cline/cline/commit/fb4d489086cf150049cb3713e13c764aa1d9184e) | maxpaulus43 |
| 2026-12-13 | [fix(desktop): clear a carried-over thinking level on models without r…](https://github.com/cline/cline/commit/df56020eed56a6f375e39f04746968d41d0b4df6) | saoudrizwan |
| 2026-12-11 | [chore(deps): override unzipper to 0.12 to drop unlicensed buffers and…](https://github.com/cline/cline/commit/e75f316da78292d15add2865b89eec8503f24b55) | jsimone |

[See all commits ↗](https://github.com/cline/cline/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cline/cline.git
```
