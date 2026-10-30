This page describes how Screen Tools is put together: its three extension entrypoints, how they find and talk to each other, and where each kind of data lives. Read it before changing anything that crosses between the toolbar popup, the background worker and the app page. The two capture flows have their own pages: [[Recording Pipeline]] and [[Screenshot Pipeline]]. [[Source Layout]] lists every file.

## Entrypoints

Screen Tools is a Chrome Manifest V3 extension built with [WXT](https://wxt.dev). WXT reads `srcDir: 'src'` from [`wxt.config.ts`](https://github.com/tombouquet/screen-tools/blob/main/wxt.config.ts) and turns each folder or file under `src/entrypoints/` into one part of the manifest.

| Entrypoint | Source | Built as | Runs |
| --- | --- | --- | --- |
| Background worker | [`src/entrypoints/background.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/background.ts) | MV3 service worker | Window management, toolbar clicks mid-recording, screenshots |
| Toolbar popup | [`src/entrypoints/popup/`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/popup/main.tsx) | `popup.html` | The menu shown when you click the toolbar icon |
| App page | [`src/entrypoints/app/`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/app/main.tsx) | `app.html` | The recorder, video and screenshot lists, editor, player, settings |

The manifest also sets `options_page` to `app.html#/settings`, so Chrome's "Extension options" link opens the app page on its settings route. The extension asks for the `desktopCapture`, `storage`, `notifications`, `activeTab` and `scripting` permissions and needs Chrome 116 or later.

### Background worker

The background worker keeps nothing in memory between events; the one value it needs later, the recorder window id, goes in `chrome.storage.session`. It registers five listeners in [`background.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/background.ts):

- `runtime.onMessage` handles `openApp` and `screenshot` messages from the popup.
- `action.onClicked` asks the recorder to stop. Chrome fires it only while the popup is switched off, which happens during a countdown or a recording.
- `windows.onRemoved` forgets the app window and resets the toolbar when you close that window.
- `runtime.onInstalled` opens the home page (`app.html#/home`) in a new tab after an install, or after an update that changes the version number.
- `runtime.onStartup` resets the toolbar, in case Chrome quit mid-recording.

The worker takes screenshots itself, because a screenshot has to outlive the popup that asked for it. The [[Screenshot Pipeline]] page covers that flow.

### Toolbar popup

The popup ([`src/pages/popup.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/popup.tsx)) offers three record buttons, three screenshot buttons and links to the app. Every action sends a message to the background worker and closes the popup, because Chrome destroys the popup page as soon as it loses focus. The footer links to Latest videos, Screenshots and Settings open the app in a normal tab instead, through `openAppTab` in [`download.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/download.ts).

### App page

The app page is a single React tree rooted at `App` in [`src/app.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/app.tsx). The same `app.html` opens in two kinds of window:

- **The recorder window.** `openApp` in the background worker opens `app.html` in a 960 × 780 window of type `popup`, centred over the Chrome window you last focused. Only one exists at a time: the worker stores its window id in `chrome.storage.session` under `appWindowId`, and a second `openApp` focuses that window and changes its hash instead of opening another.
- **Normal tabs.** Screenshots, the home page and the popup's footer links open `app.html` in a tab. A tab can show camera and microphone permission prompts, which the recorder window doesn't always show, so the recorder's "Fix in new tab" action opens Settings in a tab.

Recording runs in the app page rather than the worker, because it needs DOM APIs the service worker lacks: `<video>` elements, a canvas with `captureStream`, `AudioContext` and `MediaRecorder`.

## Routing

The app page routes on the URL hash, so a link such as `app.html#/settings` opens a route directly. [`src/hooks/use-route.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-route.ts) holds the whole router:

- `useRoute()` subscribes to `hashchange` through `useSyncExternalStore` and returns the hash without its `#`, or `/` when empty.
- `navigate(path)` sets `window.location.hash`. Changing only the hash never reloads the page.

`Page` in [`app.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/app.tsx) maps the path to a page component, after stripping any `?query`. The pages are `/videos` and `/videos/<id>`, `/screenshots` and `/screenshots/<id>`, `/player`, `/settings`, `/changelog` and `/home`. Any other path renders the recorder. The screenshot editor route (`/screenshots/<id>`) switches the layout to fill the window, since the editor sizes its canvas to the space left over.

The recorder reads one query itself: `/?start=<source>`, where `<source>` is `screen`, `camera` or `screen-camera`. The popup's record buttons send this route, and the recorder sets the capture source, starts recording straight away and navigates back to `/`. If a finished recording is still unsaved, the recorder shows "Save or discard this recording first" and doesn't start.

While a recording is starting, counting down, running or stopping, the recorder calls `setBusy(true)` from [`use-busy.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-busy.ts), and the header disables its navigation buttons.

## Message passing

All messages between extension pages go through `chrome.runtime.sendMessage`, and their shapes are the `AppMessage` union in [`src/lib/messages.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/messages.ts).

| Message | Sender | Receiver | Effect |
| --- | --- | --- | --- |
| `openApp` | Popup | Background worker | Opens or focuses the recorder window at `route` |
| `screenshot` | Popup | Background worker | Takes a screenshot of `tabId` in `windowId` |
| `stopRecording` | Background worker | Recorder page | Stops the recording; the recorder replies `true` |

The `screenshot` message carries `maxWidth` from the screenshot quality setting, because the worker can't read settings. Settings live in the `localStorage` of extension pages ([`settings.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/settings.ts)), and a service worker has no `localStorage`. A `maxWidth` of 0 keeps the native size.

### Stopping from the toolbar icon

During a countdown or a recording, [`toolbar.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/toolbar.ts) sets the action popup to an empty string, so a click on the icon fires `action.onClicked` in the worker instead of opening the menu. The worker sends `stopRecording`, and the recorder's listener in [`recorder.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/recorder.tsx) stops the session and replies `true`. If no page replies, for example because the recorder window has gone, the worker puts the menu popup back with `resetToolbar()` and calls `chrome.action.openPopup()`. That call needs Chrome 127; on older versions the next click opens the menu.

```mermaid
flowchart LR
  user((You))
  popup["Toolbar popup<br/>popup.html"]
  worker["Background worker<br/>background.ts"]
  win["Recorder window<br/>app.html, route /"]
  tab["App tab<br/>app.html, route /screenshots/id"]
  page["Captured web page"]
  idb[("IndexedDB<br/>screen-tools")]
  ls[("localStorage<br/>settings")]

  user -- "click icon" --> popup
  user -- "click icon mid-recording" --> worker
  popup -- "openApp" --> worker
  popup -- "screenshot" --> worker
  popup -. "reads quality" .-> ls
  worker -- "windows.create / focus" --> win
  worker -- "stopRecording" --> win
  worker -- "executeScript, captureVisibleTab" --> page
  worker -- "addScreenshot" --> idb
  worker -- "tabs.create" --> tab
  win -- "recording chunks" --> idb
  win -. "reads" .-> ls
  tab -- "edits" --> idb
```

## Storage

Screen Tools keeps everything on the computer it runs on, in three places:

| Store | Holds | Read and written by |
| --- | --- | --- |
| IndexedDB database `screen-tools` | Recordings, their chunks, screenshots | [`db.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/db.ts), from the app page and the worker |
| `localStorage` key `settings` | User preferences as JSON | [`settings.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/settings.ts), from extension pages only |
| `chrome.storage.session` key `appWindowId` | The recorder window's id | The background worker |

The database has three object stores with auto-increment keys: `recordings`, `chunks` (indexed by `recording`) and `screenshots`. It keeps the latest 5 recordings and the latest 10 screenshots, and deletes older ones as new ones arrive.

`getSettings()` validates every stored field and falls back to the default for anything missing or unknown, so an old or hand-edited value can't break a page. Pages subscribe through `useSettings()`, which listens for the `settings-change` event within a page and for `storage` events from other extension pages, such as an options tab.
