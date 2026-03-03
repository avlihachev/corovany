# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

KOROVANY — a browser-based 3D action game in a single `index.html` file (~2250 lines). Three.js loaded via CDN import map, no build tools.

## Running

Open `index.html` in Chrome/Firefox. No build step, no dependencies to install.

## Architecture

Everything lives in one `<script type="module">` block inside `index.html`. The code is organized as ~22 ES6 classes in dependency order:

- **CONFIG** — all tunable constants at the top
- **Utils** — noise generation (value noise + fBm), math helpers
- **ProceduralAssets** — static geometry factories for all 3D meshes (uses `MeshPhongMaterial` with `flatShading: true` for low-poly look)
- **InputManager** — keyboard/mouse state, pointer lock, edge detection (`jp()` = just pressed)
- **AudioManager** — procedural sounds via Web Audio API oscillators
- **ParticleSystem** — point cloud emitters for blood/dust/sparks
- **BodyPartSystem** — tracks HP per body part (8 parts), severing, prosthetics, bleed rate
- **Inventory** — 20-slot item array + gold, equip/use logic
- **CollisionSystem** — 2D AABB array, brute-force with distance pre-check
- **World** — terrain generation (PlaneGeometry vertex displacement), zone population, height map with bilinear interpolation via `getHeightAt(x, z)`
- **Player** — movement, gravity, camera (1st/3rd person toggle), dismemberment visuals
- **NPC** — FSM AI: idle → patrol → chase → attack → flee → dead
- **NPCManager** — spawns ~42 NPCs across 4 zones, dispatches NPC-vs-NPC and NPC-vs-player attacks
- **Caravan / CaravanManager** — cart + donkey + guard NPCs following waypoint routes
- **Combat** — player attack hit detection (distance + angle), weighted body part selection biased by camera pitch
- **Shop** — village shop HTML overlay, buy items for gold
- **SaveSystem** — JSON serialization to localStorage, single slot, autosave
- **UI** — HUD updates, inventory screen, body silhouette, state-driven screen visibility
- **Game** — renderer setup, lighting, state machine (menu/playing/inventory/shop/paused/dead), main RAF loop

## World Layout

Four quadrant zones on a 400×400 terrain centered at origin:
- **Village** (x<0, z<0): neutral NPCs, shop stalls, houses
- **Palace** (x≥0, z<0): guard NPCs, walled compound with towers
- **Forest** (x<0, z≥0): elf NPCs, LOD trees (400+), stilt houses, campfires
- **Mountains** (x≥0, z≥0): evil NPCs, ruined fort, rocks, jagged terrain

## Key Patterns

- Rotated walls (palace) need manual collision boxes — `placeObject()` only handles axis-aligned
- Severed body parts spawn as falling scene objects with timed cleanup (10s)
- NPC AI only updates within `AI_RADIUS` (100 units) of player for performance
- LOD trees use `THREE.LOD` with canvas-rendered sprite texture at distance
- Faction hostility is a matrix lookup in `NPC.isHostileTo()`

## Conventions

- Comments: rare, English only, lowercase first letter
- Materials: `MeshPhongMaterial` with `flatShading: true` (not Lambert — Lambert ignores flatShading)
- All item data in the `ITEMS` constant object, referenced by string ID
- State changes go through `Game.setState()` which manages pointer lock and UI visibility
