# lanternfall-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/yingzheng126/lanternfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/yingzheng126/lanternfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Lanternfall Tactics** — a complete turn-based tactics campaign in the
browser. The Gloom is eating the valley's lanterns; lead five
lantern-keepers (knight, archer, ember mage, cleric, rider) across
three hand-built grid maps — a village green, a river ford with two
crossings, and Emberfall, where the Gloom King waits. Units act one
by one in speed order on a visible turn ribbon; forests give cover
and block arrows, hills extend bow and spell range, lantern forts
mend whoever holds them, and every strike shows a damage / hit /
crit / counterattack preview before you commit. Enemy AI scores
every reachable tile for lethal blows, soft targets and cover.
Kills earn XP and level-ups that carry between chapters. Built for
the make.fun
[best turn-based tactics game bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).

## Play

- Click a teal tile to move, a red tile to strike, a green tile to mend
- Hover any foe in range for the full strike preview, counter included
- Keys: arrows/WASD move the cursor, Enter confirms, Tab jumps to the
  active unit, Esc undoes a move
- Undo a move freely before you act; Wait ends a unit's activation

All art is inline SVG drawn in code and all sound is synthesised with
WebAudio; the game loads nothing from the network and plays offline
from `game/index.html`.

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Hand-in check (writes `out/dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Showcase states used for the screenshots: `game/index.html?scene=battle`
(also `preview`, `boss`, `victory`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
