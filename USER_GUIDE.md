# Motion Studio 1.0: user guide

Motion Studio turns a short story idea into an animated 3D film with voices, lip-sync, music and subtitles.
Everything runs on your own computer: there are no accounts, no fees and no uploads.

---

## 1. What you need
- Windows 10 or 11 (64-bit), 16 GB RAM recommended, about 8 GB of free disk space (more for long videos).
- An NVIDIA or Intel graphics card that supports WebGL 2 (any laptop from the last 8 years).
- **Ollama**, the free local story AI. The installer sets it up for you (see step 2.2). Without it Motion Studio can still play,
  re-render and clip videos, but it cannot write new stories.

## 2. Installing
### 2.1 Motion Studio
1. Keep all the release files together in one folder: `MotionStudio-1.0.1-Setup.exe` plus the `MotionStudio-1.0.1-Setup-*.bin`
   files next to it. The installer needs all of them.
2. Double-click `MotionStudio-1.0.1-Setup.exe`. No administrator rights are needed. Motion Studio is not
   code-signed, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
3. Click **Next** through the pages. Leave "Create a desktop shortcut" ticked.
4. When it finishes, tick "Start Motion Studio now" and click **Finish**.

Motion Studio is installed in `%LOCALAPPDATA%\Programs\Motion Studio`. It brings its own voices, characters,
Python voice engine and FFmpeg video encoder, so nothing else needs to be installed for them.

### 2.2 The story AI (Ollama), one time only, needs internet
The installer does this for you. On its last page, leave **"Set up the story AI now"** ticked:
1. A window opens. It installs Ollama (free) and downloads the story model `qwen3:4b-instruct`
   (about 3.5 GB together). Anything already installed is skipped.
2. Wait until it says **"Done"**, then press Enter to close it. From then on everything works **without internet**.

If you had no internet during setup, or the download stopped, run it again any time from
**Start menu → Motion Studio → Set up story AI** (it continues where it stopped).
Doing it by hand also works: install Ollama from https://ollama.com/download/windows, then run
`ollama pull qwen3:4b-instruct` in cmd.

## 3. Starting Motion Studio
Double-click **Motion Studio** on your desktop, or open the Start menu and click **Motion Studio**.
If Windows asks "Do you want to open this file?" (Unknown Publisher), click **Open**: this happens because the
app is not code-signed.

## 4. Making an animated story
1. Click **Create Animated Story**.
2. **Type your story idea** in the box, in English, Urdu or Hindi. One or two sentences are enough, for example:
   *"Two old friends meet on the street, shake hands, then sit down for chai and talk about a new job."*
   You can mention places (home, office, street, park, kitchen, hospital, classroom, courtyard), time of day
   (morning, evening, night), weather (rain, fog) and actions (shaking hands, drinking tea, a phone call,
   sitting down, standing up, walking in).
3. **Choose the length**: 15 sec, 30 sec, 1, 2, 3 or 5 min, or type your own length (for example `8 min`) in
   the **Custom** box.
4. **Language**: leave it on "from the prompt", or pick English, Urdu or Hindi.
5. Optional: **Starring** lets you pick characters you made earlier (see section 7).
6. Click **Generate video**, then choose **Laptop / Desktop** (16:9) or **Mobile / Reels** (9:16).

### While it works
The steps light up one after another: **Story → Cast → Voices → Acting → Sound → Preview → Render → QA**.
A progress bar shows the frames rendered. A low-resolution **preview** plays as soon as it is ready, while the full
video keeps rendering. Rough times on a mid-range laptop: 30 seconds of video takes about 5 minutes, and 5 minutes of
video takes about 45–60 minutes. You can keep using the computer, but avoid games or other 3D programs while it renders.

Click **Cancel** to stop. Unfinished videos appear under **Recent projects** with a **Resume** button, which carries
on where it stopped.

### When it is finished
- The video plays in the window.
- Click **Open output folder**. Your MP4 is in **Videos\Motion Studio** (for example
  `C:\Users\<you>\Videos\Motion Studio\my-story-001.mp4`), next to a quality report (`...-qa-report.md`).

## 5. Reviewing shots before rendering (optional)
Tick **Review shots first** before clicking Generate. Motion Studio then stops after planning and shows every camera
shot with a still picture. You can change a shot's type (close-up, wide, over-the-shoulder...) or who it shows, then
click **Render final video**.

## 6. Recent projects
On the start screen, each project has the buttons **Play**, **Shots** (shot list), **Re-render**, **Resume** (if it
was interrupted), **Folder** and **Clean** (deletes temporary files and keeps the video).

## 7. Characters
Click **Characters** at the top to create characters you can reuse: name, look (77 characters to choose from),
age, personality, voice (with a **Listen** button), speed and pitch. Tick **Keep** to use them in later stories.

## 8. Other tools
- **AI Video Clipper**: import a video of yours. Motion Studio finds the best moments and exports short captioned
  clips with thumbnails.
- **Generate Viral Short**: a fast, hook-first animated short with bold captions.

## 9. Settings
The gear button (top right) opens the settings: resolution, frame rate, default language, voice preview, output folder and quality.
The defaults (1920 × 1080, 60 fps) are right for most people.

## 10. If something goes wrong
| Message or problem | What to do |
|---|---|
| "The local AI (Ollama) is not running" | Start **Ollama** from the Start menu (a llama icon appears near the clock), then press Generate again. |
| "The story model ... is not installed" | Run **Start menu → Motion Studio → Set up story AI** (step 2.2). **Settings → System check** shows what is missing. |
| "could not produce a valid story plan after 3 attempts" | Rephrase the idea in simpler words, or pick another length. |
| The story is in the wrong language | Pick the language in the **Language** box instead of "from the prompt". |
| "Finished with 1 failed QA check" | The video is still made. Open the QA report from the output folder to see what was flagged. |
| Rendering is very slow | Close other programs, especially games and browsers with many tabs. Keep the laptop plugged in. |
| The app was closed during rendering | Open it again and click **Resume** on the project. |
| Not enough disk space | Use **Clean** on old projects. It keeps the finished MP4s. |
| Nothing happens when I double-click | Wait 10–20 seconds on the first start. If it still doesn't open, restart Windows and try again. |

Technical logs (useful if you ask someone for help) are in `%LOCALAPPDATA%\Motion Studio\logs`.

## 11. Where your files are
| What | Where |
|---|---|
| Finished videos | `Videos\Motion Studio` |
| Projects (working files, can be cleaned) | `%LOCALAPPDATA%\Motion Studio\projects` |
| Settings and your characters | `%LOCALAPPDATA%\Motion Studio\database` |
| The program, voices and characters | `%LOCALAPPDATA%\Programs\Motion Studio` |

### Locally stored models
Motion Studio ships its models inside the program folder: English/Hindi voices (Kokoro), Urdu voices (Piper, MMS,
Matcha), speech recognition for the clipper (Whisper small), face detection, and 77 3D characters (Microsoft
Rocketbox). The story AI model lives in Ollama. To see or remove it, open cmd and type `ollama list` or
`ollama rm qwen3:4b-instruct`. Removing it frees 2.5 GB, but you then can't write new stories until you pull it again.

## 12. Uninstalling
Windows **Settings → Apps → Installed apps → Motion Studio → Uninstall** (or Start menu → Motion Studio → Uninstall).
Your videos in `Videos\Motion Studio` and your data in `%LOCALAPPDATA%\Motion Studio` are kept. Delete those folders
yourself if you want them gone. Ollama is a separate program with its own uninstaller.
