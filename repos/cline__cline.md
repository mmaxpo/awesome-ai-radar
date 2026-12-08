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
| ⭐ **Stars** | 72.1k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/cline/cline/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-07-06 |
| 📦 **Latest release** | [v4.1.28](https://github.com/cline/cline/releases/tag/v4.1.28) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 624.8 MB |
| 🌐 **Website** | https://cline.bot |

## 📦 Recent releases

### [v4.1.28](https://github.com/cline/cline/releases/tag/v4.1.28)
<sub>2026-11-26 · 12d ago</sub>

> **Changed**
> - Refreshed the model catalog. The OpenAI provider no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions. Adds the Concentrate and Prima Labs providers.
> - The third-party license notices in the extension package now cover software that was missing from the list.
> - Internal telemetry cleanup.
> **Full Changelog**: https://github.com/cline/cline/compare/v4.1.27...v4.1.28

### [desktop-v0.0.51](https://github.com/cline/cline/releases/tag/desktop-v0.0.51) — Desktop v0.0.51
<sub>2026-11-26 · 12d ago</sub>

> - Refreshed the model catalog. The OpenAI provider no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions. Adds the Concentrate and Prima Labs providers
> - The third-party notices in Settings → About now cover software that was missing from the list
> - Internal telemetry cleanup
> **Full Changelog**: https://github.com/cline/cline/compare/desktop-v0.0.50...desktop-v0.0.51

### [cli-v3.0.76](https://github.com/cline/cline/releases/tag/cli-v3.0.76) — CLI v3.0.76
<sub>2026-11-26 · 12d ago</sub>

> - The npm package now ships one `THIRD_PARTY_NOTICES.txt` at its root that covers every platform binary
> - Refreshed the bundled model catalog. The OpenAI picker no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions
> - Internal telemetry cleanup
> **Full Changelog**: https://github.com/cline/cline/compare/cli-v3.0.75...cli-v3.0.76

### [sdk/sdk/v0.2.2](https://github.com/cline/cline/releases/tag/sdk/sdk/v0.2.2) — SDK v0.2.2
<sub>2026-11-26 · 12d ago</sub>

> - Internal telemetry cleanup. Some telemetry helper exports were removed from `@cline/llms`, `@cline/shared` and `@cline/core`, and `@cline/llms` has fewer dependencies
> - `writeGlobalSettings`, `setTelemetryOptOutGlobally` and `setAutoUpdateEnabledGlobally` no longer take an options argument
> - Refreshed the bundled model catalog. It adds the `concentrate` and `primalabs` providers and changes the default model for 28 providers. OpenAI ids the upstream catalog now marks deprecated are no longer listed: `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `gpt-5.1`, `gpt-5.3-codex`, `gpt-5.3-codex-spark`, `gpt-5.4-nano`, `gpt-image-2`, `o3` and `o3-pro`. `MiniMax-M3` is no longer listed on the MiniMax coding plans
> **Full Changelog**: https://github.com/cline/cline/compare/sdk/sdk/v0.2.1...sdk/sdk/v0.2.2

### [v4.1.27](https://github.com/cline/cline/releases/tag/v4.1.27)
<sub>2026-11-21 · 17d ago</sub>

> **Added**
> - LM Studio settings have an API key field, for servers with "Require Authentication" turned on.
> - The MCP tab shows a "read-only" badge on tools whose server declares them read-only.
> - The Account view has a Privacy settings link to the Cline web app's data-use preferences.
> - The extension package now includes its third-party license notices.
> **Changed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [security(desktop): next 16.2.11 -> ~16.4.6 (re-cut of #15580) (#15966)](https://github.com/cline/cline/commit/9155ccd0c60f7bde01d3eb1b395b7b90281b02de) | Myrcurial |
| 2026-12-08 | [security(docs): fast-uri >=3.1.9 and fast-xml-parser >=5.12.0 floors …](https://github.com/cline/cline/commit/10957cd0dc3ead831bd08a5e0992c4328b15bab3) | Myrcurial |
| 2026-12-08 | [fix(llms): advance Bedrock prompt-cache checkpoint through tool resul…](https://github.com/cline/cline/commit/75adcab4a285887c56c493a99cd2461eec07226e) | saoudrizwan |
| 2026-12-08 | [fix(llms): keep Anthropic prompt cache advancing through tool loops (…](https://github.com/cline/cline/commit/c4488b457cec4cb00d748003224fdcd2fbaba888) | saoudrizwan |
| 2026-12-08 | [Ask before starting Cline in a folder that is not trusted (CLI, deskt…](https://github.com/cline/cline/commit/c45776bbee79afa5f4e639fb4f8a5c09c122ec5b) | saoudrizwan |
| 2026-12-07 | [fix(core): expose skill descriptions and reference roots (#16014)](https://github.com/cline/cline/commit/1abc0b82a45a9fe76e72573aaa323e6167a8fbfa) | abeatrix |
| 2026-12-01 | [Ship third-party notices in the JetBrains standalone package (#15892)](https://github.com/cline/cline/commit/fa6a3452b84b64cf6b04c59aebdb42f1386c540a) | BarreiroT |
| 2026-11-28 | [fix third party notices (#15886)](https://github.com/cline/cline/commit/d92f9393acec3f7f6d8b2bdf59f2c7e1d23ccb87) | BarreiroT |
| 2026-11-26 | [chore(vscode): release v4.1.28](https://github.com/cline/cline/commit/cbc7d1419a74464c622117a740fdfe87a5e0a7b2) | saoudrizwan |
| 2026-11-26 | [chore(desktop): release v0.0.51](https://github.com/cline/cline/commit/aa6e19157ffa709c37787f30c52ba37efcfd1120) | saoudrizwan |

[See all commits ↗](https://github.com/cline/cline/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cline/cline.git
```
