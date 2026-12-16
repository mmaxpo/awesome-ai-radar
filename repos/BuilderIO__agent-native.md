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
| 🍴 **Forks** | 745 |
| 🐞 **Open issues + PRs** | [282](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/scheduling@0.4.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.17) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 719.4 MB |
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
| 2026-12-16 | [Refuse privileged operations to identities every visitor shares (#11110)](https://github.com/BuilderIO/agent-native/commit/d16d1ed12eae36b1de8ab955094fce8fc178decb) | kylefowler |
| 2026-12-16 | [Key user-scoped secrets by subject_id instead of email (#10707)](https://github.com/BuilderIO/agent-native/commit/aff6897ab53caeb1b146f71c85152516a4e050a7) | pabloelisseo |
| 2026-12-16 | [fix(core): keep the last workspace app list for a day and share it ac…](https://github.com/BuilderIO/agent-native/commit/45ea8d9b4bfcc07d853be1754da9f2c27d100fbf) | kylefowler |
| 2026-12-16 | [Show live dbt Semantic Layer metrics on the Semantic Layer page (#11017)](https://github.com/BuilderIO/agent-native/commit/0cfbdc61cff6c9be1b4ee5558ed07d6395ddfa18) | sayapaz |
| 2026-12-16 | [docs: update the mods guide for Get-only installs (#11119)](https://github.com/BuilderIO/agent-native/commit/e94043f10161858aa6ead1a73387ce2ed1b3fee4) | steve8708 |
| 2026-12-16 | [docs: show which existing accounts connect to Store apps (#11118)](https://github.com/BuilderIO/agent-native/commit/42629931bc62f7e3fce18ecd24bf495fe4e55b8d) | steve8708 |
| 2026-12-16 | [Open Windows and Linux waitlists from Get notified buttons (#11117)](https://github.com/BuilderIO/agent-native/commit/6e35a1f01f7be8c49f035a7ab3ad5979cac8c048) | steve8708 |
| 2026-12-16 | [Let a manual beta deploy publish only the named sites (#11113)](https://github.com/BuilderIO/agent-native/commit/283dc6fed517f764bf5d0f55a1487fbf860f2c5a) | kylefowler |
| 2026-12-15 | [Restrict Clips Trash list to owner's recordings (#11104)](https://github.com/BuilderIO/agent-native/commit/a2027282c56006f361aadb9349e3dbc1a6d93989) | builder-factory |
| 2026-12-15 | [Route Store Mac downloads through the localized installer chooser (#1…](https://github.com/BuilderIO/agent-native/commit/ee28ed74aa9cb3dea885726828a6027c28cd6bec) | steve8708 |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
