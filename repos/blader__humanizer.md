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
| ⭐ **Stars** | 86.4k |
| 🍴 **Forks** | 6.9k |
| 🐞 **Open issues + PRs** | [3](https://github.com/blader/humanizer/issues) |
| 💻 **Languages** | — |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-writing` `claude-code` `codex` `cursor` `prompt-engineering` `writing-tools` `ai-humanizer` `chatgpt` `claude` `humanize-ai-text` `humanizer` `llm` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v5.0.2](https://github.com/blader/humanizer/releases/tag/v5.0.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 0.5 MB |
| 🌐 **Website** | https://skills.sh/blader/humanizer |

## 📦 Recent releases

### [v5.0.2](https://github.com/blader/humanizer/releases/tag/v5.0.2) — Humanizer v5.0.2
<sub>2026-12-19 · 12d ago</sub>

> **What changed**
> - Replaced the hero Undo Send Before/After example in `assets/undo-send.svg` and `README.md` with a more recognizable AI draft and a plain rewrite that works directly with `Humanize this:` (#393).
> Full changes since v5.0.1: https://github.com/blader/humanizer/compare/v5.0.1...v5.0.2

### [v5.0.1](https://github.com/blader/humanizer/releases/tag/v5.0.1) — Humanizer v5.0.1
<sub>2026-12-19 · 12d ago</sub>

> **What changed**
> - Tightened prose in `README.md` and `SKILL.md` to remove staged setups, aphoristic closers, forced triads, and mixed curly/straight apostrophes (#391).
> - Replaced contrived Before/After and writing-sample examples across `README.md` and `SKILL.md` with grounded drafts and plain rewrites (#391).
> - Folded the Codex plugin marketplace install commands under the `Codex` heading in `README.md` (#391).
> Full changes since v5.0.0: https://github.com/blader/humanizer/compare/v5.0.0...v5.0.1

### [v5.0.0](https://github.com/blader/humanizer/releases/tag/v5.0.0) — Humanizer v5.0.0
<sub>2026-12-13 · 19d ago</sub>

> **Humanizer now returns one finished rewrite when you paste a draft.** You can copy it straight into an email, document or chat.
> If your workflow extracts the second draft from the old response, update it to use the single rewrite before upgrading. You can stay on [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) while you make that change.
> **Choose what you get back**
> | Ask | Result |
> |---|---|
> | “Humanize this.” | The finished text, with no commentary. |
> …

### [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) — Humanizer v4.1.0
<sub>2026-12-13 · 19d ago</sub>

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
| 2026-12-30 | [Merge pull request #415 from Oscar-Williams/fix/workshop-feedback-exa…](https://github.com/blader/humanizer/commit/4440bf266fc1958ed52729e830c0c9139f6dbfc3) | blader |
| 2026-12-30 | [Make peer feedback explicit in the workshop example for pattern 6](https://github.com/blader/humanizer/commit/890c777e10bc0401b7bcd38a108cc71fe42f0bc6) | Oscar-Williams |
| 2026-12-28 | [Merge pull request #414 from blader/blader/simplify-package-checks-20…](https://github.com/blader/humanizer/commit/897c4c2d4ba6af94e842382c0a1df9fea419e121) | blader |
| 2026-12-28 | [Replace Python package checks with a direct comparison of the skill c…](https://github.com/blader/humanizer/commit/c19c8080e51ac8e33301095af1693a1607c22372) | blader |
| 2026-12-28 | [Merge pull request #383 from CJstate/fix/reject-empty-plugin-descript…](https://github.com/blader/humanizer/commit/bff6e07d4865aec6260a0e60e04fce6c420db92a) | blader |
| 2026-12-28 | [Merge main, keep the validator executable and move the fix to Unreleased](https://github.com/blader/humanizer/commit/a834f71d1cf6a604f412bf6b2c721f0f1f56baf8) | blader |
| 2026-12-28 | [Merge pull request #400 from mdabydeen/fix/humanizer-update-url](https://github.com/blader/humanizer/commit/e5cdac8abcc2e8e54f006224106a560899aaadce) | blader |
| 2026-12-28 | [Run the example checks in CI and preserve the published release notes](https://github.com/blader/humanizer/commit/1cb8710ed9e92a543d4c67579aa523e468d8584f) | blader |
| 2026-12-22 | [Keep the 99% target in the README pattern 26 example](https://github.com/blader/humanizer/commit/4350cc15847abefdf5300dd9db2dffe9a1d268a6) | mdabydeen |
| 2026-12-19 | [Merge pull request #394 from blader/release-v5.0.2](https://github.com/blader/humanizer/commit/772ddef05eaca885ea74a24eb3ff56c96a200a3b) | blader |

[See all commits ↗](https://github.com/blader/humanizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/blader/humanizer.git
```
