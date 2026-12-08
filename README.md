# Muse Charm Games

A suite of games for the **Muse Charm** (480×480), built with Muse: a tilt-controlled marble **Games launcher** plus six games. Every game is its own app, and they all link to each other — tap a marble in the launcher to open a game, tap the game's quit button to come back.

## Quick Start

1. **Send your Muse the link to this repo**
2. **Tell your Muse: "Install the Muse Charm games suite — follow AGENTS.md: games first, launcher last, then fix the quit links."**

## The games

- **Games Launcher** (`apps/`) — the home for the suite. The app icons are 108px marbles that roll around the screen as you tilt the Charm, with a weak 8ms haptic tap when marbles bump into each other or into the border.
- **Fidget** (`fidget/`) — a fidget spinner with sound and a volume slider.
- **Dice Roller** (`dice-roller/`) — shake the Charm or tap to roll 3D dice.
- **Woodland Tic-Tac-Toe** (`woodland-tic-tac-toe/`) — Acorn vs Leaf. Two-player, or play the computer on Sprout (easy) or Forest (unbeatable).
- **Pong** (`pong/`) — drag to move your paddle against the CPU, first to 7. There's extra empty space below the paddle, so your finger rides underneath it instead of covering it.
- **Asteroids** (`asteroids/`) — vector-style Asteroids with touch controls, splitting rocks, and wave after wave.
- **Snake** (`snake/`) — a garden snake. Swipe to steer, or use the arrow buttons.

## Repo layout

```
index.html                   ← redirects to the launcher (./apps/)
apps/                        ← Games launcher (index.html + VERSION)
fidget/                      ← Fidget (index.html + VERSION)
dice-roller/                 ← Dice Roller (index.html + VERSION)
woodland-tic-tac-toe/        ← Woodland Tic-Tac-Toe (index.html + VERSION)
pong/                        ← Pong (index.html + VERSION)
asteroids/                   ← Asteroids (index.html + VERSION)
snake/                       ← Snake (index.html + VERSION)
AGENTS.md                    ← install protocol for AI agents — read this before installing
CHANGELOG.md                 ← version history for the whole suite
```

Each app is a single self-contained `index.html`. The folder layout is deliberate: the apps link to each other with relative hrefs like `../pong/` and `../apps/`, which resolve correctly when the repo root is served (for example with GitHub Pages) — and mirror how Muse Spaces link to each other.

## Versions

Every app is versioned independently. They all start at **1.0** — see each folder's `VERSION` file and the suite-wide [`CHANGELOG.md`](CHANGELOG.md). When an app changes, bump that folder's `VERSION` file and add an entry to the `CHANGELOG.md`; the other apps' versions don't move.

## Built on

These games were designed to the measured Muse Charm spec in [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo) — safe zones, the camera teardrop, sensor patterns, and the quit-button standard all come from that guide. If you're building your own Charm apps, start there.

## License

MIT — see [`LICENSE`](LICENSE).
