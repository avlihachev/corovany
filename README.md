# KOROVANY

Browser-based 3D action game inspired by the legendary 2004 Russian internet meme about "korovany" (caravans).

## Play

Open `index.html` in Chrome or Firefox. No build step, no dependencies.

## Controls

| Key | Action |
|-----|--------|
| WASD | Move |
| Mouse | Look around |
| Left Click | Attack |
| Shift | Sprint |
| Space | Jump |
| V | Toggle 1st/3rd person camera |
| I | Inventory |
| E | Interact (shop, pickup, command allies) |
| Escape | Pause |

## Factions

- **Elf** — start in the forest, stealth near trees, raid caravans for loot
- **Guard** — start in the palace, command guard NPCs, protect the realm
- **Evil Lord** — start in the mountains, command minions, conquer all

## Features

- 4 world zones: village, palace, forest, mountains
- Melee combat with body-part targeting and dismemberment
- Caravans to raid — kill guards, grab loot
- Inventory with weapons, potions, bandages, prosthetics
- Village shop for supplies
- NPC AI with faction warfare
- Save/load via localStorage (autosaves every 5 min)
- Procedural terrain, low-poly flat-shaded aesthetic
- LOD system for trees, particle effects, procedural audio

## Tech

Single `index.html` file (~2250 lines). Three.js via CDN import map. No build tools.
