# assistant-ui/assistant-ui

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/assistant-ui/assistant-ui)

> Typescript/React Library for AI Chat 💬🚀

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | React chat UI for AI agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 13.7k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [20](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/trajectory@0.1.2](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.2) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 286.6 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/trajectory@0.1.2](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.2)
<sub>2026-12-20 · yesterday</sub>

> **Patch Changes**
> - [#11501](https://github.com/assistant-ui/assistant-ui/pull/11501) [`7eade94`](https://github.com/assistant-ui/assistant-ui/commit/7eade949f3358b2eae9d1ed2902269a1bf732d68) - fix: keep an edit's change and a written file exactly as written in the tree (no trimming), so copying one from its popover gives it byte for byte; `TREE_VERSION` is now 2, and trees from version 1 still draw ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/trajectory@0.1.1](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.1)
<sub>2026-12-20 · yesterday</sub>

> **Patch Changes**
> - [#11493](https://github.com/assistant-ui/assistant-ui/pull/11493) [`ab25a82`](https://github.com/assistant-ui/assistant-ui/commit/ab25a8277b79d65c7b2e22adefefc500265d0d8c) - feat: export the command helpers the tree is made with from `/tree`: `piecesOf`, `attachBefore`, `writtenText`, `statementsOf` and `statementState`, with their types (`CommandPiece`, `RecordedStatement`, `RecordedCommand`, `CommandStatement`, `Role`) ([@Yonom](https://github.com/Yonom))
> - [#11492](https://github.com/assistant-ui/assistant-ui/pull/11492) [`0948036`](https://github.com/assistant-ui/assistant-ui/commit/0948036781edbcea8f9c6b8e6bb81e5a615617f6) - feat: the transcript draws a `sed` that edits files in place as find → replace, the find struck and the replacement highlighted; a script it can't read for sure, or a `sed` that failed or never ran, draws as written ([@Yonom](https://github.com/Yonom))
> - [#11493](https://github.com/assistant-ui/assistant-ui/pull/11493) [`ab25a82`](https://github.com/assistant-ui/assistant-ui/commit/ab25a8277b79d65c7b2e22adefefc500265d0d8c) - fix: `/stream` no longer imports `statewire`, an optional peer, so it loads without it; `writeStatepatch` moves to `@assistant-ui/trajectory/stream/statewire` ([@Yonom](https://github.com/Yonom))
> - [#11492](https://github.com/assistant-ui/assistant-ui/pull/11492) [`0948036`](https://github.com/assistant-ui/assistant-ui/commit/0948036781edbcea8f9c6b8e6bb81e5a615617f6) - feat: an edit's change and a written file's content in a response popover wrap to its width, each line hanging past its indentation, and copy as written; a line over 1,000 characters leaves the view scrolling. An inline diff copies without its deleted lines or hunk breaks ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`c6f2554`](https://github.com/assistant-ui/assistant-ui/commit/c6f2554c7af880c307ba3bb963287980f07f1e1a), [`2f820e8`](https://github.com/assistant-ui/assistant-ui/commit/2f820e83ad52f6d0740dd72bbb24d5a76c77e252), [`4d93430`](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085)]:
> …

### [@assistant-ui/react@0.15.44](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.44)
<sub>2026-12-20 · yesterday</sub>

> **Patch Changes**
> - [#11499](https://github.com/assistant-ui/assistant-ui/pull/11499) [`2bd7749`](https://github.com/assistant-ui/assistant-ui/commit/2bd774963a50a55aeedc9d0c64906e971d2744ef) - fix(cli): agents are pointed at `setup` with the exact command, told to run it in the background and to add `--unattended` when nobody answers, at the agent gate, at the top of `--help`, in the package description and in the `@assistant-ui/react` entry comment; `setup <url> stream` records the setup session again, so a setup resumed after a foreground call timed out still lets its `init`, `create` and `add` steps through ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`e31f9e5`](https://github.com/assistant-ui/assistant-ui/commit/e31f9e548d997c16db2b77e219c9670a9cbf2268)]:
>   - assistant-stream@0.3.63

### [create-assistant-ui@0.0.105](https://github.com/assistant-ui/assistant-ui/releases/tag/create-assistant-ui%400.0.105)
<sub>2026-12-20 · yesterday</sub>

> **Patch Changes**
> - Updated dependencies [[`2bd7749`](https://github.com/assistant-ui/assistant-ui/commit/2bd774963a50a55aeedc9d0c64906e971d2744ef)]:
>   - assistant-ui@0.0.142

### [cmdfold@0.2.1](https://github.com/assistant-ui/assistant-ui/releases/tag/cmdfold%400.2.1)
<sub>2026-12-20 · yesterday</sub>

> **Patch Changes**
> - [#11486](https://github.com/assistant-ui/assistant-ui/pull/11486) [`c6f2554`](https://github.com/assistant-ui/assistant-ui/commit/c6f2554c7af880c307ba3bb963287980f07f1e1a) - fix: judge git's subcommand past its own options and their values (`git -C ~/x grep`, `git -c core.pager=cat log`, `--git-dir`, `--work-tree`, `--namespace`), and read `git grep`, `ls-remote`, `rev-list`, `show-ref`, `merge-base`, `name-rev`, `count-objects`, `var`, `check-attr`, `cherry`, `range-diff`, `whatchanged`, `verify-commit`/`verify-tag`, `fsck`, `stash list`/`show`, `worktree list`, `submodule status`, `notes list`/`show`, `config --get`/`--list`/`get`, and `branch`/`tag` listing forms (`--contains`, `--merged`, `--points-at`, `tag -l`); `remote add`/`set-url`, `reflog expire`/`delete`, `config k v` and `diff --output` edit ([@Yonom](https://github.com/Yonom))
>   fix: read `jj log`/`diff`/`op log`/`bookmark list` (not `jj describe`), and `gh api` with `-X GET` fields or an inline GraphQL query
> - [#11489](https://github.com/assistant-ui/assistant-ui/pull/11489) [`2f820e8`](https://github.com/assistant-ui/assistant-ui/commit/2f820e83ad52f6d0740dd72bbb24d5a76c77e252) - fix: `git branch -rd`/`-aD` and other short clusters holding a delete, move, copy or upstream flag edit; `git -c`/`--config-env` setting a program git runs (`core.pager`, `alias.*`, `diff.*.textconv`) or a value from a variable stays neutral; `gh api graphql` with a field from a variable or substitution stays neutral ([@Yonom](https://github.com/Yonom))
> - [#11490](https://github.com/assistant-ui/assistant-ui/pull/11490) [`4d93430`](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085) - fix: git and gh words are judged with their quotes taken off (`git -c 'core.pager=sh -c x' log` stays neutral, `gh api -X "GET"` reads), and an option's value that looks like a flag is skipped (`git branch --sort -committerdate` and `git tag --sort -version:refname` read, `git log --grep --output` reads) ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix: keep tool approvals on the reviewed LangChain calls (#11522)](https://github.com/assistant-ui/assistant-ui/commit/051af3400680fbbdf0aa84365359320d0f903ac3) | okisdev |
| 2026-12-21 | [feat(ui): shows archived threads and enables unarchiving (#11515)](https://github.com/assistant-ui/assistant-ui/commit/511a579aa90aaf32c7adfe582d7ebbc8567a1b2e) | okisdev |
| 2026-12-21 | [feat(ui): shows interrupted and failed counts in collapsed headers (#…](https://github.com/assistant-ui/assistant-ui/commit/ac15104a7bdaff55bb9aed84c1f75440aaccb4e5) | okisdev |
| 2026-12-21 | [docs(install): offer vlt in supported install choices (#11447)](https://github.com/assistant-ui/assistant-ui/commit/6f4b5c209e29ac949cce56cf47bc36970054dc6c) | ErickWendel |
| 2026-12-21 | [fix(docs): keep playground usable while streaming and browsing code (…](https://github.com/assistant-ui/assistant-ui/commit/34e9dc2e5148318cfcf2d63756f26e0ed9f49c52) | Kinfe123 |
| 2026-12-21 | [perf(docs): skips idle search preload in data saver mode (#11462)](https://github.com/assistant-ui/assistant-ui/commit/60228cf18d7a543d1bdc7cb971241ea82150c9c0) | Kinfe123 |
| 2026-12-21 | [feat(trajectory): renders prebuilt trees without converter imports (#…](https://github.com/assistant-ui/assistant-ui/commit/76aca16348b3baf7e1e0869636002754ba0140cb) | Yonom |
| 2026-12-21 | [ci(setup): skip Vercel builds when setup inputs are unchanged (#11453)](https://github.com/assistant-ui/assistant-ui/commit/0e786c8865b9b492cb8a063e4347e23bce3d0d2a) | Yonom |
| 2026-12-21 | [fix(react-pi): notifies extensions before evicted sessions close (#11…](https://github.com/assistant-ui/assistant-ui/commit/f450a48b1b862276e6088acdd3ae79302e65f280) | okisdev |
| 2026-12-21 | [fix(react): exclude top-anchor reserve from at-bottom state (#11508)](https://github.com/assistant-ui/assistant-ui/commit/5d04ab7e1220e3a882b236d80656e4cc8d5242b4) | rupic-app[bot] |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
