# jamiepine/voicebox

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/jamiepine/voicebox)

> The open-source AI voice studio. Clone, dictate, create.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | Klipova |
| **Why it's worth a look** | Open-source AI voice studio: clone, dictate, create |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 61.7k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [520](https://github.com/jamiepine/voicebox/issues) |
| 💻 **Languages** | Python 52% · TypeScript 38% · Rust 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `voice-clone` `qwen3-tts` `voice-ai` `whisper` `qwen3-tts-ui` `cuda` `mlx` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-01-25 |
| 📦 **Latest release** | [v0.7.0](https://github.com/jamiepine/voicebox/releases/tag/v0.7.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 102.0 MB |
| 🌐 **Website** | https://voicebox.sh |

## 📦 Recent releases

### [v0.7.0](https://github.com/jamiepine/voicebox/releases/tag/v0.7.0) — voicebox v0.7.0
<sub>2026-12-01 · today</sub>

> **The reach release.** 0.6 made Voicebox hold up; 0.7 takes it further out. You can now describe a voice in words and get a profile back, try OmniVoice's zero-shot cloning and attribute-based design across 23 languages, point any OpenAI client at Voicebox for speech, voices and transcription by changing one base URL, and give any MCP-aware agent eleven tools that can find, design and clone voices as well as speak. Dictation refinement and personalities can go to the LLM server of your choice, Linux gets a desktop app (AppImage and deb) and the CUDA and ROCm backends run natively there, and stories export as chaptered M4B audiobooks. Every model now shows its licence, and the interface speaks Bengali and Vietnamese.
> Most of this is opt-in: nothing changes for an existing setup until you use it. Two changes apply on their own. Voicebox now tests each GPU at startup and loads engines on CPU instead of crashing when one is unusable, and text that agents send to `/speak`, MCP `voicebox_speak` or `/v1/audio/speech` has its markdown turned into speakable text first.
> Underneath, the local API is harder to reach from places it shouldn't be. Requests that arrive over loopback must name a loopback host, browser requests must come from an allowed origin, every response carries `nosniff`, and API keys, tokens and credentials in URLs are scrubbed from every log line and error. Most setups notice nothing, but if you reach Voicebox through a reverse proxy, a LAN hostname or a Docker port mapping, read the Security section before you upgrade. 0.7 is also the last release with an Intel macOS build.
> **Linux desktop app**
> - **Linux desktop app: AppImage and deb.** Releases now include `Voicebox_<version>_amd64.AppImage` and `Voicebox_<version>_amd64.deb` for x86_64. Both bundle the CPU server, and the CUDA and ROCm backends download from Settings → GPU as on Windows. They are built on Ubuntu 22.04, so they run on glibc 2.35 and newer, including Fedora 43 and Arch. The AppImage updates itself through the in-app updater. A deb install updates from inside the app too; it installs the new `.deb` with `dpkg`, asking for your password through `pkexec`. The AppImage uses the system's libwayland instead of bundling Ubuntu's, because the bundled copy made WebKit abort with `EGL_BAD_PARAMETER` on current distributions. The deb depends on `libasound2` and `libssl3`. The window uses WebKitGTK's shared-memory renderer unless `WEBKIT_DISABLE_DMABUF_RENDERER` is already set, because the DMA-BUF renderer shows a blank or frozen window under NVIDIA's proprietary driver and on machines without GPU acceleration. Builds on [#1172](https://github.com/jamiepine/voicebox/pull/1172).
> - **Why Linux release builds used to hang.** The rpm target hashed the whole remaining sidecar on every partial write. Packing the 750 MB server therefore took over an hour, and the March and April 2026 Linux jobs stalled in the bundle step. The Linux job builds no rpm, downloads every AppImage tool with a timeout before it bundles, and gives every step its own timeout. It also clears the executable-stack flag on the libraries the server bundles, because glibc 2.41 and newer refuse to load a library that asks for one.
> …

### [v0.6.1](https://github.com/jamiepine/voicebox/releases/tag/v0.6.1) — voicebox v0.6.1
<sub>2026-11-27 · 4d ago</sub>

> A security and bug-fix release on top of 0.6.0. It raises the PyTorch floor for CVE-2026-24747, narrows the desktop app's shell and filesystem permissions, and fixes partial model downloads, a Windows CUDA DLL load failure in Chatterbox Turbo, and the dead end after denying microphone access.
> **Fixes**
> - **PyTorch 2.10 is now the minimum, closing CVE-2026-24747.** Before 2.10, a crafted checkpoint could run code during `torch.load` even with `weights_only=True`. `torch` and `torchaudio` now require 2.10 or newer on every platform with 2.10 wheels, and the Docker ROCm image and `just setup` on Linux AMD hosts now default to the PyTorch ROCm 7.2 wheels, because the ROCm 6.x indexes stop at 2.9.1 (set `ROCM_VERSION` / `VOICEBOX_ROCM_VERSION` to override). Two platforms cannot reach 2.10 yet and stay on their current torch: **Intel macOS** stays on 2.2.2, the last x86_64 macOS wheel PyTorch published, and **Windows ROCm** stays on AMD's 2.9.1+rocm7.2.1, the newest stable Windows ROCm wheel. On those two platforms, only load models from sources you trust. ([CVE-2026-24747](https://nvd.nist.gov/vuln/detail/CVE-2026-24747))
> - **The desktop app's shell and filesystem permissions are narrowed to what it uses.** The webview's shell `open` scope accepts only `http(s)://` and `mailto:` URLs instead of any string, the shell `execute`/`spawn` and blanket `fs` read/write grants are gone (exports write only to the file picked in the save dialog), and the capability no longer extends IPC to any page served from `http://localhost:*`. The Open folder buttons for generations, captures and models now call a new `reveal_app_folder` command that resolves the folder in Rust and checks it stays inside the app data directory or the configured models directory, instead of opening whatever path the server returned. (security hardening)
> - **A model is shown as downloaded only once every file it needs is on disk.** Voicebox writes an in-progress marker into the model's HuggingFace cache before a download starts and, once the model loads successfully from any path (generation, transcription and dictation, refinement and personalities, MCP, or the Models page), records the snapshot's file list in its place; `/models/status` and every engine's cache check now require all recorded files, and a marked model never runs in forced-offline mode. Previously any weights file was enough, so a download that failed after `model.safetensors` left the model marked *Downloaded* and every load failed with a misleading "couldn't connect to huggingface.co" error. Clicking Download again on such a model now fetches the missing files instead of being skipped, reloading it from disk if it is already in memory. Models downloaded by earlier versions keep working and get recorded on their next successful load. ([#1261](https://github.com/jamiepine/voicebox/issues/1261))
> - **Chatterbox Turbo loads on the Windows CUDA backend without a prior sample upload.** The frozen build now bundles the `onnx.libs` folder from onnx's Windows wheel through a new `pyi_hooks/hook-onnx.py`, so `onnx_cpp2py_export.pyd` finds its `msvcp140-<hash>.dll` via onnx's own `os.add_dll_directory` call instead of failing with "DLL load failed" unless pandas had already loaded an identical copy. ([#1264](https://github.com/jamiepine/voicebox/issues/1264))
> …

### [v0.6.0](https://github.com/jamiepine/voicebox/releases/tag/v0.6.0)
<sub>2026-11-21 · 10d ago</sub>

> **The stability release.** 0.5 made Voicebox a dictation and agent-voice studio; 0.6 makes it hold up. Sixty-plus contributor pull requests landed since 0.5 and most of them fix something that used to go wrong in daily use: MLX crashed with `There is no Stream(gpu, 1) in current thread` when a model was loaded on one thread and used on another, memory grew with every generation and never came back on unload, a fully-cached model retried HuggingFace five times per file before it would load offline, the Docker image could not write its own data volume, dictation refused to arm without an LLM it was never going to call, and the backend test suite would not even collect. All of that is fixed. The headline features ride on top: native AMD ROCm on Windows and in Docker, five new interface languages, and Chatterbox multilingual running on Apple Silicon through MLX.
> One change is breaking for existing MCP configs: the four MCP tools are renamed from dotted to underscore names (`voicebox.speak` → `voicebox_speak`, and so on) because Claude Desktop rejects dots in tool names. See the MCP section below.
> **Stability and reliability**
> - **Every MLX op runs on one worker thread.** MLX's Metal stream registry is thread-local and `asyncio.to_thread` hands successive calls to different pool threads, so loading a model on one thread and generating on another raised `There is no Stream(gpu, 1) in current thread` and killed the request. All MLX load, generate, transcribe and Qwen3 LLM calls (TTS, STT, personality compose and rewrite, dictation refinement) now go through a single-worker executor, reload and inference are folded into one submission so an unload cannot land between them, and `unload_model()` stays off the worker so `/models/unload` cannot stall the event loop behind an in-flight generation. Reproduced and verified on an M2 Ultra; a regression test locks the single-thread guarantee without needing `mlx` installed. — @Rdbi-The-Ai, @shsunmoonlee, @davidstrouk ([#1154](https://github.com/jamiepine/voicebox/pull/1154), from [#989](https://github.com/jamiepine/voicebox/pull/989), [#909](https://github.com/jamiepine/voicebox/pull/909), [#789](https://github.com/jamiepine/voicebox/pull/789); fixes [#699](https://github.com/jamiepine/voicebox/issues/699))
> - **MLX models release their memory on unload.** Unloading an MLX model dropped the Python reference but left the Metal allocator holding the weights, so switching models on Apple Silicon only ever grew. Unload now clears the prompt cache and the allocator, and a failing op's traceback can no longer pin the model binding alive. — @byevanli ([#1161](https://github.com/jamiepine/voicebox/pull/1161), from [#1074](https://github.com/jamiepine/voicebox/pull/1074))
> - **No more memory growth across generations.** Consecutive TTS generations accumulated tensors and cache that were never freed. Post-generation cleanup now runs after every generation, including `/generate/stream`, and is best-effort so a cleanup failure cannot fail the request that just succeeded. — @devangkantharia ([#1149](https://github.com/jamiepine/voicebox/pull/1149), from [#1032](https://github.com/jamiepine/voicebox/pull/1032); fixes [#923](https://github.com/jamiepine/voicebox/issues/923))
> …

### [v0.5.0](https://github.com/jamiepine/voicebox/releases/tag/v0.5.0)
<sub>2026-04-25 · 7mo ago</sub>

> **The Capture release.**
> Voicebox stops being just a voice-cloning studio and becomes a full AI voice studio. Hold a key anywhere on your machine, speak, release — the transcript lands in the focused text field. Flip the primitive around and any MCP-aware agent — Claude Code, Cursor, Spacebot — speaks back through an on-screen pill in one of your cloned voices. A local LLM sits between the two, so transcripts come out clean and voice profiles can carry a personality that reshapes what the agent says before it gets spoken.
> <img width="1354" height="990" alt="Screenshot 2026-04-22 at 2 37 10 PM" src="https://github.com/user-attachments/assets/853c730f-64f3-4573-bcd8-1000bdb8e11f" />
> **Dictation — speak anywhere, paste anywhere**
> - **Global hotkey capture.** Hold a customizable chord anywhere on your machine (defaults: right-Cmd + right-Option on macOS, right-Ctrl + right-Shift on Windows), speak, release. A floating on-screen pill walks through recording → transcribing → refining → done with a live elapsed timer. The transcript lands as clean text.
> - **Push-to-talk and toggle modes, each with its own chord.** The default toggle chord adds Space to the push-to-talk chord. Holding PTT and tapping Space mid-hold upgrades a hold into a hands-free session without a gap in the recording.
> …

### [v0.4.5](https://github.com/jamiepine/voicebox/releases/tag/v0.4.5)
<sub>2026-04-22 · 7mo ago</sub>

> Second hotfix for the "offline mode is enabled" crash on model load. 0.4.4 reverted the inference-path offline guards but kept the same trap on the load path, so users who updated to 0.4.4 kept hitting the exact error the release was supposed to fix ([#526](https://github.com/jamiepine/voicebox/issues/526)). This release removes the load-path guards and patches the transformers tokenizer load to be robust to HuggingFace metadata failures at the source, so the class of bug can't recur.
> **Reliability**
> - **Load no longer fails with "offline mode is enabled"** ([#530](https://github.com/jamiepine/voicebox/pull/530), fixes [#526](https://github.com/jamiepine/voicebox/issues/526)). transformers 4.57.x added an unconditional `huggingface_hub.model_info()` call inside `AutoTokenizer.from_pretrained` (via `_patch_mistral_regex`) that runs for every non-local repo load, regardless of cache state or whether the target model is actually a Mistral variant. The load-time `HF_HUB_OFFLINE` guard from 0.4.2 turned that into a hard crash for cached online users the moment 0.4.4 removed the inference-path guard that had been masking the problem. Fix wraps `_patch_mistral_regex` so any exception from the HF metadata check is caught and the tokenizer is returned unchanged — matching the success-path behavior for non-Mistral repos. The wrapper installs at `backend.backends` import time so it covers Qwen Base, Qwen CustomVoice, TADA, and every other transformers-backed engine on Windows, Linux, and CUDA alike. The load-time `force_offline_if_cached` guards were removed — with the wrapper in place they provide zero value and only risk re-introducing the same failure mode.
> - **No more 30s pause when generating without a network.** The HuggingFace metadata timeout called out as a known caveat in 0.4.4 is covered by the same patch; offline users no longer wait for the check to time out before load completes.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [chore(release): bump voicebox workspaces in bun.lock to 0.7.1](https://github.com/jamiepine/voicebox/commit/1620fa4a41b4d27fda35ed472204e3c9c95ea5ac) | jamiepine |
| 2026-12-01 | [chore(release): bump voicebox in Cargo.lock to 0.7.1](https://github.com/jamiepine/voicebox/commit/3c535c083f799e621f7c17c762bb75cffea8679e) | jamiepine |
| 2026-12-01 | [Bump version: 0.7.0 → 0.7.1](https://github.com/jamiepine/voicebox/commit/40476f87a3d1a93f971b91ad5c72ba8f95735f23) | jamiepine |
| 2026-12-01 | [test(stt): type-annotate the Whisper long-form tests](https://github.com/jamiepine/voicebox/commit/8e94e13864ca04ab7332454a420fa6cdaead9f68) | jamiepine |
| 2026-12-01 | [docs(changelog): link the transcription fix to #1350](https://github.com/jamiepine/voicebox/commit/b112d96176d198280f3ff3978226d0f83ed15cde) | jamiepine |
| 2026-12-01 | [fix(stt): stop Whisper conditioning on previous text so long audio do…](https://github.com/jamiepine/voicebox/commit/64b63712198355091b03aeb3bac51118d9ed2d70) | jamiepine |
| 2026-12-01 | [docs(changelog): link the security bullet to its issue and PR](https://github.com/jamiepine/voicebox/commit/87a350aef7c4759c9907a04e135feb8ceda5924b) | jamiepine |
| 2026-12-01 | [chore(deps): raise seroval override to 1.8.3 and refresh Rust and JS …](https://github.com/jamiepine/voicebox/commit/9bdc946ee739640aec943f16badaff9d07f88225) | jamiepine |
| 2026-12-01 | [docs(changelog): draft [Unreleased] intro, PR links and credit line](https://github.com/jamiepine/voicebox/commit/f31ed1347da6055c1b3e309ea1b7bdc183943b05) | jamiepine |
| 2026-12-01 | [chore(deps): bump i18next to 26.7.2 and tokio to 1.53.3 for security …](https://github.com/jamiepine/voicebox/commit/88f7e4980e47a0d7089ead04378fc3c8a1148582) | jamiepine |

[See all commits ↗](https://github.com/jamiepine/voicebox/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jamiepine/voicebox.git
```
