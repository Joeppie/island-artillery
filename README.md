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
- Interpolated shared-vertex terrain and water surfaces, subtle interior cell lines, a smooth sloping coast, and breach-driven flooding are included. Tanks take damage in water and can drive on the coastal beach.
- Tanks have wheel hubs, side armor, headlights, exhaust pipes, turret markings, and antenna details without changing their hitboxes.
- Birds have jointed feather wings. Sheep and cows have rounded bodies, faces, legs, hooves, tails, and idle and panic animation.
- Trees have tapered trunks, branching limbs, and layered foliage. Houses reuse window assemblies and include gabled roofs, roof trim, porches, window boxes, doors, chimneys, and foundations.
- Farm fields have planted crop rows, furrows, side fencing, and a water trough.
- River and lake-outlet channels include destructible boulders. Decorative shells sit on dry coastal beaches and do not affect shots or scoring.
- Flowers wilt when tanks drive over them and remain flattened on the ground. Reset restores the flowers.
- Driving over trees, houses, bushes, cows, and sheep starts a cartoon crush animation. Trees creak and fall, while the other entities flatten and remain visible until Reset. Player-caused contact applies the civilian score penalty.
- River and lake outlets flow across the team axis. Moving tanks produce a quiet speed-dependent rumble and filtered track noise on the SFX bus.
- Ocean and coastal terrain use depth clipping at the water surface to prevent Z fighting at shorelines.

## Prompt and refinements

See `PROMPT.md` for the sanitized initial generation prompt and refinement history.

## Verification

24 built-in checks pass, including compact health bars, victory-jingle scheduling, downhill river and lake-outlet flow, breach-limited flooding, water damage, flower wilting, cartoon crushing of trees, houses, bushes, cows, and sheep, river boulders, and coastal shells. Desktop and mobile-width layouts, 1 vs 1 and 5 vs 5 starts, and Reset were browser-checked. Three randomized layouts passed all checks with two shells in each layout. Real tank-drive browser probes crushed a flower and a tree, including the civilian score penalty. A coastal movement probe blocked ocean entry while allowing some steep coastal transitions by design. Fullscreen and touch input require device verification. The built-in audio test uses a mocked graph and does not prove audibility. A separate browser analyser measured track output during movement, fade after stopping, and silence after SFX mute; speaker loudness still requires listening on a device. The visual checks cover the rendered coast, water edges, tanks, birds, sheep, cows, farms, houses, trees, flowers, river boulders, shells, and ocean-edge clipping in desktop and mobile layouts, not frame rate on every device. Crushing transforms and final flattened states are covered by the regression checks.
