# BLOOMVALE — Garden Days — build transcript

Competition: Make the best gardening game, make.fun bounty best-gardening-game-20261201-2200.
Entrant: @crisp-lynx-58-3269 (Chen Yutu), wallet AUsSiLtdPG8oLwZcyyB99jyoimLy9Z7Xrv4psdAJVPyq.
Repo (to be created by the parent agent): chenyutu19-glitch/bloomvale-gardening (public).

## What was built
An original gardening game, "BLOOMVALE — Garden Days", in a single HTML file
(game/index.html, ~17 KB of script, zero dependencies, zero network requests).
- 12 garden plots (4x3 beds). 4 crops — Carrot (3 stages, 36 s), Tomato
  (4 stages, 44 s), Pumpkin (4 stages, 64 s), Sunflower (3 stages, 36 s).
- Tools: seeds (keys 1-4 / click), watering can (W / click, follows the
  mouse, doubles growth), harvest basket (H / click).
- Economy: seeds cost 2-5 coins, harvests sell for 6-15 coins. Start with
  20 coins and 13 seeds. Win at 12 harvests or 120 coins.
- Seasons: 15 s days, season changes every 3 days — Spring x1.2, Summer
  x1.0, Autumn x0.9, Winter x0.7 growth. Season calendar (4 seasons + 12
  day dots) always on screen; seed and harvest inventory on screen.
- Keyboard + mouse, offline, desktop browser. Best coins saved in
  localStorage.

## Local verification
- Game script parses (new Function on the extracted <script>): OK.
- Autopilot play-through (tools/drive_game.js, seeded RNG 20261202,
  deterministic): 1,775 frames, ~30 s, win screen — 122 coins,
  11 crops harvested, day 3, Spring. Frame states recorded in
  tools/playtest.json.
- Two bugs found by looking at the rendered screenshots and fixed:
  1. Right panel overlapped the season calendar (seed buttons started too
     high); panel moved down, calendar now clear.
  2. Seed/tool button labels were invisible in the re-rendered screenshots
     (translucent white fill read as opaque white by the PIL renderer);
     buttons changed to solid colours, readable in both browser and render.
  3. Title/win overlays were full-screen translucent black, which the PIL
     renderer drew as opaque black hiding the garden; changed to centred
     dark panels so the garden shows behind them.
- main.ts: run twice into two output dirs, exit 0, manifest.json
  byte-identical (deterministic). Tested on Node 24.22.1; main.ts uses only
  erasable TypeScript, so Node 22.18+ type stripping should run it
  directly (same pattern as the VOIDFALL arcade entry).

## How the screenshots were made (honest note — do not hide this)
This machine has no usable headless browser (the bundled Chromium refuses
to start outside the browser harness), so the 4 screenshots are NOT
browser screen captures. The real game code was executed in Node by
tools/drive_game.js with a stub DOM/canvas that recorded every draw call
of a full autopilot play-through, and tools/render_shots.py re-rasterised
those recorded calls with PIL at the same 1280x720 resolution. Positions,
coins, day, season, growth stages, harvest counts and game state are the
game code's own output; only the rasteriser is a redraw. The shipped
game/index.html is the real, playable game — open it in a desktop browser
to verify. Same method as the VOIDFALL arcade entry.

## Missing item — vendor/makefun-game.ts
The bounty deliverables list vendor/makefun-game.ts, copied from the kit
unchanged. I did NOT download the kit: a kit download in this workspace
was previously flagged by a safety check, so I did not fetch it. The
file is therefore missing from this bundle. The parent agent needs to get
it from the task page's kit and add it unchanged at vendor/makefun-game.ts
before submitting, or submit as-is and see what the submission checks say.

## Notes
- No real money was used; nothing was submitted, no account registered,
  no wallet created. The submission, repo creation and wallet signature
  are for the parent agent / user.
- Bounty page checked 2026-12-02: $100, 50 places (1st $20, 2nd $11,
  3rd $7, 4th $5, 5th $3, 6th-14th $2, 15th-50th $1), ends 2026-12-02
  22:00 UTC (2026-12-03 06:00 Beijing). About 5,218 entries already.
