# Motion Studio 1.0: troubleshooting

Logs are in `%LOCALAPPDATA%\Motion Studio\logs` (one file per day). Each project's working files are in
`%LOCALAPPDATA%\Motion Studio\projects\<name>`, and its quality report sits next to the finished video in
`Videos\Motion Studio`.

| Message or problem | What to do |
|---|---|
| Windows says "Windows protected your PC" when installing | The installer is not code-signed. Click **More info → Run anyway**. |
| "Open File - Security Warning" (Unknown Publisher) when opening the shortcut | Motion Studio is not code-signed. If you installed it yourself, click **Open**. |
| The installer says a disk file (`.bin`) is missing | Keep `MotionStudio-1.0.1-Setup.exe` and all `MotionStudio-1.0.1-Setup-*.bin` files in the same folder. |
| "The local AI (Ollama) is not running" | Start **Ollama** from the Start menu (a llama icon appears near the clock), then press Generate again. |
| "The story model … is not installed" | Open cmd and run `ollama pull qwen3:4b-instruct` once (needs internet). **Settings → System check** shows what is missing. |
| "could not produce a valid story plan after 3 attempts" | Rephrase the idea more simply (two people, one situation), or choose another length. |
| "The dialogue needs N s but the video is M s" | The story came out too long even after a retry. Choose a longer duration. |
| "Python with the voice packages was not found" | The program folder is damaged. Reinstall Motion Studio (your projects and videos are kept). |
| "No usable H.264 encoder found" | The bundled FFmpeg is missing. Reinstall Motion Studio. |
| "Finished with N failed QA checks" | The video is still made. Open the `-qa-report.md` next to the video to see what was flagged. |
| The app was closed or the PC turned off during a render | Open the app again. The project shows **Resume** under Recent projects; finished 5-second pieces are kept. |
| Rendering is very slow | Close games, video players and browsers with many tabs; keep the laptop plugged in (battery mode slows the graphics card). |
| Faces look dark or flicker | Another program was using the graphics card. Close it and click **Re-render** on the project. |
| A white or black window, or "WebGL" errors | Update the graphics driver. Motion Studio needs WebGL 2. |
| Disk is filling up | Press **Clean** on finished projects. It deletes the temporary pieces; the final video stays. |
| Nothing happens when I double-click the icon | Wait 10–20 seconds on the first start. If it still doesn't open, restart Windows and try again; then check the log folder. |
| I want to use the integrated (Intel) graphics instead of NVIDIA | Set the environment variable `MS_GPU=integrated` before starting. Rendering is slower. |
