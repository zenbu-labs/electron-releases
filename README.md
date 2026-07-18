# electron-releases

Prebuilt, patched Electron binaries for the pixel terminal browser, hosted as
GitHub Releases. Patches and build config live in
[zenbu-labs/pixel-electron](https://github.com/zenbu-labs/pixel-electron);
this repo runs the automation and hosts the artifacts.

## How the pipeline works (zero maintenance by design)

- **sync** (`.github/workflows/sync.yml`, every 6 hours): looks at upstream
  electron stable releases, takes the newest release of each tracked major
  (per `config.json` in pixel-electron), and for anything not yet released
  here verifies the patches still apply (`git apply --check` on a shallow
  clone — cheap), then dispatches a build.
- **build** (`.github/workflows/build.yml`): full `gclient sync` + ninja build
  of patched electron for macOS arm64, then publishes the officially-named
  assets (`electron-vX.Y.Z-darwin-arm64.zip` + `SHASUMS256.txt`) as a release
  tagged `vX.Y.Z`.

## When something breaks, it breaks loudly

- **Patch conflict with a new electron release** → the sync run fails red and
  opens an issue titled `🚨 Patch conflict: electron vX.Y.Z` with rebase
  instructions. The version is skipped until the patch is fixed in
  pixel-electron and the issue is closed; then automation resumes on its own.
- **Build failure** → the run fails red and opens
  `🚨 Build failed: electron vX.Y.Z`. Auto-retries are paused while the issue
  is open; close it to re-enable.

Watch this repo (or just its issues) to get notified.

## Build runner

Builds default to the `macos-15-xlarge` GitHub-hosted runner. If that runner
is unavailable for the org, or the build doesn't fit its disk/6h limits, set
the repo variable `MACOS_BUILD_RUNNER` to a self-hosted runner label — a
one-time change; everything else is unaffected. The build needs a Mac with
~120GB free disk; expect several hours for a cold build.

## Consuming

In the app repo's `.npmrc`:

```ini
electron_mirror=https://github.com/zenbu-labs/electron-releases/releases/download/
electron_custom_dir=v{{ version }}
```

`pnpm install` then downloads the patched binary for whatever `electron`
version package.json pins, checksum-verified against `SHASUMS256.txt`, with no
other changes. If a pinned version has no release here yet, dispatch the sync
workflow with that version as input.
