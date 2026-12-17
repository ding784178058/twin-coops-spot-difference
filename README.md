# Twin Coops — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A cozy three-level spot-the-difference game that plays offline in a desktop browser from its own static files. No build step, no network requests, no libraries.

- **Level 1 — Twin Coops:** an ornamental chicken coop with two prize chickens.
- **Level 2 — Night Market:** a lantern-lit market street with a very smug cat.
- **Level 3 — Cozy Room:** a warm little room full of small things.

Each level hides seven sneaky changes between the two pictures (21 in total).

## How to play

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
node serve.ts
# then open http://localhost:8080
```

Pick a level, compare the two pictures side by side, and click every spot that changed — on either picture. Found differences get circled on both pictures and the counter shows how many remain. Stuck? The hint button pulses one unfound spot. Race the timer, clear all seven to finish a level, and restart any level to play again. Keys `1`–`3` switch levels.

## Handing it in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json` with the vendored make.fun library in `vendor/makefun-game.ts` (copied from the bounty kit unchanged). Locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
