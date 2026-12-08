# Upstream tracking

| Item | Value |
|---|---|
| Upstream | https://github.com/Roastedd/CoffeeFlix (remote `upstream`) |
| Fork | https://github.com/BakuretsuBaka/TeaWii (remote `origin`) |
| Baseline | `ad27985972918e9f88b016b9d4fc408b42631ac1` (upstream master, fetched 2026-12-08) |
| Upstream version near baseline | 2.6.0 (`git describe` to be recorded at first build) |
| Licence at baseline | PolyForm Noncommercial 1.0.0, Required Notice: Copyright (c) 2025-2026 Roastedd |

## Pinned build dependencies at baseline (tools/build-deps.sh)

- FFmpeg-wiiu `24997bdb3e5a3bc666f05e1497b0c102390f9ae0` + `tools/patches/ffmpeg`
- SDL2 (devkitPro) `a8f1e43a4a9d70cbae397433e1a3dd40113679aa` + `tools/patches/sdl2`
- libsmb2 `557e837d3e00636b543f17ba1b9bdf872fa1644d`
- libmocha `50fefdf8307a875c63bdbdcf6c973779d4ddac92`
- devkitPro packages at first local build (macOS, 2026-12-08): devkitppc-gcc 16.2.0-1, devkitppc-binutils 2.47-2, wut 1.9.2-1, wut-tools 1.3.5-1, wiiu-sdl2 2.32.10-2, wiiu-sdl2_ttf 2.20.2-1, wiiu-sdl2_image 2.6.3-1, wiiu-curl 8.7.1-4, wiiu-mbedtls 2.28.8-1, ppc-freetype 2.14.1-1, ppc-harfbuzz 12.3.2-1, ppc-jansson 2.14-1, ppc-tinyxml2 10.0.0-1, ppc-giflib 5.1.4-2, ppc-libzip 1.10.1-1, ppc-libjpeg-turbo 3.1.4.1-1, pkg-config 0.29.2-3. Host CMake 4.5.1 (pip).
- CI uses `devkitpro/devkitppc:latest` (unpinned): record the image digest from each release build.

## Strategy

- `master` is TeaWii's main line. Phase 0 added only docs, README, icon and CI cleanup; the source code on `master` stays identical to the baseline until Phase 1. Work happens on topic branches and merges to `master`.
- `README.md` is TeaWii's own: on upstream merges keep ours.
- Integration: `git fetch upstream`, branch `upstream-sync/<date>`, merge `upstream/master`, resolve conflicts **without restoring removed features**, build, run desktop tests and the hardware smoke test, then merge. Record each sync below.
- Watch upstream for: `src/player/*`, `src/platform/wiiu/*`, `src/core/http*`, `src/services/hls*`, `src/gfx/*`, `tools/build-deps.sh`, `tools/patches/*`, `content/cacert.pem`, security fixes.
- Ignore upstream changes to removed features, the feature board, website and release automation.
- Because removals delete whole files, merges will show modify/delete conflicts for removed files: resolve by keeping the deletion.
- Fixes useful to TeaTube are carried over by cherry-pick.

## Sync log

| Date | Upstream commit | Branch | Result |
|---|---|---|---|
| 2026-12-08 | ad27985 | — | Baseline forked; built locally (macOS, with LIBS workaround) |
