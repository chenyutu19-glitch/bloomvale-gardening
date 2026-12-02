# BLOOMVALE — Garden Days · make.fun bounty "Make the best gardening game"

[![make.fun](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/chenyutu19-glitch/bloomvale-gardening/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/chenyutu19-glitch/bloomvale-gardening/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200)

An original gardening game, built from scratch in a single HTML file —
no libraries, no assets, no network. Open `game/index.html` in a desktop
browser and play offline.

## How to play

- **Plant:** pick a seed (keys 1–4 or click a seed card), then click an
  empty plot. Buy more seeds with the green `+` button (costs coins).
- **Water:** press W (or click the watering can) — the can follows your
  mouse — then click a planted plot. Watered crops grow twice as fast.
- **Harvest:** press H (or click the basket), then click a ripe crop
  (marked READY!). Harvesting sells the crop for coins.
- **Next day:** Space. **Restart:** R. **Start:** click or Enter.

Goal: harvest 12 crops or reach 120 coins.

## Crops

| Crop | Seed cost | Sell | Growth stages | Grow time |
| --- | --- | --- | --- | --- |
| Carrot | 2 | 6 | 3 | 36 s |
| Tomato | 3 | 9 | 4 | 44 s |
| Pumpkin | 5 | 15 | 4 | 64 s |
| Sunflower | 4 | 12 | 3 | 36 s |

Watering doubles growth speed. Seasons change every 3 days (15 s per day):
Spring ×1.2, Summer ×1.0, Autumn ×0.9, Winter ×0.7 growth. The season
calendar (all four seasons + 12 day dots) is always on screen, top right.

## Files

| Path | What it is |
| --- | --- |
| `game/index.html` | The whole game: HTML + CSS + JS in one file (~17 KB of script). |
| `main.ts` | Grader entrypoint: validates the game + screenshots, copies them to `$MAKEFUN_OUTPUT_DIR`, writes a deterministic `manifest.json` (sha256 of every file). Run it with `node main.ts`. |
| `screenshots/shot-1-title.png` | Title screen. |
| `screenshots/shot-2-planting.png` | Day 1, Spring: 12 sprouts at mixed stages, watering can in hand. |
| `screenshots/shot-3-harvest.png` | Day 2: a ripe carrot marked READY!, harvest basket in hand. |
| `screenshots/shot-4-win.png` | Bountiful Harvest! Day 3, 11 crops, 122 coins. |
| `tools/drive_game.js` | Local play-test driver: runs the real game code in Node with a stub DOM/canvas, autopilot plays it, records every draw call. |
| `tools/render_shots.py` | Re-renders the recorded draw calls into the PNGs in `screenshots/`. |
| `TRANSCRIPT.md` | Build log + an honest note on how the screenshots were made. |

## How the screenshots were made (honest note)

This machine has no usable headless browser (the bundled Chromium refuses
to start outside the browser harness), so the screenshots are **not**
browser screen captures. The real game code was executed in Node by
`tools/drive_game.js` with a stub DOM/canvas that recorded every draw call
of a full autopilot play-through (title → planting → harvesting → win,
~30 seconds, 11 crops harvested, 122 coins), and `tools/render_shots.py`
re-rasterised those recorded calls with PIL at the same 1280×720
resolution. Positions, coins, day, season, growth stages and game state
are the game code's own output; only the rasteriser is a redraw. See
`TRANSCRIPT.md` for the full note. The shipped `game/index.html` is the
real, playable game — open it in any desktop browser to verify.

## Local test results

- Game script parses: OK.
- Autopilot play-through (seeded, deterministic): 1,775 frames, ~30 s,
  win screen with **122 coins, 11 crops harvested, day 3**.
- `node main.ts` run twice into two output dirs: identical `manifest.json`
  (byte-identical), exit 0. Tested on Node 24.22.1; main.ts uses only
  erasable TypeScript, so Node 22.18+ type stripping should run it directly.

## Referral

Built for the make.fun bounty — referral code `qb0n4k8b`.
