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
10. **OPEN — Toolchain not installed locally.** No devkitPro, Docker, Homebrew or CMake on the development Mac (2026-12-08). Baseline build not yet attempted.
11. **OPEN — Upstream CI workflows in the fork.** Board/vote/release workflows are upstream-specific; GitHub disables Actions on forks until enabled. Prune them before enabling Actions; keep `build.yml`.
