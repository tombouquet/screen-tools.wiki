This page follows a recording from the moment you pick a source to the file in your downloads folder: capture, compositing, autosave, stopping, and the optional seekable fix and compression on save. Read it before changing anything in `src/lib/capture.ts`, `compositor.ts`, `session.ts`, `ticker.ts`, `db.ts`, `formats.ts`, `optimize.ts` or `compress.ts`. The [[Architecture]] page covers how the popup, worker and recorder window reach each other. The [[Recording]] page describes the same features from the user's side.

## Stages

All recording runs in the recorder page ([`recorder.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/recorder.tsx)), which drives one `RecordingSession` from [`session.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/session.ts) through these stages:

1. **Open.** `RecordingSession.open(settings, callbacks)` asks for the microphone, then the camera, then the screen, and builds the compositor and `MediaRecorder`. Nothing is recorded yet.
2. **Countdown.** The recorder page counts down 3 seconds, on the page and on the toolbar badge. Stopping during the countdown calls `session.cancel()`, which releases the streams and keeps no recording.
3. **Record.** `session.record()` makes room in the database, creates a recording row and starts `MediaRecorder` with a 5 s timeslice. Each chunk goes to IndexedDB as it arrives.
4. **Pause and resume.** `togglePause()` pauses and resumes `MediaRecorder`. `elapsedMs` leaves out the time spent paused.
5. **Stop.** `session.stop(optimize)` stops `MediaRecorder`, waits for every chunk to be written, joins the chunks into one blob and, for WebM, writes a duration header so players can seek it.
6. **Save.** The finished view offers playback, Save, Discard and New recording. Save goes through the save dialog, which can compress the video first.

The recorder page tracks these stages as a `Phase` union: `idle`, `starting`, `countdown`, `recording`, `stopping` and `finished`.

## Getting the streams

[`capture.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/capture.ts) wraps the three media sources. Each failure is a `CaptureError` with a `kind` (`cancelled`, `camera`, `microphone`, `system-audio` or `screen`), which the recorder page turns into a toast.

`RecordingSession.open` asks for the microphone and camera before the screen, so their permission prompts appear before Chrome's screen picker. The microphone and camera are optional extras when a screen is also being captured: if either fails, the session reports a warning through `onWarning` and carries on without it. The camera is required for a camera-only recording, so its failure there aborts the session.

### Screen

`captureScreen` calls `chrome.desktopCapture.chooseDesktopMedia` with the source types `screen`, `window` and `tab`, plus `audio` when system audio is wanted. Chrome's picker returns a stream id, which `getUserMedia` turns into a stream using Chrome's legacy `mandatory` constraints (`chromeMediaSource: 'desktop'`). Those constraints carry `maxWidth`, `maxHeight` and `maxFrameRate`, and Chrome scales the source down to fit while keeping its shape.

The Resolution setting supplies the cap. "Native" is stored as 0 × 0, and `screenCaptureSize` turns it into the screen size times `devicePixelRatio`, capped at 3840 × 2160. When you pick a source that has no audio to share, for example a window, `hasAudio` comes back `false` and the session warns that system audio wasn't found.

If you end the share from Chrome's own "Stop sharing" bar, the screen track fires `ended`, and the session calls `onEndedExternally`, which stops the recording as if you had pressed Stop.

### Camera and microphone

`captureCamera` and `captureMicrophone` call `getUserMedia` with the device ids from Settings as `ideal` constraints, so a missing device falls back to the default one. The camera also asks for the resolution and frame rate from Settings.

### Audio mixing

`AudioMixer` sends every audio source through one `AudioContext` into a `MediaStreamAudioDestinationNode`, so the recording has a single mixed audio track. With "System + mic", the screen's audio and the microphone both feed the mixer. With audio set to None, the session creates no mixer and the recording has no audio track.

## Compositing

The recording is always of a canvas, never of the raw screen stream. [`compositor.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compositor.ts) plays each stream in a detached, muted `<video>` and draws the frames onto one canvas with `alpha: false`. `canvas.captureStream(fps)` provides the video track for `MediaRecorder` and the live preview.

The canvas takes the size of the first full-frame source: the screen video's native size, or the camera's when recording the camera alone. Each frame, `draw()` fills the canvas black, then draws its layers in order:

- **The full-frame layer** is the screen, or the camera alone. It's scaled to fit inside the canvas and centred, with black bars where the shapes differ. A camera-only recording is mirrored when the mirror setting is on.
- **The overlay layer** is the camera in a corner over the screen. `overlayBox` sizes and places it, and the frame is clipped to the overlay's shape before the camera is drawn.

### Camera overlay geometry

`overlayBox` measures against the widest 16:9 area that fits the canvas (`min(width, height × 16/9)`), so an ultrawide or portrait capture doesn't get an overlay that swamps it. The overlay width is a share of that reference: 0.25 for small, 1/3 for medium and 0.45 for large. At 1080p that's 480, 640 and 864 px. The gap to the frame edge is 1.25 % of the reference, at least 8 px.

The default shape is a 16:9 rectangle. Circle and squircle use a square box as tall as the 16:9 overlay would be. The squircle outline comes from [`squircle.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/squircle.ts), which the Settings preview also uses so the two match. Inside the clip, the camera image is scaled to cover the box, then enlarged by the zoom setting (1 to 2) around its centre, and flipped when mirrored.

### Drawing in the background

[`ticker.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/ticker.ts) calls `draw()` about `fps` times a second, even when the recorder window is hidden or minimised. Chrome stops `requestAnimationFrame` and throttles timers in background windows, which would freeze the recording. Audio keeps running in the background, so the ticker schedules a silent oscillator that ends one frame later, and its `onended` handler draws a frame and schedules the next one.

## Formats

[`formats.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/formats.ts) picks the `MediaRecorder` MIME type for the Format setting. `pickMimeType` takes the first candidate that `MediaRecorder.isTypeSupported` accepts:

| Format | Candidates, in order |
| --- | --- |
| MP4 | `video/mp4;codecs=avc1.640028,mp4a.40.2`, `video/mp4;codecs=avc1,mp4a.40.2`, `video/mp4` |
| WebM | `video/webm;codecs=h264,opus`, `video/webm;codecs=vp9,opus`, `video/webm;codecs=vp8,opus`, `video/webm` |

MP4 is the default. When Chrome can't record any MP4 candidate, `pickMimeType` falls back to WebM, the format select shows "MP4 (not supported)" and disables it, and `getSettings()` reports the format as WebM. The recording row stores the MIME type `MediaRecorder` reports, and the file extension follows it.

The same file builds file names: `recordingFileName` gives `screen-recording-<yyyy>-<mm>-<dd>-<hhmmss>.<ext>` in local time, and `cleanFileName` replaces characters that file systems reject before a typed-in name is used.

## Autosave

[`db.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/db.ts) stores each recording as a row in `recordings` and its data as many rows in `chunks`, linked by the `recording` index. `MediaRecorder` hands over a chunk every 5 s (`CHUNK_MS` in `session.ts`), and the session writes each one straight away. The session chains the writes on one promise, so they land in order and `stop()` can wait for the last one.

A crash or a closed window therefore loses at most the last 5 s. The row's `durationMs` is set only when the recording stops normally. A recording without it shows as "Interrupted" in Latest videos ([`videos.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/videos.tsx)), where you can still play, save or delete it. If the recorder page unloads mid-recording, its cleanup effect calls `session.stop(false)`, which finishes the row without the seekable fix.

`getRecordingBlob` rebuilds the video by joining the chunks in key order, which is recording order because the keys auto-increment. Before each recording starts, `pruneRecordings()` deletes the oldest recordings until 4 remain, so the new one makes 5 (`MAX_RECORDINGS`).

## Seekable WebM

`MediaRecorder` writes WebM without a duration, so players can't show its length or seek it. MP4 from `MediaRecorder` doesn't have this problem. [`optimize.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/optimize.ts) fixes WebM files with `fix-webm-duration`, which writes the duration into the file header.

With the "Optimize video (make seekable)" setting on (the default), `stop()` runs `makeSeekable` on a WebM recording, replaces its chunks with the single fixed blob through `replaceRecordingBlob`, and sets `seekable: true` on the row. For a recording that skipped the fix, Latest videos shows a "Make seekable" button, and the Player page offers the same for a WebM file from disk. When no duration is known, as after a crash, `probeDuration` loads the file in a `<video>` and seeks past the end, which makes Chrome scan to the real end and report the duration.

## Saving and compression

The Save button calls `useSaveVideo()` in [`save-video.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/save-video.tsx). With "Show save options" off, it downloads the original straight away. Otherwise it opens a dialog for the file name and size, where the size is the original or one of the compression presets. The dialog remembers the last size picked in the `saveSize` setting.

### Compression presets

[`compress.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compress.ts) re-encodes a video with [Mediabunny](https://mediabunny.dev) over WebCodecs, which uses Chrome's own encoders. Each preset caps the output height, and the width at the matching 16:9 width, and sets a bitrate:

| Preset | Max height | Video bitrate | Audio bitrate |
| --- | --- | --- | --- |
| High quality | 1080 | 4 Mbit/s | 128 kbit/s |
| Balanced | 720 | 2 Mbit/s | 96 kbit/s |
| Small | 720 | 1 Mbit/s | 64 kbit/s |
| Smallest | 480 | 500 kbit/s | 48 kbit/s |

When the dialog opens, `analyzeVideo` reads the duration, size and tracks, and `planPreset` works out each preset's output:

- The video is scaled down to fit the cap and never scaled up, with both sides rounded to even numbers.
- The video bitrate drops in proportion when the output has fewer pixels than the preset's full size.
- The estimated size is `(video + audio bitrate) × duration ÷ 8`, plus 2 % for the container.
- A preset whose estimate isn't under 90 % of the current file size is greyed out as "No smaller".

A video over 25 MiB (`LARGE_FILE_BYTES`, about the attachment limit of email and most chat apps) shows a notice with "Save a smaller copy". That button opens the dialog with `suggestedPreset` picked: the best-quality preset whose estimate is under 25 MiB, or else the smallest preset that helps.

`compressVideo` keeps the container: MP4 stays MP4 and WebM stays WebM. It takes the first codec Chrome can encode at the target size, from AVC, HEVC, VP9 and AV1 for MP4, or VP9, VP8 and AV1 for WebM. Audio is AAC or Opus in MP4 and Opus or Vorbis in WebM, and the audio track is dropped if Chrome can encode neither. MP4 output is written with its index at the front (`fastStart: 'in-memory'`). The dialog shows progress, and its Stop button cancels the conversion.

### Downloading

`downloadBlob` in [`download.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/download.ts) saves through Chrome's normal download flow: it clicks a hidden `<a download>` pointing at an object URL. It revokes the URL after 60 s, because revoking it straight away can cancel the download in some Chrome versions. After a save, the recording row gets `saved: true`, which Latest videos shows as a "Saved" badge.
