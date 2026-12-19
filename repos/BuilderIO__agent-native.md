# BuilderIO/agent-native

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/BuilderIO/agent-native)

> A framework for building agentic apps

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Apps that mix agent chat with traditional UI |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 7.9k |
| 🍴 **Forks** | 743 |
| 🐞 **Open issues + PRs** | [315](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/pinpoint@0.1.139](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/pinpoint%400.1.139) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 757.5 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/pinpoint@0.1.139](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/pinpoint%400.1.139)
<sub>2026-12-18 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

### [@agent-native/dispatch@0.43.20](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/dispatch%400.43.20)
<sub>2026-12-18 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [47608cd]
> - Updated dependencies
> - Updated dependencies [de183d8]
>   - @agent-native/toolkit@0.245.1
> …

### [@agent-native/core@0.245.1](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/core%400.245.1)
<sub>2026-12-18 · today</sub>

> **Patch Changes**
> - c1356b5: Collaborative presence no longer gets stuck after a tab is restored from the browser's back/forward cache on hosts that do not run the recurring sweep.
> - 85ff08f: Builder gateway model requests on Cloud Run, Fly, and Render are no longer cut off at 45 seconds. Those hosts stream long requests, so a slow first response now waits for the 120-second first-event deadline. Netlify, AWS Lambda, Vercel, and Cloudflare Pages keep the 45-second cap their request walls need.
> - d266c60: Expose a reactive desktop starter mod flag for optional template controls.
> - 47608cd: Show a Studio credit limit in chat as its local reset time with nothing to retry, add `formatResetTime` to `useFormatters()`, and accept Design's waitlist use cases for more credits and apps.
> - 0d484a6: Hand GET Google sign-in requests from Agent-Native Desktop to the system browser via the signed desktop OAuth handoff and browser-binding cookie so passkeys and password managers work outside embedded webviews.
> …

### [@agent-native/skills@0.4.31](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.31)
<sub>2026-12-18 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [c1356b5]
> - Updated dependencies [85ff08f]
> - Updated dependencies [d266c60]
> - Updated dependencies [47608cd]
> …

### [@agent-native/scheduling@0.4.20](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.20)
<sub>2026-12-18 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [47608cd]
> - Updated dependencies
> - Updated dependencies [de183d8]
>   - @agent-native/toolkit@0.245.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Recover interrupted mod resolutions after Git applies a later patch (…](https://github.com/BuilderIO/agent-native/commit/91d8883185d0a3b0581605219cc443b143e1e68d) | steve8708 |
| 2026-12-19 | [Recover mod resolutions after Git exits during staging (#11302)](https://github.com/BuilderIO/agent-native/commit/f4c7a30420645343dae207efe6ea7ab0f7b5c609) | steve8708 |
| 2026-12-19 | [Recover mod conflict resolution after an interrupted Git index replac…](https://github.com/BuilderIO/agent-native/commit/a4767e4dfe69bad2eba1c19f94507b7cc08453b2) | steve8708 |
| 2026-12-19 | [Protect concurrent Git edits when staging mod resolutions (#11300)](https://github.com/BuilderIO/agent-native/commit/8da1484b0617cbecff874b596baa6c3489a62305) | steve8708 |
| 2026-12-19 | [Preserve separately staged edits during mod conflict resolution (#11299)](https://github.com/BuilderIO/agent-native/commit/adf5fc676b70c15e95b41b6c7dcce008294540e1) | steve8708 |
| 2026-12-19 | [Protect mod review branches during Git rebase and bisect (#11298)](https://github.com/BuilderIO/agent-native/commit/b14d53cde28fcc937f64eba868ca3dce7ccb96cb) | steve8708 |
| 2026-12-19 | [Report incomplete mod skill installs across configured agents (#11297)](https://github.com/BuilderIO/agent-native/commit/7caea212acd88d138175dbfac2be7669af9a3368) | steve8708 |
| 2026-12-19 | [Recheck linked worktrees before committing mod branch updates (#11296)](https://github.com/BuilderIO/agent-native/commit/13ac3cea7fcaf3333b0ad84a6a7f3618294b9473) | steve8708 |
| 2026-12-19 | [Keep unattended mod skill installs local unless --global is set (#11295)](https://github.com/BuilderIO/agent-native/commit/4bd87de865654a7da7636e87229c19ed37d39608) | steve8708 |
| 2026-12-19 | [fix(mods): stop stale conflict resolution after a source branch switc…](https://github.com/BuilderIO/agent-native/commit/56bca318a5f8cf8a135db1b4ae70cf0b9420ada1) | steve8708 |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
