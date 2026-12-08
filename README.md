# Muse Charm Game Launcher

A **demo of a launcher app for the Muse Charm** (480×480). App icons are marbles that roll as you tilt the Charm — tap one to open its game, and every game has a quit button back to the launcher. The launcher and each game are separate Muse Spaces, linked with simple relative links. The six games are simple examples so the launcher has something to launch — the launcher pattern is the demo, not a game library.

![The Games launcher on the Muse Charm — six game marbles lined up in their rows](images/launcher.png)

![The Games launcher and its six example games](images/banner.png)

The Games launcher (centre) and its six example games — Fidget, Dice Roller and Tic-Tac-Toe on the left; Pong, Asteroids and Snake on the right.

## Quick Start

1. **Send your Muse the link to this repo**
2. **Tell your Muse: "Install the Muse Charm game launcher demo — follow AGENTS.md: games first, launcher last, then fix the quit links."**

## Keep the launcher one tap away on your Charm

1. Tell your Muse: "Create a side chat called Games and send the game launcher card to it."
2. Pin that chat.

The launcher card stays in the pinned Games chat — open the chat, tap the card, and you're in the launcher.

## The launcher and the example games

- **Games Launcher** (`apps/`) — the demo itself: the launcher the six example games hang off. The app icons are 108px marbles that roll around the screen as you tilt the Charm, with a weak 8ms haptic tap when marbles bump into each other or into the border.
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
images/                      ← screenshots used in this README
AGENTS.md                    ← install protocol for AI agents — read this before installing
CHANGELOG.md                 ← version history for the whole suite
```

Each app is a single self-contained `index.html`. The folder layout is deliberate: the apps link to each other with relative hrefs like `../pong/` and `../apps/`, which resolve correctly when the repo root is served (for example with GitHub Pages) — and mirror how Muse Spaces link to each other.

## Versions

Every app is versioned independently. They all start at **1.0** — see each folder's `VERSION` file and the suite-wide [`CHANGELOG.md`](CHANGELOG.md). When an app changes, bump that folder's `VERSION` file and add an entry to the `CHANGELOG.md`; the other apps' versions don't move.

## Built on

These apps were designed to the measured Muse Charm spec in [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo) — safe zones, the camera teardrop, sensor patterns, and the quit-button standard all come from that guide. If you're building your own Charm apps, start there.

## License

MIT — see [`LICENSE`](LICENSE).
