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
| ⭐ **Stars** | 351.4k |
| 🍴 **Forks** | 29.8k |
| 🐞 **Open issues + PRs** | [231](https://github.com/mattpocock/skills/issues) |
| 💻 **Languages** | Shell 66% · JavaScript 34% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-02-03 |
| 📦 **Latest release** | [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2) — 2026-10-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 2.7 MB |
| 🌐 **Website** | https://aihero.dev/skills |

## 📦 Recent releases

### [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2)
<sub>2026-10-29 · 1mo ago</sub>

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
| 2026-12-17 | [wayfinder: a map isn't done until Not yet specified is empty (#1621)](https://github.com/mattpocock/skills/commit/61703f8f71d668e40369940cc95e0d758d02e67b) | mattpocock |
| 2026-12-17 | [wayfinder: research tickets always block a grilling ticket (#1620)](https://github.com/mattpocock/skills/commit/58a9c78923dc201690c7e39e61d7bde3f393cb5c) | mattpocock |
| 2026-12-16 | [setup-matt-pocock-skills: remove the symlink line (#1616)](https://github.com/mattpocock/skills/commit/0cf239c83ccd814b53e8d526dd7bef0e9a49aca3) | mattpocock |
| 2026-12-15 | [Rename the chief-of-staff skill to ea (#1612)](https://github.com/mattpocock/skills/commit/4cf254eb8ad1036500595515332f8b3030c25cce) | mattpocock |
| 2026-12-15 | [out-of-scope: list #1386 under grilling question metadata (#1609)](https://github.com/mattpocock/skills/commit/295a2de07ad67c3a37665d2784377a030dcffac4) | mattpocock |
| 2026-12-15 | [implement: review all commits made in this session (#1608)](https://github.com/mattpocock/skills/commit/830563b137a12139f022e76a3cdea95617620e44) | mattpocock |
| 2026-12-15 | [out-of-scope: metadata on grilling questions (#1607)](https://github.com/mattpocock/skills/commit/c3674cb29712e7ba0d9786212cf51b464bcad33e) | mattpocock |
| 2026-12-14 | [code-review: drop the 400-word cap on sub-agent reports (#1605)](https://github.com/mattpocock/skills/commit/665a2d04a818b88e57e5f535f958794134857c25) | mattpocock |
| 2026-12-14 | [improve-codebase-architecture: name the codebase-design skill, not a …](https://github.com/mattpocock/skills/commit/257dd28df846e3efef340922a6053963467a3d1f) | mattpocock |
| 2026-12-14 | [teach: only cite URLs opened this session (#1603)](https://github.com/mattpocock/skills/commit/6227b3e6ec195c38463dce2f11b1ad15a4c7d383) | mattpocock |

[See all commits ↗](https://github.com/mattpocock/skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mattpocock/skills.git
```
