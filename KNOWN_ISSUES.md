# Known issues and risks (Phase 0)

Status legend: OPEN / PENDING-HW (needs a console) / DECIDE (needs the owner's decision).

1. **OPEN — Updater targets CoffeeFlix.** `src/app/updater.cpp:42-44` fetches `Roastedd/CoffeeFlix` releases and can install them over the running app. An unmodified baseline build behaves exactly like CoffeeFlix. Must be removed or repointed in Phase 1 before TeaWii has its own identity.
2. **OPEN — Shared SD path and identity.** Data dir is hardcoded to `/vol/external01/wiiu/apps/coffeeflix` (`platform_wiiu.cpp:785-789`), WUHB is `coffeeflix.wuhb` with `APP_NAME/APP_SHORTNAME CoffeeFlix`, author `Roastedd`. Installing the baseline overwrites/uses a real CoffeeFlix install's settings. Phase 1 must change name, author, target, data dir and `build_variant.hpp` together.
3. **PENDING-HW — Aroma title ID derivation.** [A] Aroma derives a WUHB's menu title ID from its metadata; confirm on console that a renamed TeaWii shows as a separate icon next to CoffeeFlix.
4. **OPEN — SMB coupling.** `services/smb.hpp` is included by `player/player.cpp`, `player/smb_io.cpp`, `gfx/images.cpp` and `app/bug_report.cpp`; SMB cannot be deleted by removing the My Media screens alone.
5. **OPEN — Live TV code in the player.** `player::Lineup` and its UI in `player_screens.cpp` are outside TeaWii's scope; remove after confirming no other user.
6. **OPEN — Detached threads.** heartbeat, blackbox, crash watchdog, lan_form, dev_log, crash_report spawn detached or long-lived threads; review each when the feature owning it is removed.
7. **DECIDE — Profiles / kids / screen time.** Per-profile history and watchlists could be useful for a family console; kids mode is YouTube-centric. Decide before Phase 1 removal.
8. **DECIDE — Local SD video playback.** "My Media" SD playback is out of the stated scope but is the simplest way to run a known H.264/AAC file during development.
9. **OPEN — Licensing.** PolyForm NC: noncommercial only, keep `LICENSE.md` + Required Notice; LGPL static linking requires TeaWii's own NOTICES to point at TeaWii's published source and build scripts.
10. **RESOLVED 2026-12-08 — Toolchain installed locally.** devkitPro (pacman) + CMake 4.5.1 via pip; no Homebrew/Docker.
11. **RESOLVED 2026-12-08 — Upstream CI workflows in the fork.** Deleted on `phase0/baseline-audit`; on `master` the remaining upstream workflows are disabled in GitHub (manually or `disabled_fork`). Only Build is active. Delete them from `master` when this branch merges.
12. **OPEN — macOS-only link failure (SDL2_ttf → HarfBuzz).** devkitPro's `wiiu-sdl2_ttf 2.20.2-1` `SDL2_ttf.pc` has two `Requires.private` lines (`harfbuzz freetype2`, then `freetype2`). macOS devkitPro `pkg-config 0.29.2` keeps the last, so `-lharfbuzz` is dropped and the link fails on `hb_ft_*`. Upstream's Linux CI links fine. Workaround: the `LIBS` override in TESTING.md. Proper fix candidate for Phase 1: list `-lharfbuzz -lfreetype` after the pkg-config output in the Makefile (harmless on Linux); also worth reporting to devkitPro.
