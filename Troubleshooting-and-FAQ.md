This page covers known limits of Screen Tools and what to do when something doesn't work. Each entry starts with what you see.

## Installing and updating

### The v1.0.0 release has no zip

The v1.0.0 release shipped without its zip. Install v1.0.1 or later from the [releases page](https://github.com/tombouquet/screen-tools/releases). The release workflow attaches the zip after the release is published, and the immutable releases setting made GitHub reject the upload for v1.0.0. The [`release-please.yml`](https://github.com/tombouquet/screen-tools/blob/main/.github/workflows/release-please.yml) workflow builds and uploads the zip, and [[Releasing]] covers the process.

### The extension didn't update

Chrome doesn't update unpacked extensions. Download the new zip, unzip it over your current folder, and click reload on `chrome://extensions`. See [[Installation and Updating]].

### My settings, videos and screenshots disappeared after an update

Chrome ties an unpacked extension's storage to its ID, and the ID comes from the folder you load it from. Loading a new version from a different folder installs a second copy with empty storage. Update in place: unzip over the folder you first loaded.

### The home page opens after every update

The home page opens after each install and version change, with what's new in that version. Close the tab to dismiss it. Reloading the extension at the same version doesn't open it.

## Recording

### Chrome didn't ask for camera or microphone access, or the prompt didn't show

Chrome doesn't always show permission prompts in the recorder's popup window. Click **Fix in new tab** on the warning or on the **Recording permission** card in [[Settings]], allow access there, then go back to the recorder. If you blocked access earlier, allow it from the site settings for the extension in Chrome, then click **Try again**.

### "Camera not found" or "Microphone not found"

Screen Tools couldn't open the device. Check that it's connected and that no other app has it locked, then check access as above. A Screen + camera recording carries on without the camera, and any recording carries on without the microphone. A Camera recording can't start without a camera.

### "System audio track not found"

You asked for system audio, but the stream had no audio. Tick **Also share audio** in Chrome's screen picker. Chrome doesn't offer audio for every source, so if the tickbox isn't there, pick a different source.

### Why are the System audio options greyed out?

System audio comes from the screen capture, so it needs Screen or Screen + camera mode. In Camera mode, use **Mic**.

### MP4 shows "(not supported)"

This version of Chrome can't record H.264 MP4, so Screen Tools records WebM. Update Chrome to record MP4.

### Clicking the toolbar icon stops my recording instead of opening the menu

That's how the icon works while the badge shows a number, `REC` or a pause sign: a click cancels the countdown or stops the recording. The menu comes back once the recording ends. If Chrome quit mid-recording, the menu comes back when Chrome starts again.

### The recorder closed or Chrome crashed mid-recording

Open **Latest videos**. Screen Tools saves the recording every 5 seconds as you record, so you lose at most the last 5 seconds. The recording shows **Interrupted**. If it's a WebM file, click **Make seekable** before saving.

### A recording I didn't save is gone

**Latest videos** keeps the 5 most recent recordings. Starting a new recording deletes the oldest beyond that, saved or not, so save each recording you want to keep.

### I can't skip around in an old WebM recording

Chrome's recorder writes WebM files with no duration, so players can't seek them. Recordings made with **Optimize video** on, the default, have the duration written in. For older files, open the **Player** page, drop the file on it, click **Make seekable**, and save the fixed copy. A WebM recording still in **Latest videos** has the same button.

### Stopping a long recording takes a while

With **Optimize video** on, Screen Tools writes the duration into WebM files when they stop. Turn it off in [[Settings]] if that's slow, and use **Make seekable** later on the recordings you need. MP4 recordings skip this step.

### The file is too big to send

Save a smaller copy. Videos over 25 MB show **Save a smaller copy**, and the save dialog offers four smaller sizes with estimated file sizes for any video. Compression runs on your computer and keeps the original. See [[Recording]].

### "This file can't be compressed" or "Chrome can't encode video on this computer"

Chrome couldn't read the file's tracks or has no encoder for its format on this computer. Save the original instead.

## Screenshots

### "Can't capture this page"

Chrome blocks extensions from capturing its own pages (`chrome://` pages, including the new tab page), the Chrome Web Store and some other pages. Switch to another tab. This isn't an error in Screen Tools: it logs a warning, not an error, so nothing shows under **Errors** on `chrome://extensions`.

### Full page captured only part of the page

Full page scrolls the window. Pages that scroll a panel inside the window, such as Gmail and many web apps, capture only what's visible. Use **Capture visible area** or **Capture selected area** on those pages, and scroll between shots.

Full page also stops after 100 screens on very long pages.

### The full-page screenshot looks blurry or smaller than expected

If the stitched image would be bigger than a canvas allows, about 32,767 px a side or 268 million pixels, Screen Tools shrinks the whole image to fit. The **Quality** setting in [[Settings]] can also cap the width.

### Screenshots are twice as big as the page

On a high-density display, Native quality keeps every screen pixel, which is twice the page size in each direction. Pick a lower **Quality** in [[Settings]] to cap the width.

### A screenshot I didn't save is gone

The **Screenshots** page keeps the 10 most recent screenshots. Taking a new one deletes the oldest beyond that, saved or not.

### Copy to clipboard failed

Chrome refused the clipboard write. Download the image instead.

## General

### Does anything leave my computer?

No. Screen Tools records, compresses and stores everything inside Chrome on your computer, with no account and no server. Recordings and screenshots stay in the extension's storage until you save them to your downloads folder or they're replaced by newer ones.

### Which languages does Screen Tools support?

English only.
