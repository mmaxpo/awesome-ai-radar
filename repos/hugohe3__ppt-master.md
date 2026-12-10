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
| ⭐ **Stars** | 83.8k |
| 🍴 **Forks** | 6.5k |
| 🐞 **Open issues + PRs** | [1](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 95% · JavaScript 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v6.11.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.11.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 138.3 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v6.11.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.11.0)
<sub>2026-12-07 · 3d ago</sub>

> This minor release adds per-item transparency, animated GIF, and dependency-ordered reference-image editing directly to `image_gen.py --manifest`, improves native-alpha contact-sheet slicing in `slice_images.py`, fixes a false native table fill-parity block on `style.body_fill` / `style.band_fill`, and bundles Windows UTF-8 and text-wrapping fixes from the community.
> **AI Image Generation & Slicing**
> - **Unified mixed manifests (`image_gen.py`, `backend_openai.py`)**: `image_prompts.json` items now support optional `background` (`auto` | `opaque` | `transparent`), `reference_image` (with automatic DAG wave scheduling when referencing a same-manifest producer and cascade failure if the producer fails), `gif_frames` (2–16, OpenAI GPT Image 2.6+), and `gif_frame_ms`, alongside a single-image CLI `--background` option and per-call `background` overrides in the OpenAI backend (`4db48b29`, `5f8021c2`).
> - **Native-alpha contact-sheet slicing (`slice_images.py`)**: `--strict-alpha` failures on natively transparent sheets no longer sample hidden border RGB or print chroma-key `--bg`/`--tolerance` rerun advice; interior grid dividers that cross content now snap within ±25% of one cell span into nearby ≥2 px transparent (`alpha < 20`) gutters (row-first with column-first fallback), preventing organic silhouettes from clipping across nominal midlines (`ad487b74`, `f0fe791d`).
> **Converter, Quality Checker & CLI**
> - **Native table fill parity (`svg_to_pptx/native_objects/table.py`)**: `_native_table_fill_warnings` now shares `_resolved_table_cell_fill` with the exporter so whole-body or banded fallback rectangles carried by `style.body_fill` / `style.band_fill` no longer emit false fill-projection warnings (`e8950214`).
> …

### [v6.10.1](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.1)
<sub>2026-11-30 · 10d ago</sub>

> This patch release hardens concurrent project source imports, tightens Windows preview-server hosting behavior, redacts Pixabay API keys from error logs, and removes dev-only regression tests from the distributed skill-only ZIP so static skill security scanners no longer trip on test fixtures.
> **Packaging and Security**
> - **Skill-only release ZIP**: excluded `skills/ppt-master/scripts/tests/**` from `ppt-master-skill-v6.10.1.zip` (tests remain in the Git repository and full source archives) and replaced the `/etc/passwd` placeholder in `test_web_to_md_security.py` with `file:///fixture/example.txt` while keeping all URL-rejection and response-close assertions intact (#360, `6b01ba10`).
> - **Image search**: redacted Pixabay's query-string `key` parameter in `_try_provider` error messages so failed HTTP or transport requests never leak API credentials to stderr or error summaries (`758f825d`).
> **Project Management and Local Servers**
> - **Source import**: serialized overlapping `project_manager.py import-sources` runs per project with OS-level locking (`fcntl.flock` on POSIX, `msvcrt.locking` on Windows) to prevent filename collisions under `sources/` and lost updates to `images/image_manifest.json` (#359 by @jaewon0502, `f67aa5cf`).
> …

### [v6.10.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.0)
<sub>2026-11-19 · 21d ago</sub>

> Personal templates created through Create Template now live in a Git-ignored local library so repository updates never trip over personal registrations, the OpenAI image backend defaults to `gpt-image-2.6-sunburst`, Volcengine adds Seedream 5.0 with Ark as the default gateway, and a set of conversion, icon, notes, and Edit Native round-trip fixes resolves silent content loss and export aborts.
> **Templates and repository updates**
> - Personal library workspaces and indexes now default to Git-ignored `skills/ppt-master/templates/local/<kind_dir>/` while official built-in templates stay read-only unless `--builtin` is passed to `register_template.py`. Confirm UI, chat discovery, `apply_template.py`, and `mirror_template_materialize.py` merge built-in and local layers in memory without mutating tracked files (`fd2f058d`, `7e0df670`).
> - `update_repo.py` automatically migrates additive unstaged personal entries out of tracked `*_index.json` files into `templates/local/` before `git pull --ff-only`, so existing clones with registered custom templates update cleanly (`fd2f058d`).
> **AI image generation**
> - The OpenAI backend defaults to `gpt-image-2.6-sunburst` across `image_gen.py`, `.env.example`, and documentation (`5495a5cb`).
> …

### [v6.9.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.9.0)
<sub>2026-11-08 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Merge pull request #370 from NEW-Euglena/fix/windows-mirror-asset-and…](https://github.com/hugohe3/ppt-master/commit/a085102ddb68fb465c4b44f7597c7af34b2cca80) | hugohe3 |
| 2026-12-10 | [fix(mirror): handle Windows asset paths and refresh import authoring …](https://github.com/hugohe3/ppt-master/commit/b533dfda9a7af9e315a6920c58a213e44779d2ce) | NEW-Euglena |
| 2026-12-10 | [Merge pull request #371 from NANA-YMS/fix/notes-utf8-bom](https://github.com/hugohe3/ppt-master/commit/7bb168c72db57c56667e4668d2f9ef18b7d7d1b8) | hugohe3 |
| 2026-12-10 | [Fix speaker notes splitting with UTF-8 BOM](https://github.com/hugohe3/ppt-master/commit/ddfaf15aef20aa5707ccb75528332150f85017db) | NANA-YMS |
| 2026-12-10 | [docs(animations): balance object-lifecycle guidance and fix motion re…](https://github.com/hugohe3/ppt-master/commit/58cf5cc4b6e3b5a422a8dd51b233986461a4fd72) | hugohe3 |
| 2026-12-10 | [fix(animations): keep scaffold sparse, clarify group listing, and tig…](https://github.com/hugohe3/ppt-master/commit/731839796b128e90c12fd5d107ba5163922f4a9b) | hugohe3 |
| 2026-12-10 | [docs(image): record NB3 svg_layering blind and image-to-pptx falsific…](https://github.com/hugohe3/ppt-master/commit/f1c07aeba507bb67625668aeda10023274e0a8b0) | hugohe3 |
| 2026-12-10 | [fix(plugin): point plugin.json skills to ./ppt-master for Codex compa…](https://github.com/hugohe3/ppt-master/commit/1e951c4d7450b8fe135977e03deb465e5783eb26) | hugohe3 |
| 2026-12-09 | [docs(image): add 4K, mask sweep, 21:9 GIF, and multi-ref OpenAI 2.6 b…](https://github.com/hugohe3/ppt-master/commit/6358a54055d9b8f1d5ad97e2a7f8d8ebbd8a099e) | hugohe3 |
| 2026-12-09 | [docs(image): record OpenAI 2.6 benchmarks, decision boundaries, and a…](https://github.com/hugohe3/ppt-master/commit/80b6b19ed9152c4daa2863db94ccdfd6fc205c4f) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
