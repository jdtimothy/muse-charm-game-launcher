# AGENTS.md — Installing the Muse Charm Game Launcher demo

**You are installing a finished launcher demo — a Games launcher plus six simple example games — as Muse Spaces in the user's own Muse account. Follow this file exactly. The install ORDER matters — the apps link to each other, and the links can only be written correctly once you know the slug each Space actually got.**

## First: read before you create anything

- Read this file fully before creating anything.
- Also read the design guide in the companion repo — [muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo), especially `muse-charm-app-design.md` — for the Muse Charm screen spec (480×480 stage, safe zones, camera teardrop). You won't need to redesign anything; the spec explains why these files are built the way they are.

## The key fact: slugs belong to the installing account

- Each app in this suite is a **Muse Space in the installing user's own Muse account** — not a shared page, not a file on the Charm.
- The apps link to each other with **relative hrefs built from each Space's slug**: the launcher links to `../pong/`, `../fidget/`, and so on; each game links back to `../apps/`.
- **Slugs are assigned when a Space is created in that account, and they CAN differ from this repo's folder names** — name collisions, an existing Space with the same name, or a rename can all change them.
- The Charm device itself doesn't change the links. Any Charm signed into the same Muse account sees the same Spaces, with the same slugs.
- **Therefore: never assume a slug. Always use the slug the create call actually returned.**

## Install order (mandatory)

### Step 1 — Create the six game Spaces FIRST

Create one Space per game, using that folder's `index.html` as the source for the app:

| Repo folder | App |
|---|---|
| `fidget/` | Fidget |
| `dice-roller/` | Dice Roller |
| `woodland-tic-tac-toe/` | Woodland Tic-Tac-Toe |
| `pong/` | Pong |
| `asteroids/` | Asteroids |
| `snake/` | Snake |

**After each creation, RECORD the actual slug** the Space was given, in a mapping table:

| Repo folder | Actual slug |
|---|---|
| `fidget/` | _(fill in)_ |
| `dice-roller/` | _(fill in)_ |
| `woodland-tic-tac-toe/` | _(fill in)_ |
| `pong/` | _(fill in)_ |
| `asteroids/` | _(fill in)_ |
| `snake/` | _(fill in)_ |
| `apps/` (launcher) | _(filled in at Step 2)_ |

Do not move on until all six slugs are recorded.

### Step 2 — Create the launcher LAST

Create the launcher Space from `apps/index.html`, but **rewrite its six game hrefs to the recorded actual slugs first** (or immediately within the build): each `../<folder>/` link becomes `../<actual slug>/` for that game. Record the launcher's own actual slug in the mapping table when the create call returns it.

### Step 3 — Final pass: fix every quit link

Each game's quit/exit button currently points at `../apps/`. **Edit each of the six game Spaces so its quit/exit button href points to the launcher's ACTUAL slug** from your mapping table — `../<launcher's actual slug>/`, whatever it turned out to be. If the launcher's slug really is `apps`, the links are already correct — confirm that from the recorded slug, don't assume it.

### Step 4 — Verify every link, both directions

- Open the launcher and tap through to **each** of the six games.
- From **each** game, tap its quit/exit button and confirm it returns to the launcher.
- Fix any dead link (usually a slug that was assumed instead of recorded) before reporting done.

Only report the suite installed when all twelve links (six out, six back) have been verified.

### Step 5 — Optional final step: quick access on the Charm

After verification, offer to set up quick access (or just do it if the user asked): create a side chat named **"Games"**, send the launcher's open card into that chat, and tell the user to pin the chat. The launcher card then lives in the pinned Games chat, always quick and easy to find on their Charm.

## Do not redesign while installing

Do not change gameplay, layout, or styling while installing. These files are finished **v1.0** builds, fitted to the Charm's 480×480 screen, its camera notch, and its rounded corners. The only edits authorised during install are the href rewrites in Steps 2 and 3. If something doesn't fit or doesn't work on the device, report it — don't quietly restyle it.
