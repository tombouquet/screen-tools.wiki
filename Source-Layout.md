This page is an annotated index of the source tree: one line per file under `src/` and `scripts/`, grouped by directory. Use it to find where something lives. The [[Architecture]], [[Recording Pipeline]] and [[Screenshot Pipeline]] pages explain how the files work together. The index reflects the `main` branch; check the [source tree](https://github.com/tombouquet/screen-tools/tree/main/src) when a file here is missing or new.

Imports use the `@/` alias for `src/`, so `@/lib/db` is `src/lib/db.ts`.

## Repository root

The root holds configuration rather than code:

- [`wxt.config.ts`](https://github.com/tombouquet/screen-tools/blob/main/wxt.config.ts) sets `srcDir: 'src'`, adds the React module and the Tailwind Vite plugin, and holds the manifest fields WXT can't infer: name, description, permissions, minimum Chrome version and the options page.
- [`package.json`](https://github.com/tombouquet/screen-tools/blob/main/package.json) holds the scripts (`dev`, `build`, `zip`, `compile`, `screenshots`, `showcase`) and the version that Release Please bumps.
- [`components.json`](https://github.com/tombouquet/screen-tools/blob/main/components.json) configures the shadcn/ui CLI for `src/components/ui/`.
- [`CHANGELOG.md`](https://github.com/tombouquet/screen-tools/blob/main/CHANGELOG.md) is written by Release Please and bundled into the app for the home and changelog pages.
- `public/icon/` holds the 16, 32, 48 and 128 px icons that `scripts/make-icons.mjs` draws.

## src/

| File | Contents |
| --- | --- |
| [`app.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/app.tsx) | App page shell: header, navigation, hash-route-to-page mapping, toaster |
| [`env.d.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/env.d.ts) | Type references for `chrome` and Vite |

## src/entrypoints/

WXT builds one manifest entry from each file or folder here.

| File | Contents |
| --- | --- |
| [`background.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/background.ts) | Service worker: opens the recorder window, takes screenshots, stops recordings from the toolbar, opens the home page on install and update |
| [`popup/index.html`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/popup/index.html) | HTML for the toolbar popup |
| [`popup/main.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/popup/main.tsx) | Mounts `PopupPage` with the global CSS |
| [`app/index.html`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/app/index.html) | HTML for the app page (`app.html`) |
| [`app/main.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/entrypoints/app/main.tsx) | Mounts `App` with the global CSS |

## src/pages/

Each file is one screen. All but `popup.tsx` render inside the app page.

| File | Route | Contents |
| --- | --- | --- |
| [`recorder.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/recorder.tsx) | `/` | Recording options, countdown, live view, finished view; listens for `stopRecording` |
| [`videos.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/videos.tsx) | `/videos`, `/videos/<id>` | Latest videos list and detail: play, save, make seekable, delete |
| [`screenshots.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/screenshots.tsx) | `/screenshots`, `/screenshots/<id>` | Screenshot list with quick download and copy; detail page hosting the editor and revert |
| [`player.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/player.tsx) | `/player` | Plays a video file from disk and can make a WebM seekable |
| [`settings.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/settings.tsx) | `/settings` | Every setting, camera and microphone permission check, camera overlay preview |
| [`home.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/home.tsx) | `/home` | Welcome page with links to each section and the current release's notes |
| [`changelog.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/changelog.tsx) | `/changelog` | Parses the Release Please format of `CHANGELOG.md` and lists every release |
| [`popup.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/popup.tsx) | none | Toolbar popup: record buttons, screenshot buttons, app links |

## src/lib/

Logic with no React in it, except where a file builds DOM elements to do its work.

| File | Contents |
| --- | --- |
| [`annotate.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/annotate.ts) | Screenshot annotation model (`Doc`, `Shape`), rendering, pixelation and flattening |
| [`capture.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/capture.ts) | Screen, camera and microphone streams, audio mixer, permission check, device list |
| [`compositor.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compositor.ts) | Draws the screen and camera overlay onto the canvas that gets recorded |
| [`compress.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/compress.ts) | Compression presets, size estimates, re-encoding with Mediabunny |
| [`db.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/db.ts) | IndexedDB schema and access for recordings, chunks and screenshots, with retention limits |
| [`download.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/download.ts) | `downloadBlob`, the `app.html` URL builder, opening the app in a tab |
| [`formats.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/formats.ts) | MIME type choice for MP4 and WebM, file names, duration and byte formatting |
| [`messages.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/messages.ts) | `AppMessage` union for runtime messages |
| [`optimize.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/optimize.ts) | Writes a duration into WebM files so they can be seeked; probes the duration of files without one |
| [`page-scripts.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/page-scripts.ts) | Functions injected into the captured tab: area picker and full-page scroll helpers |
| [`screenshot.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/screenshot.ts) | Visible, area and full-page capture in the background worker |
| [`session.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/session.ts) | `RecordingSession`: opens streams, records, autosaves chunks, stops |
| [`settings.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/settings.ts) | Settings types, defaults, validation and `localStorage` persistence |
| [`squircle.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/squircle.ts) | Squircle outline shared by the compositor and the settings preview |
| [`ticker.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/ticker.ts) | Frame timer driven by Web Audio, so drawing continues in hidden windows |
| [`toolbar.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/toolbar.ts) | Toolbar badge, title and popup switching during countdowns and recordings |
| [`utils.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/utils.ts) | `cn()` class name helper (clsx with tailwind-merge) |
| [`version.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/lib/version.ts) | `currentVersion()` from the manifest |

## src/hooks/

| File | Contents |
| --- | --- |
| [`use-before-unload.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-before-unload.ts) | Makes Chrome ask before the page closes while a flag is set |
| [`use-busy.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-busy.ts) | Shared flag for a recording in progress, which locks the navigation |
| [`use-route.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-route.ts) | Hash router: `useRoute()` and `navigate()` |
| [`use-settings.ts`](https://github.com/tombouquet/screen-tools/blob/main/src/hooks/use-settings.ts) | `useSettings()`, which re-renders when settings change in any extension page |

## src/components/

App-specific components. Generic primitives live in `ui/`.

| File | Contents |
| --- | --- |
| [`choice-tiles.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/choice-tiles.tsx) | Row of large single-choice tiles, used for capture and audio source |
| [`confirm-dialog.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/confirm-dialog.tsx) | Delete confirmation and the unsaved-recording prompt |
| [`icons.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/icons.tsx) | `MonitorCamera`, a custom Lucide icon for screen plus camera |
| [`option-select.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/option-select.tsx) | Select built from a list of `{ value, label }` options |
| [`recorded-video.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/recorded-video.tsx) | Video player for a blob, with 5 s skip buttons and keyboard shortcuts |
| [`save-video.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/save-video.tsx) | `useSaveVideo()` and the save dialog with compression; the large-file notice |
| [`screenshot-editor.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/screenshot-editor.tsx) | Annotation editor: tools, undo history, download, copy |
| [`theme-provider.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/components/theme-provider.tsx) | Applies the light, dark or system theme as a `dark` class on `<html>` |

### src/components/ui/

shadcn/ui components in the `base-nova` style, built on Base UI (`@base-ui/react`), except `card.tsx`, `label.tsx` and `sonner.tsx`, which don't use it. The directory holds `alert-dialog`, `badge`, `button`, `card`, `dialog`, `input`, `label`, `progress`, `radio-group`, `select`, `separator`, `slider`, `sonner` (the toast container), `switch`, `toggle`, `toggle-group` and `tooltip`.

## src/assets/

| File | Contents |
| --- | --- |
| [`globals.css`](https://github.com/tombouquet/screen-tools/blob/main/src/assets/globals.css) | Tailwind v4 entry, theme colour variables for light and dark, including the `record` red |

## scripts/

Node scripts for the Chrome Web Store listing and the icons. None of them is part of the extension build. The [listing screenshots guide](https://github.com/tombouquet/screen-tools/blob/main/docs/guides/listing-screenshots.md) covers running the capture script.

| File | Run with | Contents |
| --- | --- | --- |
| [`capture-screenshots.ts`](https://github.com/tombouquet/screen-tools/blob/main/scripts/capture-screenshots.ts) | `pnpm screenshots` | Builds the extension, loads it in headless Chromium with Playwright, seeds sample data, captures each view to `out/screenshots/` |
| [`listing-samples.ts`](https://github.com/tombouquet/screen-tools/blob/main/scripts/listing-samples.ts) | imported | Made-up web pages that the capture script turns into sample screenshots and recordings |
| [`build-showcase.ts`](https://github.com/tombouquet/screen-tools/blob/main/scripts/build-showcase.ts) | `pnpm showcase` | Turns the captures into listing images and promo tiles in `out/showcase/`, in the style of [`listing-image-style.md`](https://github.com/tombouquet/screen-tools/blob/main/docs/reference/listing-image-style.md) |
| [`make-icons.mjs`](https://github.com/tombouquet/screen-tools/blob/main/scripts/make-icons.mjs) | `node scripts/make-icons.mjs` | Draws the extension icon with no dependencies and writes `public/icon/*.png` |
