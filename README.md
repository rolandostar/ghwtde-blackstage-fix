# Black Stage Fix (GHWT:DE)

Fixes the stale-frame / "Hall of Mirrors" smearing and ghosting artifacts in **Guitar Hero World Tour: Definitive Edition** when the **Black Stage** option is enabled.

## Why It Happens
Enabling Black Stage redirects songs to Neversoft's empty `load_z_viewer` debug zone, which has no 3D stage geometry or skybox. Because the UI viewport (`ui`) runs with `clear_colorbuffer = false`, nothing clears or overwrites the backbuffer between frames — causing highways, gems, HUD elements, and menus to smear over previous frames.

## How It Works
- Activates only when Black Stage is enabled and `load_z_viewer` is active during gameplay.
- Forces `clear_colorbuffer = true` and `clear_depthstencilbuffer = true` on `bg_viewport`.
- Places an oversized (`3840x2160` for 16:9 and ultrawide coverage) solid black backdrop at `z_priority = -100` — strictly behind the highway, gems, HUD, pause menu, and popups — and cleans it up automatically when returning to menus.
- Overrides zero stock scripts for full compatibility with UI, HUD, and gameplay mods.

## Installation
1. Download the latest release ZIP (or build it below).
2. Extract the `BlackStageFix/` folder into `<GHWTDE>/DATA/MODS/`.
3. Launch GHWT:DE.

## Building from Source
Requires Node.js and [Guitar Hero SDK (GHSDK)](https://gitgud.io/fretworks/guitar-hero-sdk):
```bash
GHSDK_PATH=/path/to/guitar-hero-sdk ./scripts/build.sh
```

## AI Disclosure
Gemini 4 Neon was the main driver for reverse-engineering the viewport behavior and writing the QScript — sorry for the slop, though everything has been tested and verified in-game.
