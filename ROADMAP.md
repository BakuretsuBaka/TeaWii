# Cinema — development roadmap

## Phase 0 — Baseline audit (v0.0.1)

Clone/fork CoffeeFlix, record revision, build unchanged and establish hardware smoke tests. Map player, networking, hardware decoder, UI, service integrations, Jellyfin catalogue/episodes, storage, threads, caches, dependencies, licensing and desktop testing. Classify retain/adapt/remove candidates and document dependency relationships. Check how remote MP4/HLS URLs reach playback. Do not refactor prematurely.

Gate: reproducible build, architecture report and baseline tested on user's Wii U (or explicitly pending hardware verification).

## Phase 0 findings that refine this roadmap (2026-12-08, source audit only)

- Verified: `player::Source` with its `resolve` callback (runs on the opener thread, cancellable) already separates services from the player. Phase 2 should build on it rather than invent a new player interface.
- Verified: remote MP4 goes through `player/http_io` (ranged libcurl); HLS masters through `services/hls`; H.264 8-bit ≤1080p uses the hardware decoder, everything else falls back to software. 720p60 is the comfortable ceiling; 1080p60 is not sustained.
- Phase 1 order changes: **first** give TeaWii its own identity (name, author, WUHB target, data dir, build variant) and remove/disable the updater, which today installs upstream CoffeeFlix releases. Only then remove features, one per commit, with a build after each.
- SMB must be decoupled from player/images/bug report before My Media removal (KNOWN_ISSUES #4).
- Keep a local SD video playback path (or a developer URL entry) through Phase 1 so "plays remote/known-good video before and after removals" stays testable; decide later whether it ships.
- Assumption to verify on hardware: a renamed WUHB gets its own Wii U Menu icon/title ID.

## Phase 1 — Minimal cinema fork (v0.0.2)

Retain video/audio/subtitle engines, networking, graphics, controller/GamePad, texture cache, reusable navigation and storage. Adapt reusable Jellyfin catalogue and episode primitives, remove service-specific logic. Remove YouTube, Twitch, radio, podcasts, music, ebooks/comics, games, disc playback and unused dependencies incrementally. Replace branding once name is chosen; preserve licence notices and upstream history. Verify direct remote video with a known authorised H.264/AAC stream before and after removals.

Gate: minimal app builds and reliably plays remote video on Wii U; no unrelated UI sections or dangling dependencies.

## Phase 2 — Cinema architecture

Separate metadata, media models, providers, playback, local persistence and UI. Providers are built-in native modules with common capabilities and structured results/errors. Keep player independent of provider identity. Support unknown stream properties and inspect before playback. Avoid a general plugin runtime initially.

Gate: adding a provider needs no player modification; failure isolated from UI and other providers.

## Phase 3 — Metadata and discovery (v0.1.0)

Investigate TMDB for movie and TV metadata and AniList as complementary anime metadata. Verify API access, attribution and credential requirements. Implement trending/popular, genre/year filtering, search, posters/backdrops, descriptions, ratings, seasons and episodes. Use pagination, asynchronous image loading and bounded caching. Normalise identities, alternate titles, language and episode numbering across metadata services; distinguish catalogue presence from playback availability.

Gate: responsive catalogue on real hardware, including failed requests and empty results. A small end-to-end playback proof should already exist from Phase 1; do not delay core playback risk until the UI is complete.

## Phase 4 — Built-in streaming providers (v0.2.0)

Review VyseTV for architectural inspiration rather than translating Dart wholesale. Select authorised providers based on actual access, codec and protocol compatibility. Prefer HTTPS H.264 8-bit/AAC MP4 or HLS; target 720p initially, investigate 1080p only after profiling. Use inherited playback path; do not transcode on console. Support manual provider and quality selection, bounded automatic fallback, cancellation, timeouts and clear errors. Detect unsupported media; do not assume containers imply codec compatibility. No P2P or mandatory private server.

Gate: independently retrieve and play supported media on actual Wii U, including failed-source recovery. Document compatibility and untested formats.

## Phase 5 — Everyday cinema experience (v0.3.0–0.4.0)

Complete movie, series and anime browsing; season/episode navigation; pause/seek; audio and subtitle selection; automatic next episode; local resume/history; watchlist and mark watched. Quality selection and fallback are high priority; subtitle styling later; skip intro/outro and speed optional. Avoid incorrect episode matching or resume state across mismatched streams. Persist locally and recover safely from corrupted state.

Gate: watch a film and multiple episodes, restart app and resume accurately; local state survives clean restart.

## Phase 6 — Independent interface (v0.5.0)

Original visual identity, distinct from CoffeeFlix and the sister app. Proposed navigation: Home, Movies, Series, Anime, Search, Watchlist, Settings. Home includes continue watching and discovery. Prioritise legible television typography, predictable controller focus, responsive search and GamePad touch/remote or off-TV modes as inherited capabilities permit. Avoid costly animations. Final name and visual style require user choice.

Gate: complete primary workflows with supported controllers, no performance regressions.

## Phase 7 — Stability and release (v0.9.0–1.0.0)

Execute SHARED_ENGINEERING.md hardware checklist; profile actual memory, startup latency, playback drops and network failures. Fix root causes, not symptoms. Verify clean installation, independent app ID, build reproducibility, required notices, release packaging and documented known issues.

Gate: release candidate verified on real hardware; unresolved blockers explicitly recorded.

## Phase 8 — Optional expansion

Consider Stremio direct-stream addon compatibility if feasible, further metadata services, themes, advanced subtitles and additional media formats. Do not expand into torrents, IPTV, live TV or account synchronisation. Require evidence that new features preserve performance and reliability.
