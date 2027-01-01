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
| ⭐ **Stars** | 88.0k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.6.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.6.0) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 148.5 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.6.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.6.0)
<sub>2027-01-01 · today</sub>

> **What's Changed**
> This minor release removes PPT Master's legacy system-font ceiling with an **18-family curated OFL-1.1 open font catalog**, **automatic PowerPoint EOT v2.1 subset font embedding**, **cross-platform user-level font installation**, and **preflight font readiness checks**, alongside a comprehensive hardening sweep across text encoding, HTML/image `data:` URIs, XML recovery, and media validation.
> **Curated Open Font System & EOT v2.1 Auto-Embedding**
> - **18-family / 23-source curated OFL-1.1 catalog & 5-tier font availability strategy** (`2cb4049a`, `f76b8887`): Expanded beyond legacy Windows/Office fonts to 18 verified OFL-1.1 families (`Noto Serif SC`, `Noto Sans SC`, `LXGW WenKai`, `Ma Shan Zheng`, `ZCOOL KuaiLe`, `LXGW Marker Gothic`, `Swei Gothic CJK SC`, `Smiley Sans`, `ZCOOL XiaoWei`, `Noto Serif TC`, `Noto Serif JP`, `Noto Sans KR`, `Source Serif 4`, `Inter`, `Playfair Display`, `Space Grotesk`, `Fredoka`, `IBM Plex Mono`), including 3 dedicated true-italic variable sources (`Source Serif 4`, `Playfair Display`, `Inter`) and standalone 500 `Medium` weights. Stopped silently downgrading Office cloud (`STZhongsong`, `STKaiti`, `Aptos`, etc.) and custom fonts back to `Microsoft YaHei`.
> - **On-demand external cache & EOT v2.1 subset embedding** (`8be46efc`): Cached curated OFL TTFs outside Git (`~/.cache/ppt-master/fonts/`) with SHA-256 verification and added automatic PowerPoint-native EOT v2.1 `.fntdata` subset embedding (`--font-embed subset` default, plus `editable` / `full` / `none`) and automatic LibreOffice font mounting for accurate slide previews.
> - **Cross-platform user-level font install & preflight readiness** (`f76b8887`): Added `font_assets.py install` / `uninstall` / `sync --install` (macOS, Linux, Windows without admin privileges), updated onboarding & brand docs, and integrated non-blocking `fontTools` / curated OFL readiness checks (`--require fonts` / `--require font-embed`) into `preflight.py`.
> …

### [v8.5.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.5.2)
<sub>2026-12-31 · today</sub>

> **What's Changed**
> Hotfix release addressing Python 3.10–3.13 compatibility and real-world PPTX slide part numbering edge cases reported after `v8.5.0`/`v8.5.1`.
> **Python 3.10–3.13 Compatibility**
> - **Fix missing `Optional` import in `svg_quality/checker.py`** (#421, closes #420): Resolved an import-time `NameError` on Python 3.10–3.13 (previously masked on Python 3.14 by PEP 649 deferred annotations). Thanks to @tom613951 for the PR.
> - **Guard deferred annotations & import `Any` in `slide_to_svg.py`** (`ca553ac9`): Added `typing.get_type_hints()` regression checks in `test_svg_quality_checker.py` so missing annotation imports are caught on Python 3.14 as well, and added the missing `Any` import in `pptx_to_svg/slide_to_svg.py`.
> **Native PPTX Preserve & OOXML Slide Part Resolution**
> …

### [v8.5.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.5.1)
<sub>2026-12-31 · today</sub>

> This patch release significantly accelerates native PPTX export, lossless slide preview rendering, and multi-slide backdrop contrast checking, cleans up disposable draft staging files after publication, resolves workflow friction across transition-only verification, slice grid orientation, Wikimedia rate-limit reporting, and `svg_slide.py` study discovery, and sharpens aesthetic-fit judgment for canvas grounds and spot-illustration sheets.
> **Export, Preview & Checker Performance + Post-Publish Cleanup**
> - **Per-export media optimization cache**: cached `_optimize_image_for_pptx()` output bytes across slides within a single export lifecycle (keyed by source content SHA-256 and exact sizing/format/quality parameters while keeping per-placement crop, geometry, and relationships independent), cutting repeated large-PNG re-encoding dramatically (up to ~5.9× faster native export on image-reuse decks with byte-identical media/XML) (`95346572`).
> - **Fast lossless 150 DPI preview PNGs**: switched `pptx_preview.py` to Poppler PPM output + Pillow `compress_level=1` lossless PNG encoding with bounded 2-worker page streaming (up to ~8× faster PDF-to-PNG conversion with 100% pixel-identical RGB output) (`95346572`).
> - **Project-scoped backdrop contrast cache & advisory aggregation**: lifted raster decoding cache across pages within one `svg_quality_checker.py` run and grouped shared backdrop/foreground advisories under an explicit `backdrop_contrast` diagnostic category (`95346572`).
> - **Post-publish staging cleanup**: `--publish-draft` now removes consumed one-shot draft artifacts (`draft.pptx`, `draft.pdf`, `draft.odp`, `draft.report.json`, `draft_meta.json`, `png/`, `chartex_svg/`) after atomic publication while retaining `contact_sheet.png`, `delivery_receipt.json`, and compact audit reports/logs — trimming published `validation/` footprints by ~94–95% (`95346572`).
> …

### [v8.5.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.5.0)
<sub>2026-12-31 · yesterday</sub>

> This minor release expands PPT Master into a 25-preset multi-surface design system with surface-aware archetypes and typography norms, upgrades `inspect-reference` to full-deck multimodal inspection across PPTX, PDF, and static images, refines dense-deck motion defaults and Beautify VI palette anchoring, and ships targeted fixes across ChartEx waterfall charts, structured layout export, PDF table reconstruction, and orientation-aware image search.
> **Multi-Surface Canvas Catalog & Surface Archetypes**
> - **Canva-aligned 25-preset canvas system**: expanded `CANVAS_FORMATS` and `canvas-formats.md` with Canva-aligned presentation, print, social, cover, ultra-wide, standee, card, and e-commerce presets, preset-specific margins and keep-clear safe zones, alias normalization, Confirm UI catalog/validation/UX improvements, and updated position calculation (`d52aa544`, `1045c74e`, `bf3b66f9`, `fa361d0b`).
> - **Surface archetypes & viewing-distance typography norms**: introduced `surface-archetypes.md` covering format-native composition, viewing-distance font norms, and static defaults for non-slide media, paired with localized surface-aware delivery placeholders and production default hints in Confirm UI (`b4bdefaa`, `9d069fc9`).
> - **Surface-aware quality checker**: de-biased readability and table checks for non-slide surfaces and forwarded initialized format metadata reliably across workflow commands (`2dacfc3b`).
> **Full-Deck Visual Reference Inspection (`inspect-reference`)**
> …

### [v8.4.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.4.1)
<sub>2026-12-30 · yesterday</sub>

> This patch release strengthens out-of-the-box visual richness and runtime reliability across Quick Mode and Guided Mode: adding a tiered `preflight.py` dependency gate, hardening Live Preview startup and local UI server locks, upgrading composition recall to 9-tile sampling, activating reusable role-tiered canvas grounds and transparent spot-illustration sheets under a default-on capability kit, adding composite backdrop contrast verification, and recording provenance automatically for AI-generated and sliced assets.
> **Preflight Gate, Live Preview & Local UI Hardening**
> - **Tiered dependency preflight (`preflight.py`)**: introduced profile- and feature-scoped startup dependency validation (`--profile`, `--require`), interpreter path preservation, real version/API probes, Windows quoting fixes, explicit surfacing of import failures, and remote-document preflight scoping (`78d2a2ed`, `013bddf7`, `d857dcb0`).
> - **Live Preview & local server reliability**: restored default pre-P01 Live Preview auto-startup, guarded plain-mode reuse when `--live` is requested, enforced route revision gates on browser re-export, bypassed environment proxies for loopback `/api/health` checks (`urlopen_local`), verified server identity across `confirm_ui` / `svg_editor`, added frontend `/api/config` retries, and recovered dead/recycled self-PID locks cleanly before daemon spawn (`970347aa`, `db8f20b8`, `6c871697`, `c8157fc9`).
> - **Intake & image-validation security**: hardened HTML/web intake against non-public targets and WeChat anti-bot challenge false positives, fixed bounded response streaming, validated XML prolog `<!ENTITY` guards, aligned SVG asset metadata, and passed `inspect-images` cleanly (`afdbb29f`, `8023bd04`, `d857dcb0`).
> **Composition Recall, Default-On Capability Kit & Visual Craft**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [chore(release): bump version to 8.6.0](https://github.com/hugohe3/ppt-master/commit/10418bdd618ac3258cf21e7986b2564490aec17e) | hugohe3 |
| 2027-01-01 | [feat(fonts): expand curated OFL catalog to 18 families with true ital…](https://github.com/hugohe3/ppt-master/commit/f76b88874abe693330acbb8959ea868b11372439) | hugohe3 |
| 2027-01-01 | [Add bundled OFL glyph advances and mount font cache in text_measure c…](https://github.com/hugohe3/ppt-master/commit/5e63019fc16ad10ba4be391816ce61d0d3ea2c0a) | hugohe3 |
| 2027-01-01 | [Update typography prompts, docs, and manifest for curated OFL fonts (…](https://github.com/hugohe3/ppt-master/commit/9c233fa02b7b78506df6bbc764c748eb2670650e) | hugohe3 |
| 2027-01-01 | [Fix svg_slide external image data URI call arguments](https://github.com/hugohe3/ppt-master/commit/324ae93931f0856007c242bf416b26e2132173fc) | hugohe3 |
| 2027-01-01 | [Add on-demand OFL font cache, EOT v2.1 embedding, and preview mountin…](https://github.com/hugohe3/ppt-master/commit/8be46efc12de6b264c00fb59a9d3695a12686298) | hugohe3 |
| 2027-01-01 | [Add curated font catalog, resolver, and stop silent font downgrades (…](https://github.com/hugohe3/ppt-master/commit/2cb4049aa2fe47cdbf59e8f979ccfff07dde03d5) | hugohe3 |
| 2027-01-01 | [fix(image-backends): harden data URI parsing and pixel-level image va…](https://github.com/hugohe3/ppt-master/commit/5b7f26ce3d64b8f5fe85450ad77718ba3a527f72) | hugohe3 |
| 2027-01-01 | [fix(svg,pptx): align XML encoding recovery, raster verification, data…](https://github.com/hugohe3/ppt-master/commit/ac13096f958cfff4216b9e01207a7e7c38195c07) | hugohe3 |
| 2027-01-01 | [fix(source-to-md): harden charset priority, EPUB/IPYNB/web media, SVG…](https://github.com/hugohe3/ppt-master/commit/646c4bfe8881020f0c5a30ec4567c33018d8e6a5) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
