# Motion Studio 1.0: known limitations

These are honest limits of version 1.0, found while testing on a laptop with an Intel i7-8850H, 16 GB RAM and an
NVIDIA Quadro P2000 (4 GB).

## Stories (the local AI)
- Stories are written by a small local model (qwen3 4B) so they can run offline on a laptop. Plots are simple, and
  motivations sometimes change abruptly. Very long requests (10 minutes and more) may need two or three tries, and
  the AI sometimes repeats ideas.
- **Urdu writing quality is weaker than English.** The model sometimes picks the wrong family word or an odd title.
  Watch the quick preview, and generate again with a more detailed prompt if a line is wrong. Story text cannot be
  edited inside the app in 1.0.
- The AI does not always follow the requested actions exactly (for example, it may skip the phone call you asked for).
  Motion Studio ignores impossible action tags (sitting down when already seated), so they never break the animation.
- For long videos the AI writes fewer, longer lines and may merge the scenes you described: in the 5-minute test
  five story beats became three scenes, and a "park" became a street at sunset. Spare time goes into pauses between
  lines (about 8 s in that test), which the camera fills with reaction shots. If you need a specific scene, mention
  it clearly in the prompt (the story text cannot be edited inside the app in 1.0).
- Without Ollama running, no new story can be written. Everything else (playing, re-rendering, the clipper) still works.

## Characters and acting
- Always **two characters on screen** per scene. There are no crowds, extras or third speakers.
- Actions available: walk in, sit down, stand up, shake hands, drink tea, look at a phone, phone call. There is no
  running, fighting, hugging, eating, carrying objects other than a cup or phone, or walking between rooms.
- 77 ready-made characters. There is no old woman with a headscarf, few clearly older men in traditional dress (a
  father can look barely older than his son), and no children in some outfits; casting picks
  the closest look.
- Fingers use a fixed curl: a hand on a cup or in a handshake looks right at normal distance, but is not checked at
  extreme close range for every character.
- Arms can pass close to the body in some gestures.

## Voices and lip-sync
- English and Hindi voices (Kokoro) sound natural. **Urdu voices (Piper / MMS) sound more robotic**, and Urdu lip
  movement is approximate (it follows the sounds, not exact Urdu mouth shapes).
- Lip-sync is aligned to the voice audio by the voice engine's own timing; it is checked automatically in every
  quality report, but small offsets can appear on fast speech.

## Sets and camera
- Eight places: home (living room), office, street, park, kitchen, hospital, classroom, courtyard. Times of day:
  morning, day, evening, night. Weather: clear, rain, fog.
- The automatic camera chooses standard shots (wide, two-shot, close-up, over-the-shoulder). It can't do handheld,
  drone or very fast action shots.

## Rendering
- Rendering is **slower than real time**: see the release report for measured times (a 5-minute video takes
  roughly an hour on the test laptop). Long videos need free disk space (several GB while rendering).
- Run **one render at a time**, and avoid games or other 3D programs during a render: another program using the
  graphics card at the same time can cause dark or wrong lighting on faces.
- NVIDIA hardware video encoding (NVENC) is not used on older NVIDIA cards with older drivers; Windows' own encoder
  is used instead (same quality, slightly larger files).

## Other
- Windows 10/11, 64-bit only. No macOS or Linux version.
- The installer is large (2.1 GB download, two files: Setup.exe + Setup-1.bin; 3.0 GB installed) because it contains all voices, characters and the voice engine, so it works
  offline.
- The installer is not code-signed: Windows SmartScreen may show "Windows protected your PC". Click
  **More info → Run anyway**.
  For the same reason Windows may ask "Open File - Security Warning: Do you want to open this file?" (publisher
  unknown) when the shortcut is opened. Click **Open** if you installed Motion Studio yourself.
