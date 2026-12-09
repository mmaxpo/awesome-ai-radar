# pbakaus/impeccable

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pbakaus/impeccable)

> The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Front-end design quality skill: shape, critique, polish, animate |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 124.5k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [100](https://github.com/pbakaus/impeccable/issues) |
| 💻 **Languages** | Rust 70% · JavaScript 27% · TypeScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai` `anti-slop` `design` `slop` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-11-16 |
| 📦 **Latest release** | [loop-v0.2.7](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.7) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 953.7 MB |
| 🌐 **Website** | https://impeccable.style |

## 📦 Recent releases

### [loop-v0.2.7](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.7) — Loop 0.2.7
<sub>2026-12-09 · today</sub>

> Loop 0.2.7. Not offered as an update yet: Loop 0.2.6 stays current.

### [cli-v4.13.6](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.6) — CLI 4.13.6 (beta) _(pre-release)_
<sub>2026-12-09 · today</sub>

> - **Engine 0.1.40.** Updated runtime binary and platform packages with leaner `context` boots, `DESIGN.md` component indexing and `design-lookup`, and the current mark on the question page and Live bar.
> - **Removed retired health and Foundations uploads.** Deprecated health commands and legacy scan uploads were removed while preserving existing `DESIGN.md` opt-out preferences.
> - **Quiet scans after updating.** Older CLIs with design health or Foundations uploads enabled may print "Foundations not saved to Impeccable" or "This scan not saved" once per scan now that those uploads have been retired; updating to 4.13.6 stops the message, and nothing is lost.

### [skill-v4.13.6](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.6) — Skill 4.13.6 (beta) _(pre-release)_
<sub>2026-12-09 · today</sub>

> - **Layout sketches for new pages.** Adding a page to an existing site now explores three layout directions before building.
> - **Trimmed skill references.** Core critique, polish, document, new-work, live, and setup guides were trimmed without losing design rules, and Foundations left the local skill.
> - **Richer project context.** `context` indexes components, type sizes, and build conventions from `DESIGN.md`, and `design-lookup` finds them directly.
> - **Consistent critique notes.** Every provider now receives the Run Notes section it is asked to write.
> - **Quiet scans after updating.** Older CLIs with design health or Foundations uploads enabled may print "Foundations not saved to Impeccable" or "This scan not saved" once per scan now that those uploads have been retired; updating to 4.13.6 stops the message, and nothing is lost.

### [engine-v0.1.40](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.40) — impeccable engine engine-v0.1.40
<sub>2026-12-08 · today</sub>

> Prebuilt impeccable engine binaries (engine-v0.1.40). The launcher, the npm shim and impeccable install download these on first run. Docs: https://impeccable.style

### [cli-v4.13.5](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.5) — CLI 4.13.5 (beta) _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> - **Loop in Antigravity.** `impeccable loop connect --agent antigravity` connects Antigravity to Impeccable Loop, and waiting for an answer runs in the background, so a card never blocks your agent.
> - **The designer starts itself.** Your connected agents are told to run `impeccable designer` when they start a dev server for a site you are iterating on, so you no longer start it by hand. A version whose CSS Loop's preview would drop is refused, with the selector to fix.
> - **Loop 0.2.6.** `impeccable loop install` installs Loop 0.2.6.
> - **Fewer false alarms.** The static scan resolves `rem` against the page's root font size, and a freshly seeded world no longer reads as out of date.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Merge pull request #2027 from pbakaus/loop/pin-0.2.7](https://github.com/pbakaus/impeccable/commit/06588f921cfe1dd0d4744976a8ca71edb2955237) | pbakaus |
| 2026-12-09 | [loop: pin Loop 0.2.7's checksum](https://github.com/pbakaus/impeccable/commit/12779bdea9bdbf9dcd9557c56fed13b7dbcf4e97) | pbakaus |
| 2026-12-09 | [Merge pull request #2023 from pbakaus/ext/live-browse-and-blur-resync](https://github.com/pbakaus/impeccable/commit/446a8aa66ce04ca9cfc5290c8b6352507cb57942) | pbakaus |
| 2026-12-09 | [Fix: hard-close paused tabs on URL updates and clear pending removal …](https://github.com/pbakaus/impeccable/commit/56426106d3c7b43f501185ec142d61232468e457) | pbakaus |
| 2026-12-09 | [Live extension: default to browse mode and preserve state across blur…](https://github.com/pbakaus/impeccable/commit/a00c1437cd33bf145e1db9c235820dbed1ac64fc) | pbakaus |
| 2026-12-09 | [Merge pull request #1999 from pbakaus/cli/login-own-home-loop-guard](https://github.com/pbakaus/impeccable/commit/5086aca52af224e1a9d90d1155ab919381c6077c) | pbakaus |
| 2026-12-09 | [Merge pull request #1995 from pbakaus/mcp/artifact-update-omitted-keys](https://github.com/pbakaus/impeccable/commit/f665d0ce5dbb155a3b57e9512285560b38e0e21c) | pbakaus |
| 2026-12-09 | [Extension: "You're connected" no longer shows the comped plan line (#…](https://github.com/pbakaus/impeccable/commit/866676875ba92d3c60f4db37c2da0766d5f57f0b) | abdulwahabone |
| 2026-12-09 | [Merge pull request #1951 from pbakaus/ext/no-internal-names](https://github.com/pbakaus/impeccable/commit/0e75bc064dfb95799c5f21d96482c68d1f5fe0f2) | pbakaus |
| 2026-12-09 | [Merge pull request #2018 from pbakaus/ext/remove-no-walks-fallback](https://github.com/pbakaus/impeccable/commit/127218bae5afd47d2d49c26e5e795e153606cfe8) | pbakaus |

[See all commits ↗](https://github.com/pbakaus/impeccable/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pbakaus/impeccable.git
```
