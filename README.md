# mpv macOS ARM64 builds

Automated, self-contained builds of `mpv` for Apple Silicon Macs (`arm64`, macOS 12+).

## What's included

Each release packages `mpv.app` with bundled dynamic libraries, Swift runtime libraries, and MoltenVK/Vulkan loader files:

- **FFmpeg (`gpl` + `version3` + `nonfree`):** VideoToolbox/AudioToolbox hardware acceleration, `libfdk-aac`, AV1 (`dav1d`, `rav1e`, `svt-av1`, `aom`), `x264`, `x265`, `vpx`, `libjxl`, `libass`, `whisper`, `librubberband`, `libvmaf`, `libsrt`, `librist`, `libsmbclient`, `gnutls`, and more (see [`ffmpeg_options`](ffmpeg_options)).
- **mpv features:** Cocoa/VideoToolbox-GL, `libplacebo`/MoltenVK, Dolby Vision (`libdovi`), VapourSynth, LuaJIT, JavaScript (`mujs`), `libarchive`, `dvdnav`, `cdda`, `sixel`, `caca`, `uchardet`, touchbar support, and manpages (see [`mpv_options`](mpv_options)).

## Installation

### Homebrew (recommended)

```sh
brew tap justsrc/tap
brew install --cask mpv@nightly
```

### Direct download

Download `mpv-macos-arm64.zip` and `SHA256SUMS.txt` from [Releases](https://github.com/justsrc/mpv-builder/releases), verify the archive, and extract `mpv.app`:

```sh
shasum -a 256 -c SHA256SUMS.txt
ditto -x -k mpv-macos-arm64.zip .
```

> [!NOTE]
> `mpv.app` is ad-hoc signed (`codesign -s -`), not Apple-notarized, so browser downloads may require allowing the app in macOS Privacy & Security settings on first launch.

## Workflows and releases

All build workflows publish `mpv-macos-arm64.zip`, `SHA256SUMS.txt`, and `build-metadata.json`.

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| [`nightly.yml`](.github/workflows/nightly.yml) | Daily at `19:30 UTC` / manual | Updates the rolling `nightly` prerelease and `nightly` tag, then opens a tap PR for `Casks/mpv@nightly.rb`. |
| [`release.yml`](.github/workflows/release.yml) | Manual (`workflow_dispatch`) | Builds a permanent release for a new tag `version` (fails if the tag exists). Updates `Casks/mpv.rb` only when `update_homebrew` is `true` and `draft` is `false`. |
| [`update-homebrew.yml`](.github/workflows/update-homebrew.yml) | Manual (`workflow_dispatch`) | Resyncs `Casks/mpv@nightly.rb` (`nightly`) or `Casks/mpv.rb` (`release`) from an existing `release_tag` without rebuilding. |

### Revision gating and caching

- Scheduled [`nightly.yml`](.github/workflows/nightly.yml) runs compare `HEAD` for `mpv`, `mpv-build`, `ffmpeg`, `libass`, `libplacebo`, and `libdovi` ([`scripts/check_upstream.py`](scripts/check_upstream.py)) against the SHAs recorded in the current `nightly` release body. If none changed, the scheduled build is skipped; manual `workflow_dispatch` and [`release.yml`](.github/workflows/release.yml) runs always build.
- Because `FFmpeg` master changes frequently, most scheduled runs trigger a rebuild.
- `mpv`, `mpv-build`, `ffmpeg`, `libass`, `libplacebo`, and `libdovi` are pinned to the resolved commits during the build, while system dependencies in [`scripts/build_libdovi.sh`](scripts/build_libdovi.sh) install from current Homebrew bottles.
- `libdovi` build artifacts are cached strictly by `libdovi_sha`; `cargo-c` resolves `HEAD`, uses a `cargo_c_sha` cache with prefix fallback, and reinstalls only when its tracked SHA changes.

### Build verification

Before publishing assets, CI runs:

1. [`scripts/check_link_deps.py`](scripts/check_link_deps.py) to confirm all `-L` paths and `-l` libraries emitted by generated `.pc` files resolve.
2. `meson test -C build` for mpv's unit tests.
3. [`osxbundle.py`](osxbundle.py) (`otool -L` check) to fail if any unbundled external user library paths remain in `mpv.app`.
4. `mpv.app/Contents/MacOS/mpv -v --no-config` as a runtime smoke test.
5. An asset-state check in [`nightly.yml`](.github/workflows/nightly.yml) confirming every uploaded release asset reaches `uploaded`.

## Homebrew tap automation

Tap updates run through [`.github/actions/homebrew-tap-token`](.github/actions/homebrew-tap-token/action.yml) and [`scripts/update_formula.py`](scripts/update_formula.py):

- The composite action mints a short-lived GitHub App installation token (`contents: write`, `pull-requests: write`) scoped to the tap repository and resolves `<bot-id>+<app-slug>[bot]@users.noreply.github.com`, attributing both the commit and PR to the app bot (`mpv-builder-bot` in this repository).
- [`scripts/update_formula.py`](scripts/update_formula.py) verifies `mpv-macos-arm64.zip` against `SHA256SUMS.txt` and rewrites only `version` and `sha256` stanzas in an existing cask (`Casks/mpv@nightly.rb` or `Casks/mpv.rb`). Adding a channel requires creating its cask in the tap first.
- Nightly casks use `sha256 :no_check` because the rolling `nightly` release reuses one asset URL; versioned casks pin the archive's SHA-256.
- Because [`update-homebrew.yml`](.github/workflows/update-homebrew.yml) is manual-only and uses its own concurrency group, it does not trigger automatically alongside [`nightly.yml`](.github/workflows/nightly.yml) or [`release.yml`](.github/workflows/release.yml).

### Repository configuration (forks or key rotation)

> [!NOTE]
> If either `HOMEBREW_TAP_APP_CLIENT_ID` or `HOMEBREW_TAP_APP_PRIVATE_KEY` is unset, tap updates skip with exit `0` instead of failing the workflow.

| Name | Kind | Purpose |
| --- | --- | --- |
| `HOMEBREW_TAP_APP_CLIENT_ID` | Variable | GitHub App Client ID (`mpv-builder-bot` on `justsrc/mpv-builder`). |
| `HOMEBREW_TAP_APP_PRIVATE_KEY` | Secret | PEM private key for the GitHub App. |
| `HOMEBREW_TAP_REPO` | Variable (optional) | Target tap as `owner/repo` (defaults to `justsrc/homebrew-tap`). |

To enable tap PRs on a fork, create your own GitHub App (app slugs are globally unique, and the action looks up the slug from your Client ID) with webhooks disabled and repository permissions **Contents: Read and write** and **Pull requests: Read and write**, install it on your tap repository, and configure the variable and secret above.

## Build flag notes

- **macOS 12 deployment target:** `MACOSX_DEPLOYMENT_TARGET=12.0` covers C, Objective-C, FFmpeg, and Rust (`libdovi`), while Swift requires `-Dswift-flags=-target arm64-apple-macosx12.0` in [`mpv_options`](mpv_options) because `swiftc` ignores `MACOSX_DEPLOYMENT_TARGET`.
- **`-Dc_args` / `-Dobjc_args` instead of `--werror`:** Since Meson 1.12, `--werror` passes `-Wl,-fatal_warnings` to `ld64`. Homebrew bottles target newer macOS versions than 12.0, so every link emits deployment-target warnings that `ld64` cannot unsuppress once fatal warnings are enabled. Setting `-Werror` in `c_args` and `objc_args` (with `-Wno-error=deprecated -Wno-error=deprecated-declarations` for Objective-C) keeps compiler warnings fatal without failing linking.
- **`-Dobjc_link_args=-framework Foundation -L/opt/homebrew/lib`:** Upstream `test/paths` links `osdep/path-mac.m` (`NSAutoreleasePool`) without declaring `Foundation`. Dynamic upstream builds only pass because `-Wl,-dead_strip_dylibs` retains `libavutil.dylib`, which pulls `Foundation` in transitively. Static FFmpeg builds lack that load command and crash at launch (`dyld: symbol not found in flat namespace`) unless `Foundation` is linked explicitly. `objc_link_args` is required because Meson selects the Objective-C linker driver when an `.m` object arrives via `extract_objects`; `-L/opt/homebrew/lib` exposes Homebrew libraries to that link step.
