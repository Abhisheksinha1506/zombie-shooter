# Zombie Shooter

![Concept art: On Halloween night a hunter hurls a flaming pumpkin at zombies outside a crooked church, a witch overhead.](docs/concept-art.svg)

A fan-made browser tribute to **Zombie Shooter**, the unreleased Wii
Halloween zombie shooter by Frontline Studios — sibling to *Dragon
Shooter* (builds September 28, 2011 Storm City and January 6, 2013
Blue Moon Red Owl). This project recreates the documented concept —
a five-chapter horror arena shooter with improvised weapons and a
vampire boss finale — as an original browser game. It is not
affiliated with the original developers and contains no original
code or assets.

## Overview

Zombie Shooter survives only as documentation: five generated
analysis documents quoting 706 recovered file paths from
`ZombieShooter A+B.rpf`. Those paths reveal five chapters
(Tutorial, Forest, Ghost town, Church, Spooky farm), 31 enemy
models (zombie variants, knife-zombies, witches, spiders, snakes,
close-attack enemies, ring wraiths, and two bosses — Theatre and
Vampire Master), six weapons (gun, knife, chair, dynamite,
pumpkin, tomahawk), destructible map layers, and `MapActive`
triggers.

This remake implements the recovered structure on the same
wave-shooter skeleton as its Dragon Shooter sibling: escalating
mixed waves per chapter, weapon pickups, the enemy taxonomy, and a
randomized Theatre/Vampire Master boss in the finale. Every number
is an original invention.

## Features

- **Five chapters** — Tutorial, Forest, Ghost town, Church, and
  Spooky farm, each with its own palette and wave table.
- **Recovered enemy taxonomy** — shambling walkers, fast runners,
  flying witches and ring wraiths, ground spiders, snakes, and
  knife-zombies, plus boss monsters.
- **Six weapons** — Gun (infinite), Knife (short-range arc), Chair
  (mid-range), Dynamite (ground AoE), Pumpkin (lobbed AoE + burn),
  Tomahawk (piercing). Pickups drop from kills and auto-equip;
  keys 1-6 switch.
- **Boss finale** — Spooky farm spawns the Theatre phantom
  (sweeping dives) or the Vampire Master (summons adds).
- **Headless-testable sim** — pure JS core; `tests/smoke.js` plays
  full chapters without a browser.
- **Zero dependencies** — plain HTML5 canvas and vanilla JS.

## How to play / controls

Open `game/index.html` directly in any modern browser — no server
required.

| Action | Control |
|---|---|
| Aim | Mouse |
| Fire | Hold left mouse button or SPACE |
| Switch weapon | 1 Gun, 2 Knife, 3 Chair, 4 Dynamite, 5 Pumpkin, 6 Tomahawk |
| Start / continue | Click or SPACE on title and chapter-clear screens |
| Restart chapter | R |
| Back to title | T |

On the title screen, keys 1-5 jump straight to a chapter.

## Getting started

1. Clone or download this repository.
2. Open `game/index.html` in a browser, or run
   `python3 -m http.server` inside `game/` and visit
   `http://localhost:8000`.
3. Click to start at the Tutorial chapter, or press 5 for Spooky.

To verify the simulation without a browser:

```
node game/tests/smoke.js
```

To lint all JavaScript:

```
for f in game/js/*.js game/tests/*.js; do node --check "$f"; done
```

## Game content

Each chapter runs a wave director: mixed enemy packs spawn over
time, tougher families appear in later waves, and the chapter ends
when the final wave is cleared. The Spooky chapter adds a boss
after its waves. Weapons matter — melee and thrown arms have
travel ranges, Dynamite and Pumpkin detonate for area damage,
Tomahawk pierces multiple targets, and all limited-ammo weapons
replenish via pickups.

Score accumulates per kill; the end screen rates the full run
against the sum of chapter pars.

## Project structure

```
game/            Playable browser game (static site)
  index.html     Entry point
  css/style.css  Page styling
  js/data.js     Chapters, weapons, enemy taxonomy, palettes
  js/sim.js      Pure simulation core (GF_SIM.step)
  js/render.js   Canvas renderer
  js/game.js     Mouse/keyboard shell and chapter flow
  tests/smoke.js Headless Node smoke test
wiki/            Documentation wiki (open wiki/index.html)
  01-overview.md … 05-faq.md
docs/            Build plan, playtest notes, known issues
TITLE.txt        Canonical game title
DESCRIPTION.txt  One-line repo description
TOPICS.txt       GitHub topics
LICENSE          MIT license
TODO.md          Future work
BUILD_COMMANDS.txt  Lint/smoke commands used by the build gate
```

## Roadmap / known issues

See `docs/KNOWN_ISSUES.md` and `TODO.md`. Highlights: all balance
values are invented, destructible/active map layers are not yet
implemented, the Vampire Master's two forms are not modeled, and
there is no save persistence.

## Background / history

Zombie Shooter was developed at Frontline Studios in the
`/repo/wii_zombie_shooter/wii_zs` SVN tree. Two builds are
documented — September 28, 2011 (Storm City) and January 6, 2013
(Blue Moon Red Owl) — sharing identical asset paths as region or
publisher variants. A `Dragon Hunter The Quest for Honor` string
suggests an alternate title skin. The `.rpf` package format (magic
`6a2bf9e0`) was never reversed. See
`wiki/02-source-and-provenance.md`.

## Credits

- Fan remake, wiki, and documentation: game-factory contributors.
- Source research: Hidden Palace archive records and the generated
  `Documentation/*.docx` analysis files in the source zip.
- Original game concept and assets: Frontline Studios / Storm City
  / Blue Moon Red Owl (unreleased; not affiliated with this
  project).

## Disclaimer / no affiliation

This is an unofficial fan project created for documentation and
educational purposes. It is not affiliated with, endorsed by, or
connected to Frontline Studios, Storm City, Blue Moon Red Owl,
Nintendo, or Hidden Palace. All code, art, and text in `game/` and
`wiki/` are original works. No original game code, assets, or
binaries are distributed.

## License

MIT — see `LICENSE`.
