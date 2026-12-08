# Claude Code instructions — Cinema

This is an independent native Wii U cinema streaming application derived from CoffeeFlix and loosely inspired by VyseTV (https://gitlab.com/ayman707-ux/vysetv). It is not a port or a feature-parity project. Develop this application first.

## Scope

- Movies, television shows and anime with browsable metadata, search and episode navigation.
- Built-in modular direct-stream providers; no mandatory companion service.
- Reuse CoffeeFlix playback infrastructure, including hardware acceleration, audio and subtitles.
- Local history, playback progress, watchlist and settings; no external synchronisation or mandatory accounts.
- Original interface and branding; remove unrelated CoffeeFlix features.
- No torrents, IPTV, live television, community video platforms, music streaming, radio, podcasts, ebooks, games or social features. Stremio compatibility is optional after a stable release.
- Use authorised media access and respect licensing.

## Rules

Read ROADMAP.md and SHARED_ENGINEERING.md before working. Stability and real-hardware performance outrank feature count. Inspect upstream architecture before major changes. Prefer adapting proven code; no speculative rewrites, dependencies or abstraction layers. Implement incremental, compilable milestones. Isolate providers from player and UI. Bound memory, queues, threads and networking; handle cancellation and failures. Avoid dead code, placeholders, silent errors, duplicate logic, hardcoded secrets and superficial fixes. Keep Git history and upstream compatibility; selectively incorporate relevant improvements. Distinguish compiled, automated-tested, desktop-tested and Wii U-tested code. Never claim unverified hardware behaviour works.

Maintain ARCHITECTURE.md, PROGRESS.md, KNOWN_ISSUES.md, UPSTREAM.md and TESTING.md. At session start inspect repository state and next milestone; at session end document changes, tests, limitations and next steps. Do not skip acceptance gates.
