This page covers recording with Screen Tools: starting a recording, what you can capture, audio, the camera overlay, the countdown and toolbar controls, output formats, autosave, and saving. For how recording works inside the extension, see [[Recording Pipeline]].

## Starting a recording

Click the Screen Tools toolbar icon and pick **Screen**, **Camera** or **Screen + camera** under **Record**. The background service worker opens the recorder in its own 960×780 window, centred over the Chrome window you're in, and the recording starts with that capture mode. Only one recorder window is open at a time: if it's already open, Screen Tools focuses it.

**Open recorder** in the toolbar menu opens the same window without starting. From there, pick the capture mode, audio, format and resolution, then click **Start recording**. Your choices are saved as you make them and become the defaults for the toolbar menu's quick-start buttons.

If the recorder holds a recording you haven't saved, a quick-start button doesn't start a new one. It shows "Save or discard this recording first".

## Capture modes

| Mode | What it records | Resolution |
| --- | --- | --- |
| Screen | A whole screen, a window or a Chrome tab, picked in Chrome's screen picker | Screen resolution setting |
| Camera | The camera alone, filling the frame | Camera resolution setting |
| Screen + camera | The screen, with the camera in a corner | Screen resolution setting |

In Screen + camera mode, a missing or blocked camera shows a "Camera not found" warning and the screen records without it. In Camera mode, the recording can't start without a camera.

If you click **Stop sharing** in Chrome's sharing bar, the recording stops as if you'd clicked **Stop**.

## Audio

| Option | Records |
| --- | --- |
| None | No sound. The default. |
| Mic | Your microphone. |
| System | The sound from the screen, window or tab you share. |
| System + mic | Both, mixed into one track. |

System audio needs a screen capture, so **System** and **System + mic** are greyed out in Camera mode. Switching to Camera mode changes System to None and System + mic to Mic.

To record system audio, tick **Also share audio** in Chrome's screen picker. Chrome doesn't offer audio for every source. If the source you pick has no audio, Screen Tools warns "System audio track not found" and records without it.

Chrome asks for microphone access before showing the screen picker. If the microphone is missing or blocked, Screen Tools warns "Microphone not found" and records without it. The microphone comes from the **Preferred microphone** setting, or the system default.

## Camera overlay

In Screen + camera mode, the camera sits in a corner over the screen. Set its look under **Camera overlay** in [[Settings]], where a preview shows where it sits:

- **Position:** any of the four corners. Bottom right by default.
- **Size:** small, medium or large. At 1080p, the overlay is 480, 640 or 864 px wide for the rectangle shape. Sizes scale with the capture resolution, so the overlay looks the same at any resolution.
- **Shape:** squircle (the default), rectangle or circle. Squircle and circle use a square box, and rectangle a 16:9 box.
- **Zoom:** 1× to 2×, which crops into the middle of the camera image.
- **Mirror:** on by default. Mirroring also applies to Camera mode.

The sizing code is `overlayBox` in [`compositor.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compositor.ts).

## Countdown and stopping

After you pick what to share, a 3-second countdown runs before recording starts. It shows over the live preview in the recorder and on the toolbar icon's badge. **Cancel** in the recorder, or a click on the toolbar icon, stops the countdown without keeping anything.

While recording, the toolbar icon shows a red `REC` badge, or a grey pause sign while paused. Clicking the icon stops the recording instead of opening the menu. The recorder window shows the live preview, a timer, **Pause**/**Resume** and **Stop**. The badge code is in [`toolbar.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/toolbar.ts).

Closing the recorder window mid-recording stops the recording. Chrome asks before closing it while a recording runs or an unsaved recording is open. The recording up to that point stays in **Latest videos**.

## Formats, frame rate and resolution

- **Format:** MP4 (the default) or WebM. MP4 uses H.264 video and AAC audio. Where Chrome can't record MP4, Screen Tools records WebM instead. The format list is in [`formats.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/formats.ts).
- **Frame rate:** 15, 24, 30 (the default) or 60 fps, set in [[Settings]]. Higher rates make bigger files.
- **Screen resolution:** native (the default), 4K, 1440p, 1080p, 720p or 480p. Each option caps the capture size, and Chrome scales the source down to fit, keeping its shape. Native captures the screen at its full pixel density, up to 3840×2160.
- **Camera resolution:** 1080p (the default), 720p, 480p, 360p or 240p, as an ideal the camera tries to match.

WebM files from Chrome's recorder have no duration in the header, so players can't seek them. With **Optimize video** on (the default), Screen Tools writes the duration in when the recording stops. MP4 files don't need it.

## Autosave and Latest videos

Screen Tools writes the recording to the extension's IndexedDB database every 5 seconds while you record. If Chrome crashes or the window closes, you lose at most the last 5 seconds.

**Latest videos** lists the 5 most recent recordings, newest first, with their date, length, format and whether you've saved them. A recording that didn't stop cleanly shows **Interrupted** and "Recovered" in place of its length. Open a recording to play it, save it, delete it, or make it seekable if it's an unoptimised WebM. Starting a new recording deletes the oldest beyond 5, whether you saved it or not, so save the ones you want to keep. See [`db.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/db.ts).

## Playback

After you stop, the recorder shows the recording with its length, format and size, a player, and **Discard**, **New recording** and **Save video**. **New recording** asks whether to save first if you haven't.

The player has Chrome's native controls plus buttons to skip back and forward 5 seconds. Space plays and pauses, and the left and right arrow keys skip.

The **Player** page plays any video file from your computer. Drop a file on it or click to pick one. For a WebM file, **Make seekable** writes the missing duration into it. Save the result to keep the fixed copy. See [`player.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/player.tsx).

## Saving and compressing

**Save video** opens the save dialog, where you set the file name and pick a size. The video goes to your downloads folder. The default name is `screen-recording-YYYY-MM-DD-HHMMSS` with the recording's extension.

| Size | Maximum resolution | Note |
| --- | --- | --- |
| Original | As recorded | The file as stored. |
| High quality | 1080p | Small text stays sharp. |
| Balanced | 720p | Good for sharing. |
| Small | 720p at a lower bitrate | Fine for chat apps. |
| Smallest | 480p | Small text may blur. |

Each smaller size shows an estimated file size and how much smaller it is. Sizes that wouldn't come out at least 10% smaller show "No smaller" and can't be picked. The estimates come from each preset's bitrate, so recordings with little movement usually come out smaller than estimated. The dialog remembers the size you picked last.

Compression runs on your computer with Chrome's own video encoders and keeps the container: MP4 stays MP4 and WebM stays WebM. The stored recording isn't replaced. Keep the window open until the download starts, and click **Stop** to cancel. The presets are in [`compress.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compress.ts).

Videos over 25 MB show a notice that they're too big for email and many chat apps, with **Save a smaller copy**. That button opens the dialog with a size already picked: the best-quality size that gets under 25 MB, or else the smallest size that helps.

With **Show save options** off in [[Settings]], **Save video** downloads the original straight away with the dated name. **Save a smaller copy** still opens the dialog.
