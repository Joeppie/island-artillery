# Generation prompt and refinement history

## Initial prompt

Build a self-contained 3D browser artillery game with real-time combat, destructible terrain, wildlife, water, and procedural audio. Inline Three.js and require no external runtime assets. Preserve real-time play with independent reloads and concurrent projectiles. Preserve smooth shared-vertex terrain and render the river above ground.

## Refinements

- Added layered procedural march music at 132 BPM with an eight-bar D-minor phrase, brass, bass, pads, drums, and a final snare roll. Added independent music and SFX buses, a shared limiter, tracked voice cleanup, and phrase rewind when music stops.
- Enlarged and randomized the island with more trees, rocks, bushes, houses, cows, and sheep.
- Simplified the HUD and added scoring for direct hits, splash damage, and tank destruction.
- Added explosion sparks, a bright flash, two shockwaves, smoke, and debris.
- Added 1 vs 1 and 5 vs 5 modes. In 5 vs 5, the player controls one tank with four AI teammates against five AI enemies.
- Added a start screen with mode selection and mouse and phone instructions.
- Added compact phone layouts, fullscreen controls, independent music and SFX toggles, and removed advanced controls from the visible HUD.
- Removed unnecessary interface elements and kept a compact status line, firing control, and utility buttons.
- Made the camera follow the player tank at a closer distance.
- Added compact HP labels and health bars for both sides; the 5 vs 5 enemy bar shows average team health.
- Added a victory jingle when the enemy team is eliminated, with music stopping independently of SFX.
- Added a randomized central mountain, a carved downhill river channel, and a lake basin.
- Replaced the river ribbon with volumetric water that distinguishes moving channels from stagnant pools.
- Added breach-limited flooding, tank damage in water, dirt roads, and small flowers.
- Made the mountain slightly off center and generated a narrow river and a separate lake outlet to the coast without requiring a river-lake connection.
- Routed roads around water and steep slopes, and kept buildings, wildlife, and flowers clear of water corridors.
- Added subtle interior cell lines and driveable coastal beach transitions.
- Rebuilt the visible terrain and water with interpolated shared vertices, smoothed the outer coast, and kept carved river beds above the ocean mask.
- Improved bird models with jointed feather wings, beaks, eyes, tails, and flapping animation, and improved sheep with rounded wool, faces, legs, hooves, and idle and panic animation.
- Constrained the river and lake outlet to flow across the team axis instead of toward either spawn.
- Added a restrained procedural tank rumble and filtered track noise with speed dependence, distance attenuation, panning, fade-out, and SFX mute support.
- Clipped terrain and river-water fragments at the ocean surface and separated their depth handling to prevent Z fighting at shorelines.
- Added tapered trunks, branching limbs, and layered foliage to trees; added gabled roofs, framed windows, doors, chimneys, and foundations to houses; and added rounded bodies, patches, horns, legs, and tails to cows.
- Added flower wilting after tank contact, with a short bend-and-flatten animation and persistent crushed remains until Reset.
- Added tank wheel hubs, side armor, headlights, exhaust pipes, turret markings, and antenna details while preserving the existing hitboxes.
- Reused house window assemblies and improved houses with roof trim, porches, and window boxes. Improved farm fields with planted rows, furrows, side fencing, and a water trough.
- Added destructible boulders along river and lake-outlet channels, plus decorative shells on dry coastal beaches that do not affect shots or scoring.
- Added tank-contact cartoon crushing for trees, houses, bushes, cows, and sheep. Trees creak and fall before flattening; houses, bushes, and animals compress into visible remains until Reset. Animal feet splay farther outward, and player-caused contact plays a splat sound and applies the civilian score penalty.
- Added a white-flag soldier when the player tank is destroyed. The soldier can be walked with pointer and keyboard controls while the match remains active, with firing disabled and movement locked at game over.
- Added elevation-based rock and pale peak colors to high terrain without changing the driveable heightmap.
- Destroyed tanks remain as tilted wrecks with their original colors, flames, and rising smoke columns. Reset removes the wrecks.
- Burning trees burn down to smouldering stumps with smoke, and tank contact can crush the stumps into flattened remains.
- Added one carrier boat per side with offshore movement, small artillery damage, and replacement plane launches.
- Added plane-versus-plane air combat, attacks on enemy flak, carriers, and tanks, and side-specific flak defenses. Enemy units are more aggressive and deal more damage.
- Added click and tap targeting for military units, plus destructible carriers, flak cannons, and planes. Carriers and flak remain disabled until Reset; destroyed planes can be replaced by their carrier.
- Extended shell speed and added wind-compensated, lead-adjusted aiming for moving military targets.
- Added two-finger pinch zoom and visible +/− camera controls for phone play. Pinch cancels an active drive or charge to prevent accidental actions.
- Added visible procedural WRECK markers and stronger tilt with a drooped turret while preserving original tank colors.
- Reduced phone smoke workload with capped driving and explosion particles, fewer wreck puffs, and throttled wreck-smoke updates.

- Added campaign and Freemode setup, water and carrier targeting, terrain-aligned impact crosshairs, and neutral turret restoration when aiming ends.
- Improved campaign balance and close-range firing, three-hit plane and flak combat, and tank and soldier turret repair.
- Added falling trees, wandering and dazed blackened animals, crushable blackened animals, and timed leaf-float recovery to normal shape.
- Enabled Rubicon airfield plane spawning, added harbor target arrows, direct tank repair, and harbor-seeking AI after tank elimination.

## Publish scope

The publish folder contains only the game, this documentation, the third-party notice, and `.nojekyll`. Local paths, preview addresses, personal email addresses, credentials, screenshots, logs, and machine-specific details are excluded.
