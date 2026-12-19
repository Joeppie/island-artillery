# Island Artillery

A self-contained 3D browser artillery game with real-time combat, destructible terrain, wildlife, water, and procedural audio.

## Run

Serve this folder with any static web server and open `index.html`. The root file is also the GitHub Pages entry point. Three.js is inlined. No external runtime assets are required.

## Modes and controls

- **1 vs 1:** one player tank against one AI tank.
- **5 vs 5:** you control one tank with four AI teammates against five AI tanks.
- **Mouse:** click ground to drive; hold left mouse to charge; release to fire; move while holding to adjust; drag to orbit.
- **Phone:** tap ground to drive; hold and release to fire; move while holding to adjust; drag before holding to orbit.
- Music and SFX have independent toggles. Fullscreen depends on browser support.

## Prompt and refinements

See `PROMPT.md` for the sanitized initial generation prompt and refinement history.

## Verification

16 built-in checks pass. Desktop and mobile-width layouts and mode starts were browser-checked. Fullscreen, touch input, and audible output require device verification.
