This page lists every Screen Tools setting, its options and its default. Open Settings from the gear in the toolbar menu, the **Settings** tab in the app, or **Extension options** in the Screen Tools details at `chrome://extensions`.

Settings take effect as soon as you change them, with no save button. Screen Tools stores them in the extension's `localStorage`, and every open Screen Tools page picks up a change straight away. If a stored value is missing or invalid, Screen Tools uses the default. The definitions and defaults are in [`settings.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/settings.ts), and the page is [`settings.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/settings.tsx).

## Recording permission

The top card checks camera and microphone access, which Screen Tools needs for camera recordings and microphone audio. Opening Settings asks Chrome for both, then releases them straight away. The card shows one of these states, with a **Video** and an **Audio** badge for each device:

- **Permission granted:** both work.
- **Permission partially granted:** one works.
- **Permission denied:** you or Chrome blocked access.
- **Error getting media stream:** something else failed, with Chrome's message.

When access isn't fully granted, **Try again** checks again. In the recorder window, **Fix in new tab** opens Settings in a normal tab, because Chrome doesn't always show permission prompts in popup windows. The device lists below only show names once access is granted.

## Video

| Setting | Options | Default |
| --- | --- | --- |
| Screen resolution | Native (full size), 4K (2160p), 1440p QHD, 1080p Full HD, 720p HD, 480p SD | Native |
| Preferred camera | System default, or any camera Chrome can see | System default |
| Camera resolution | 1080p Full HD, 720p HD, 480p SD, 360p, 240p | 1080p |
| Output format | MP4, WebM | MP4 |
| Frame rate | 15, 24, 30 or 60 fps | 30 fps |
| Show save options | On, off | On |
| Optimize video (make seekable) | On, off | On |

- **Screen resolution** caps the size of the screen capture. Chrome scales the source down to fit, keeping its shape. Native is the screen at full pixel density, up to 3840×2160. The recorder window has the same select.
- **Camera resolution** is the size Screen Tools asks the camera for. A camera that can't match it gets as close as it can. In Camera mode, it sets the recording's resolution.
- **Output format** shows "MP4 (not supported)" and records WebM where Chrome can't record MP4. The recorder window has the same select.
- **Show save options** opens the save dialog, with a file name and a choice of the original or a smaller copy, when you save a video. Off saves the original straight away with a dated name. See [[Recording]].
- **Optimize video** writes the duration into WebM recordings when they stop, so players can seek them. It has no effect on MP4. Turn it off if stopping a long WebM recording is slow.

## Camera overlay

These settings apply to Screen + camera recordings. A preview next to them shows where the camera sits on a 16:9 frame.

| Setting | Options | Default |
| --- | --- | --- |
| Position | Top left, top right, bottom left, bottom right | Bottom right |
| Size | Small, medium, large | Small |
| Shape | Squircle, default (rectangle), circle | Squircle |
| Zoom | 1.0× to 2.0× in steps of 0.1 | 1.0× |
| Mirror camera image | On, off | On |

Mirror also applies to Camera recordings. [[Recording]] gives the overlay's sizes.

## Audio

| Setting | Options | Default |
| --- | --- | --- |
| Preferred microphone | System default, or any microphone Chrome can see | System default |

## Screenshots

| Setting | Options | Default |
| --- | --- | --- |
| Quality | Native (full resolution), High (up to 2560 px wide), Medium (up to 1920 px wide), Small (up to 1280 px wide) | Native |
| Download format | PNG, JPG | PNG |

**Quality** applies when Screen Tools takes a screenshot, so changing it doesn't resize screenshots you already have. **Download format** is the same setting as the format select in the screenshot editor. See [[Screenshots]].

## Appearance

| Setting | Options | Default |
| --- | --- | --- |
| Theme | Light, dark, system | System |

System follows your operating system's light or dark mode and changes with it.

## Choices remembered from the recorder

Screen Tools also stores choices you make outside the Settings page, using the same storage and the same rules:

| Choice | Where you make it | Options | Default |
| --- | --- | --- | --- |
| Capture | Recorder window, or the toolbar menu's Record buttons | Screen, camera, screen + camera | Screen |
| Audio | Recorder window | None, mic, system, system + mic | None |
| Save size | Save dialog | Original, high quality, balanced, small, smallest | Original |

Picking Camera changes a System audio choice to None and System + mic to Mic, because system audio needs a screen capture.

The save dialog preselects the remembered size only if it would make the video at least 10% smaller. Otherwise it preselects Original.
