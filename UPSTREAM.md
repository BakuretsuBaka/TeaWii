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
- devkitPro package versions: to be recorded at the first successful build (`dkp-pacman -Q`).

## Strategy

- `master` of the fork stays identical to the baseline until Phase 1 lands; TeaWii work happens on topic branches and merges to `master`.
- Integration: `git fetch upstream`, branch `upstream-sync/<date>`, merge `upstream/master`, resolve conflicts **without restoring removed features**, build, run desktop tests and the hardware smoke test, then merge. Record each sync below.
- Watch upstream for: `src/player/*`, `src/platform/wiiu/*`, `src/core/http*`, `src/services/hls*`, `src/gfx/*`, `tools/build-deps.sh`, `tools/patches/*`, `content/cacert.pem`, security fixes.
- Ignore upstream changes to removed features, the feature board, website and release automation.
- Because removals delete whole files, merges will show modify/delete conflicts for removed files: resolve by keeping the deletion.
- Fixes useful to TeaTube are carried over by cherry-pick.

## Sync log

| Date | Upstream commit | Branch | Result |
|---|---|---|---|
| 2026-12-08 | ad27985 | — | Baseline forked; not yet built |
