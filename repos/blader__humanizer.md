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
| ⭐ **Stars** | 80.7k |
| 🍴 **Forks** | 6.4k |
| 🐞 **Open issues + PRs** | [5](https://github.com/blader/humanizer/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-writing` `claude-code` `codex` `cursor` `prompt-engineering` `writing-tools` `ai-humanizer` `chatgpt` `claude` `humanize-ai-text` `humanizer` `llm` |
| 🕒 **Last activity** | 2026-12-13 (yesterday) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v5.0.0](https://github.com/blader/humanizer/releases/tag/v5.0.0) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 0.6 MB |
| 🌐 **Website** | https://skills.sh/blader/humanizer |

## 📦 Recent releases

### [v5.0.0](https://github.com/blader/humanizer/releases/tag/v5.0.0) — Humanizer v5.0.0
<sub>2026-12-13 · yesterday</sub>

> **Humanizer now returns one finished rewrite when you paste a draft.** You can copy it straight into an email, document or chat.
> If your workflow extracts the second draft from the old response, update it to use the single rewrite before upgrading. You can stay on [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) while you make that change.
> **Choose what you get back**
> | Ask | Result |
> |---|---|
> | “Humanize this.” | The finished text, with no commentary. |
> …

### [v4.1.0](https://github.com/blader/humanizer/releases/tag/v4.1.0) — Humanizer v4.1.0
<sub>2026-12-13 · yesterday</sub>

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

### [v3.1.0](https://github.com/blader/humanizer/releases/tag/v3.1.0) — Humanizer v3.1.0
<sub>2026-09-28 · 2mo ago</sub>

> Humanizer 3.1.0 adds a pattern for replies that re-explain what the reader already knows, and it tightens the skill so each rule is stated once.
> **What changed**
> - Added pattern #26 and section F for replies that re-explain context the reader already has (#269). It acts on replies, not standalone writing. 26 patterns total.
> - Extended the core rule so "something the reader did not already have" counts the surrounding conversation, not only earlier text.
> - Widened #25 to text that describes its own sourcing, assembly, or layout (#290), and added headings written for effect to #20.
> - Extended #2 to "That distinction matters." (#277) and to a sentence that explains what an example already showed (#295).
> …

### [v3.0.0](https://github.com/blader/humanizer/releases/tag/v3.0.0) — Humanizer v3.0.0
<sub>2026-09-06 · 3mo ago</sub>

> Humanizer 3.0.0 rebuilds the skill around one account of why AI text sounds the way it does, and consolidates 35 patterns into 25 with nothing dropped.
> **What changed**
> - **One account up front.** The skill opens with why AI text sounds the way it does: a model makes the choice that fits the widest range of readers, and every tell is a form of that default. Two rules follow: every kept sentence must add something the reader did not have, and a tell counts in proportion to how rarely a careful writer would make it on purpose.
> - **Patterns grouped in five sections and ordered by strength and frequency.** Staging instead of stating (1 to 5), Rhythm by rule (6 to 11), Inflation and borrowed authority (12 to 18), Formatting by rule (19 to 21), Leftovers from the chat and the draft (22 to 25). The not-X-but-Y contrast and the one-line closer come first and get the fullest treatment: every variant named, the paragraph-scale form, a one-sighting rule, and a final scan step.
> - **Duplicate guidance merged.** The workflow is one section instead of five. The dash rule is stated once. Each false-positive guard lives inside the pattern it guards, marked *weak alone* where one sighting should not trigger an edit.
> - **Aligned with the current Wikipedia article.** Dropped false ranges and synonym cycling, which Wikipedia now lists as a human habit and a historical indicator. Added vague connection or association. Extended the watch lists for words, notability, copulatives, sales language, disclaimers, and Markdown formatting. Moved dashes below triads.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Merge pull request #382 from blader/release-v5.0.0](https://github.com/blader/humanizer/commit/a7d8ee075f06e624024beac0d4485b179a5e16ab) | blader |
| 2026-12-13 | [Prepare Humanizer 5.0.0 for the new default rewrite format](https://github.com/blader/humanizer/commit/8ae163ecb5b4ff30fd9e8ab459563b70accde03f) | blader |
| 2026-12-13 | [Merge pull request #381 from blader/humanizer-editorial-pass](https://github.com/blader/humanizer/commit/187f882629019622705c6992496d98c667db0116) | blader |
| 2026-12-13 | [Restore the original Sonnet 5.5 rewrite, prompt and attribution](https://github.com/blader/humanizer/commit/253fada2f5f4a87f24644cb48537c13a88a881c0) | blader |
| 2026-12-13 | [Replace the model transcript with an illustrative Undo Send rewrite](https://github.com/blader/humanizer/commit/6dd72f0499856e8cccd59f1f3b7bea51b1042c89) | blader |
| 2026-12-13 | [Give the Undo Send demo a developer’s voice and a more recognizable s…](https://github.com/blader/humanizer/commit/bb40ea302d3a5ea1dcb5c1b20785886a4f570c1b) | blader |
| 2026-12-13 | [Show Undo Send in plain English and avoid manufactured dramatic fragm…](https://github.com/blader/humanizer/commit/d3ae5c1c087ea16ff5d47b1d7b48239410ef8d9d) | blader |
| 2026-12-13 | [Edit for voice and meaning without targeting a word count](https://github.com/blader/humanizer/commit/4b592f70ca55c154217d32d9fcc0f6de6f4274a2) | blader |
| 2026-12-13 | [Keep the greeting visible at every point in the animation](https://github.com/blader/humanizer/commit/d59d205f9f3b5c0a3c368851ba9a5e91030536ae) | blader |
| 2026-12-13 | [Show how Humanizer adds voice, context and humor when a draft needs more](https://github.com/blader/humanizer/commit/73d6729835f1e08d674405ad72738efa02af37ce) | blader |

[See all commits ↗](https://github.com/blader/humanizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/blader/humanizer.git
```
