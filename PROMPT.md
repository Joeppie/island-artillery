# Generation prompt and refinement history

## Initial prompt

Build a self-contained 3D browser artillery game with real-time combat, destructible terrain, wildlife, water, and procedural audio. Inline Three.js and require no external runtime assets. Preserve real-time play with independent reloads and concurrent projectiles. Preserve smooth shared-vertex terrain and render the river above ground.

## Refinements

- Raised music and sound-effect gain and added layered procedural music.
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
- Aligned shared terrain and water corners, added subtle cell lines and a beveled coast, and allowed driveable coastal beach transitions.

## Publish scope

The publish folder contains only the game, this documentation, the third-party notice, and `.nojekyll`. Local paths, preview addresses, personal email addresses, credentials, screenshots, logs, and machine-specific details are excluded.
