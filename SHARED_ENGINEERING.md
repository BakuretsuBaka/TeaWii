# Shared engineering and upstream maintenance

## Priorities

1. Stability and reliability.
2. Performance on real Wii U hardware.
3. Correct functionality.
4. Maintainability and upstream compatibility.
5. Extensibility where useful.
6. Visual polish.
7. Additional features.

## Technical approach

Reuse proven CoffeeFlix playback, hardware decoding, audio, subtitles, networking, graphics and controller infrastructure where applicable. Audit the actual implementation before choosing libraries or frameworks. Keep platform, network, provider, playback, persistence and UI concerns separated without speculative abstractions. Avoid unnecessary rewrites, dependencies and duplicated logic. Remove features incrementally; preserve shared dependencies and useful UI primitives.

Both apps must operate without a mandatory companion computer or privately hosted server. Ordinary remote metadata and media services are expected. Use authorised integrations and respect applicable service and software licensing. Do not hardcode secrets, expose credentials in logs, or disable TLS verification to mask errors.

Use asynchronous cancellable networking, bounded buffers and caches, limited concurrency, explicit timeouts and reliable cleanup. Do not block the UI thread. Profile memory, CPU, texture usage, playback frame drops and startup latency on hardware before choosing numerical budgets. Keep heavy background work away from playback. Use safe persistent writes and recover from corrupt settings.

## Git and upstream

- Preserve original history and notices; configure Roastedd/CoffeeFlix as `upstream`.
- Record upstream commit and build dependencies for each baseline and release.
- Keep project-specific changes isolated; prefer small coherent commits.
- Periodically review upstream for relevant playback, graphics, networking, decoder, build and security fixes.
- Integrate on a dedicated branch; review conflicts and avoid restoring removed features.
- Run build/tests and hardware smoke tests before merging to main. Record decisions in UPSTREAM.md.
- Transfer relevant fixes between sister forks; avoid a third shared framework until justified.
- Verify CoffeeFlix's current licence and dependency licences before distributing. Prior discussion identified PolyForm Noncommercial 1.0.0; confirm the actual revision, notices and redistribution terms. Do not assume it is OSI-approved open source or freely relicensable.

## Acceptance and testing

Compilation is necessary, not sufficient. Record distinct statuses: implemented, compiled, automated tests passed, desktop verified (if available), Wii U verified. Never invent test results. Log exact revision, hardware/environment and reproducible steps. If hardware is unavailable, give the user a short test procedure and leave the gate pending.

Hardware acceptance checklist:
- [ ] Clean installation and launch from SD card; correct independent application identity.
- [ ] Continuous playback for at least two hours.
- [ ] Repeated play/stop and video or episode switching.
- [ ] Pause, resume and seeking; audio/video sync and subtitles where supported.
- [ ] Network disconnect, reconnect, timeout and unavailable provider handling.
- [ ] No UI freeze when a provider stalls; cancellation works.
- [ ] Monitor memory usage over extended sessions; no sustained leak or unbounded queue growth.
- [ ] TV, GamePad and supported controllers; off-TV playback where supported.
- [ ] Recovery from corrupt/incomplete local settings and interrupted writes.
- [ ] Upstream integration regression tests.

## Documentation and session discipline

Maintain ROADMAP.md, ARCHITECTURE.md, PROGRESS.md, KNOWN_ISSUES.md, UPSTREAM.md and TESTING.md. Start each session by checking repository state, roadmap, progress and known issues. Work on the next justified milestone; avoid broad unrelated changes. End each session with changes, exact test outcomes, unresolved problems, hardware checks and next steps. Update architecture documentation when decisions change. Do not treat placeholders or partially working functionality as complete.
