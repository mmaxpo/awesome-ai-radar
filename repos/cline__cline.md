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
| ⭐ **Stars** | 72.2k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/cline/cline/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-07-06 |
| 📦 **Latest release** | [v4.1.28](https://github.com/cline/cline/releases/tag/v4.1.28) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 624.9 MB |
| 🌐 **Website** | https://cline.bot |

## 📦 Recent releases

### [v4.1.28](https://github.com/cline/cline/releases/tag/v4.1.28)
<sub>2026-11-26 · 14d ago</sub>

> **Changed**
> - Refreshed the model catalog. The OpenAI provider no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions. Adds the Concentrate and Prima Labs providers.
> - The third-party license notices in the extension package now cover software that was missing from the list.
> - Internal telemetry cleanup.
> **Full Changelog**: https://github.com/cline/cline/compare/v4.1.27...v4.1.28

### [desktop-v0.0.51](https://github.com/cline/cline/releases/tag/desktop-v0.0.51) — Desktop v0.0.51
<sub>2026-11-26 · 14d ago</sub>

> - Refreshed the model catalog. The OpenAI provider no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions. Adds the Concentrate and Prima Labs providers
> - The third-party notices in Settings → About now cover software that was missing from the list
> - Internal telemetry cleanup
> **Full Changelog**: https://github.com/cline/cline/compare/desktop-v0.0.50...desktop-v0.0.51

### [cli-v3.0.76](https://github.com/cline/cline/releases/tag/cli-v3.0.76) — CLI v3.0.76
<sub>2026-11-26 · 14d ago</sub>

> - The npm package now ships one `THIRD_PARTY_NOTICES.txt` at its root that covers every platform binary
> - Refreshed the bundled model catalog. The OpenAI picker no longer lists ids the upstream catalog marks deprecated, including `gpt-4o`, `gpt-4.1`, `gpt-5`, `gpt-5-mini`, `gpt-5.1`, `gpt-5.3-codex`, `o3` and `o3-pro`. `gpt-5.3-codex-spark` is no longer listed for ChatGPT subscriptions
> - Internal telemetry cleanup
> **Full Changelog**: https://github.com/cline/cline/compare/cli-v3.0.75...cli-v3.0.76

### [sdk/sdk/v0.2.2](https://github.com/cline/cline/releases/tag/sdk/sdk/v0.2.2) — SDK v0.2.2
<sub>2026-11-26 · 14d ago</sub>

> - Internal telemetry cleanup. Some telemetry helper exports were removed from `@cline/llms`, `@cline/shared` and `@cline/core`, and `@cline/llms` has fewer dependencies
> - `writeGlobalSettings`, `setTelemetryOptOutGlobally` and `setAutoUpdateEnabledGlobally` no longer take an options argument
> - Refreshed the bundled model catalog. It adds the `concentrate` and `primalabs` providers and changes the default model for 28 providers. OpenAI ids the upstream catalog now marks deprecated are no longer listed: `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `gpt-5.1`, `gpt-5.3-codex`, `gpt-5.3-codex-spark`, `gpt-5.4-nano`, `gpt-image-2`, `o3` and `o3-pro`. `MiniMax-M3` is no longer listed on the MiniMax coding plans
> **Full Changelog**: https://github.com/cline/cline/compare/sdk/sdk/v0.2.1...sdk/sdk/v0.2.2

### [v4.1.27](https://github.com/cline/cline/releases/tag/v4.1.27)
<sub>2026-11-21 · 19d ago</sub>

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
| 2026-12-09 | [First class local model support and new onboarding option (#15994)](https://github.com/cline/cline/commit/271201e0432e841a32e04ed4b00ee95d75cf7624) | saoudrizwan |
| 2026-12-08 | [fix(core): keep structured tool results in compaction summaries (#15551)](https://github.com/cline/cline/commit/6e5075d51d5a4237f11b058e8500a24b58ab5366) | mk-0 |
| 2026-12-08 | [fix(vscode): stop yanking the chat to the bottom after keyboard scrol…](https://github.com/cline/cline/commit/571f041b952b9058ffc470d60f80d7198d01f366) | saoudrizwan |
| 2026-12-08 | [fix(core): keep the skill root out of derived session titles (#16029)](https://github.com/cline/cline/commit/6b97108babb882229f4f134ff3cd75f248998fa0) | saoudrizwan |
| 2026-12-08 | [security(llms): vendor the Dify provider so published @cline/llms sto…](https://github.com/cline/cline/commit/0671eee43f724187c0d081e29db19d2081bce6ea) | Myrcurial |
| 2026-12-08 | [security(desktop): next 16.2.11 -> ~16.4.6 (re-cut of #15580) (#15966)](https://github.com/cline/cline/commit/9155ccd0c60f7bde01d3eb1b395b7b90281b02de) | Myrcurial |
| 2026-12-08 | [security(docs): fast-uri >=3.1.9 and fast-xml-parser >=5.12.0 floors …](https://github.com/cline/cline/commit/10957cd0dc3ead831bd08a5e0992c4328b15bab3) | Myrcurial |
| 2026-12-08 | [fix(llms): advance Bedrock prompt-cache checkpoint through tool resul…](https://github.com/cline/cline/commit/75adcab4a285887c56c493a99cd2461eec07226e) | saoudrizwan |
| 2026-12-08 | [fix(llms): keep Anthropic prompt cache advancing through tool loops (…](https://github.com/cline/cline/commit/c4488b457cec4cb00d748003224fdcd2fbaba888) | saoudrizwan |
| 2026-12-08 | [Ask before starting Cline in a folder that is not trusted (CLI, deskt…](https://github.com/cline/cline/commit/c45776bbee79afa5f4e639fb4f8a5c09c122ec5b) | saoudrizwan |

[See all commits ↗](https://github.com/cline/cline/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cline/cline.git
```
