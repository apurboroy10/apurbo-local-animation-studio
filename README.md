# অপূর্ব — Local Animation Studio

Standalone local app. It does not call an AI provider. On pressing the video download button, the rendered file is posted only to this same-phone local server so it can offer a regular attachment download.

## Run on Android / Termux

From this directory, start the local server:

```sh
./start-server.sh
```

Open `http://localhost:8090` in the phone browser. Use the browser menu’s “Add to Home screen” to install the local app shortcut. Keep the command session open while using the app. If that session ends, the server stops; press Ctrl+C in that session to stop it intentionally. Android may also stop AntiGem in the background due to battery limits, force-stop, reboot, or uninstall.

Android can still stop a background process when it force-stops or removes AntiGem, restarts the phone, or applies battery limits. To reduce interruptions, allow AntiGem background activity / unrestricted battery use in Android app settings. After a phone restart, open AntiGem and start the server session again with `./start-server.sh`. This project is stored inside AntiGem's private app folder, so it cannot run after AntiGem is uninstalled; a separately installed Android app or another host would be needed for that.

## What this version does

- Splits pasted script paragraphs into editable scenes and durations.
- Previews a procedural character plus per-scene selectable backgrounds and user-provided image layers; the background stays still while actions animate the characters and selected nature objects.
- Includes 12 selectable boy/girl stylized character presets per scene. Recognized action verbs can be sequenced within a scene (run, walk, jump, catch, hold, throw, pass, dance, cry/laugh), with a hand-following prop for common objects.
- Draws simple templates for common nature items and props such as trees, flowers, rocks, clouds, fire, boats, balls, fruit, books, and cups.
- Uses an uploaded voice recording as the video soundtrack. After the upload finishes reading its duration, scene times are proportioned from the script and the final scene closes at the exact audio duration. The render starts the uploaded track and animation together, plays the file at normal speed, and reports an error if the browser cannot play it. Use SRT when exact per-line timing is needed. Without SRT, scene boundaries are estimated from each script segment’s text length; audio playback itself is not sped up or slowed down. The app also generates a simple emotional music bed and can mix user-provided voice/music.
- Saves the prompt/script and editable scene settings as a JSON project directly to Android Downloads through the local server, with a browser download fallback. Displays captions, exports SRT, and records the 540×960 canvas at 60 fps as MP4 when supported or WebM otherwise. Use “ফোনে ভিডিও ডাউনলোড”. The local server writes directly to `/sdcard/Download` when Android storage is writable, without relying on the browser download manager; otherwise it shows a direct attachment link. The standalone browser download link remains as a fallback.
- Script words like “close-up”, “tracking”, running, surprise, and looking up/down trigger automatic character framing. Background art stays still while the characters and selected leaves/flowers/fruit animate.
- Uses uploaded SRT timing for approximate character mouth flap.

This is a local animation prototype, not a Claude-class language model or a full 3D video generator. It uses keyword-driven motion and a limited library of object/background drawings; arbitrary actions/objects are not understood or generated. It does not cut objects out of photos, infer phonemes, or provide human-quality lip-sync. Transparent cutout PNGs must be supplied by the user. Browser support determines the output format.
