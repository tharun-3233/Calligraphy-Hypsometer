# G1429: Calligraphy Hypsometer

G1429 is a standalone 2D arcade platformer set in an antique scientific calligraphy studio. Guide a field researcher through scroll-parchment shafts, align a boil-driven barometric hypsometer, record elevation steps, chain clean passes, and outrun spreading blotting ink.

## Project structure

- `index.html` — game shell, Canvas host, menus, tutorial, HUD, dialogs, and state screens.
- `style.css` — responsive parchment, brass, bronze, ink, menu, tutorial, HUD, pause, victory, and failure styling.
- `game.js` — complete runtime: state manager, levels, player physics, collisions, shafts, stations, tube readings, measurements, combos, timer, ink hazards, checkpoints, audio, progression, and rendering.

No external assets or network services are required. Visuals are Canvas/CSS generated and audio is generated through the Web Audio API.

## Installation and launch

There is no installation or build process. Open the project folder and double-click `index.html`. It launches directly through `file://` in a normal browser. Live Server, localhost, Node.js, backend services, and `fetch()` are not required.

## Controls

- **A / Left Arrow** — move left
- **D / Right Arrow** — move right
- **W / Up Arrow** — jump or climb upward in supported shafts
- **S / Down Arrow** — descend in supported shafts
- **Space** — perform a measurement stroke
- **R** — restart from the latest checkpoint
- **ESC** — skip the tutorial or leave tutorial flow
- **Mouse** — interact with menus, tutorial controls, settings, level selection, and pause controls

Held keys are cleared when the browser loses focus, and the game pauses when its tab becomes hidden.

## Tutorial

Choose **Play Game** to open the interactive field manual before gameplay begins. Use Next, Previous, keyboard arrows, or Skip Tutorial to navigate the twelve animated lessons. The tutorial covers movement, shafts, tubes, station alignment, clean passes, combos, timer extensions, ink spills, blocked routes, and level completion. Replay it from the main menu or How to Play dialog.

## Levels

### Level 1 — Controlled Tutorial Room

A staged studio route with basic platforms, an introductory shaft, four measurement stations, a moving platform, a controlled ink spill, checkpoints, and a gated exit. It introduces alignment, clean passes, combos, timer extensions, and route blocking.

### Level 2 — High-Pressure Finale

A distinct harder layout with multiple vertical routes, six measurement stations, four faster moving platforms, a shorter starting timer, aggressive spreading ink patterns, and a final high-pressure alignment sequence. Every station must be completed before the final exit activates. Level 2 unlocks after Level 1 completion.

## Core mechanics

1. Move between scroll platforms and vertical measurement shafts.
2. Approach a brass measurement station.
3. Watch the boiling barometric tube reading.
4. Press **Space** when the live tube value aligns with the station target.
5. A clean pass records elevation, adds score, extends the timer, and increases the combo.
6. Incorrect readings break the combo.
7. Blotting ink begins with a warning phase and becomes a solid route-blocking hazard.
8. Collision with blocked ink resets the attempt at the latest checkpoint.
9. Reach the brass exit only after all required elevation measurements are complete.

## HUD, audio, and settings

The HUD displays level, objective, timer, combo, elevation progress, tube boil percentage, hypsometer status, ink warnings, player state, checkpoint, and feedback. Pause, victory, and failure screens provide resume, restart, retry, tutorial, settings, next-level, and main-menu actions.

The optional Web Audio system generates menu and level ambience, movement, measurement, boiling, success, failure, combo, countdown, spill, and completion cues. Autoplay restrictions are handled by unlocking audio after user interaction. Settings include music, sound effects, master volume, and music volume. Audio failure never blocks gameplay.

## Progress saving

Level unlocks, completed levels, checkpoint positions, measured stations, and checkpoint score are stored in LocalStorage when available. Storage errors are caught safely, so the game remains playable in restricted browser contexts. Refreshing the browser preserves progress when LocalStorage is enabled.

## Technical notes

The game uses a stable 1280×720 virtual Canvas coordinate system, delta-time updates, bounded `requestAnimationFrame`, responsive 16:9 scaling, and no server dependencies.
