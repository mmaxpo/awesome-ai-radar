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
| 🐞 **Open issues + PRs** | [288](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/scheduling@0.4.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.17) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 718.2 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/scheduling@0.4.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.17)
<sub>2026-12-15 · yesterday</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [05e6b13]
> - Updated dependencies
> - Updated dependencies [6723853]
> - Updated dependencies [3838da5]
> …

### [@agent-native/creative-context@0.8.93](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/creative-context%400.8.93)
<sub>2026-12-15 · yesterday</sub>

> **Patch Changes**
> - 0bd09e7: Removing a member no longer fails in apps that mount Creative Context: its audit tables now declare how `actor_email` is handled.
> - Release all public npm packages with a patch version bump.

### [@agent-native/core@0.243.0](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/core%400.243.0)
<sub>2026-12-15 · yesterday</sub>

> **Minor Changes**
> - 912f56a: Core now exports Design's style presets, brief-to-style chooser, subject guides, Diverge direction and in-page render checker from `@agent-native/core/design-harness`, so other agents can import them instead of copying them.
> - 41360c9: Add `embedApp({ source: "result" })`, an MCP App view that draws the tool's own answer with the app's React component and never starts a sign-in.
> **Patch Changes**
> - cb91dda: Say in the server log why the A2A endpoint refused a bearer token. The 401 "Invalid or expired A2A token" is unchanged; each cause is logged once per instance with the token's issuer, audience, type and org domain and the audience the receiver expected, never the token, a secret, or the caller's email. `diagnoseA2ATokenFailure` takes an optional `routePrefix`, so a token for a custom mounted route is checked against that route's audience.
> - 0bd09e7: An admin can retry removing a member whose earlier removal failed during local cleanup, instead of being refused with "pending identity-authority cleanup".
> …

### [@agent-native/skills@0.4.28](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.28)
<sub>2026-12-15 · yesterday</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [cb91dda]
> - Updated dependencies [0bd09e7]
> - Updated dependencies [24ddf7f]
> - Updated dependencies [d036b1b]
> …

### [@agent-native/dispatch@0.43.17](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/dispatch%400.43.17)
<sub>2026-12-15 · yesterday</sub>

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
| 2026-12-17 | [test: isolate dynamic suggestions timer test (#11156)](https://github.com/BuilderIO/agent-native/commit/519c94a2e0c0b347d96cc63c28fdcad7573a51a0) | builder-factory |
| 2026-12-17 | [fix: keep Design agent suggestions in sidebar (#11153)](https://github.com/BuilderIO/agent-native/commit/dbebe48811848a67d0e19f3adcfc1b887a888fe5) | builder-factory |
| 2026-12-17 | [fix: cut idle background requests from an open Design editor (#11151)](https://github.com/BuilderIO/agent-native/commit/73329d56e5ecc87e044478609e52ae4fbabb7d55) | kylefowler |
| 2026-12-16 | [fix: Keep the Builder preview URL for the Design editor (#11149)](https://github.com/BuilderIO/agent-native/commit/cdfddb34edbec3d6809edab2a7c67a640b6e27c8) | liamdebeasi |
| 2026-12-16 | [chore: cut CI toward 5 minutes, part 3 (#11130)](https://github.com/BuilderIO/agent-native/commit/d39d31f3e8b97f155edf5f44b906ee4d1280cbc3) | liamdebeasi |
| 2026-12-16 | [Add a ratcheted per-file baseline for graduated templates (#11143)](https://github.com/BuilderIO/agent-native/commit/09e6dc04ca4790c6e6076ce30211ea3236ae8476) | steve8708 |
| 2026-12-16 | [Add the House app toolkit under @agent-native/toolkit/app/house (#11135)](https://github.com/BuilderIO/agent-native/commit/0d06a35426790f55d62de89e6e726b1264a517be) | steve8708 |
| 2026-12-16 | [Explain Google Workspace data use in the Agent-Native privacy policy …](https://github.com/BuilderIO/agent-native/commit/273017bd2e29c9c37b781e9a31a20c4b84cb4eb2) | steve8708 |
| 2026-12-16 | [fix: Keep a running Studio build's edits out of the waiting list (#11…](https://github.com/BuilderIO/agent-native/commit/0438d7799359baf04912034ab098df1de08b4734) | liamdebeasi |
| 2026-12-16 | [Restart browser Google sign-in from the app after an incomplete callb…](https://github.com/BuilderIO/agent-native/commit/aec0df71851ca9a35cc52dc0d733b39b1c43e2b7) | steve8708 |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
