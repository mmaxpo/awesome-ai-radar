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
| ⭐ **Stars** | 61.9k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [518](https://github.com/jamiepine/voicebox/issues) |
| 💻 **Languages** | Python 54% · TypeScript 37% · Rust 7% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `voice-clone` `qwen3-tts` `voice-ai` `whisper` `qwen3-tts-ui` `cuda` `mlx` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-01-25 |
| 📦 **Latest release** | [v0.7.2](https://github.com/jamiepine/voicebox/releases/tag/v0.7.2) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.4 MB |
| 🌐 **Website** | https://voicebox.sh |

## 📦 Recent releases

### [v0.7.2](https://github.com/jamiepine/voicebox/releases/tag/v0.7.2)
<sub>2026-12-04 · 2d ago</sub>

> Two fixes lead this patch. MCP tools no longer fail with "Error -3 while decompressing data" after an update when "Keep server running on close" is on, and Kokoro runs on the GPU again on the Linux CUDA backend. The rest is small: Windows machines whose driver reports AMD under its long name now get the ROCm download, 4 GB GPUs start on Qwen 0.6B, Intel Arc is detected with current PyTorch, the Linux dictate pill paints fully again, and every installer and backend archive now carries the GPL-3.0 text and a source offer.
> **Fixes**
> - **MCP tools work again after an update when the server was kept running.** With "Keep server running on close" on, the server from the previous version stayed up through the update and the new app kept using it. Its program files had been replaced underneath it, so the first MCP tool call failed with "Error -3 while decompressing data: incorrect header check" and restarting Voicebox didn't clear it. The app now checks the running server's version at startup and replaces a server from another version. Thanks to @OK100000 for the report. ([#1392](https://github.com/jamiepine/voicebox/issues/1392), [#1394](https://github.com/jamiepine/voicebox/pull/1394))
> - **The Linux CUDA backend can run Kokoro again.** The 0.7.x Linux CUDA backend shipped without `libnvrtc-builtins.so.12.8`, so Kokoro, and any other op that PyTorch compiles at runtime, failed with "failed to open libnvrtc-builtins.so.12.8". The library now ships in the CUDA server download, so existing installs pick it up with the update. ([#1377](https://github.com/jamiepine/voicebox/issues/1377), [#1396](https://github.com/jamiepine/voicebox/pull/1396))
> - **The ROCm download appears for more AMD GPUs on Windows.** Windows only offered the ROCm backend when the driver reported its maker as "AMD". Many drivers report "Advanced Micro Devices, Inc.", and those systems (for example an RX 9070 XT) now see it in Settings → GPU. Thanks to @Ha1baraA11 for the report and the fix. ([#1380](https://github.com/jamiepine/voicebox/issues/1380), [#1381](https://github.com/jamiepine/voicebox/pull/1381), [#1393](https://github.com/jamiepine/voicebox/pull/1393))
> - **4 GB GPUs start on Qwen 0.6B.** On an NVIDIA or AMD GPU with less than about 5.5 GB of memory, Generate defaults Qwen to 0.6B, and the model picker marks the 1.7B models with "Needs about 6 GB of GPU memory; this GPU has 3.7 GB" before you load one. If you pick 1.7B, it stays picked. ([#1358](https://github.com/jamiepine/voicebox/issues/1358), [#1395](https://github.com/jamiepine/voicebox/pull/1395))
> …

### [v0.7.1](https://github.com/jamiepine/voicebox/releases/tag/v0.7.1) — voicebox v0.7.1
<sub>2026-12-02 · 3d ago</sub>

> Long transcriptions come first: on Apple Silicon, audio over about 30 seconds no longer loops or ends in garbage or the wrong script, and it transcribes faster, up to about 12x on the worst files. The rest of the release is about the first five minutes. A fresh install opens a four-step setup that checks your machine, downloads a starter voice and plays a welcome line, and every page now says whether Speech, Dictation, Transcription and Writing help can run and offers a one-click fix when they can't. Generate also stops starting multi-GB model downloads silently. The Linux download links and install docs now match the AppImage and deb that shipped in 0.7.0, and the web bundle and desktop app pick up patched dependencies for several security advisories. Windows builds also load soxr again, which fixes the "DLL load failed while importing soxr_ext" error that broke Qwen downloads and adding voice samples. On Linux, the AppImage plays audio again and no longer freezes on Fedora.
> **Transcription**
> - **Long transcriptions on Apple Silicon no longer loop or end in garbage, and they're faster.** On Apple Silicon, where Whisper runs on MLX, audio longer than about 30 seconds could end in a repeating loop ("I know. I know. I know..." dozens of times), random text, or text in the wrong script. Whisper decodes in 30-second windows, and the MLX path fed each window the text of the one before it, so the short, silence-padded last window was primed to repeat it, and the temperature fallback then climbed until it produced garbage. The MLX path now decodes each window on its own. The PyTorch path (Windows, Linux, Intel Macs) wasn't affected; it now pins the same setting as a guard. Turbo stays the default model; in testing on real voice memos every loop was gone and the worst files transcribed up to about 12x faster. Thanks to Jamie for the investigation that found the cause. (FAN-15784; [#1350](https://github.com/jamiepine/voicebox/pull/1350))
> - Some transcripts on Apple Silicon may now come back lowercase and without periods, a known side effect of decoding each window on its own.
> **Fixes**
> - **Windows builds load soxr again.** v0.7.0's frozen Windows backend (CPU, CUDA and ROCm) failed with `DLL load failed while importing soxr_ext`, which broke Qwen model downloads and loads and adding voice samples. The wheel keeps soxr's DLL in a sibling `soxr.libs` directory that PyInstaller did not collect; a new `pyi_hooks/hook-soxr.py` bundles it, the same way `hook-onnx.py` already does for `onnx.libs`. — @Ha1baraA11 ([#1355](https://github.com/jamiepine/voicebox/pull/1355), [#1352](https://github.com/jamiepine/voicebox/issues/1352), [#1353](https://github.com/jamiepine/voicebox/issues/1353), [#1354](https://github.com/jamiepine/voicebox/issues/1354), [#1360](https://github.com/jamiepine/voicebox/issues/1360))
> …

### [v0.7.0](https://github.com/jamiepine/voicebox/releases/tag/v0.7.0) — voicebox v0.7.0
<sub>2026-12-01 · 5d ago</sub>

> **The reach release.** 0.6 made Voicebox hold up; 0.7 takes it further out. You can now describe a voice in words and get a profile back, try OmniVoice's zero-shot cloning and attribute-based design across 23 languages, point any OpenAI client at Voicebox for speech, voices and transcription by changing one base URL, and give any MCP-aware agent eleven tools that can find, design and clone voices as well as speak. Dictation refinement and personalities can go to the LLM server of your choice, Linux gets a desktop app (AppImage and deb) and the CUDA and ROCm backends run natively there, and stories export as chaptered M4B audiobooks. Every model now shows its licence, and the interface speaks Bengali and Vietnamese.
> Most of this is opt-in: nothing changes for an existing setup until you use it. Two changes apply on their own. Voicebox now tests each GPU at startup and loads engines on CPU instead of crashing when one is unusable, and text that agents send to `/speak`, MCP `voicebox_speak` or `/v1/audio/speech` has its markdown turned into speakable text first.
> Underneath, the local API is harder to reach from places it shouldn't be. Requests that arrive over loopback must name a loopback host, browser requests must come from an allowed origin, every response carries `nosniff`, and API keys, tokens and credentials in URLs are scrubbed from every log line and error. Most setups notice nothing, but if you reach Voicebox through a reverse proxy, a LAN hostname or a Docker port mapping, read the Security section before you upgrade. 0.7 is also the last release with an Intel macOS build.
> **Linux desktop app**
> - **Linux desktop app: AppImage and deb.** Releases now include `Voicebox_<version>_amd64.AppImage` and `Voicebox_<version>_amd64.deb` for x86_64. Both bundle the CPU server, and the CUDA and ROCm backends download from Settings → GPU as on Windows. They are built on Ubuntu 22.04, so they run on glibc 2.35 and newer, including Fedora 43 and Arch. The AppImage updates itself through the in-app updater. A deb install updates from inside the app too; it installs the new `.deb` with `dpkg`, asking for your password through `pkexec`. The AppImage uses the system's libwayland instead of bundling Ubuntu's, because the bundled copy made WebKit abort with `EGL_BAD_PARAMETER` on current distributions. The deb depends on `libasound2` and `libssl3`. The window uses WebKitGTK's shared-memory renderer unless `WEBKIT_DISABLE_DMABUF_RENDERER` is already set, because the DMA-BUF renderer shows a blank or frozen window under NVIDIA's proprietary driver and on machines without GPU acceleration. Builds on [#1172](https://github.com/jamiepine/voicebox/pull/1172).
> - **Why Linux release builds used to hang.** The rpm target hashed the whole remaining sidecar on every partial write. Packing the 750 MB server therefore took over an hour, and the March and April 2026 Linux jobs stalled in the bundle step. The Linux job builds no rpm, downloads every AppImage tool with a timeout before it bundles, and gives every step its own timeout. It also clears the executable-stack flag on the libraries the server bundles, because glibc 2.41 and newer refuse to load a library that asks for one.
> …

### [v0.6.1](https://github.com/jamiepine/voicebox/releases/tag/v0.6.1) — voicebox v0.6.1
<sub>2026-11-27 · 9d ago</sub>

> A security and bug-fix release on top of 0.6.0. It raises the PyTorch floor for CVE-2026-24747, narrows the desktop app's shell and filesystem permissions, and fixes partial model downloads, a Windows CUDA DLL load failure in Chatterbox Turbo, and the dead end after denying microphone access.
> **Fixes**
> - **PyTorch 2.10 is now the minimum, closing CVE-2026-24747.** Before 2.10, a crafted checkpoint could run code during `torch.load` even with `weights_only=True`. `torch` and `torchaudio` now require 2.10 or newer on every platform with 2.10 wheels, and the Docker ROCm image and `just setup` on Linux AMD hosts now default to the PyTorch ROCm 7.2 wheels, because the ROCm 6.x indexes stop at 2.9.1 (set `ROCM_VERSION` / `VOICEBOX_ROCM_VERSION` to override). Two platforms cannot reach 2.10 yet and stay on their current torch: **Intel macOS** stays on 2.2.2, the last x86_64 macOS wheel PyTorch published, and **Windows ROCm** stays on AMD's 2.9.1+rocm7.2.1, the newest stable Windows ROCm wheel. On those two platforms, only load models from sources you trust. ([CVE-2026-24747](https://nvd.nist.gov/vuln/detail/CVE-2026-24747))
> - **The desktop app's shell and filesystem permissions are narrowed to what it uses.** The webview's shell `open` scope accepts only `http(s)://` and `mailto:` URLs instead of any string, the shell `execute`/`spawn` and blanket `fs` read/write grants are gone (exports write only to the file picked in the save dialog), and the capability no longer extends IPC to any page served from `http://localhost:*`. The Open folder buttons for generations, captures and models now call a new `reveal_app_folder` command that resolves the folder in Rust and checks it stays inside the app data directory or the configured models directory, instead of opening whatever path the server returned. (security hardening)
> - **A model is shown as downloaded only once every file it needs is on disk.** Voicebox writes an in-progress marker into the model's HuggingFace cache before a download starts and, once the model loads successfully from any path (generation, transcription and dictation, refinement and personalities, MCP, or the Models page), records the snapshot's file list in its place; `/models/status` and every engine's cache check now require all recorded files, and a marked model never runs in forced-offline mode. Previously any weights file was enough, so a download that failed after `model.safetensors` left the model marked *Downloaded* and every load failed with a misleading "couldn't connect to huggingface.co" error. Clicking Download again on such a model now fetches the missing files instead of being skipped, reloading it from disk if it is already in memory. Models downloaded by earlier versions keep working and get recorded on their next successful load. ([#1261](https://github.com/jamiepine/voicebox/issues/1261))
> - **Chatterbox Turbo loads on the Windows CUDA backend without a prior sample upload.** The frozen build now bundles the `onnx.libs` folder from onnx's Windows wheel through a new `pyi_hooks/hook-onnx.py`, so `onnx_cpp2py_export.pyd` finds its `msvcp140-<hash>.dll` via onnx's own `os.add_dll_directory` call instead of failing with "DLL load failed" unless pandas had already loaded an identical copy. ([#1264](https://github.com/jamiepine/voicebox/issues/1264))
> …

### [v0.6.0](https://github.com/jamiepine/voicebox/releases/tag/v0.6.0)
<sub>2026-11-21 · 15d ago</sub>

> **The stability release.** 0.5 made Voicebox a dictation and agent-voice studio; 0.6 makes it hold up. Sixty-plus contributor pull requests landed since 0.5 and most of them fix something that used to go wrong in daily use: MLX crashed with `There is no Stream(gpu, 1) in current thread` when a model was loaded on one thread and used on another, memory grew with every generation and never came back on unload, a fully-cached model retried HuggingFace five times per file before it would load offline, the Docker image could not write its own data volume, dictation refused to arm without an LLM it was never going to call, and the backend test suite would not even collect. All of that is fixed. The headline features ride on top: native AMD ROCm on Windows and in Docker, five new interface languages, and Chatterbox multilingual running on Apple Silicon through MLX.
> One change is breaking for existing MCP configs: the four MCP tools are renamed from dotted to underscore names (`voicebox.speak` → `voicebox_speak`, and so on) because Claude Desktop rejects dots in tool names. See the MCP section below.
> **Stability and reliability**
> - **Every MLX op runs on one worker thread.** MLX's Metal stream registry is thread-local and `asyncio.to_thread` hands successive calls to different pool threads, so loading a model on one thread and generating on another raised `There is no Stream(gpu, 1) in current thread` and killed the request. All MLX load, generate, transcribe and Qwen3 LLM calls (TTS, STT, personality compose and rewrite, dictation refinement) now go through a single-worker executor, reload and inference are folded into one submission so an unload cannot land between them, and `unload_model()` stays off the worker so `/models/unload` cannot stall the event loop behind an in-flight generation. Reproduced and verified on an M2 Ultra; a regression test locks the single-thread guarantee without needing `mlx` installed. — @Rdbi-The-Ai, @shsunmoonlee, @davidstrouk ([#1154](https://github.com/jamiepine/voicebox/pull/1154), from [#989](https://github.com/jamiepine/voicebox/pull/989), [#909](https://github.com/jamiepine/voicebox/pull/909), [#789](https://github.com/jamiepine/voicebox/pull/789); fixes [#699](https://github.com/jamiepine/voicebox/issues/699))
> - **MLX models release their memory on unload.** Unloading an MLX model dropped the Python reference but left the Metal allocator holding the weights, so switching models on Apple Silicon only ever grew. Unload now clears the prompt cache and the allocator, and a failing op's traceback can no longer pin the model binding alive. — @byevanli ([#1161](https://github.com/jamiepine/voicebox/pull/1161), from [#1074](https://github.com/jamiepine/voicebox/pull/1074))
> - **No more memory growth across generations.** Consecutive TTS generations accumulated tensors and cache that were never freed. Post-generation cleanup now runs after every generation, including `/generate/stream`, and is best-effort so a cleanup failure cannot fail the request that just succeeded. — @devangkantharia ([#1149](https://github.com/jamiepine/voicebox/pull/1149), from [#1032](https://github.com/jamiepine/voicebox/pull/1032); fixes [#923](https://github.com/jamiepine/voicebox/issues/923))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [fix(composer): preserve only an automatic 0.6B when releasing a Qwen pin](https://github.com/jamiepine/voicebox/commit/593f3b45c98d9bcb12c290c32672d4d5f3d6cd35) | jamiepine |
| 2026-12-06 | [fix(composer): keep an automatic Qwen size when releasing a pin](https://github.com/jamiepine/voicebox/commit/8d36c3f47a1a5ed5fde3619e8cf983e230b26e3f) | jamiepine |
| 2026-12-06 | [fix(composer): pause automatic size changes while the selected voice'…](https://github.com/jamiepine/voicebox/commit/ba2d1f637bad1b8caab2d8619779f9f60d8776de) | jamiepine |
| 2026-12-06 | [fix(composer): keep the applied-defaults key while a voice's detail i…](https://github.com/jamiepine/voicebox/commit/af4f8015b1d45086977fad90e95da7121d204c1f) | jamiepine |
| 2026-12-06 | [fix(composer): apply a voice's saved defaults only when they change, …](https://github.com/jamiepine/voicebox/commit/ed9f464273b7b759f94bdae3c16020c419063609) | jamiepine |
| 2026-12-06 | [fix(composer): use the list entry when voice details fail; never keep…](https://github.com/jamiepine/voicebox/commit/e26d03905ac2f6f6c724974765e464859d4edb9e) | jamiepine |
| 2026-12-06 | [fix(composer): release a pin unless the user picked a model manually;…](https://github.com/jamiepine/voicebox/commit/f1b4259ef96cee6d7086c9ff641e76e8b4ede5a6) | jamiepine |
| 2026-12-06 | [fix(composer): release a pin by engine ownership via applyEngineSelec…](https://github.com/jamiepine/voicebox/commit/88892314bd0b5941b10ff9e992702db7d3394833) | jamiepine |
| 2026-12-06 | [fix(composer): decide pin ownership before the engine changes; block …](https://github.com/jamiepine/voicebox/commit/68b1e93c05a7a122342c961e99e60a4e883fa185) | jamiepine |
| 2026-12-06 | [fix(composer): only release a profile pin once the next profile has l…](https://github.com/jamiepine/voicebox/commit/479ea4b2d84a0055654a63cc593218b8bffba388) | jamiepine |

[See all commits ↗](https://github.com/jamiepine/voicebox/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jamiepine/voicebox.git
```
