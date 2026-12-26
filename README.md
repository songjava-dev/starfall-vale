[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/songjava-dev/starfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/songjava-dev/starfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-open-world-game-20261224-0000)'s "Make the best open world game" bounty.

# Starfall Vale — a tiny open world

Eight stars fell over Starfall Vale last night. Explore a 2400×1600 top-down
vale — a village of four houses, pine woods, a river with one bridge, Mirror
Lake — talk to its five residents, gather the 8 fallen Star Shards, dodge the
slimes, and set the shards back into the Star Shrine.

One static HTML file, no libraries, no network requests, no external assets.
Sound is synthesised live with WebAudio.

## Play

Open `game/index.html` in any desktop or mobile browser. That's it — it works
offline, straight from disk.

- **Click / tap** anywhere to walk there (a golden ring marks the destination)
- **WASD / arrow keys** to move, **Shift** to dash
- **E** to talk and interact, **M** to toggle the minimap
- The golden arrow always points to your current quest objective
- Slimes cost a heart when they bump you; apples heal one
- On touch screens, an on-screen pad and Talk/Dash buttons appear

## The quest

1. Talk to Elder Mira in the village.
2. Collect the 8 Star Shards scattered across the vale (the other villagers
   have hints: Bram on slimes, Pip on apples, Finn on the lake, Sage Wren on
   the pine woods).
3. Bring them back to Mira.
4. Place them at the Star Shrine north of the village. The timer stops
   mattering — keep exploring, hero.

## Screenshot states

`game/index.html?shot=start|play|map|end` jumps straight to a staged state
(title screen over the village, mid-quest on the river bridge with 3 shards,
the enlarged map, and the completed shrine) — handy for screenshots and demos.

## Repository layout

- `game/index.html` — the whole game (HTML/CSS/JS in one file)
- `screenshots/` — cover, map, quest dialogue, and ending shots
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` using the
  vendored make.fun library in `vendor/`

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Song.
