This page covers how a change on `main` becomes a tagged GitHub release with an installable zip. Read it before you merge a pull request you want to ship, or when a release comes out wrong. For the checks each pull request passes first, see [[Development]].

## Release flow

[Release Please](https://github.com/googleapis/release-please) owns the version number, the changelog and the GitHub release. Nobody bumps the version by hand. A release goes through these stages:

1. A pull request with a [Conventional Commits](https://www.conventionalcommits.org/) title merges into `main`. The repo allows only squash merges, so the pull request title becomes the commit message Release Please reads.
2. On that push, the [Release Please workflow](https://github.com/tombouquet/screen-tools/blob/main/.github/workflows/release-please.yml) opens or updates a release pull request titled `chore(main): release <version>`. The release pull request bumps `version` in `package.json`, updates `.release-please-manifest.json`, and adds the new section to `CHANGELOG.md`.
3. When you merge the release pull request, the same workflow tags `v<version>` and creates the GitHub release, with the changelog section as its notes.
4. A second job in the workflow builds the extension from the tag and attaches `screen-tools-v<version>.zip` to the release.

Merge the release pull request when you want to ship. Until then it collects every releasable commit merged after the last release.

## Commit types and version bumps

Release Please picks the next version from the commit types since the last tag:

| Commit type                     | Version bump | Changelog section |
| ------------------------------- | ------------ | ----------------- |
| `feat:`                         | Minor        | Features          |
| `fix:`                          | Patch        | Bug Fixes         |
| `feat!:` or `BREAKING CHANGE:`  | Major        | ⚠ BREAKING CHANGES |
| `chore:`, `docs:` and the rest  | None         | Left out          |

The changelog shows the commit subject, so write the pull request title as the line users read. The extension bundles [`CHANGELOG.md`](https://github.com/tombouquet/screen-tools/blob/main/CHANGELOG.md) at build time: the home page that opens after an update shows the section for the installed version, or the latest section when a dev build is ahead of the changelog, and the changelog page shows the whole file. See [`src/pages/home.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/home.tsx) and [`src/pages/changelog.tsx`](https://github.com/tombouquet/screen-tools/blob/main/src/pages/changelog.tsx).

## Configuration files

Two files at the repo root configure Release Please:

- [`release-please-config.json`](https://github.com/tombouquet/screen-tools/blob/main/release-please-config.json) sets one package at the repo root with the `node` release type, so the bump lands in `package.json`. Tags take the form `v1.4.0`, with no component prefix, and the changelog goes to `CHANGELOG.md`. The first release was `1.0.0`.
- [`.release-please-manifest.json`](https://github.com/tombouquet/screen-tools/blob/main/.release-please-manifest.json) holds the version of the latest release. Release Please updates it in each release pull request, so don't edit it.

WXT copies `version` from `package.json` into the extension manifest, so the release pull request is the only change a version needs.

## Release workflow

[`.github/workflows/release-please.yml`](https://github.com/tombouquet/screen-tools/blob/main/.github/workflows/release-please.yml) runs on every push to `main` and has two jobs:

- `release-please` runs `googleapis/release-please-action` with the two configuration files. It outputs `release_created` and `tag_name`.
- `upload-zip` runs only when `release_created` is `true`. It checks out the tag, installs with the frozen lockfile and runs `pnpm zip`. It then renames `.output/screen-tools-<version>-chrome.zip` to `screen-tools-<tag>.zip` and uploads it with `gh release upload --clobber`.

The workflow needs `contents: write` to create tags and releases and `pull-requests: write` to open the release pull request. Both are set in the workflow file, so the repo needs no extra token.

The zip is what users install: they unzip it and load the folder unpacked, so they need neither Node nor a clone. The README's [Install](https://github.com/tombouquet/screen-tools#install) and [Updating](https://github.com/tombouquet/screen-tools#updating) sections cover that side.

## Immutable releases

Keep **immutable releases** turned off in the repo settings. Release Please publishes the release before the `upload-zip` job builds the zip, and GitHub rejects uploads to an immutable release, so the release ships with no zip. v1.0.0 has no zip for this reason, and every release from v1.0.1 on has one.

If a release ends up without a zip, check the `upload-zip` job log first. To attach the zip by hand, build from the tag and upload it:

```bash
git checkout v<version>
pnpm install --frozen-lockfile
pnpm zip
mv .output/screen-tools-*-chrome.zip screen-tools-v<version>.zip
gh release upload v<version> screen-tools-v<version>.zip --clobber
```
