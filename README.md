# Button & Broom — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jingchenkai795-lgtm/button-and-broom-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jingchenkai795-lgtm/button-and-broom-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original top-down curling game in one self-contained HTML file. No network,
no assets: the pebbled ice, granite stones, brooms, crowd and sound are all
procedural.

You skip the reds against an AI blue skip over a full match (2, 4 or 6 ends,
three AI strengths). Eight stones a side each end, hammer with the last rock,
guards, draws, takeouts, hog-line rule, blank ends and an extra end if tied.

## How to play

- **Aim** — mouse (or ← →); the dotted line previews the stone's curl.
- **Power** — ↑ ↓ or mouse wheel, from soft draw to takeout weight.
- **Turn** — Q / E for in-turn or out-turn.
- **Throw** — Enter or the THROW button.
- **Sweep** — hold SPACE (or hold the mouse) while the stone slides: sweeping
  carries it farther and holds its line against the curl. Watch the brush
  trail it leaves on the ice.
- **H** help · **M** sound · **R** restart.

Scoring: after 16 stones only the team closest to the button scores, one
point per stone nearer than the best opponent stone. The team that did not
score takes the hammer; a blank end keeps it.

## Run it

Open `game/index.html` in a desktop browser — it plays offline from its own
files. The hand-in program is `main.ts` (Node 22.18+):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
with the vendored `vendor/makefun-game.ts`.

## Screenshots

1. `01-sweeping.jpg` — a red draw mid-slide, sweepers on it, brush trail behind.
2. `02-aiming.jpg` — reading the ice: aim preview around a centre guard.
3. `03-end-scored.jpg` — end complete, reds count two.
4. `04-title.jpg` — title screen over the sheet.

MIT licensed — see `LICENSE`.
