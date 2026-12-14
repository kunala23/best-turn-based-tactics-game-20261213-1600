# Thornbanner Tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kunala23/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kunala23/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A complete, original turn-based tactics game in the browser, built for the
make.fun bounty "Make the best turn-based tactics game"
(https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).

![Thornbanner Tactics](screenshots/2-play.jpg)

Five heroes — Bram the knight, Sella the archer, Odric the mage, Mira the
cleric and Pip the rogue — cross three chapters of grid battles: the toll
bridge, the burned mill, and Ghorza the Thorn Warlord, who enrages at half
health.

## How it plays

- **Grid tactics**: blue tiles show a hero's move range (terrain costs
  movement), red foes are in strike range, green allies can be healed.
- **Combat forecast**: hover any foe in reach to preview damage, hit chance,
  double strikes, crits and the counterattack before you commit. The log
  explains every miss ("the forest cover turned the blow").
- **Terrain matters**: forests give cover, hills extend ranged reach and
  defense, rivers block movement, forts mend 6 HP a turn.
- **Enemy plans**: foes pick the tile and target with the best expected
  damage, chase kills, avoid counters and take cover.
- **Keyboard and mouse**: click to select/move/attack/heal, or arrows +
  Enter, Tab to cycle heroes, W to wait, E to end the turn, Esc to cancel.
- **Sound**: a tiny WebAudio synth — strikes, heals, a fanfare and a looping
  march. No audio files, no network requests, one static file.

## Run it

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
node serve.ts
```

Hand-in (copies `game/` + `screenshots/` to the output dir and writes
`dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshot states used for the entry images: `game/index.html#shot=play`,
`#shot=boss`, `#shot=win` (the title screen is the default view).
