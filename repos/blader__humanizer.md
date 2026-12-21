# blader/humanizer

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/blader/humanizer)

> Agent skill that removes signs of AI-generated writing from text

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Skill that removes signs of AI-generated writing |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 83.1k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [7](https://github.com/blader/humanizer/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-writing` `claude-code` `codex` `cursor` `prompt-engineering` `writing-tools` `ai-humanizer` `chatgpt` `claude` `humanize-ai-text` `humanizer` `llm` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v5.0.2](https://github.com/blader/humanizer/releases/tag/v5.0.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 0.5 MB |
| 🌐 **Website** | https://skills.sh/blader/humanizer |

## 📦 Recent releases

### [v5.0.2](https://github.com/blader/humanizer/releases/tag/v5.0.2) — Humanizer v5.0.2
<sub>2026-12-19 · yesterday</sub>

> **What changed**
> - Replaced the hero Undo Send Before/After example in `assets/undo-send.svg` and `README.md` with a more recognizable AI draft and a plain rewrite that works directly with `Humanize this:` (#393).
> Full changes since v5.0.1: https://github.com/blader/humanizer/compare/v5.0.1...v5.0.2

### [v5.0.1](https://github.com/blader/humanizer/releases/tag/v5.0.1) — Humanizer v5.0.1
<sub>2026-12-19 · yesterday</sub>

> **What changed**
> - Tightened prose in `README.md` and `SKILL.md` to remove staged setups, aphoristic closers, forced triads, and mixed curly/straight apostrophes (#391).
> - Replaced contrived Before/After and writing-sample examples across `README.md` and `SKILL.md` with grounded drafts and plain rewrites (#391).
> - Folded the Codex plugin marketplace install commands under the `Codex` heading in `README.md` (#391).
> Full changes since v5.0.0: https://github.com/blader/humanizer/compare/v5.0.0...v5.0.1

### [v5.0.0](https://github.com/blader/humanizer/releases/tag/v5.0.0) — Humanizer v5.0.0
<sub>2026-12-13 · 8d ago</sub>

> **Humanizer now returns one finished rewrite when you paste a draft.** You can copy it straight into an email, document or chat.
> If your workflow extracts the second draft from the old response, update it to use the single rewrite before upgrading. You can stay on [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) while you make that change.
> **Choose what you get back**
> | Ask | Result |
> |---|---|
> | “Humanize this.” | The finished text, with no commentary. |
> …

### [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) — Humanizer v4.1.0
<sub>2026-12-13 · 8d ago</sub>

> You can now preview and install Humanizer with GitHub CLI.
> ```sh
> gh skill preview blader/humanizer humanizer
> gh skill install blader/humanizer humanizer
> ```
> The install command adds Humanizer to the current project. Add `--scope user` to use it across projects. If your version of GitHub CLI lacks the skill command, [update GitHub CLI](https://cli.github.com/) or use the [other installation options](https://github.com/blader/humanizer/tree/v4.1.0#installation).
> …

### [v4.0.0](https://github.com/blader/humanizer/releases/tag/v4.0.0) — Humanizer v4.0.0
<sub>2026-11-10 · 1mo ago</sub>

> Humanizer 4.0.0 lets the skill add a specific detail where the text is generic, and it rewrites the skill's own instructions and examples to be clearer.
> A rewrite may now contain a detail that was not in your text. If you rely on the old rule, stay on v3.1.0.
> **What changed**
> - The skill no longer forbids adding facts. Where the text is generic, it now adds a specific detail it knows to be true. It still keeps every claim the original made and treats a lost or changed claim as an error. This reverses the no-invention rule from 2.9.0. Patterns 14 and 17 follow the same change.
> - Reworked 15 "After" examples in `SKILL.md` and both README examples. Several were vaguer or stiffer than the text they replaced, used phrases from the skill's own watch lists, or changed a stated fact.
> - File mode now reads the whole current file before editing, even one written in the same session. Its summary says how many sections it reviewed, so a partial pass is visible (#326, #327).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Merge pull request #394 from blader/release-v5.0.2](https://github.com/blader/humanizer/commit/772ddef05eaca885ea74a24eb3ff56c96a200a3b) | blader |
| 2026-12-19 | [Release Humanizer 5.0.2](https://github.com/blader/humanizer/commit/0c6cec54e991838dec02f94cb796f219489ecaab) | blader |
| 2026-12-19 | [Merge pull request #393 from blader/update-hero-example](https://github.com/blader/humanizer/commit/8bdda5edb9f781d7b1664ab145067d650b2c4d1c) | blader |
| 2026-12-19 | [Update Undo Send hero example and SVG](https://github.com/blader/humanizer/commit/90c774db8734508155c1715f3b6cd49793d10d51) | blader |
| 2026-12-19 | [Merge pull request #392 from blader/release-v5.0.1](https://github.com/blader/humanizer/commit/f71fb82485eea4b8c4ba046d18578fe780f5fc04) | blader |
| 2026-12-19 | [Release Humanizer 5.0.1](https://github.com/blader/humanizer/commit/124aa87154d68ff0d85926c0fcc66acfc4606edd) | blader |
| 2026-12-19 | [Merge pull request #391 from blader/humanize-readme-prose](https://github.com/blader/humanizer/commit/7531e8b5844ced77335a273c19802098fb539897) | blader |
| 2026-12-19 | [Humanize README examples and SKILL.md prose and examples](https://github.com/blader/humanizer/commit/cfb36833960581f0557e3397452c38d5ae8a0fd9) | blader |
| 2026-12-19 | [Humanize README prose](https://github.com/blader/humanizer/commit/918c06d285a8b6d19bdb82b0f1bb5025e93a79c4) | blader |
| 2026-12-13 | [Merge pull request #382 from blader/release-v5.0.0](https://github.com/blader/humanizer/commit/a7d8ee075f06e624024beac0d4485b179a5e16ab) | blader |

[See all commits ↗](https://github.com/blader/humanizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/blader/humanizer.git
```
