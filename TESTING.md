# Testing

Never record a result that was not observed. Status per item: implemented / compiled / automated tests passed / desktop verified / Wii U verified.

## Build commands

Reference build: GitHub Actions `build.yml` in the `devkitpro/devkitppc:latest` Linux container (same as upstream).

Local build on macOS (devkitPro pacman install). Needs `/opt/devkitpro/tools/bin` on PATH (a new terminal gets it from
`/etc/paths.d`) and CMake (`python3 -m pip install --user cmake`, then `~/Library/Python/3.9/bin` on PATH):

    export DEVKITPRO=/opt/devkitpro DEVKITPPC=/opt/devkitpro/devkitPPC WUT_ROOT=/opt/devkitpro/wut
    export PATH="/opt/devkitpro/tools/bin:$HOME/Library/Python/3.9/bin:$PATH"
    tools/build-deps.sh      # once; builds FFmpeg-wiiu, libsmb2, SDL2, libmocha into deps/install
    PK=$(/opt/devkitpro/portlibs/wiiu/bin/powerpc-eabi-pkg-config --libs --static SDL2_ttf SDL2_image libcurl jansson libzip)
    make -j8 LIBS="-lavformat -lavcodec -lswresample -lswscale -lavutil -lsmb2 -lmocha $PK -lharfbuzz -lfreetype \
      -ltinyxml2 -lgif -ljpeg -lbrotlidec -lbrotlicommon -lmbedtls -lmbedx509 -lmbedcrypto -lz -lwut -lm"

The `LIBS` override is a macOS-only workaround (KNOWN_ISSUES #12); plain `make` links on Linux/CI.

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
| 2026-12-08 | bdd62f7 (`v2.6.0-12`; source identical to upstream ad27985) | macOS 15.7.9 x86_64, devkitPPC GCC 16.2.0, wut 1.9.2 | `tools/build-deps.sh` (all four libs) | Passed |
| 2026-12-08 | bdd62f7 | same | `make` (plain) | **Failed at link**: undefined `hb_ft_font_create`, `hb_ft_font_set_load_flags` (KNOWN_ISSUES #12) |
| 2026-12-08 | bdd62f7 | same | `make` with `LIBS` override above | **Compiled**: coffeeflix.wuhb 16,038,296 B, sha256 59fc0cc8…f5bb; rpx sha256 1f796788…5331 |
| 2026-12-08 | bdd62f7 | TeaWii GitHub Actions, devkitpro/devkitppc:latest | `build.yml` (plain `make`) | **Compiled**: run 48072610406, artifact `coffeeflix-bdd62f7…` (wuhb, zip, tiramisu zip), expires 2027-03-08 |
| 2026-12-05 | ad27985 | upstream GitHub Actions, devkitpro/devkitppc:latest | upstream `build.yml` | Passed (upstream run 47538379012) |
| — | ad27985 | — | Wii U smoke test | Pending owner |
