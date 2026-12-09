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
| ⭐ **Stars** | 343.5k |
| 🍴 **Forks** | 29.2k |
| 🐞 **Open issues + PRs** | [241](https://github.com/mattpocock/skills/issues) |
| 💻 **Languages** | Shell 66% · JavaScript 34% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-02-03 |
| 📦 **Latest release** | [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2) — 2026-10-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 2.6 MB |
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
| 2026-12-09 | [grilling: done means every fact looked up (#1574)](https://github.com/mattpocock/skills/commit/1fffdf0c54d934d4cde43044cdf7477ec5284dfd) | mattpocock |
| 2026-12-08 | [plugin: declare the version in marketplace.json and sync it on releas…](https://github.com/mattpocock/skills/commit/9169c92c5e536f285f006f878095963b4afc675e) | mattpocock |
| 2026-12-07 | [setup-ts-deep-modules: catch type-only deep imports, explain 0-module…](https://github.com/mattpocock/skills/commit/b2fb44151ea2afdfc7a15b5928eff495285e2dc4) | mattpocock |
| 2026-12-07 | [docs: recommend disableBundledSkills for harness name collisions (#1567)](https://github.com/mattpocock/skills/commit/3744ea927a04433bce380acf70dcb4e7aa18c217) | mattpocock |
| 2026-12-07 | [setup-matt-pocock-skills: drop "don't raise it" from the request-surf…](https://github.com/mattpocock/skills/commit/0cd50ebe0d89e84c0473c6f01a7874c44305149a) | mattpocock |
| 2026-12-06 | [teach: remove orphaned GLOSSARY-FORMAT.md (#1565)](https://github.com/mattpocock/skills/commit/3e16bfae7f8810fc16e49adce5e7fe0773c79762) | mattpocock |
| 2026-12-06 | [check-frontmatter: build the repo path with fileURLToPath so it works…](https://github.com/mattpocock/skills/commit/c31e1691f9d22911b0819d8bf8e4624fdf190a9f) | mattpocock |
| 2026-12-05 | [implement-spec: delegate all hands-on work, including debugging (#1556)](https://github.com/mattpocock/skills/commit/f72828b1963140a33111a18bb3c4c64ebac305bc) | mattpocock |
| 2026-12-05 | [handoff: date the document and warn that its claims may be stale (#1554)](https://github.com/mattpocock/skills/commit/4536c43243015826ff5a107fa6379f3f2419ae6c) | mattpocock |
| 2026-12-04 | [grilling: stop asking questions while sub-agents explore (#1553)](https://github.com/mattpocock/skills/commit/72188b29f453b07d5759c56e303e1542cb1cea92) | mattpocock |

[See all commits ↗](https://github.com/mattpocock/skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mattpocock/skills.git
```
