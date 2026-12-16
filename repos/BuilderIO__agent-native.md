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
| 🍴 **Forks** | 744 |
| 🐞 **Open issues + PRs** | [281](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/scheduling@0.4.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.17) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 719.3 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/scheduling@0.4.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.17)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [05e6b13]
> - Updated dependencies
> - Updated dependencies [6723853]
> - Updated dependencies [3838da5]
> …

### [@agent-native/creative-context@0.8.93](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/creative-context%400.8.93)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - 0bd09e7: Removing a member no longer fails in apps that mount Creative Context: its audit tables now declare how `actor_email` is handled.
> - Release all public npm packages with a patch version bump.

### [@agent-native/core@0.243.0](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/core%400.243.0)
<sub>2026-12-15 · today</sub>

> **Minor Changes**
> - 912f56a: Core now exports Design's style presets, brief-to-style chooser, subject guides, Diverge direction and in-page render checker from `@agent-native/core/design-harness`, so other agents can import them instead of copying them.
> - 41360c9: Add `embedApp({ source: "result" })`, an MCP App view that draws the tool's own answer with the app's React component and never starts a sign-in.
> **Patch Changes**
> - cb91dda: Say in the server log why the A2A endpoint refused a bearer token. The 401 "Invalid or expired A2A token" is unchanged; each cause is logged once per instance with the token's issuer, audience, type and org domain and the audience the receiver expected, never the token, a secret, or the caller's email. `diagnoseA2ATokenFailure` takes an optional `routePrefix`, so a token for a custom mounted route is checked against that route's audience.
> - 0bd09e7: An admin can retry removing a member whose earlier removal failed during local cleanup, instead of being refused with "pending identity-authority cleanup".
> …

### [@agent-native/skills@0.4.28](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.28)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [cb91dda]
> - Updated dependencies [0bd09e7]
> - Updated dependencies [24ddf7f]
> - Updated dependencies [d036b1b]
> …

### [@agent-native/dispatch@0.43.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/dispatch%400.43.17)
<sub>2026-12-15 · today</sub>

> **Patch Changes**
> - 73fc96c: Keep custom Dispatch workspaces focused on their own apps and direct connections. Offer the desktop download from the account menu and hide public app catalogs.
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [05e6b13]
> - Updated dependencies
> - Updated dependencies [6723853]
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Restrict Clips Trash list to owner's recordings (#11104)](https://github.com/BuilderIO/agent-native/commit/a2027282c56006f361aadb9349e3dbc1a6d93989) | builder-factory |
| 2026-12-15 | [Route Store Mac downloads through the localized installer chooser (#1…](https://github.com/BuilderIO/agent-native/commit/ee28ed74aa9cb3dea885726828a6027c28cd6bec) | steve8708 |
| 2026-12-15 | [Find Clips recordings and meetings by meaning and by any words in a t…](https://github.com/BuilderIO/agent-native/commit/4e3fff2ea2bd04280a49651fd82a88d7ba38e0f1) | 3mdistal |
| 2026-12-15 | [Follow Figma's new auto layout when Design imports a .fig file (#11076)](https://github.com/BuilderIO/agent-native/commit/77c42d2dd1784889f5d34997fd5f1dddeef8b50c) | 3mdistal |
| 2026-12-15 | [Export each person's Google Sheets to their own Drive (#11082)](https://github.com/BuilderIO/agent-native/commit/0ff58673c20a67b4baa0fe8826a30c75401e824f) | kylefowler |
| 2026-12-15 | [chore: cut CI to under 10 min (#11092)](https://github.com/BuilderIO/agent-native/commit/aa4f993521a3aef231a7c4fa87d1d13457bed59e) | liamdebeasi |
| 2026-12-15 | [Show customization in the README and bring T3 Code and OpenCode to De…](https://github.com/BuilderIO/agent-native/commit/4ecb35348919d4be27a1ad3d8628e47f8e098e9a) | steve8708 |
| 2026-12-15 | [Preserve Store selections when redirecting English locale URLs (#11107)](https://github.com/BuilderIO/agent-native/commit/8335d5cb6f80d4afcc2d199aa9cca3ef8e03a12d) | steve8708 |
| 2026-12-15 | [Let search registrations embed more of each resource for meaning sear…](https://github.com/BuilderIO/agent-native/commit/19df2cabff5c3a5cac2a2154dab11a3c3a5b62d1) | 3mdistal |
| 2026-12-15 | [Resolve pinned desktop update assets from their tagged release (#11108)](https://github.com/BuilderIO/agent-native/commit/70571955a1dacbebbff6a58596308876f0c02fd8) | steve8708 |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
