<div align="center">

<img src=".github/assets/teawii-icon.png" alt="TeaWii icon (provisional)" width="140">

# TeaWii

**A movie, series and anime app for the Wii U.**

*Early development. Nothing to download yet.*

</div>

## What it will be

TeaWii is a native Wii U app (Aroma) for watching films, TV series and anime on the TV or the GamePad. It's built on the playback engine of [CoffeeFlix](https://github.com/Roastedd/CoffeeFlix), and focuses on one thing: finding something to watch and playing it smoothly.

Planned:

- **Browse and search** movies, series and anime, with posters, descriptions, ratings, seasons and episodes.
- **Built-in streaming sources** that play directly on the console, with no extra server or computer needed. Only sources that are legitimately accessible will be supported.
- **Smooth playback** with the Wii U's hardware video decoder, audio track and subtitle choice, and quality selection (720p first).
- **Continue watching**, watch history, a watchlist and *mark as watched*, all stored on your SD card. No accounts needed and no syncing.
- **Next episode** starts automatically.
- **TV and GamePad**, including GamePad-as-remote and off-TV play.

Not planned: torrents, IPTV/live TV, YouTube/Twitch-style platforms (that's the sister app, TeaTube), music, radio, podcasts, books or games.

Stability and performance on real hardware come before adding features.

## Status

| Phase | What | State |
|---|---|---|
| 0 | Baseline audit and build of unmodified CoffeeFlix | Builds locally and on GitHub Actions; Wii U test pending |
| 1 | Own identity, remove unrelated CoffeeFlix features | Not started |
| 2–5 | Media architecture, catalogue, streaming sources, everyday features | Not started |
| 6–7 | Own interface, stability, release | Not started |

Details: [ROADMAP.md](ROADMAP.md) · [PROGRESS.md](PROGRESS.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [KNOWN_ISSUES.md](KNOWN_ISSUES.md) · [TESTING.md](TESTING.md)

> [!WARNING]
> The code here is currently still **unmodified CoffeeFlix**. A build installs into CoffeeFlix's SD folder (`wiiu/apps/coffeeflix`) and its updater offers CoffeeFlix releases. Don't install it next to a CoffeeFlix you care about until Phase 1 is done.

## Building

See [TESTING.md](TESTING.md) for the exact commands (devkitPro on macOS or Linux). GitHub Actions builds every push.

## License and credits

TeaWii is a fork of **CoffeeFlix** by Roastedd and is distributed under the same terms: the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Noncommercial use only.

Required Notice: Copyright (c) 2025-2026 Roastedd (https://github.com/Roastedd)

Third-party libraries and their licences are listed in [content/licenses/NOTICES.txt](content/licenses/NOTICES.txt). TeaWii is not affiliated with or endorsed by Nintendo, the CoffeeFlix project, or any service it connects to.
