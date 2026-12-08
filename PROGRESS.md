# Progress

## Session 1 — 2026-12-08 — Phase 0 audit (in progress)

Done:
- Forked `Roastedd/CoffeeFlix` → `BakuretsuBaka/TeaWii` with full history; `upstream` remote set; baseline `ad27985`.
- Added CLAUDE.md, ROADMAP.md, SHARED_ENGINEERING.md (from the planning pack).
- Source audit written to ARCHITECTURE.md; risks in KNOWN_ISSUES.md; upstream policy in UPSTREAM.md; build/smoke test in TESTING.md.
- No source code changed.

Status of the Phase 0 gate:
- Reproducible build: **compiled locally** (macOS, needs a LIBS workaround, KNOWN_ISSUES #12); **compiled on GitHub Actions** (run 48072610406, plain `make`).
- Architecture report: **done** (source reading only).
- Baseline on Wii U: **pending owner** (procedure in TESTING.md). The owner has no console on hand during the week; hardware tests are batched for weekends. Work proceeds on compile/desktop-verifiable steps meanwhile, and every hardware gate stays explicitly pending until then.

Next:
1. ~~Install devkitPro and build~~ done 2026-12-08.
2. Owner runs the baseline smoke test.
3. Owner decides KNOWN_ISSUES #7 (profiles) and #8 (local SD playback).
4. Phase 1 starts only after the weekend baseline test (owner's decision, 2026-12-08). Then Phase 1: identity/updater first, then removals one feature per commit.
