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
| 🐞 **Open issues + PRs** | [293](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/skills@0.4.27](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.27) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 712.1 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/skills@0.4.27](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.27)
<sub>2026-12-14 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [329a214]
> - Updated dependencies [8cc923b]
> - Updated dependencies [3c2fe26]
> - Updated dependencies [ec67f0a]
> …

### [@agent-native/core@0.242.0](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/core%400.242.0)
<sub>2026-12-14 · today</sub>

> **Minor Changes**
> - 8cc923b: `analyticsPanelRowsRequestSchema` and `analyticsPanelRowsSchema` (from `@agent-native/core/shared`) describe a read of every row a saved Analytics panel returns, in batches of up to `ANALYTICS_PANEL_ROWS_MAX_PAGE` rows, for an app that keeps the rows as records, such as a Content collection.
> - 3c2fe26: Add `publishAppSelection` and `useAppSelection` to `@agent-native/core/client/host`. They post the app's current selection to the host window as `agentNative.selection` on change, and again when the host dispatches `agentNative.selectionRequest`. Design reports the selected layer or the screens selected in the overview.
> - ec67f0a: Let an app decide who can sign up. Set `AUTH_SIGNUP=app` and register a policy with `registerSignupAdmission` from `@agent-native/core/org`: an account is created only when the policy admits it. Under `open` and `invited`, a registered policy can refuse people those settings admit. Nothing changes without a policy or the new setting.
> - a7ae2ae: Meaning search embeds with Builder's text model, `builder-text-embedding` (OpenAI `text-embedding-3-small` at 1,024 dimensions), instead of its multimodal Voyage model, when an organization uses Builder's gateway. `createBuilderTextEmbeddingFamily()` makes that family, and `readEmbeddingFamilyAvailability`, `availableEmbeddingFamilies` and `resolveDefaultEmbeddingFamily` take `{ textOnly: true }` to pick it; without it they still return the multimodal family, so callers that embed images are unchanged. The text model's similarity floor is 0.22, measured on the question-search eval's invented pages, and it indexes up to 20 calls a minute per key, on a budget of its own, where the multimodal model allows 2. Its vectors don't match the multimodal model's, so an app's pages need embedding again: add another `semanticSearchMigration()`, as Content does here. The gateway must serve `builder-text-embedding` (BuilderIO/ai-services#7315) before this ships.
> - a3653aa: Migration: call `applyText`, `applyJson`, `applyPatchOps`, `searchAndReplace` and `applyUpdate` after your database transaction commits. Inside one they now throw `CollabWriteInTransactionError` for ordinary documents (live copies keep refusing with `LiveCopyError`).
> …

### [@agent-native/dispatch@0.43.16](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/dispatch%400.43.16)
<sub>2026-12-14 · today</sub>

> **Patch Changes**
> - 2167fd5: Show a live, scaled-down preview of each app on its Apps page tile instead of only its icon.
> - 90b9084: Search pinned and workspace apps from an empty chat.
> - 05cafd3: Clear the saved app pane when switching chats so new conversations open without a false restore warning.
> - Release all public npm packages with a patch version bump.
> - d59e218: Keep sonner toasts from picking up the design system's `.toast` styles, which collapsed top-positioned toasts to their padding.
> …

### [@agent-native/otel@0.1.59](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/otel%400.1.59)
<sub>2026-12-14 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

### [@agent-native/pinpoint@0.1.135](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/pinpoint%400.1.135)
<sub>2026-12-14 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Show customization in an animated homepage, browsable Store and unifi…](https://github.com/BuilderIO/agent-native/commit/5cbde8a3ed400f24bd05fbac4fde75096bf955cb) | steve8708 |
| 2026-12-14 | [Drop Design render-check false positives for truncation, parked drawe…](https://github.com/BuilderIO/agent-native/commit/a7ee769de67eb3f25be24885144a56412eb9afe7) | kylefowler |
| 2026-12-14 | [fix(core): accept current @builder.io/ai-utils as the optional peer (…](https://github.com/BuilderIO/agent-native/commit/9c5b5f8342892327f95ada1d9d335d2cbfbfadb5) | kylefowler |
| 2026-12-14 | [Stop boot-time migrations on release-owned Node servers (#11039)](https://github.com/BuilderIO/agent-native/commit/ac856cabd36bb44b96e60f1b670fe24e7fa603ab) | kylefowler |
| 2026-12-14 | [Stable publish: resume tagging when npm reports a version already pub…](https://github.com/BuilderIO/agent-native/commit/4211fa532e58cb5d7738c8c546af259feb2cab6b) | samijaber |
| 2026-12-14 | [Analytics: show only the open tab's filters on tabbed dashboards (#11…](https://github.com/BuilderIO/agent-native/commit/4776688cea7f76344698c080023c8a4bc73e7f33) | sayapaz |
| 2026-12-14 | [Measure Design contrast on composited translucent and oklch colors (#…](https://github.com/BuilderIO/agent-native/commit/dcf1a9c50c4c6db378a9aab17084275d6b1bc04f) | kylefowler |
| 2026-12-14 | [docs: add an optional Desktop example after Quick start (#10971)](https://github.com/BuilderIO/agent-native/commit/2c1ac092f64a1afbae18047fcfac39bddb718f32) | steve8708 |
| 2026-12-14 | [Show how apps adapt through community mods, prompts and connected wor…](https://github.com/BuilderIO/agent-native/commit/5b76cb3ccd8e57bfbcd03d7978c758deed03f463) | steve8708 |
| 2026-12-14 | [fix: leave the app's empty toast region out of canvas copies (#11038)](https://github.com/BuilderIO/agent-native/commit/1ac1b584fe072be36e6f3fce8e70ca24e3d40618) | liamdebeasi |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
