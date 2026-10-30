Screen Tools is a free Chrome extension that records your screen, a window, a tab or your camera, with microphone and system audio, and takes annotated screenshots. Nothing leaves your computer: there's no account, no upload and no watermark.

This wiki covers how to use the extension and how it's built. The [README](https://github.com/tombouquet/screen-tools#readme) has the short version, and the [changelog](https://github.com/tombouquet/screen-tools/blob/main/CHANGELOG.md) lists what changed in each release.

## Using Screen Tools

- [[Installation and Updating]]: install the release zip as an unpacked extension and keep it up to date.
- [[Recording]]: capture modes, audio, the camera overlay, formats, autosave and saving.
- [[Screenshots]]: area, visible and full-page captures, and the annotation editor.
- [[Settings]]: every option and its default.
- [[Troubleshooting and FAQ]]: known limits and fixes for common problems.

## How it works

- [[Architecture]]: the service worker, popup and app page, and how they talk to each other.
- [[Recording Pipeline]]: from picking a source to a saved MP4 or WebM.
- [[Screenshot Pipeline]]: capturing, stitching and annotating screenshots.
- [[Source Layout]]: what lives where in `src/` and `scripts/`.

## Contributing

- [[Development]]: set up, run and build the extension locally.
- [[Releasing]]: how Release Please cuts versions and attaches the zip.
- [[Store Listing Images]]: building the Chrome Web Store screenshots.
