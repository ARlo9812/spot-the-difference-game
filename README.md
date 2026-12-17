# spot-the-difference-game

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ARlo9812/spot-the-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ARlo9812/spot-the-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

An original spot-the-difference game — entry for the make.fun bounty
**“Make the best spot the difference game”**
(`best-spot-the-difference-game-20261216-0400`).

Two hand-drawn SVG pictures of a cottage, a tree, a fence and a cat sit side
by side — almost the same. Click every difference, on either picture, before
the clock runs out.

## How to play

- **3 levels**, 5, 6 and 7 differences, with 90 / 80 / 70 seconds on the clock.
- **Click** a difference on either board: +100 points and a red ring marks it
  on both pictures.
- **Wrong click:** −5 seconds and −25 points, and the board shakes.
- **Hint button:** names the region of one remaining difference for −50 points.
- **Clear a level** to bank a time bonus of 10 points per second left.

## Run it

Fully offline — no network requests, no external assets, no dependencies.
The scenes are generated SVG from one HTML file.

```sh
node main.ts        # builds out/ (game/ + screenshots/ + dossier.json + build-info.json)
# then open out/game/index.html (or game/index.html) in a desktop browser
```

## Files

- `main.ts` — Node 22 entrypoint; writes `out/` (incl. `dossier.json` via `buildDossier`)
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `game/index.html` — the whole game: scenes, levels, timer, scoring
- `screenshots/` — real renders captured from the running game
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
