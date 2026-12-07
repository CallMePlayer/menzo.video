# Menzo Video

A music video film slate and audio loop tool that runs in the browser and installs as an app on your phone, tablet or computer. Load a song, loop a section by measures or frames, and slate each take with a clap sound, a timecode sync point and an automatic take counter.

Everything runs on the device. There is no server, no account and nothing is uploaded, and once installed it works fully offline.

## Features

- **Film slate**: production, scene and take fields on a clapperboard display, with the audio sync timecode.
- **CLAP & PLAY LOOP**: plays a clap sound and starts the loop. The slate records the loop's **In** and **Out** timecodes and frame numbers when you clap, so the audio can be lined up in the edit.
- **Automatic take counting**: the take number goes up each time the loop comes round again while the slate is running.
  - **Next take** adds one.
  - **Reset take to 1** sets it back to 1 at any time.
  - Slating a different scene (a different loop range or a different audio file) starts again at take 1 by itself.
- **Loop by Measures or Frames**: set the loop with BPM, beats per measure and a measure range, or with start and end frames at 24, 25, 29.97, 30 or 60 fps.
- **Scene markers**:
  - **Add measure range** saves a named scene from a measure range.
  - **Add at playhead** (or press `M`) drops a named marker at the current position.
  - **Loop this**, **Start** and **End** on a saved marker set the loop from it. They work in both Measures and Frames mode, and the marker's name goes onto the slate as the scene when you clap.
  - Markers are saved on the device, per audio file.
- **Video recording**: record the camera with the song and clap sound mixed into the video.
  - **Start camera** shows a preview (**Switch camera** flips front and back).
  - **Record** and **Stop recording** work by hand. By default, **CLAP & PLAY LOOP** also starts the recording, so the clap is in the video, and the slate's **Stop** button ends it. **Stop recording** also stops the loop.
  - **Audio sync offset (ms)** lines the recorded song up with the camera. If the song is early in the saved video, raise it (try +100); if it is late, lower it. It only changes the recording, not what you hear. By default the app also adds this device's reported speaker delay. Your settings are remembered.
  - Tick **Also record the microphone** to add the mic as well. It is off by default.
  - When you stop, you can play the video back, then **Save video** or **Share** it. Files are named from the production, scene and take, for example `MyBand_Verse1_take3.mp4`.
  - The video is saved as MP4 where the browser supports it, otherwise WebM. Nothing is uploaded.
- **Fullscreen slate**: a large display for the set, sized to fit the screen with the buttons always visible. Press `Esc` to leave it.
- **Installable and offline**: works as a PWA on Android, iOS and desktop browsers.

## Quick start

1. Open the app and load an audio file with the file picker.
2. Set the BPM and beats per measure, or switch to Frames mode and choose a frame rate.
3. Choose the loop range, or tap **Loop this** on a saved scene marker.
4. Fill in the production and scene names (both start empty).
5. Press **CLAP & PLAY LOOP**. The take number increases each time the loop repeats.
6. Use **Next take** or **Reset take to 1** whenever you need to change the number by hand.

Videos are not stored by the app either. Tap **Save video** after each recording, because an unsaved video is lost when the app closes.

The audio file is not stored by the app. Pick it from your device at the start of each session. Your scene markers are remembered.

## Installing as an app

The app has to be served over HTTPS (or from `localhost`) for installing and offline use to work. It will not install if you open the file directly from disk.

1. Upload the contents of this folder to any static host, such as Netlify, GitHub Pages or Cloudflare Pages.
2. Open the site once while online. A green "Ready to use offline" message confirms it has cached itself.
3. Install it:
   - **Android (Chrome)**: menu, then **Install app** or **Add to Home screen**.
   - **iOS (Safari)**: Share, then **Add to Home Screen**.
   - **Desktop (Chrome or Edge)**: the install icon in the address bar.

To try it locally on the same computer, run this in the folder and open `http://localhost:8000`:

```
python3 -m http.server
```

Phones and tablets cannot use that address. Opening `http://<your-computer's-IP>:8000` on another device is not secure, so the browser blocks the camera, the service worker and installing. To test on Android or iPad, use the hosted `https://` address (or a temporary https tunnel such as Cloudflare Tunnel or ngrok).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: page, styles and code in one file |
| `manifest.webmanifest` | App name, colors and icons for installing |
| `sw.js` | Service worker that caches the app for offline use |
| `favicon.ico` | Browser tab icon |
| `icons/icon-192.png`, `icons/icon-512.png` | Standard app icons |
| `icons/icon-maskable-512.png` | Android adaptive icon, with the logo kept inside the safe zone |
| `icons/apple-touch-icon.png` | iOS home screen icon |

## Updating the app

The service worker shows the cached copy first and refreshes it in the background, so a new version appears the next time you open the app after it has been downloaded.

When you change any file, **change `CACHE_VERSION` in `sw.js`** (for example `menzo-video-v6` to `menzo-video-v7`). Without that, installed copies keep serving the old files.

If you change an icon or the app name, Android keeps the old ones until you remove the installed app and add it again.

## Notes

- Keyboard shortcuts: `M` adds a marker at the playhead, `Esc` leaves fullscreen.
- Frame numbers from measure-based markers are rounded to the nearest whole frame, so they can be off by up to half a frame when a measure does not land exactly on a frame edge.
- Clearing the browser's site data removes your saved scene markers.
- Video recording needs HTTPS and camera permission. Keep the screen on while recording, because phones can pause the camera in the background.
