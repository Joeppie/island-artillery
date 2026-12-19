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
- The island includes an off-center mountain, a narrow downhill river, and a lake with its own coastal outlet. The river and lake do not have to connect.
- Roads avoid water corridors and steep slopes. Buildings, wildlife, and flowers stay clear of the river and lake outlet.
- Shared terrain and water corners, subtle cell lines, a beveled coast, and breach-driven flooding are included. Tanks take damage in water and can drive on the coastal beach.

## Prompt and refinements

See `PROMPT.md` for the sanitized initial generation prompt and refinement history.

## Verification

21 built-in checks pass, including compact health bars, victory-jingle scheduling, downhill river and lake-outlet flow, breach-limited flooding, and water damage. Desktop and mobile-width layouts, 1 vs 1 and 5 vs 5 starts, and Reset were browser-checked. A coastal movement probe found allowed steep coastal transitions and blocked ocean entry. Fullscreen, touch input, and audible output require device verification; the audio check uses a mocked graph and does not prove audibility.
