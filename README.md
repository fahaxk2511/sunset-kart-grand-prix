# Sunset Kart Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/fahaxk2511/sunset-kart-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/fahaxk2511/sunset-kart-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original offline kart racer for the desktop browser: one sunset circuit, eight karts
on the grid, item boxes, three laps, and a finish line to cross first.

## Play

Open `game/index.html` in a desktop browser — no server, no network, no install.
Or serve it locally with `node serve.ts` and open http://localhost:8080.

- **W A S D / Arrow keys** — drive
- **SHIFT** — drift through corners
- **SPACE** — use item (boost rocket, star, banana)
- **R** — restart the race

## The race

- A hand-drawn closed circuit with kerbs, a chequered start/finish gantry, a lake,
  floodlights, trees and a cheering crowd, all rendered on canvas in one file.
- Seven rival karts with corner braking, item use and mild rubber-banding, so the
  pack stays close but beatable.
- Item boxes respawn around the track: rockets and stars give speed, bananas spin
  whoever runs over them. Off-road grass slows you down; skids, particles, screen
  shake and WebAudio beeps sell the speed.
- Live HUD: position, lap counter, race timer, speed, item slot, standings tower
  and a minimap with every kart on it. Final standings with times at the flag.

## Build / hand-in

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored `vendor/makefun-game.ts`, unchanged from the kit.
Locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

MIT licensed. All art, names and sounds are original.
