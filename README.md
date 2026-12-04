[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/Biose-dot/space-game-20261204/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/Biose-dot/space-game-20261204/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Built for the [best space exploration game bounty](https://make.fun/bounty/best-space-exploration-game-20261204-1200) on make.fun — $175 prize pool, judged by AI win rate.

# EMBER REACH — Deep Survey

An original 2D space exploration game. You are the survey pilot of the ship **Kestrel**, alone in the Ember Reach star system. Chart six planets, investigate three anomalies, find the **Lost Beacon**, and bring the survey home to Haven Station.

## How to play

Open `game/index.html` in a desktop browser (or serve `game/` with any static HTTP server). No build step, no network requests — static files only.

### Controls

- **W / ↑** — thrust forward (burns fuel)
- **A / D** or **← / →** — steer left / right
- **S / ↓** — slow down
- **Space** — brake
- **Click a planet, anomaly, or fuel asteroid** — autopilot to it
- **E** (or the **SCAN / MINE** button) — scan / mine when close
- **R** — restart after winning or losing
- **M** — mute / unmute sound

On-screen buttons (Scan/Mine, Brake) make the game playable mouse-only.

### Goal

1. Survey all **6 planets** (fly close, press **E**).
2. Find the **Lost Beacon** anomaly (press **E** near it).
3. Return to **Haven Station** and press **E** to deliver the survey and win.

You lose if your **hull** reaches 0 (asteroid collisions) or your **fuel** reaches 0 far from the station.

## Planets

| Planet | Type | Survey reward |
|---|---|---|
| Pyraxis | Lava world | +40 Ore, +60 Credits |
| Glacies | Ice world | +25 Crystal, +70 Credits |
| Verdania | Forest world | +10 Ore, +30 Crystal, +80 Credits |
| Duneshard | Desert world | +50 Ore, +5 Crystal, +65 Credits |
| Zephyros | Gas giant | +35 Crystal, +90 Credits |
| Reliquia | Ancient ruins | +45 Ore, +10 Crystal, +100 Credits |

## Resources

- **Ore** — mined from planet surveys and fuel asteroids.
- **Crystal** — found on ice, forest, and gas-giant surveys.
- **Fuel** — burned by thrusting; refuel for free at Haven Station or mine it from fuel asteroids (+35 per rock).
- **Credits** — earned from every survey, anomaly, and refuel stop.
- **Hull** — damaged by asteroid collisions (−12 per hit); the game ends at 0.

## Features

- 2D canvas map (5200×3600) with a following camera, parallax starfield, and nebulae
- Six hand-drawn planets (lava, ice, forest, desert, gas giant with rings, ancient ruins), an asteroid belt, and 3 anomalies
- Autopilot, scan/mine actions, mining particles, thruster flame, and a discovery log
- HUD with Fuel, Hull, Ore, Crystal, Credits, surveyed count, and mission timer
- Minimap, objective tracker, win screen with run statistics, and game-over screen
- WebAudio synthesized sound effects (no audio files)
- Deterministic screenshot modes: `?shot=start`, `?shot=play`, `?shot=end`, plus `?seed=N` (mulberry32 RNG)

## Notes

- Static files, no network: all art is drawn on canvas, all sound is synthesized with WebAudio, no CDN, fonts, or external images.
- Original work: no copied game names, characters, art, music, or levels.
- License: MIT (see `LICENSE`).
