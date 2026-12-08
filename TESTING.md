# Testing

Never record a result that was not observed. Status per item: implemented / compiled / automated tests passed / desktop verified / Wii U verified.

## Build commands

Wii U (devkitPro installed, `DEVKITPRO=/opt/devkitpro`):

    tools/build-deps.sh      # once; builds FFmpeg-wiiu, libsmb2, SDL2, libmocha into deps/install
    make -j"$(sysctl -n hw.ncpu)"   # -> coffeeflix.wuhb, coffeeflix.rpx

Docker alternative: `tools/docker-build.sh`.
Desktop preview (needs Homebrew libraries listed in desktop.mk): `make -f desktop.mk run`.
Desktop tests: `make -f desktop.mk -f tools/tests/<name>.mk <name>-tests`.

## Baseline smoke test on the Wii U (Aroma) — needs the owner

The console is only available on weekends: collect every pending hardware check into one weekend run.

Before you start: the baseline build **is CoffeeFlix** and uses `sd:/wiiu/apps/coffeeflix/`. If you have CoffeeFlix installed, copy that folder to your computer first and restore it afterwards. Do **not** accept an update prompt during the test (the built-in updater targets upstream releases).

1. Copy `coffeeflix.wuhb` to `sd:/wiiu/apps/coffeeflix/`. Boot with Aroma; launch from the Wii U Menu. Note: launches? splash correct? time to Home screen.
2. Jellyfin (if you have a server) or a local file: put a known H.264/AAC 720p MP4 (e.g. Big Buck Bunny 720p, CC-BY) on `sd:/wiiu/apps/coffeeflix/` and play it from *My Media*. Note: picture, sound, A/V sync, codec line in the player info (should say `HW`).
3. Pause, resume, seek forward/back 3×, stop, play again 3×.
4. If you have a Jellyfin server: open a series, play an episode, let it end, confirm next-episode countdown; also play a movie with subtitles.
5. GamePad: switch to Remote/off-TV view while playing.
6. Press HOME during playback, return; then close from HOME. Note any freeze.
7. Turn Wi-Fi off at the router for 30 s during remote playback; note behaviour and recovery.
8. Report: console region, Aroma version, what you did, what happened, and `sd:/wiiu/apps/coffeeflix/coffeeflix.log` (+ `coffeeflix-crash.log` if present).

## Results

| Date | Revision | Environment | Test | Result |
|---|---|---|---|---|
| — | ad27985 | — | Baseline build | Not attempted (toolchain missing) |
| — | ad27985 | — | Wii U smoke test | Pending owner |
