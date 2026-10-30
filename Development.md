This page covers setting up a local checkout, the package scripts, and the checks CI runs on each pull request. Read it before you change the extension's code. To ship a change, see [[Releasing]].

## Prerequisites

The extension needs Node 26 or later and pnpm:

- [`.nvmrc`](https://github.com/tombouquet/screen-tools/blob/main/.nvmrc) pins Node 26, and `engines.node` in [`package.json`](https://github.com/tombouquet/screen-tools/blob/main/package.json) requires `>=26`. With nvm, run `nvm use` in the repo root.
- `packageManager` in `package.json` pins the pnpm version. CI's `pnpm/action-setup` step reads it, and Corepack uses it locally when you've enabled Corepack.
- [`pnpm-workspace.yaml`](https://github.com/tombouquet/screen-tools/blob/main/pnpm-workspace.yaml) exempts a few pinned packages from pnpm's minimum release age check.

`pnpm install` runs the `postinstall` script, `wxt prepare`, which generates `.wxt/`. The root [`tsconfig.json`](https://github.com/tombouquet/screen-tools/blob/main/tsconfig.json) extends `.wxt/tsconfig.json`, so the typecheck fails until that script has run once.

## Package scripts

| Script             | Runs                                | Does                                                                  |
| ------------------ | ----------------------------------- | --------------------------------------------------------------------- |
| `pnpm dev`         | `wxt`                               | Opens Chrome with the extension loaded and hot reload                 |
| `pnpm compile`     | `tsc --noEmit`                      | Typechecks the project                                                |
| `pnpm build`       | `wxt build`                         | Writes a production build to `.output/chrome-mv3`                     |
| `pnpm zip`         | `wxt zip`                           | Builds and zips the extension into `.output/`                         |
| `pnpm screenshots` | `node scripts/capture-screenshots.ts` | Captures the listing screenshots; see [[Store Listing Images]]      |
| `pnpm showcase`    | `node scripts/build-showcase.ts`    | Composes the listing images; see [[Store Listing Images]]             |

The two listing scripts run TypeScript directly with Node, which Node 26 supports without a loader.

## Dev loop

Run `pnpm dev`. WXT builds the extension, starts a Chrome profile with it loaded, and reloads the extension when you save a file. [`wxt.config.ts`](https://github.com/tombouquet/screen-tools/blob/main/wxt.config.ts) sets `src/` as the source directory, adds the React module and the Tailwind CSS v4 Vite plugin, and holds the manifest fields that aren't derived from `package.json`: the name, description, minimum Chrome version (116), permissions, and the options page (`app.html#/settings`).

The entry points live in [`src/entrypoints/`](https://github.com/tombouquet/screen-tools/tree/main/src/entrypoints): `background.ts`, `popup/` and `app/`. WXT turns each one into a manifest entry, so a new page or script goes in that directory.

## Typecheck

Run `pnpm compile` before you push. The `tsconfig.json` turns on `strict`, `noUncheckedIndexedAccess` and `noFallthroughCasesInSwitch`, and maps `@/*` and `~/*` to `src/*`. The repo has no lint or test script, so the typecheck and the production build are the only automated checks.

## Production build

Run `pnpm build`, then load `.output/chrome-mv3` on `chrome://extensions` with **Load unpacked** to try it the way users get it. `pnpm zip` writes `.output/screen-tools-<version>-chrome.zip`, the file the release workflow attaches to each GitHub release. WXT takes the version from `package.json`, so don't edit the version by hand.

## Icons

[`scripts/make-icons.mjs`](https://github.com/tombouquet/screen-tools/blob/main/scripts/make-icons.mjs) draws the icon, a red dot in a white ring on a dark rounded square, and writes `public/icon/16.png`, `32.png`, `48.png` and `128.png`. WXT picks those files up for the manifest. The script has no dependencies: it paints the shapes in a 128 × 128 space, anti-aliases with 8 × 8 samples per pixel, and encodes the PNGs with `node:zlib`. Run it from the repo root after changing a shape or colour in the script:

```bash
node scripts/make-icons.mjs
```

The icon PNGs are committed, so you only run the script when the design changes.

## UI components

The UI uses [shadcn/ui](https://ui.shadcn.com) on Base UI (`@base-ui/react`). [`components.json`](https://github.com/tombouquet/screen-tools/blob/main/components.json) configures the shadcn CLI:

- Style `base-nova` with the `neutral` base colour and CSS variables.
- No React Server Components (`rsc: false`), TSX on, and Lucide for icons.
- Tailwind v4 with no config file: the theme lives in [`src/assets/globals.css`](https://github.com/tombouquet/screen-tools/blob/main/src/assets/globals.css).
- Aliases: components in `@/components`, primitives in `@/components/ui`, and the `cn` helper in `@/lib/utils`.

Add a primitive with the shadcn CLI (`pnpm dlx shadcn@latest add <component>`) so it lands in [`src/components/ui/`](https://github.com/tombouquet/screen-tools/tree/main/src/components/ui) with the project's style.

## Continuous integration

[`.github/workflows/ci.yml`](https://github.com/tombouquet/screen-tools/blob/main/.github/workflows/ci.yml) runs on every pull request and every push to `main`. One job on `ubuntu-latest` sets up pnpm and the Node version from `.nvmrc`, then runs:

1. `pnpm install --frozen-lockfile`
2. `pnpm compile`
3. `pnpm build`

The frozen lockfile makes the install fail when `package.json` and `pnpm-lock.yaml` disagree, so commit the lockfile with any dependency change. CI doesn't run the listing scripts, because they need Playwright's Chromium.
