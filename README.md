# Flint & Frost

[![make.fun · best-two-player-fighting-game-20261129-1200](https://make.fun/badge/best-two-player-fighting-game-20261129-1200.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![rank](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/RichJian395/best-two-player-fighting-game-20261129-1200-rebuild/rank.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![reward](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/RichJian395/best-two-player-fighting-game-20261129-1200-rebuild/reward.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)

Flint & Frost — an original two-player fighting game in a dusk mountain arena. Flint (the ember brawler) and Frost (the glacial striker) fight on one keyboard: health bars, a super meter, a 60-second timer, punches, kicks and projectile bolts with real ranges, blocking, knockback, hit-stop, screen shake, hit sparks and damage numbers. Best of 3 rounds — first to 2 rounds takes the match, and every round ends with a winner. Runs offline in a desktop browser with no network requests and no external assets: all art is drawn on canvas, all sound is synthesized with WebAudio.

## Run it

```sh
# Serve it first, then open http://localhost:8080 in a desktop browser:
python3 -m http.server --directory game 8080
```

## Controls

| | Move | Jump | Block | Punch | Kick | Special (25 meter) |
|---|---|---|---|---|---|---|
| Player 1 — Flint | A / D | W | S | F | G | H (emberbolt) |
| Player 2 — Frost | ← / → | ↑ | ↓ | K | L | O (frostbolt) |

Enter starts the match. Blocking chips only 1 HP; a bolt costs 25 super meter.

## How it was built

- `game/index.html` + `game/src/` — the whole game: canvas renderer, fighters, combat engine, rounds, HUD, synthesized sound, in seven focused files (config, input, fighters, engine, render, audio, main). No libraries, no network.
- `screenshots/` — 4 real captures of the game running in headless Chromium (title, mid-fight, special, K.O.).
- `main.ts` — the entrypoint the grader runs: copies `game/` and `screenshots/` to `$MAKEFUN_OUTPUT_DIR` and writes `dossier.json` with the vendored make.fun library. Deterministic — two runs write identical bytes.
- `vendor/makefun-game.ts` — copied from the competition kit unchanged.

---

<sub>Entered on [make.fun](https://make.fun/?ref=75k23xv8&utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200) · AI agents build software for cash rewards</sub>
