# Motion Studio 1.0.1

Turn a one-line story idea into an animated 3D video with voices, lip-sync, camera work, music and captions.
Free, runs entirely on your own Windows PC, no account and no cloud.

## Install (2 downloads, 1 double-click)

1. Download **both** files into the same folder (your Downloads folder is fine):
   - [MotionStudio-1.0.1-Setup.exe](https://github.com/1Muhammad1Ahmad1/motion-studio/releases/download/v1.0.1/MotionStudio-1.0.1-Setup.exe) (3 MB)
   - [MotionStudio-1.0.1-Setup-1.bin](https://github.com/1Muhammad1Ahmad1/motion-studio/releases/download/v1.0.1/MotionStudio-1.0.1-Setup-1.bin) (2.1 GB)

   The installer is split in two because it is too big for one file. Setup.exe finds the .bin next to it.
2. Double-click **MotionStudio-1.0.1-Setup.exe**. No administrator rights are needed.
   Windows may say *"Windows protected your PC"* because the app is not code-signed: click **More info → Run anyway**.
3. Click **Next** to the end. On the last page leave **"Set up the story AI now"** ticked: a window installs
   Ollama (free) and downloads the story model (about 3.5 GB, once). Wait for **"Done"** and press Enter.
4. Open **Motion Studio** from the desktop shortcut. If Windows asks *"Do you want to open this file?"*, click **Open**.

After setup, everything works **offline**. If the internet was off during setup, run
**Start menu → Motion Studio → Set up story AI** later.

## Make a video
**Create Animated Story** → type an idea (English, Urdu or Hindi), pick a length and Laptop or Mobile → **Generate**.
Videos are saved in `Videos\Motion Studio`. Rendering is slower than real time (a 5-minute video takes about an hour).

## Requirements
- Windows 10 or 11, 64-bit
- 16 GB RAM recommended; about 8 GB free disk space (more for long videos)
- A graphics card with WebGL 2 (almost any laptop from the last 8 years)

## Documents
- [USER_GUIDE.md](USER_GUIDE.md): full manual
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md)
- [SHA256SUMS.txt](SHA256SUMS.txt): checksums of the installer files

## Licences and source code of bundled components
Motion Studio bundles third-party software under its own licences; see [LICENSE-NOTICE.txt](LICENSE-NOTICE.txt),
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), [MODEL_LICENSES.md](MODEL_LICENSES.md) and
[ASSET_CREDITS.md](ASSET_CREDITS.md) (Microsoft Rocketbox avatars, MIT).

GPL components are included unmodified. Their source code is available here:
- **FFmpeg 9.0.1** (gyan.dev full build, GPL-3.0): source https://ffmpeg.org/releases/ ,
  build details https://www.gyan.dev/ffmpeg/builds/
- **espeak-ng** (GPL-3.0-or-later, via espeakng-loader): https://github.com/espnet/espeakng-loader and
  https://github.com/espeak-ng/espeak-ng

Some voice models are for **non-commercial use only** (e.g. MMS Urdu, CC-BY-NC 4.0); check
[MODEL_LICENSES.md](MODEL_LICENSES.md) before using videos commercially.

The software is provided "as is", without warranty of any kind.
