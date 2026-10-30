This page covers installing Screen Tools from a release zip, updating it, the home page that opens after each install or update, and the permissions the extension asks for. You install Screen Tools from the zip attached to each GitHub release, as an unpacked extension.

## Requirements

Screen Tools needs Chrome 116 or later, set by `minimum_chrome_version` in [`wxt.config.ts`](https://github.com/tombouquet/screen-tools/blob/main/wxt.config.ts). Some behaviour depends on newer versions:

- Chrome 127 or later reopens the toolbar menu by itself when you click the icon after the recorder window has closed mid-recording. On older versions, the next click opens the menu.
- MP4 recording needs a Chrome that can record H.264 through `MediaRecorder`. Where it can't, the format select shows "MP4 (not supported)" and recordings fall back to WebM. See [[Recording]].

## Installing

1. Download `screen-tools-vX.Y.Z.zip` from the [latest release](https://github.com/tombouquet/screen-tools/releases/latest).
2. Unzip it into a folder you'll keep. Chrome loads the extension from that folder every time it starts, so don't unzip it into a temporary location.
3. Open `chrome://extensions`.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and pick the folder.
6. Pin the extension: click the puzzle piece in the Chrome toolbar, then the pin next to Screen Tools.

Expect: a new tab opens with the Screen Tools home page.

v1.0.0 has no zip attached. Install v1.0.1 or later. [[Troubleshooting and FAQ]] explains why.

## Updating

Chrome doesn't update unpacked extensions on its own. To update:

1. Download the new zip from the [latest release](https://github.com/tombouquet/screen-tools/releases/latest).
2. Unzip it over your current folder, replacing the old files.
3. Open `chrome://extensions` and click the reload button on the Screen Tools card.

Your settings, latest videos and screenshots survive an update. Settings live in the extension's `localStorage` and recordings and screenshots in its IndexedDB database, and Chrome keeps both while the extension's ID stays the same. Loading the new version from a different folder gives the extension a new ID, so update in place.

## Home page on install and update

The background service worker opens the home page in a new tab when the extension is installed and whenever its version changes. Reloading an unpacked extension at the same version doesn't open it. The logic is in the `onInstalled` listener in [`background.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/background.ts).

The home page has shortcuts to each part of the app, three quick-start steps, and the changelog entries for the installed version. You can open it again from the Screen Tools logo at the top of any app page. The version number next to the title opens the full changelog. See [`home.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/home.tsx).

## Permissions

The manifest permissions are set in [`wxt.config.ts`](https://github.com/tombouquet/screen-tools/blob/main/wxt.config.ts). The extension asks for no host permissions, so it can't read or change pages until you click the toolbar icon on one.

| Permission | What uses it |
| --- | --- |
| `desktopCapture` | The screen picker, where you choose a whole screen, a window or a tab to record, with its audio. |
| `activeTab` | Screenshots. Clicking a screenshot action in the toolbar menu grants temporary access to the current tab, which lets the extension capture it. |
| `scripting` | Screenshots. The extension injects the area picker and the scrolling helper for full-page captures into the current tab. |
| `notifications` | The "Can't capture this page" notice when Chrome refuses a screenshot. |
| `storage` | Remembers which window holds the recorder, so a second click focuses it instead of opening another. |

Camera and microphone access aren't manifest permissions. Chrome asks for them the first time you record with a camera or microphone, or when you open Settings, which checks access so it can list your devices by name. If you deny access, see [[Troubleshooting and FAQ]].

## Uninstalling

Click **Remove** on the Screen Tools card at `chrome://extensions`. Chrome deletes the extension's stored settings, recordings and screenshots with it. Videos and images you saved stay in your downloads folder.
