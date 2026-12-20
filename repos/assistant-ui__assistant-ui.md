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
| 🐞 **Open issues + PRs** | [35](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/trajectory@0.1.2](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.2) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 286.2 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/trajectory@0.1.2](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.2)
<sub>2026-12-20 · today</sub>

> **Patch Changes**
> - [#11501](https://github.com/assistant-ui/assistant-ui/pull/11501) [`7eade94`](https://github.com/assistant-ui/assistant-ui/commit/7eade949f3358b2eae9d1ed2902269a1bf732d68) - fix: keep an edit's change and a written file exactly as written in the tree (no trimming), so copying one from its popover gives it byte for byte; `TREE_VERSION` is now 2, and trees from version 1 still draw ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/trajectory@0.1.1](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.1)
<sub>2026-12-20 · today</sub>

> **Patch Changes**
> - [#11493](https://github.com/assistant-ui/assistant-ui/pull/11493) [`ab25a82`](https://github.com/assistant-ui/assistant-ui/commit/ab25a8277b79d65c7b2e22adefefc500265d0d8c) - feat: export the command helpers the tree is made with from `/tree`: `piecesOf`, `attachBefore`, `writtenText`, `statementsOf` and `statementState`, with their types (`CommandPiece`, `RecordedStatement`, `RecordedCommand`, `CommandStatement`, `Role`) ([@Yonom](https://github.com/Yonom))
> - [#11492](https://github.com/assistant-ui/assistant-ui/pull/11492) [`0948036`](https://github.com/assistant-ui/assistant-ui/commit/0948036781edbcea8f9c6b8e6bb81e5a615617f6) - feat: the transcript draws a `sed` that edits files in place as find → replace, the find struck and the replacement highlighted; a script it can't read for sure, or a `sed` that failed or never ran, draws as written ([@Yonom](https://github.com/Yonom))
> - [#11493](https://github.com/assistant-ui/assistant-ui/pull/11493) [`ab25a82`](https://github.com/assistant-ui/assistant-ui/commit/ab25a8277b79d65c7b2e22adefefc500265d0d8c) - fix: `/stream` no longer imports `statewire`, an optional peer, so it loads without it; `writeStatepatch` moves to `@assistant-ui/trajectory/stream/statewire` ([@Yonom](https://github.com/Yonom))
> - [#11492](https://github.com/assistant-ui/assistant-ui/pull/11492) [`0948036`](https://github.com/assistant-ui/assistant-ui/commit/0948036781edbcea8f9c6b8e6bb81e5a615617f6) - feat: an edit's change and a written file's content in a response popover wrap to its width, each line hanging past its indentation, and copy as written; a line over 1,000 characters leaves the view scrolling. An inline diff copies without its deleted lines or hunk breaks ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`c6f2554`](https://github.com/assistant-ui/assistant-ui/commit/c6f2554c7af880c307ba3bb963287980f07f1e1a), [`2f820e8`](https://github.com/assistant-ui/assistant-ui/commit/2f820e83ad52f6d0740dd72bbb24d5a76c77e252), [`4d93430`](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085)]:
> …

### [@assistant-ui/react@0.15.44](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.44)
<sub>2026-12-20 · today</sub>

> **Patch Changes**
> - [#11499](https://github.com/assistant-ui/assistant-ui/pull/11499) [`2bd7749`](https://github.com/assistant-ui/assistant-ui/commit/2bd774963a50a55aeedc9d0c64906e971d2744ef) - fix(cli): agents are pointed at `setup` with the exact command, told to run it in the background and to add `--unattended` when nobody answers, at the agent gate, at the top of `--help`, in the package description and in the `@assistant-ui/react` entry comment; `setup <url> stream` records the setup session again, so a setup resumed after a foreground call timed out still lets its `init`, `create` and `add` steps through ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`e31f9e5`](https://github.com/assistant-ui/assistant-ui/commit/e31f9e548d997c16db2b77e219c9670a9cbf2268)]:
>   - assistant-stream@0.3.63

### [create-assistant-ui@0.0.105](https://github.com/assistant-ui/assistant-ui/releases/tag/create-assistant-ui%400.0.105)
<sub>2026-12-20 · today</sub>

> **Patch Changes**
> - Updated dependencies [[`2bd7749`](https://github.com/assistant-ui/assistant-ui/commit/2bd774963a50a55aeedc9d0c64906e971d2744ef)]:
>   - assistant-ui@0.0.142

### [cmdfold@0.2.1](https://github.com/assistant-ui/assistant-ui/releases/tag/cmdfold%400.2.1)
<sub>2026-12-20 · today</sub>

> **Patch Changes**
> - [#11486](https://github.com/assistant-ui/assistant-ui/pull/11486) [`c6f2554`](https://github.com/assistant-ui/assistant-ui/commit/c6f2554c7af880c307ba3bb963287980f07f1e1a) - fix: judge git's subcommand past its own options and their values (`git -C ~/x grep`, `git -c core.pager=cat log`, `--git-dir`, `--work-tree`, `--namespace`), and read `git grep`, `ls-remote`, `rev-list`, `show-ref`, `merge-base`, `name-rev`, `count-objects`, `var`, `check-attr`, `cherry`, `range-diff`, `whatchanged`, `verify-commit`/`verify-tag`, `fsck`, `stash list`/`show`, `worktree list`, `submodule status`, `notes list`/`show`, `config --get`/`--list`/`get`, and `branch`/`tag` listing forms (`--contains`, `--merged`, `--points-at`, `tag -l`); `remote add`/`set-url`, `reflog expire`/`delete`, `config k v` and `diff --output` edit ([@Yonom](https://github.com/Yonom))
>   fix: read `jj log`/`diff`/`op log`/`bookmark list` (not `jj describe`), and `gh api` with `-X GET` fields or an inline GraphQL query
> - [#11489](https://github.com/assistant-ui/assistant-ui/pull/11489) [`2f820e8`](https://github.com/assistant-ui/assistant-ui/commit/2f820e83ad52f6d0740dd72bbb24d5a76c77e252) - fix: `git branch -rd`/`-aD` and other short clusters holding a delete, move, copy or upstream flag edit; `git -c`/`--config-env` setting a program git runs (`core.pager`, `alias.*`, `diff.*.textconv`) or a value from a variable stays neutral; `gh api graphql` with a field from a variable or substitution stays neutral ([@Yonom](https://github.com/Yonom))
> - [#11490](https://github.com/assistant-ui/assistant-ui/pull/11490) [`4d93430`](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085) - fix: git and gh words are judged with their quotes taken off (`git -c 'core.pager=sh -c x' log` stays neutral, `gh api -X "GET"` reads), and an option's value that looks like a flag is skipped (`git branch --sort -committerdate` and `git tag --sort -version:refname` read, `git log --grep --output` reads) ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [chore: update versions (#11502)](https://github.com/assistant-ui/assistant-ui/commit/47cc85f61369b2c92b40826115550cd0ad29d1ac) | assistant-ui-bot[bot] |
| 2026-12-20 | [fix(trajectory): preserves edit and write text exactly (#11501)](https://github.com/assistant-ui/assistant-ui/commit/7eade949f3358b2eae9d1ed2902269a1bf732d68) | Yonom |
| 2026-12-20 | [chore: update versions (#11488)](https://github.com/assistant-ui/assistant-ui/commit/aa61a45305c24eaea924b3c112db821f4b38f968) | assistant-ui-bot[bot] |
| 2026-12-20 | [fix(cli): agents resume setup without losing sessions (#11499)](https://github.com/assistant-ui/assistant-ui/commit/2bd774963a50a55aeedc9d0c64906e971d2744ef) | Yonom |
| 2026-12-20 | [chore(trajectory-ui): registry installs use published trajectory pack…](https://github.com/assistant-ui/assistant-ui/commit/0948036781edbcea8f9c6b8e6bb81e5a615617f6) | Yonom |
| 2026-12-20 | [feat(trajectory-ui): wrap file contents and diffs in response popover…](https://github.com/assistant-ui/assistant-ui/commit/3c36d3c7e46861113aeb026141aab83d14618276) | Yonom |
| 2026-12-20 | [feat(trajectory): exposes command helpers from /tree; fixes /stream w…](https://github.com/assistant-ui/assistant-ui/commit/ab25a8277b79d65c7b2e22adefefc500265d0d8c) | Yonom |
| 2026-12-19 | [feat(trajectory-ui): renders in-place sed edits as find and replace (…](https://github.com/assistant-ui/assistant-ui/commit/65c06099283dd7327e555288e23d8cadfd8b0c30) | Yonom |
| 2026-12-19 | [fix(setup): install prestyled shadcn components by default (#11456)](https://github.com/assistant-ui/assistant-ui/commit/f3ea2f7b40fdd01dc030dedb51f9b7977ada4fa7) | Yonom |
| 2026-12-19 | [fix(cmdfold): classifies shell words and skips option values (#11490)](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
