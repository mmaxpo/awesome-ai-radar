# mattpocock/skills

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/mattpocock/skills)

> Skills for Real Engineers. Straight from my .agents directory.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Matt Pocock's agent skills |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 365.6k |
| 🍴 **Forks** | 30.9k |
| 🐞 **Open issues + PRs** | [234](https://github.com/mattpocock/skills/issues) |
| 💻 **Languages** | Shell 67% · JavaScript 33% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-02-03 |
| 📦 **Latest release** | [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2) — 2026-10-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 2.7 MB |
| 🌐 **Website** | https://aihero.dev/skills |

## 📦 Recent releases

### [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2)
<sub>2026-10-29 · 2mo ago</sub>

> **Patch Changes**
> - [#1194](https://github.com/mattpocock/skills/pull/1194) [`b645f47`](https://github.com/mattpocock/skills/commit/b645f47de3e17ed3bf60586c9bebb8092e0f79fd) Thanks [@mattpocock](https://github.com/mattpocock)! - `ask-matt` now reads a skill's `SKILL.md` before stating what it does or recommending a step be skipped, instead of trusting its own one-line summaries ([#614](https://github.com/mattpocock/skills/issues/614)).
> - [#1304](https://github.com/mattpocock/skills/pull/1304) [`5beb35b`](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) Thanks [@mattpocock](https://github.com/mattpocock)! - `chief-of-staff` now keeps its memory in an LLM wiki (an `index.md` plus one page per topic, maintained through ingest, query and lint) and writes it as a historical record: every claim is dated, and every claim about code cites the commit it was true at.
> - [#1208](https://github.com/mattpocock/skills/pull/1208) [`3da8c01`](https://github.com/mattpocock/skills/commit/3da8c01116264675eeefbd6e9d59c734de9095cc) Thanks [@mattpocock](https://github.com/mattpocock)! - `code-review` now searches the repo for standards files and always hands `CODING_STANDARDS.md` / `CONTRIBUTING.md` to the Standards sub-agent ([#1065](https://github.com/mattpocock/skills/issues/1065)), runs both sub-agents in the foreground and uses their returned reports ([#1073](https://github.com/mattpocock/skills/issues/1073)), and resolves the issue tracker through the provided tracker doc instead of a hard-coded path ([#937](https://github.com/mattpocock/skills/issues/937)).
> - [#1209](https://github.com/mattpocock/skills/pull/1209) [`f3fc563`](https://github.com/mattpocock/skills/commit/f3fc5632f401156837ee3872f14fe33ccf1024ea) Thanks [@mattpocock](https://github.com/mattpocock)! - `diagnosing-bugs` Phase 5 now has the agent `diff` a forced mutation against a pristine copy before trusting the red, so an edit that silently changed nothing can't pass as a failing test ([#955](https://github.com/mattpocock/skills/issues/955)).
> - [#1187](https://github.com/mattpocock/skills/pull/1187) [`e0efb6e`](https://github.com/mattpocock/skills/commit/e0efb6e7435ebb420d8a25d6816ed1ebaa2d23d2) Thanks [@mattpocock](https://github.com/mattpocock)! - Fixed the GitHub tracker template's external-PR listing, which failed on `authorAssociation` ([#468](https://github.com/mattpocock/skills/issues/468), thanks @lofi-coding). Re-run `/setup-matt-pocock-skills` to refresh `docs/agents/issue-tracker.md`.
> …

### [v1.3.1](https://github.com/mattpocock/skills/releases/tag/v1.3.1)
<sub>2026-10-04 · 2mo ago</sub>

> **Minor Changes**
> - [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) Thanks [@mattpocock](https://github.com/mattpocock)! - Graduate **`implement-spec`** into the **Engineering** bucket, so it ships in the Claude Code plugin, gets a docs page, and is routed by `ask-matt` as the parallel alternative to per-ticket `implement`.
>   `implement-spec` (user-invoked) implements a whole spec in one run. It reads the tickets as a **task graph**, runs implementer subagents in their own worktrees across the ready **frontier**, and lands everything on one **integration branch**, closing out with `code-review`. Ahead of graduating:
>   - The goal is now the integration branch, not a PR. A draft PR opens only when the issue tracker closes work through PRs or you ask for one, and only after the first merge (a branch with no commits ahead of main can't open one). Without a PR, the tickets are resolved the way the tracker closes work.
>   - It points at the issue tracker like its siblings, telling you to run `/setup-matt-pocock-skills` when none has been provided, rather than silently defaulting to `gh`.
>   - Each implementer confirms its worktree is based on the integration branch, builds its ticket with `tdd`, and merges the integration tip into its own branch before reporting done, so each merge is a fast-forward.
> …

### [v1.3.0](https://github.com/mattpocock/skills/releases/tag/v1.3.0)
<sub>2026-10-04 · 2mo ago</sub>

> **Minor Changes**
> - [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) Thanks [@mattpocock](https://github.com/mattpocock)! - Graduate **`implement-spec`** into the **Engineering** bucket, so it ships in the Claude Code plugin, gets a docs page, and is routed by `ask-matt` as the parallel alternative to per-ticket `implement`.
>   `implement-spec` (user-invoked) implements a whole spec in one run. It reads the tickets as a **task graph**, runs implementer subagents in their own worktrees across the ready **frontier**, and lands everything on one **integration branch**, closing out with `code-review`. Ahead of graduating:
>   - The goal is now the integration branch, not a PR. A draft PR opens only when the issue tracker closes work through PRs or you ask for one, and only after the first merge (a branch with no commits ahead of main can't open one). Without a PR, the tickets are resolved the way the tracker closes work.
>   - It points at the issue tracker like its siblings, telling you to run `/setup-matt-pocock-skills` when none has been provided, rather than silently defaulting to `gh`.
>   - Each implementer confirms its worktree is based on the integration branch, builds its ticket with `tdd`, and merges the integration tip into its own branch before reporting done, so each merge is a fast-forward.
> …

### [v1.2.3](https://github.com/mattpocock/skills/releases/tag/v1.2.3)
<sub>2026-08-06 · 4mo ago</sub>

> **Patch Changes**
> - [#779](https://github.com/mattpocock/skills/pull/779) [`efce423`](https://github.com/mattpocock/skills/commit/efce423018fc6468a3239621f1c1bcaacc723801) Thanks [@mattpocock](https://github.com/mattpocock)! - Make `diagnosing-bugs` redact secrets.
>   - Add a **Redact** section to `SKILL.md`. The skill has the agent show commands, outputs and captured artifacts; the section makes redaction the first move on each — write `<REDACTED>`, build loops against env vars so the credential stays in the environment, and quote only the signal-carrying lines of a captured artifact.
>   - The Phase 1 completion criterion said "paste the invocation and its output". It now says show it redacted, and Phase 1 asks the user for a **redacted** captured artifact.
>   - Note in `scripts/hitl-loop.template.sh` that `capture` prints its value back to the terminal, so it takes observations while signing in stays a `step`.
> - [#781](https://github.com/mattpocock/skills/pull/781) [`14bfbbd`](https://github.com/mattpocock/skills/commit/14bfbbd8654a8d2910299e1a004c19c1979687d8) Thanks [@mattpocock](https://github.com/mattpocock)! - Drop Claude Code's tool and agent-type names from the subagent-dispatch instructions in `code-review`, `codebase-design`, and `improve-codebase-architecture`, so the step is followable on Codex and other harnesses.
> …

### [v1.2.2](https://github.com/mattpocock/skills/releases/tag/v1.2.2)
<sub>2026-08-05 · 4mo ago</sub>

> **Patch Changes**
> - [#766](https://github.com/mattpocock/skills/pull/766) [`4aaccb5`](https://github.com/mattpocock/skills/commit/4aaccb58d40559d7e3c59a029b2290ae5ba538de) Thanks [@mattpocock](https://github.com/mattpocock)! - Make `writing-for-agents` model-invokable in Codex again.
>   - Drop `policy.allow_implicit_invocation: false` from `agents/openai.yaml`. Codex filtered the skill out of the model-visible skills list, so its description could not trigger it — only an explicit `$writing-for-agents` mention worked.
>   - Update the stale `interface.display_name` and `interface.short_description`, which still named the old `writing-great-skills` skill.
>   - Move the skill from the **User-invoked** list to the **Model-invoked** list in `README.md` and `skills/productivity/README.md`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [implement: claim a fetched ticket; drop stating its title (#1693)](https://github.com/mattpocock/skills/commit/03e803c058c5ce2c73de44cf0ebadb3945e136a4) | mattpocock |
| 2027-01-02 | [setup-matt-pocock-skills: Agent skills block as pointers (#1630)](https://github.com/mattpocock/skills/commit/97598d8dfc44360e2d3af93b806c4ea88ed60f93) | mattpocock |
| 2027-01-02 | [codebase-design: remove design-it-twice (#1692)](https://github.com/mattpocock/skills/commit/31cbe8df0ed5952069e307cc69775f5483538306) | mattpocock |
| 2026-12-28 | [docs: add internal aihero.dev links to 4 skill docs (round 2) (#1657)](https://github.com/mattpocock/skills/commit/558baad362af1352fb24c7998d758ba15ed8d581) | joelhooks |
| 2026-12-27 | [implement: call tdd before changing behaviour (#1654)](https://github.com/mattpocock/skills/commit/a4351dd7ce7ab86cc94a183efb05abaccbae2470) | mattpocock |
| 2026-12-27 | [improve-codebase-architecture: drop Mermaid's loose security level (#…](https://github.com/mattpocock/skills/commit/7abba51febbd2ba636a1b9198192ab673f650af2) | mattpocock |
| 2026-12-27 | [Revert "grilling: stop after the summary; act only on an explicit req…](https://github.com/mattpocock/skills/commit/5f1b898d6bba14deb58e3055ae5333753333b245) | mattpocock |
| 2026-12-27 | [grilling: stop after the summary; act only on an explicit request (#1…](https://github.com/mattpocock/skills/commit/368d722bf705427c51418c802a20b1bf33ddb449) | mattpocock |
| 2026-12-27 | [Out of scope: a step before grilling's first round (#1650)](https://github.com/mattpocock/skills/commit/c00d7366b32ef2322bdf338c32962d7599c189d9) | mattpocock |
| 2026-12-23 | [docs: add internal aihero.dev links to 6 skill docs (#1643)](https://github.com/mattpocock/skills/commit/688f28b1fffc493a91d0d92f4a41ec1a8a853194) | joelhooks |

[See all commits ↗](https://github.com/mattpocock/skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mattpocock/skills.git
```
