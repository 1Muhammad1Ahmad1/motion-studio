# Third-party software

Verified 2026-11-09 from each package's own metadata or licence file. Nothing here requires payment, an API key or an account.

## Bundled with the app (npm, pinned in package.json / package-lock.json)

| Component | Version | Licence | Use |
|---|---|---|---|
| Electron | 44.9.0 | MIT | Desktop shell, Chromium WebGL renderer |
| React, React DOM | 19.1.10 | MIT | User interface |
| three.js (incl. FBXLoader from examples/jsm) | 0.186.1 | MIT | 3D rendering, FBX avatar loading |
| Ajv | 8.20.0 | MIT | JSON-schema validation of AI story plans |
| Vite, @vitejs/plugin-react | 8.3.4 / 6.1.2 | MIT | Build only (dev dependency) |
| TypeScript | 5.9.3 | Apache-2.0 | Build only (dev dependency) |

## Python audio worker (separate process, pinned in python/requirements.txt)

| Component | Version | Licence | Notes |
|---|---|---|---|
| NumPy | 2.5.4 | BSD-3-Clause | Audio synthesis/mixing |
| ONNX Runtime | 1.31.0 | MIT | Runs the TTS models on the CPU |
| kokoro-onnx | 0.6.1 | MIT | English TTS wrapper |
| phonemizer | 3.4.0 | **GPL-3.0** | Text to phonemes (used by kokoro-onnx and the Urdu Piper path) |
| onnx | 1.19.1 | Apache-2.0 | Reads the exact phoneme-duration tensors out of the Piper/Matcha voice graphs |
| faster-whisper | 1.2.1 | MIT | AI Video Clipper speech recognition |
| opencv-python | 5.0.0.93 | Apache-2.0 (bundles LGPL FFmpeg libraries, not used: frames are decoded by the app's FFmpeg) | Clipper face detection (YuNet) |
| CTranslate2 (dependency of faster-whisper) | 4.8.4 | MIT | Fast int8 inference on the CPU |
| PyAV (dependency of faster-whisper) | 19.0.2 | BSD-3-Clause (bundles LGPL FFmpeg libraries) | Installed but not used for decoding; the app decodes audio with its own FFmpeg |
| espeakng-loader (bundles espeak-ng) | 0.2.4 | MIT wrapper; **espeak-ng is GPL-3.0-or-later** | Phoneme dictionaries incl. Urdu (`ur`) |

The GPL components run only inside the separate Python worker process, which talks to the app over stdin/stdout.
For personal use this has no consequence. If you redistribute Motion Studio together with that Python
environment, you must also comply with the GPL for those components (their source code is public).

## External tools (installed by the user, not shipped)

| Tool | Licence | Notes |
|---|---|---|
| FFmpeg / ffprobe | LGPL-2.1+ or GPL depending on the build | See below |
| Ollama 0.40.15 | MIT | Local LLM runtime on 127.0.0.1 only; Motion Studio never uses Ollama Cloud |
| Python 3.12 | PSF | Runs the audio worker |
| Node.js | MIT | Needed only for setup/build |

### FFmpeg (audited 2026-11-09)
**Status: private, personal-use installation.** Motion Studio is used only on this PC and is not distributed or sold.
GPL and LGPL do not charge fees; their conditions (offering source code, licence notices) apply when software is
*distributed*. Running an unmodified GPL FFmpeg privately creates no such obligation. This is a reading of the licences,
not legal advice. Re-check the points below if you ever decide to share the app.

| | |
|---|---|
| Executable used | `C:\Users\HC\AppData\Local\Microsoft\WinGet\Links\ffmpeg.exe` and `ffprobe.exe` from the same folder (winget package `Gyan.FFmpeg`) |
| Version | `ffmpeg 9.0.1-full_build-www.gyan.dev` (ffprobe 9.0.1, same build) |
| Source | gyan.dev "full" build, installed through winget |
| Licence of this binary | **GPL-3.0** (built with `--enable-gpl --enable-version3`); not `--enable-nonfree` |
| Why it is GPL | The "full" build links GPL libraries, e.g. libx264, libx265, libxavs2, libvidstab, frei0r, librubberband |
| Encoders Motion Studio uses | `h264_mf` (Windows Media Foundation H.264), native `aac`, `pcm_s16le`; muxers mp4, wav, concat |
| Filters Motion Studio uses | vflip, loudnorm, astats, asetrate/aresample/atempo, apad/atrim, blackdetect, freezedetect, silencedetect, select/scale/tile |
| Not used | libx264 (only if chosen manually in Settings), NVENC (not working, see below) |

Discovery: the app uses `tools/ffmpeg/bin` if present, otherwise the **first** `ffmpeg.exe` on PATH, resolved to an absolute
path. ffprobe must be in the same folder with the same version, otherwise the app stops with an error instead of mixing
builds. This matters because PATH also contains a second, different GPL build
(`yt-dlp.FFmpeg ... ffmpeg-N-125875-...-win64-gpl`, installed by yt-dlp). The detected path, version and licence are
written to the log and shown in Settings > System check.

If the app is ever shared: replace FFmpeg with an LGPL build in `tools/ffmpeg/bin` (`h264_mf` and `aac` are available
in LGPL builds), include FFmpeg's licence and source offer, and re-check the GPL Python components listed above.

### NVIDIA NVENC (investigated 2026-11-09)
- GPU: Quadro P2000 (Pascal, compute 6.1, has an NVENC block), driver **581.42** (NVENC API 13.0, CUDA 13.0).
- Both installed FFmpeg builds (gyan 9.0.1 and BtbN N-125875) fail to open `h264_nvenc` with the same error:
  "Driver does not support the required nvenc API version. Required: 13.1 Found: 13.0 … The minimum required Nvidia
  driver for nvenc is 610.00 or newer".
- Upgrading is not a fix: NVIDIA has announced that the R580 branch is the last to support Maxwell, Pascal and Volta
  GPUs, so a 610 driver is not expected to support the P2000. **Do not change the driver for this.**
- NVENC could only work with an FFmpeg built against NVENC headers 13.0 or older (nv-codec-headers 13.0 states a
  minimum driver of 570). Which ready-made Windows builds use those headers was not verified, and none was installed.
  This is optional: `h264_mf` already renders 1080p60 at about
  12 frames/s, and the bottleneck is 3D rendering and pixel read-back, not encoding.
