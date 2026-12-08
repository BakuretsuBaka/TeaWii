# TeaWii — architecture (Phase 0 baseline audit)

Audited revision: upstream `Roastedd/CoffeeFlix` master `ad27985972918e9f88b016b9d4fc408b42631ac1` (2026-12-08).
Method: source reading only (no build or hardware run yet, see PROGRESS.md). Each claim below is marked:
**[V]** verified in the named file, **[A]** an assumption still to be confirmed.

## 1. Repository layout and build

| Path | Purpose |
|---|---|
| `src/` | ~65.8k lines of C++20, 12 modules (sizes below) |
| `content/` | Bundled into the WUHB as `/vol/content`: fonts (Inter, Material Icons), 11 `lang/*.json`, `cacert.pem`, licences, `twitch-client-id.txt`, `supporter-server.txt` |
| `branding/` | Icon, TV/DRC splash, boot sound, HBAS badge |
| `Makefile` | Wii U build via devkitPro `wut_rules` → `coffeeflix.rpx` + `coffeeflix.wuhb` [V] |
| `desktop.mk` | macOS/Linux SDL2 preview build of the same sources minus `src/platform/wiiu` [V] |
| `tools/build-deps.sh` | Builds pinned FFmpeg-wiiu, libsmb2, SDL2 (devkitPro fork, patched) and libmocha into `deps/install` (or `deps/host` with `--host`) [V] |
| `tools/docker-build.sh` | Same build inside `devkitpro/devkitppc` [V] |
| `tools/tests/` | 19 desktop test programs (`*.mk` included alongside `desktop.mk`) [V] |
| `tools/*.py` | Mostly upstream's feature-board / roadmap / release automation [V] |
| `.github/workflows/` | `build.yml` (CI build in `devkitpro/devkitppc:latest`) plus 10 board/vote/release workflows [V] |
| `docs/` | Upstream project website (GitHub Pages) [V] |

Module sizes (lines incl. headers): screens 20.8k · services 11.2k · player 8.8k · core 6.5k · app 5.3k · platform 4.4k · gfx 3.0k · storage 2.5k · ui 1.1k · audio 0.8k · reader 0.7k · logger 0.6k.

### Build dependencies [V: README, Makefile, build-deps.sh]

devkitPro packages: `wut`, `wiiu-sdl2*` (SDL2_ttf, SDL2_image), `wiiu-curl`, `ppc-jansson`, `ppc-tinyxml2`, `ppc-giflib`, `ppc-libzip`, `ppc-libjpeg-turbo`, freetype from portlibs.
Built from source at pinned revisions:

| Library | Revision | Why |
|---|---|---|
| FFmpeg-wiiu (GaryOderNichts) | `24997bdb3e5a…` + `tools/patches/ffmpeg` | Demux, software decode, `h264_wiiu` hardware decoder; `--disable-everything --enable-version3` with an explicit decoder list, mbedtls TLS |
| SDL2 (devkitPro fork) | `a8f1e43a4a9d…` + `tools/patches/sdl2` | GPU YUV conversion, bicubic scaling |
| libsmb2 | `557e837d3e00…` | SMB shares (My Media) |
| libmocha | `50fefdf8307a…` | Raw USB access (USB DVD drives) |

`Makefile` refuses duplicate source basenames, builds with `-Wall -Werror`, and auto-sets `NO_USB=1` because the file `no-usb-in-this-build` exists [V].

## 2. Platform, playback and decoding

- **Platform seam** `src/platform/platform.hpp` [V]: init/lifecycle (ProcUI foreground/background/exit), input polling, data dir, crash reporter, signature check, app bundle. Wii U impl `platform/wiiu/platform_wiiu.cpp`; desktop impl `platform/desktop/`.
- **Player** `src/player/player.hpp/.cpp` (4k lines) [V]: one FFmpeg-based engine for every source. Threads per session: demuxer per input, video decoder (+ colour-conversion helper), audio decoder; audio clock is master. Main thread calls `player::update()` each frame and draws `video_texture()`.
- **Hardware decode** [V `player.cpp:781-814`, `platform/wiiu/video_frames_wiiu.cpp`]: H.264 ≤1920×1088, 8-bit (High10/422/444 excluded) goes to `h264_wiiu` (Wii U `h264.rpl` via `<h264/decode.h>`); anything else is software-decoded. There is a decoding-fallback watchdog (`decoding_floor`) that steps down to safer levels per video. 1080p60 is not sustained (≈45–48 fps shown), 720p60 is the comfortable ceiling (comment in `player.hpp`).
- **Remote MP4/HLS path** [V]: a `player::Source` carries `url`, optional separate `audio_url`, headers, user agent, `chunked_http`, quality lists and an optional **`resolve` callback that runs on the player's opener thread** to turn an ID into stream URLs, with `resolve_cancel` for cancellation. Remote progressive files go through `player/http_io.cpp` (libcurl ranged 256 KB chunks, multiple connections, read-ahead, quiet-connection restarts, per-host bitrate budget). HLS master playlists are parsed by `services/hls.cpp` (`hls::pick` selects ≤ height / bandwidth, AVC-only by default); segments are read by FFmpeg.
- **This `Source` + `resolve` contract is already the provider/player seam Phase 2 asks for**: Jellyfin, YouTube and Twitch all produce a `Source` and the player never needs to know which service it was. TeaWii providers should produce `Source`s the same way. [V in `jellyfin.hpp: make_source`, A for "no player change needed for every provider type"]
- **Subtitles** `player/subtitles.cpp` [V]: external tracks `{label,url|path}`, embedded text tracks, DVD bitmap subs; language preference and on/off policy on `Source`.
- **Audio** `src/audio/` [V]: mixer, tempo (speed 0.5–2× pitch-kept), UI sounds.
- **Live TV hooks** [V]: `player::Lineup` (channels, now/next, guide) exists in player and `player_screens.cpp`. Out of scope for TeaWii (no live TV) → removal candidate once its only users are gone.

## 3. Networking, threading, memory

- **HTTP** `core/http.hpp/.cpp` [V]: blocking libcurl client meant for worker threads; per-request timeout, stall detection, `max_bytes` (32 MB default), cancel flag, `keep_going` callback, streaming `on_data`, TLS verify with bundled `content/cacert.pem`, `require_tls` for installables, redirect control, private-URL log scrubbing, global pause/background states, `cancel_running()` on exit.
- **Tasks** `core/tasks.hpp/.cpp` [V]: two worker pools (`API`, `IMAGES`) at lowered thread priority; `tasks::Scope` drops completions after the owning screen is gone; completions run on the main thread in `tasks::pump()`. This is the pattern for non-blocking UI work.
- **Images** `gfx/images.cpp` [V]: decode cache with a 96 MB budget (`g_budget`), 16 MP decode ceiling with power-of-two downscale, small atomic on-disk logo cache (≤300 KB each). `gfx/thumb_cache`, `core/thumb_pack` for thumbnails.
- **Other threads** [V]: logger writer, heartbeat, blackbox, crash watchdog, exit watchdog, dev-log sender, speedtest, LAN form/media transfer servers. Several are detached; each must be reviewed when its feature is removed.
- Exit is bounded by `app/exit_watchdog` because native I/O cannot always be interrupted [V `player.hpp` comment].

## 4. UI, input, storage, settings

- **App shell** `app/app.cpp` [V]: screen stack (`app::Screen`), left navigation rail driven by `enum Section` (`SEC_HOME … SEC_SETTINGS`) and the entry table at `app.cpp:88-100`; `screens/sections.cpp` maps a section to its root screen.
- **Immediate-mode UI** `ui/ui.cpp` + `gfx/` (SDL2 renderer, FreeType text, focus, animation) [V]. Reusable widgets in `screens/widgets.hpp`: `card` (poster/thumb with progress bar and badges), `shelf` (horizontal row), grid, `Page` scroller [V]. These are what a movie/series catalogue needs.
- **Two-screen support** `app/pad_views.cpp` [V]: TV + GamePad scenes, GamePad-as-remote, off-TV play.
- **Input** `core/input.hpp` [V]: GamePad, Pro, Classic, Wii Remote; system keyboard on GamePad, own OSK (`screens/osk.cpp`) otherwise.
- **Persistence** `core/store.cpp` [V]: one JSON file `coffeeflix.json` in the data dir; writes via a `.tmp` file and recovers from a save cut off between remove and rename (`store.cpp:168`). Profiles live inside it.
- **Data dir** [V `platform_wiiu.cpp:788`]: hardcoded `/vol/external01/wiiu/apps/coffeeflix`. Log `coffeeflix.log`, crash log, update staging also go there.
- **i18n** `core/i18n.cpp` + `content/lang/*.json` (11 languages) [V].

## 5. Existing service integrations

| Service | Files | Notes for TeaWii |
|---|---|---|
| Jellyfin | `services/jellyfin.*` (0.8k), `screens/jellyfin_screen.cpp` (1k) | Item model (`overview, year, rating, series/season ids, runtime, position, played, favorite`), seasons/episodes/next-up/resume, poster/backdrop/thumb URLs, `make_source`. Its *UI flow* (library → series → season → episode → play, continue watching, next-episode countdown via `screens/end_card`) is the best template for TeaWii's catalogue. The API client itself is Jellyfin-specific. |
| YouTube | `services/youtube*`, `yt_*`, 7 screens (~5k) | Remove. Its chapter, quality-ladder and dubbed-audio logic in the player is generic and stays. |
| Twitch | `services/twitch*` (~2.8k), 6 screens | Remove. Uses `hls.cpp`, which stays. Bundled public client ID goes with it. |
| Radio / Podcasts / Navidrome | `services/radio,podcasts,navidrome`, screens | Remove. |
| SMB / DLNA / My Media | `services/smb,dlna`, `player/smb_io`, `screens/media*,smb,dlna` | **Coupled**: `smb.hpp` is included by `player.cpp`, `player/smb_io.cpp`, `gfx/images.cpp`, `app/bug_report.cpp`. Remove only after decoupling those call sites. Local SD playback (`media_files`) may be worth keeping as a test vehicle — decision for Phase 1. |
| DVD / USB | `player/dvd.cpp`, `vob_io`, `storage/*`, `platform/*usb*`, libmocha | Remove (disc playback out of scope). USB is already compiled out by `NO_USB`. |
| Games, photos, EPUB/CBZ reader, profiles/kids/screentime, birthday/greeting/celebrate/surprise, supporter gate | various | Remove (out of scope). Profiles are a judgement call: local per-person history/watchlist may be wanted. |
| Updater | `app/updater.cpp` | **Points at `Roastedd/CoffeeFlix` releases** (`updater.cpp:42-44`), with a supporter server and signed developer builds. Must be removed or repointed before any TeaWii build is installed. |

Cross-module includes of services from non-screen code [V]: `app.cpp` (jellyfin, yt_account, twitch_account, twitch_chat), `bug_report.cpp` (smb, twitch_account), `images.cpp`/`player.cpp`/`smb_io.cpp` (smb). Screens included from app: `osk`, `screens`, `twitch_vod_fixture`, `widgets`, `youtube_common`, `surprise` (via photo_frame).

## 6. Desktop build and tests

`make -f desktop.mk run` builds an SDL2 preview on macOS/Linux (Homebrew packages listed in `desktop.mk`) [V]. 19 focused desktop tests exist under `tools/tests` (HTTP/TLS, net loss, ranged spans, probe, subtitles, H.264 packet validation, player end, decoding floor, exit, images, updater catalog, …) built with `make -f desktop.mk -f tools/tests/<name>.mk <name>-tests` [V]. Several are YouTube/updater-specific and go with their features.

## 7. Licensing and redistribution [V: LICENSE.md, content/licenses/NOTICES.txt]

- CoffeeFlix is **PolyForm Noncommercial 1.0.0**, `Required Notice: Copyright (c) 2025-2026 Roastedd`. Not OSI open source. Forking, changing and redistributing is allowed **for noncommercial purposes only**, and every copy must carry the licence terms/URL and the Required Notice line. TeaWii cannot be relicensed; TeaWii's own additions can carry an additional notice, but the combined work stays under PolyForm NC.
- FFmpeg (LGPL-3.0+, built without GPL/nonfree parts) and libsmb2 (LGPL-2.1+) are **statically linked**. Obligation: publish complete source, exact library revisions and build settings so users can relink — the fork must keep `tools/build-deps.sh`, the patches and an equivalent NOTICES entry pointing at **TeaWii's** source URL.
- Other components (SDL2, SDL_ttf/image, FreeType, HarfBuzz, libpng, libjpeg-turbo, libwebp, Mbed TLS Apache-2.0, Inter OFL, Material Icons Apache-2.0, …) need their notices kept.
- NOTICES contains a non-affiliation statement; TeaWii should keep an equivalent.
- [A] Ask the upstream author before public distribution as a courtesy; not required by PolyForm NC.

## 8. Retain / adapt / replace / remove

**Retain**: `player/*` (minus dvd/vob/smb_io), `platform/*` (minus usb), `core/http`, `core/tasks`, `core/store`, `core/i18n`, `core/input`, `core/util`, `core/json`, `core/sha256`, `services/hls`, `gfx/*` (minus photo_motion?), `ui/*`, `audio/*`, `logger/*`, crash/exit watchdogs, `screens/widgets`, `screens/osk`, `screens/player_screens` (minus lineup UI), `screens/end_card`, `screens/settings_screen` (trimmed), licences screen, `pad_views`.

**Adapt**: `app/app.cpp` section table → Home/Movies/Series/Anime/Search/Watchlist/Settings; `jellyfin_screen` browsing patterns → TeaWii catalogue screens; `jellyfin::Item` → a provider-neutral media model (Phase 2, not earlier); `store` key names; branding (`Makefile APP_*`, `TARGET`, `build_variant.hpp`, `branding/`); data dir; NOTICES.

**Replace**: updater (remove for now; repoint to TeaWii releases only with TeaWii's own signing key later).

**Remove (incrementally, Phase 1)**: YouTube, Twitch, radio, podcasts, Navidrome, DLNA, SMB (after decoupling), DVD/USB/libmocha, games, photos/photo frame, reader/EPUB, kids/screentime/lock (decision), birthday/greeting/celebrate/surprise/idle mug, supporter gate, feature-board tooling and workflows, upstream website `docs/`.

## 9. Upstream integration strategy

See UPSTREAM.md.
