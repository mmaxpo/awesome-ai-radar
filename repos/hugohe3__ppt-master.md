# hugohe3/ppt-master

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/hugohe3/ppt-master)

> AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | Documents or topics to native PowerPoint decks |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 81.7k |
| 🍴 **Forks** | 6.4k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 95% · JavaScript 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v6.10.1](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.1) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 138.3 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v6.10.1](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.1)
<sub>2026-11-30 · yesterday</sub>

> This patch release hardens concurrent project source imports, tightens Windows preview-server hosting behavior, redacts Pixabay API keys from error logs, and removes dev-only regression tests from the distributed skill-only ZIP so static skill security scanners no longer trip on test fixtures.
> **Packaging and Security**
> - **Skill-only release ZIP**: excluded `skills/ppt-master/scripts/tests/**` from `ppt-master-skill-v6.10.1.zip` (tests remain in the Git repository and full source archives) and replaced the `/etc/passwd` placeholder in `test_web_to_md_security.py` with `file:///fixture/example.txt` while keeping all URL-rejection and response-close assertions intact (#360, `6b01ba10`).
> - **Image search**: redacted Pixabay's query-string `key` parameter in `_try_provider` error messages so failed HTTP or transport requests never leak API credentials to stderr or error summaries (`758f825d`).
> **Project Management and Local Servers**
> - **Source import**: serialized overlapping `project_manager.py import-sources` runs per project with OS-level locking (`fcntl.flock` on POSIX, `msvcrt.locking` on Windows) to prevent filename collisions under `sources/` and lost updates to `images/image_manifest.json` (#359 by @jaewon0502, `f67aa5cf`).
> …

### [v6.10.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.0)
<sub>2026-11-19 · 12d ago</sub>

> Personal templates created through Create Template now live in a Git-ignored local library so repository updates never trip over personal registrations, the OpenAI image backend defaults to `gpt-image-2.6-sunburst`, Volcengine adds Seedream 5.0 with Ark as the default gateway, and a set of conversion, icon, notes, and Edit Native round-trip fixes resolves silent content loss and export aborts.
> **Templates and repository updates**
> - Personal library workspaces and indexes now default to Git-ignored `skills/ppt-master/templates/local/<kind_dir>/` while official built-in templates stay read-only unless `--builtin` is passed to `register_template.py`. Confirm UI, chat discovery, `apply_template.py`, and `mirror_template_materialize.py` merge built-in and local layers in memory without mutating tracked files (`fd2f058d`, `7e0df670`).
> - `update_repo.py` automatically migrates additive unstaged personal entries out of tracked `*_index.json` files into `templates/local/` before `git pull --ff-only`, so existing clones with registered custom templates update cleanly (`fd2f058d`).
> **AI image generation**
> - The OpenAI backend defaults to `gpt-image-2.6-sunburst` across `image_gen.py`, `.env.example`, and documentation (`5495a5cb`).
> …

### [v6.9.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.9.0)
<sub>2026-11-08 · 23d ago</sub>

> Image to PPTX gains OCR text evidence, text-removed bases, and checked image layers, and now runs on any vision host with an `image_gen.py` reference-image backend. Narration adds an OpenAI Realtime provider, `image_gen.py` can produce animated GIFs on OpenAI `gpt-image-2.6`, and a round of conversion and round-trip fixes stops sources from being overwritten or silently altered.
> **Image to PPTX**
> - New `scripts/image_ocr.py`: `scan` OCRs normalized page images into reviewable text blocks (line boxes, estimated font size, sampled ink color), and the text layer becomes native text over a text-removed base. Removal results are composited back onto source pixels, and merged bases are checked for text left inside removal boxes (37efd014, e55a56ff, 574265a0, d1619e4f).
> - New `scripts/image_layers.py`: `check` verifies an extracted layer is registered against the page, `diff-matte` derives a layer from the page's own pixels, `mono-matte` cuts a single-color graphic (such as a white logo) cleanly from a key plate, and merges are layer-aware and honour occlusion (bbc84447, 3c5cd655, 4a68cdda, 79d7cf57).
> - The profile is no longer tied to one host: any vision host with a reference-image path works, either host-native editing or `image_gen.py --reference-image` (OpenAI, Gemini). Every page follows one assembly path; text removal defaults to `-b openai` and registered layers to `-b gemini`, with at most two residue retries before a page is marked for manual work (9577d604, 09547b1a, 7387d7b9, 6b0a2a5a, 8e809511).
> **AI image generation**
> …

### [v6.8.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.8.0)
<sub>2026-10-30 · 1mo ago</sub>

> The OpenAI image backend now defaults to `gpt-image-2.5-sunburst`, and image generation accepts any W:H aspect ratio. This release also brings a round of Edit Native, template-import, and source-conversion fixes that stop content from being silently dropped, plus PowerPoint-exact animation timing.
> **AI image generation**
> - The OpenAI backend now defaults to `gpt-image-2.5-sunburst`. Measured on the official endpoint at 1024×1024 medium, it used about a quarter of the output tokens of `gpt-image-2` (~$0.013 vs ~$0.053) and returned in about half the time. It also returns real RGBA for `OPENAI_BACKGROUND=transparent`. `OPENAI_MODEL` still overrides it (fc7aa7c5, 27be992f, af5029c7).
> - `aspect_ratio` accepts any positive W:H, decimals included (e.g. `1.85:1`). Unsupported ratios no longer fail a request: each backend picks the nearest size its model allows, reports the adaptation, and placement crops to the requested shape (b1b7f1b2, be8a19da, e61c34ed).
> - Rate limits are handled properly. `Retry-After` is honored by every backend and by manifest requeues. Waits are capped so that a huge header value can no longer crash the run or block it for a day, and a run that stops with items still pending exits non-zero (c02689f4, 230afab1, 4c3961a8, 625e05a9).
> - `--filename` values containing dots (`gpt-image-2.5-sunburst_hero`) are no longer truncated at the last dot, which made each such run silently overwrite the previous file (c02689f4).
> …

### [v6.7.3](https://github.com/hugohe3/ppt-master/releases/tag/v6.7.3)
<sub>2026-10-22 · 1mo ago</sub>

> Patch release: Edit Native and native-object fixes that stop a round trip from failing or silently replacing content, plus a readable fallback for native formulas outside PowerPoint.
> **Edit Native PPTX**
> - An explicit Morph pair whose endpoint sits on an otherwise unchanged page no longer crashes with `KeyError`. The page keeps its source bytes, and only the shape name the pair needs is patched (604ecdec).
> - Moving an imported object that kept its source text body (for example Office Math that could not be rebuilt as a formula) restores that text body at the new position. Before, any move rebuilt the formulas as plain text. Edits that do change the text still rebuild it, and now warn when native math would become plain text (2e1658cc).
> - Imported charts and block formulas rebuilt during a round trip keep their source shape id. Before, export stopped with "Edited slide removed source animation target(s)" (0db9d903, cd445683).
> **Native charts and formulas**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(tests): read materialized SVG as UTF-8 in degenerate text-frame r…](https://github.com/hugohe3/ppt-master/commit/36da87803977e55bb6ea5de6ec1deab18f4656c2) | hugohe3 |
| 2026-12-01 | [Merge pull request #362 from gao-jian-bin/fix/utf8-stdin-windows](https://github.com/hugohe3/ppt-master/commit/8f2f5e72a931e9ee0133eb4e6df25b754a909bf6) | hugohe3 |
| 2026-12-01 | [fix(console): decode piped stdin as strict UTF-8 at UTF-8 CLI read sites](https://github.com/hugohe3/ppt-master/commit/91be963b6e716325cb8afbccc53ee5aca011357d) | gao-jian-bin |
| 2026-12-01 | [fix(text-measure): preserve explicit non-breaking spaces during wrap …](https://github.com/hugohe3/ppt-master/commit/5860bbe22076339160a73f200a0ea02b382fe6ef) | hugohe3 |
| 2026-11-30 | [chore(release): bump version to 6.10.1](https://github.com/hugohe3/ppt-master/commit/ecc52633e52b010b42cc74264500d5b8aadf170b) | hugohe3 |
| 2026-11-30 | [fix(image-search): redact Pixabay API keys from provider errors](https://github.com/hugohe3/ppt-master/commit/758f825d4ece93737f350cee0867358b46f15de6) | hugohe3 |
| 2026-11-30 | [test(web-to-md): use a harmless file URL in rejection tests (#360)](https://github.com/hugohe3/ppt-master/commit/6b01ba102677589a44f2377c90d380b5938dfff5) | hugohe3 |
| 2026-11-28 | [Merge pull request #359 from jaewon0502/fix/atomic-source-import](https://github.com/hugohe3/ppt-master/commit/bb48b2b114256ae9734f84e8ff18cb050b6d27e0) | hugohe3 |
| 2026-11-28 | [fix(import): serialize concurrent import-sources runs per project](https://github.com/hugohe3/ppt-master/commit/f67aa5cf81027c19c2bd76320c5d37e75404f447) | jaewon0502 |
| 2026-11-20 | [fix(servers): narrow Windows breakaway fallback and document foregrou…](https://github.com/hugohe3/ppt-master/commit/63a03673d5c3c928e7f52983a2c8ec65bac30002) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
