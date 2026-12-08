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
| 🍴 **Forks** | 736 |
| 🐞 **Open issues + PRs** | [239](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/recap-cli@0.5.116](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/recap-cli%400.5.116) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 665.7 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/recap-cli@0.5.116](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/recap-cli%400.5.116)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

### [@agent-native/scheduling@0.4.9](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.9)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - 605687b: Requires zod ^4.6.7, which builds schemas about 2.5x faster at server startup. Provider tool schemas still send tuples open (zod 4.6 closes them with `items: false` and `maxItems`), and action input errors still name the field that failed inside a union, which zod 4.6 otherwise reports as "Invalid input". `flattenUnionIssues` is exported from `@agent-native/core/action` for apps that report zod issues themselves.
> - Updated dependencies [30e742c]
> - Updated dependencies [156aafa]
> - Updated dependencies [521bee0]
> …

### [@agent-native/pinpoint@0.1.128](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/pinpoint%400.1.128)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - 605687b: Requires zod ^4.6.7, which builds schemas about 2.5x faster at server startup. Provider tool schemas still send tuples open (zod 4.6 closes them with `items: false` and `maxItems`), and action input errors still name the field that failed inside a union, which zod 4.6 otherwise reports as "Invalid input". `flattenUnionIssues` is exported from `@agent-native/core/action` for apps that report zod issues themselves.

### [@agent-native/core@0.238.0](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/core%400.238.0)
<sub>2026-12-08 · today</sub>

> **Minor Changes**
> - 97fc66d: Add a per-chat Leave out for what goes with each message. `context-leave-out-set` and `context-leave-out-list` (user-only actions, kept in Context X-Ray's directives table) record what a chat leaves out; the agent then sends that chat's later messages without your personal instructions or your memory index and memory preload when they are left out. Apps can honour their own items through `isContextLeftOut` from `@agent-native/core/server`. A new chat starts with nothing left out.
> - e3462f8: Apps embedded in a host chat (the Agent-Native desktop pane, or Claude and Codex as an MCP App) now have no chat of their own. `useHostChat()` / `getHostChat()` report the host; the shared sidebar, toggle button, and chat shortcuts render nothing; `PromptComposer` drops its model picker and AI connection gate because the host owns the model; and `sendToAgentChat` sends every prompt to the host with `submitToHostChat`, showing a visible error when the host does not take it.
> - 864c2f0: Add an opt-in policy for who may invite organization members. Apps keep owner/admin-only invitations by default; server code can set `access.memberInvitations` to `members` or `org-setting` (members invite until an admin turns on only-admins-can-invite through `PUT /_agent-native/org/invitation-policy`). The invitation route, batch invites, and the `invite-organization-member` action share one org-scoped authorizer; members can never grant admin or app roles, delegated peer-app identities cannot invite as members, a corrupt stored setting fails closed while `/org/me` still reports it so admins can reset it from the new Members toggle, and `OrgInfo.canInviteMembers` carries the resolved permission to `useOrgRole()` and the Members UI.
>   Add an optional `onAgentShareHandoff` callback to `ShareButton`, `AgentPanel`, and `AgentSidebar` so an app can receive the Send to menu's agent prompt instead of launching a native app.
> - 791f295: Add a `reopen-resource-suggestion` action, and its `useReopenResourceSuggestion` hook, that undoes accepting a suggestion: it puts back the words the accept replaced, makes the suggestion pending again as its next revision and reopens its comment thread. As after an amendment, a later accept or reject must send that new revision as `observedRevision`. It refuses with 409 `suggestion_stale`, changing nothing, when those words have been edited since. Pass the revision you saw accepted as its optional `observedRevision`, and it refuses with 409 `suggestion_not_accepted` when the suggestion has been reopened or accepted again since, as it does for a suggestion that isn't accepted. Adapters opt in by returning the undoing operations from the new `reopenOperations`; core then writes them through `coordinateDecision` and `apply` as an accept, with `reopening` set. A retry of the undone accept's own idempotency key now fails with 409 `suggestion_conflict` instead of reporting the suggestion accepted without writing it.
> …

### [@agent-native/creative-context@0.8.85](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/creative-context%400.8.85)
<sub>2026-12-08 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - 605687b: Requires zod ^4.6.7, which builds schemas about 2.5x faster at server startup. Provider tool schemas still send tuples open (zod 4.6 closes them with `items: false` and `maxItems`), and action input errors still name the field that failed inside a union, which zod 4.6 otherwise reports as "Invalid input". `flattenUnionIssues` is exported from `@agent-native/core/action` for apps that report zod issues themselves.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Keep action identity, schema and tool verdict for lazily loaded deplo…](https://github.com/BuilderIO/agent-native/commit/4dd622939c63fb1b8c1d92dde52ca0d4e4d5b2cd) | mwang1026 |
| 2026-12-08 | [Tell outside agents when open_app did not put the app on screen (#10612)](https://github.com/BuilderIO/agent-native/commit/6bd3faa3c333b36290c97d4858419a02079a2579) | steve8708 |
| 2026-12-08 | [feat: add Base UI components and design tokens to the Builder Code st…](https://github.com/BuilderIO/agent-native/commit/21a0abfc6f4f86dc13f32c29da03afbdc3a46f79) | liamdebeasi |
| 2026-12-08 | [feat: Design color picker opens on tokens when the app has them (#10619)](https://github.com/BuilderIO/agent-native/commit/1d5894ce6e2b112f20675866b22ab684ab5b0f4f) | liamdebeasi |
| 2026-12-08 | [feat: keep Design's credit limit notice up and offer to delete an old…](https://github.com/BuilderIO/agent-native/commit/7eea8112e95077002f3e262df95ecf05a016649c) | liamdebeasi |
| 2026-12-08 | [chore: balance fast-test lanes by measured time (#10595)](https://github.com/BuilderIO/agent-native/commit/c37b1947e65b1c6190f3b0dfe7aaa18314fa3301) | liamdebeasi |
| 2026-12-08 | [chore: release packages (patch) [stable-release] [skip netlify] (#10416)](https://github.com/BuilderIO/agent-native/commit/113bb227c9e6093d975edecb32e4b444488a6199) | builder-io-integration[bot] |
| 2026-12-08 | [Stop the stable release from bumping to 1.0.0 (#10629)](https://github.com/BuilderIO/agent-native/commit/be3a260ceb9fa6e4f1aceff802449f77a8372092) | shomix |
| 2026-12-08 | [Dispatch: show account menu links in the chat-first shell and let app…](https://github.com/BuilderIO/agent-native/commit/435c5560025df25f24ef584571efce13775930a2) | steve8708 |
| 2026-12-08 | [fix(design): bring the home greeting down one type step on desktop (#…](https://github.com/BuilderIO/agent-native/commit/f6f1857ad2058a40f219bd4a5adba45a59faaf25) | enzoames |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
