# Island Artillery

A self-contained 3D browser artillery game with real-time tank, naval, and air combat, destructible terrain, wildlife, water, procedural sound effects, and layered procedural march music.

## Run

Serve this folder with any static web server and open `index.html`. The root file is also the GitHub Pages entry point. Three.js is inlined. No external runtime assets are required.

## Modes and controls

- **1 vs 1:** one player tank against one AI tank.
- **5 vs 5:** you control one tank with four AI teammates against five AI tanks.
- **Mouse:** click ground to drive; click a carrier, flak cannon, or plane to target it; hold left mouse to charge; release to fire; move while holding to adjust; drag to orbit.
- **Phone:** tap ground to drive; tap a military target to aim at it; pinch or use + and − to zoom; hold and release to fire; move while holding to adjust; drag before holding to orbit.
- Music and SFX have independent toggles and buses with a shared limiter. The procedural march uses a 132 BPM, eight-bar D-minor phrase with brass, bass, pads, drums, and a final snare roll. Stopping music cleans up tracked voices and rewinds the phrase. Fullscreen depends on browser support.
- Phone camera zoom supports two-finger pinch and visible +/− buttons. Pinch cancels an active drive or charge to prevent accidental actions.
- Phone smoke use is capped: fewer explosion particles, one driving puff per emitter, a 24-puff driving-smoke limit, an eight-effect limit, and throttled wreck-smoke updates.
- The island includes an off-center mountain, a narrow downhill river, and a lake with its own coastal outlet. The river and lake do not have to connect.
- Roads avoid water corridors and steep slopes. Buildings, wildlife, and flowers stay clear of the river and lake outlet.
- Interpolated shared-vertex terrain and water surfaces, subtle interior cell lines, a smooth sloping coast, and breach-driven flooding are included. Tanks take damage in water and can drive on the coastal beach.
- Tanks have wheel hubs, side armor, headlights, exhaust pipes, turret markings, and antenna details without changing their hitboxes.
- Birds have jointed feather wings. Sheep and cows have rounded bodies, faces, legs, hooves, tails, and idle and panic animation.
- Trees have tapered trunks, branching limbs, and layered foliage. Houses reuse window assemblies and include gabled roofs, roof trim, porches, window boxes, doors, chimneys, and foundations.
- Farm fields have planted crop rows, furrows, side fencing, and a water trough.
- River and lake-outlet channels include destructible boulders. Decorative shells sit on dry coastal beaches and do not affect shots or scoring.
- Flowers wilt when tanks drive over them and remain flattened on the ground. Reset restores the flowers.
- Driving over trees, houses, bushes, cows, and sheep starts a cartoon crush animation. Trees creak and fall, while the other entities flatten with wider foot splay and remain visible until Reset. Player-caused contact applies the civilian score penalty and plays a splat sound.
- A destroyed player tank spawns a soldier holding a white flag. While the match is active, click or tap the ground and use WASD to walk the soldier; firing is disabled. Movement stops when the match ends.
- High terrain uses elevation-based rock and pale peak colors without changing the driveable heightmap.
- Destroyed tanks remain visible as tilted wrecks with their original colors, flames, and rising smoke columns. A procedural WRECK marker and stronger tilt make them easy to identify. Reset removes the wrecks.
- Burning trees burn down to smouldering stumps with smoke. Tank contact can crush the stumps into flattened remains.
- Each side has one carrier boat sailing offshore. Its artillery does small damage to opposing tanks, and it launches replacement planes while active.
- Planes fight opposing aircraft, then attack enemy flak, carriers, or tanks. Each side also has a flak cannon for defense against enemy planes. Enemy units are more aggressive and deal more damage.
- Click or tap military units to aim at them. Destroying a carrier stops its artillery and launches; destroying flak reduces defense against your planes. Carriers and flak remain as wrecks until Reset. Destroyed planes are removed and can be replaced by their carrier.
- River and lake outlets flow across the team axis. Moving tanks produce a quiet speed-dependent rumble and filtered track noise on the SFX bus.
- Ocean and coastal terrain use depth clipping at the water surface to prevent Z fighting at shorelines.

## Prompt and refinements

See `PROMPT.md` for the sanitized initial generation prompt and refinement history.

## Verification

37 built-in checks pass in a headless Chromium load of the self-contained file with software WebGL. Coverage includes the staged gameplay systems listed above and four music checks: the 132 BPM eight-bar D-minor phrase, drums and final snare roll, independent music and SFX gains with a shared limiter, and tracked-voice stop and phrase-rewind behavior. This release check verifies script execution and built-in assertions only. It does not rerun the earlier randomized-layout, touch, Reset, or visual probes, and it does not establish phone frame rate, fullscreen, touch input, visual quality, or speaker audibility. Audio tests use mocked graphs; speaker audibility was not verified and requires listening on a device.
