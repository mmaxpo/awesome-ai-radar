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
| ⭐ **Stars** | 62.8k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [519](https://github.com/jamiepine/voicebox/issues) |
| 💻 **Languages** | Python 55% · TypeScript 36% · Rust 7% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `voice-clone` `qwen3-tts` `voice-ai` `whisper` `qwen3-tts-ui` `cuda` `mlx` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-01-25 |
| 📦 **Latest release** | [v0.7.3](https://github.com/jamiepine/voicebox/releases/tag/v0.7.3) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.0 MB |
| 🌐 **Website** | https://voicebox.sh |

## 📦 Recent releases

### [v0.7.3](https://github.com/jamiepine/voicebox/releases/tag/v0.7.3)
<sub>2026-12-11 · 2d ago</sub>

> Seven fixes for problems reported against 0.7.2, led by MP3 export on Linux: it no longer fails with "GLIBC_2.42 not found" on distros with an older glibc. The rest: LuxTTS generates on NVIDIA GPUs again after a CPU session, model download errors say why Hugging Face couldn't be reached, RX 5000-series (RDNA 1) GPUs fall back to CPU instead of crashing the ROCm backend, the app no longer risks crashing at launch when a server is already running, builds no longer pull in an OpenTelemetry release that breaks fastapi, and first-run setup no longer reports some Macs as offline.
> **Fixes**
> - **MP3 export works with the system ffmpeg on Linux.** Voicebox ran `/usr/bin/ffmpeg` with its own bundled libraries on the library path, so on Linux Mint 22 and other distros with an older glibc, ffmpeg failed with "GLIBC_2.42 not found". ffmpeg now runs with your system's libraries. This also fixes mp3, aac and opus from the OpenAI-compatible speech endpoint. Thanks to @epchile1 for the report. ([#1400](https://github.com/jamiepine/voicebox/issues/1400), [#1405](https://github.com/jamiepine/voicebox/pull/1405))
> - **LuxTTS generates on NVIDIA GPUs again after a CPU session.** A voice prompt prepared while LuxTTS ran on the CPU was reused with its CPU data once the model loaded on the GPU, and generation failed with "Expected all tensors to be on the same device". LuxTTS now moves the prompt to the GPU first. Thanks to @notanewbie for the report. ([#1403](https://github.com/jamiepine/voicebox/issues/1403), [#1404](https://github.com/jamiepine/voicebox/pull/1404))
> - **Model download errors say why Hugging Face couldn't be reached.** "We couldn't connect to huggingface.co" now ends with the underlying cause (connection refused, proxy, TLS or timeout errors, or offline mode). When a model that looked downloaded fails and Voicebox retries online, you see the online attempt's error instead of the offline one. Thanks to @rocdrive1 for the report. ([#1379](https://github.com/jamiepine/voicebox/issues/1379), [#1406](https://github.com/jamiepine/voicebox/pull/1406))
> - **RX 5000-series (RDNA 1) GPUs run on CPU instead of crashing the ROCm backend.** Voicebox no longer forces `HSA_OVERRIDE_GFX_VERSION=10.3.0` on RDNA 1 cards or on machines with an RDNA 3/4 GPU. The GPU self-test now checks the card against the ROCm build's supported list before running anything on it, so an unsupported AMD GPU falls back to CPU with a clear message instead of a memory-access crash. The GPU docs say RDNA 1 is unsupported. Thanks to @5y3b for the report. ([#1398](https://github.com/jamiepine/voicebox/issues/1398), [#1123](https://github.com/jamiepine/voicebox/issues/1123), [#1407](https://github.com/jamiepine/voicebox/pull/1407))
> …

### [v0.7.2](https://github.com/jamiepine/voicebox/releases/tag/v0.7.2)
<sub>2026-12-04 · 9d ago</sub>

> Two fixes lead this patch. MCP tools no longer fail with "Error -3 while decompressing data" after an update when "Keep server running on close" is on, and Kokoro runs on the GPU again on the Linux CUDA backend. The rest is small: Windows machines whose driver reports AMD under its long name now get the ROCm download, 4 GB GPUs start on Qwen 0.6B, Intel Arc is detected with current PyTorch, the Linux dictate pill paints fully again, and every installer and backend archive now carries the GPL-3.0 text and a source offer.
> **Fixes**
> - **MCP tools work again after an update when the server was kept running.** With "Keep server running on close" on, the server from the previous version stayed up through the update and the new app kept using it. Its program files had been replaced underneath it, so the first MCP tool call failed with "Error -3 while decompressing data: incorrect header check" and restarting Voicebox didn't clear it. The app now checks the running server's version at startup and replaces a server from another version. Thanks to @OK100000 for the report. ([#1392](https://github.com/jamiepine/voicebox/issues/1392), [#1394](https://github.com/jamiepine/voicebox/pull/1394))
> - **The Linux CUDA backend can run Kokoro again.** The 0.7.x Linux CUDA backend shipped without `libnvrtc-builtins.so.12.8`, so Kokoro, and any other op that PyTorch compiles at runtime, failed with "failed to open libnvrtc-builtins.so.12.8". The library now ships in the CUDA server download, so existing installs pick it up with the update. ([#1377](https://github.com/jamiepine/voicebox/issues/1377), [#1396](https://github.com/jamiepine/voicebox/pull/1396))
> - **The ROCm download appears for more AMD GPUs on Windows.** Windows only offered the ROCm backend when the driver reported its maker as "AMD". Many drivers report "Advanced Micro Devices, Inc.", and those systems (for example an RX 9070 XT) now see it in Settings → GPU. Thanks to @Ha1baraA11 for the report and the fix. ([#1380](https://github.com/jamiepine/voicebox/issues/1380), [#1381](https://github.com/jamiepine/voicebox/pull/1381), [#1393](https://github.com/jamiepine/voicebox/pull/1393))
> - **4 GB GPUs start on Qwen 0.6B.** On an NVIDIA or AMD GPU with less than about 5.5 GB of memory, Generate defaults Qwen to 0.6B, and the model picker marks the 1.7B models with "Needs about 6 GB of GPU memory; this GPU has 3.7 GB" before you load one. If you pick 1.7B, it stays picked. ([#1358](https://github.com/jamiepine/voicebox/issues/1358), [#1395](https://github.com/jamiepine/voicebox/pull/1395))
> …

### [v0.7.1](https://github.com/jamiepine/voicebox/releases/tag/v0.7.1) — voicebox v0.7.1
<sub>2026-12-02 · 10d ago</sub>

> Long transcriptions come first: on Apple Silicon, audio over about 30 seconds no longer loops or ends in garbage or the wrong script, and it transcribes faster, up to about 12x on the worst files. The rest of the release is about the first five minutes. A fresh install opens a four-step setup that checks your machine, downloads a starter voice and plays a welcome line, and every page now says whether Speech, Dictation, Transcription and Writing help can run and offers a one-click fix when they can't. Generate also stops starting multi-GB model downloads silently. The Linux download links and install docs now match the AppImage and deb that shipped in 0.7.0, and the web bundle and desktop app pick up patched dependencies for several security advisories. Windows builds also load soxr again, which fixes the "DLL load failed while importing soxr_ext" error that broke Qwen downloads and adding voice samples. On Linux, the AppImage plays audio again and no longer freezes on Fedora.
> **Transcription**
> - **Long transcriptions on Apple Silicon no longer loop or end in garbage, and they're faster.** On Apple Silicon, where Whisper runs on MLX, audio longer than about 30 seconds could end in a repeating loop ("I know. I know. I know..." dozens of times), random text, or text in the wrong script. Whisper decodes in 30-second windows, and the MLX path fed each window the text of the one before it, so the short, silence-padded last window was primed to repeat it, and the temperature fallback then climbed until it produced garbage. The MLX path now decodes each window on its own. The PyTorch path (Windows, Linux, Intel Macs) wasn't affected; it now pins the same setting as a guard. Turbo stays the default model; in testing on real voice memos every loop was gone and the worst files transcribed up to about 12x faster. Thanks to Jamie for the investigation that found the cause. (FAN-15784; [#1350](https://github.com/jamiepine/voicebox/pull/1350))
> - Some transcripts on Apple Silicon may now come back lowercase and without periods, a known side effect of decoding each window on its own.
> **Fixes**
> - **Windows builds load soxr again.** v0.7.0's frozen Windows backend (CPU, CUDA and ROCm) failed with `DLL load failed while importing soxr_ext`, which broke Qwen model downloads and loads and adding voice samples. The wheel keeps soxr's DLL in a sibling `soxr.libs` directory that PyInstaller did not collect; a new `pyi_hooks/hook-soxr.py` bundles it, the same way `hook-onnx.py` already does for `onnx.libs`. — @Ha1baraA11 ([#1355](https://github.com/jamiepine/voicebox/pull/1355), [#1352](https://github.com/jamiepine/voicebox/issues/1352), [#1353](https://github.com/jamiepine/voicebox/issues/1353), [#1354](https://github.com/jamiepine/voicebox/issues/1354), [#1360](https://github.com/jamiepine/voicebox/issues/1360))
> …

### [v0.7.0](https://github.com/jamiepine/voicebox/releases/tag/v0.7.0) — voicebox v0.7.0
<sub>2026-12-01 · 12d ago</sub>

> **The reach release.** 0.6 made Voicebox hold up; 0.7 takes it further out. You can now describe a voice in words and get a profile back, try OmniVoice's zero-shot cloning and attribute-based design across 23 languages, point any OpenAI client at Voicebox for speech, voices and transcription by changing one base URL, and give any MCP-aware agent eleven tools that can find, design and clone voices as well as speak. Dictation refinement and personalities can go to the LLM server of your choice, Linux gets a desktop app (AppImage and deb) and the CUDA and ROCm backends run natively there, and stories export as chaptered M4B audiobooks. Every model now shows its licence, and the interface speaks Bengali and Vietnamese.
> Most of this is opt-in: nothing changes for an existing setup until you use it. Two changes apply on their own. Voicebox now tests each GPU at startup and loads engines on CPU instead of crashing when one is unusable, and text that agents send to `/speak`, MCP `voicebox_speak` or `/v1/audio/speech` has its markdown turned into speakable text first.
> Underneath, the local API is harder to reach from places it shouldn't be. Requests that arrive over loopback must name a loopback host, browser requests must come from an allowed origin, every response carries `nosniff`, and API keys, tokens and credentials in URLs are scrubbed from every log line and error. Most setups notice nothing, but if you reach Voicebox through a reverse proxy, a LAN hostname or a Docker port mapping, read the Security section before you upgrade. 0.7 is also the last release with an Intel macOS build.
> **Linux desktop app**
> - **Linux desktop app: AppImage and deb.** Releases now include `Voicebox_<version>_amd64.AppImage` and `Voicebox_<version>_amd64.deb` for x86_64. Both bundle the CPU server, and the CUDA and ROCm backends download from Settings → GPU as on Windows. They are built on Ubuntu 22.04, so they run on glibc 2.35 and newer, including Fedora 43 and Arch. The AppImage updates itself through the in-app updater. A deb install updates from inside the app too; it installs the new `.deb` with `dpkg`, asking for your password through `pkexec`. The AppImage uses the system's libwayland instead of bundling Ubuntu's, because the bundled copy made WebKit abort with `EGL_BAD_PARAMETER` on current distributions. The deb depends on `libasound2` and `libssl3`. The window uses WebKitGTK's shared-memory renderer unless `WEBKIT_DISABLE_DMABUF_RENDERER` is already set, because the DMA-BUF renderer shows a blank or frozen window under NVIDIA's proprietary driver and on machines without GPU acceleration. Builds on [#1172](https://github.com/jamiepine/voicebox/pull/1172).
> - **Why Linux release builds used to hang.** The rpm target hashed the whole remaining sidecar on every partial write. Packing the 750 MB server therefore took over an hour, and the March and April 2026 Linux jobs stalled in the bundle step. The Linux job builds no rpm, downloads every AppImage tool with a timeout before it bundles, and gives every step its own timeout. It also clears the executable-stack flag on the libraries the server bundles, because glibc 2.41 and newer refuse to load a library that asks for one.
> …

### [v0.6.1](https://github.com/jamiepine/voicebox/releases/tag/v0.6.1) — voicebox v0.6.1
<sub>2026-11-27 · 16d ago</sub>

> A security and bug-fix release on top of 0.6.0. It raises the PyTorch floor for CVE-2026-24747, narrows the desktop app's shell and filesystem permissions, and fixes partial model downloads, a Windows CUDA DLL load failure in Chatterbox Turbo, and the dead end after denying microphone access.
> **Fixes**
> - **PyTorch 2.10 is now the minimum, closing CVE-2026-24747.** Before 2.10, a crafted checkpoint could run code during `torch.load` even with `weights_only=True`. `torch` and `torchaudio` now require 2.10 or newer on every platform with 2.10 wheels, and the Docker ROCm image and `just setup` on Linux AMD hosts now default to the PyTorch ROCm 7.2 wheels, because the ROCm 6.x indexes stop at 2.9.1 (set `ROCM_VERSION` / `VOICEBOX_ROCM_VERSION` to override). Two platforms cannot reach 2.10 yet and stay on their current torch: **Intel macOS** stays on 2.2.2, the last x86_64 macOS wheel PyTorch published, and **Windows ROCm** stays on AMD's 2.9.1+rocm7.2.1, the newest stable Windows ROCm wheel. On those two platforms, only load models from sources you trust. ([CVE-2026-24747](https://nvd.nist.gov/vuln/detail/CVE-2026-24747))
> - **The desktop app's shell and filesystem permissions are narrowed to what it uses.** The webview's shell `open` scope accepts only `http(s)://` and `mailto:` URLs instead of any string, the shell `execute`/`spawn` and blanket `fs` read/write grants are gone (exports write only to the file picked in the save dialog), and the capability no longer extends IPC to any page served from `http://localhost:*`. The Open folder buttons for generations, captures and models now call a new `reveal_app_folder` command that resolves the folder in Rust and checks it stays inside the app data directory or the configured models directory, instead of opening whatever path the server returned. (security hardening)
> - **A model is shown as downloaded only once every file it needs is on disk.** Voicebox writes an in-progress marker into the model's HuggingFace cache before a download starts and, once the model loads successfully from any path (generation, transcription and dictation, refinement and personalities, MCP, or the Models page), records the snapshot's file list in its place; `/models/status` and every engine's cache check now require all recorded files, and a marked model never runs in forced-offline mode. Previously any weights file was enough, so a download that failed after `model.safetensors` left the model marked *Downloaded* and every load failed with a misleading "couldn't connect to huggingface.co" error. Clicking Download again on such a model now fetches the missing files instead of being skipped, reloading it from disk if it is already in memory. Models downloaded by earlier versions keep working and get recorded on their next successful load. ([#1261](https://github.com/jamiepine/voicebox/issues/1261))
> - **Chatterbox Turbo loads on the Windows CUDA backend without a prior sample upload.** The frozen build now bundles the `onnx.libs` folder from onnx's Windows wheel through a new `pyi_hooks/hook-onnx.py`, so `onnx_cpp2py_export.pyd` finds its `msvcp140-<hash>.dll` via onnx's own `os.add_dll_directory` call instead of failing with "DLL load failed" unless pandas had already loaded an identical copy. ([#1264](https://github.com/jamiepine/voicebox/issues/1264))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [fix(rocm): tie the runtime probe's lifetime to the server that starte…](https://github.com/jamiepine/voicebox/commit/1b81777c8567b6dea519defa256d5073b201079d) | jamiepine |
| 2026-12-13 | [fix(startup): forget a sidecar that failed to start; run the ROCm che…](https://github.com/jamiepine/voicebox/commit/57a0a1c4f9ab3e7efe7aebf1fd57c8897aa9dfaf) | jamiepine |
| 2026-12-13 | [fix(rocm): start the GPU runtime in a child process first so a native…](https://github.com/jamiepine/voicebox/commit/827a32a65f54b02a8081dd2fc35309f96da5aa53) | jamiepine |
| 2026-12-13 | [fix(services): Reuse installed CUDA libraries when the manifest has a…](https://github.com/jamiepine/voicebox/commit/1d6e008dd14de6afe93d5ac247334440fa001e34) | mvanhorn |
| 2026-12-12 | [fix(dub): fall back to the stored tag when Intl can't name a language](https://github.com/jamiepine/voicebox/commit/64509c9081191b9a46b33cf6f4c6c6bf58ad7c51) | jamiepine |
| 2026-12-12 | [fix(captures): name regional capture languages safely; keep Stop enabled](https://github.com/jamiepine/voicebox/commit/6dddfe9641981ddf457b70ae4740fa574ddfba3d) | jamiepine |
| 2026-12-12 | [fix(captures): disable Play as for capture languages generation can't…](https://github.com/jamiepine/voicebox/commit/6d37bae3bcb157ba7690b9bcc66124c28d3d062f) | jamiepine |
| 2026-12-12 | [fix(stt): guard Parakeet unloads, check capture languages before loading](https://github.com/jamiepine/voicebox/commit/8499446afb7816815669c935f05297839c068a03) | jamiepine |
| 2026-12-12 | [feat(stt): add NVIDIA Parakeet TDT 0.6B v3 beside Whisper](https://github.com/jamiepine/voicebox/commit/fd47c4bd39b30107acf22dc75db03fd2f589a88b) | jamiepine |
| 2026-12-12 | [fix(app): keep a saved localhost:8000 as custom everywhere; drop the …](https://github.com/jamiepine/voicebox/commit/1e7f23cae1e90847f9c95860d00790e6a425fadd) | jamiepine |

[See all commits ↗](https://github.com/jamiepine/voicebox/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jamiepine/voicebox.git
```
