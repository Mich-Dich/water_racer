# Milestones

The order is chosen so that **boat feel is proven first**, on flat water with debug graphics, before any content work.
Each milestone has a "done when" that can be checked.

## M0: Floating box

- Physics gaps 1–4 and 8 from [10_engine_requirements.md](10_engine_requirements.md) (pre-step hook, force at point,
  torque, CoM offset, interpolation).
- `plugin/water` with a flat surface + the Gerstner function on the CPU only; `float_body` helper.
- Water drawn as a plain transparent-ish plane (or a debug grid) at y = 0, seabed a flat box at −4 m.
- **Done when:** a box with 16 samples floats, bobs on waves, settles after a drop, and the debug draw shows the
  samples and forces.

## M1: Boat feel (the big one)

- Boat component, drag, grip curve, planing, propulsion, steering, banking, trim, assists, control frames.
- Gamepad + keyboard input.
- Chase camera.
- The test lake (slalom, circle, ramp, wave machine, timing line), hot reloaded tuning file, telemetry graph.
- **Done when:** all 8 points of the feel checklist in [02_boat_handling.md](02_boat_handling.md) pass, and driving on
  the test lake for 10 minutes is fun with programmer art. Get other people to try it.

## M2: Water looks

- Transparent pass with scene colour/depth copy, water shader (absorption, refraction, sky reflection, glitter, foam by
  depth), GLSL surface function matching the CPU, caustics, height field terrain with sand material.
- **Done when:** the bottom at 2 m looks clear, at 7 m blue but visible; the boat floats exactly on the visible waves
  (CPU/GPU match test passes).

## M3: Tracks

- PRNG streams, spline module, layout, sections, seabed, buoys (tethered), gates, baking into regions, seed codes.
- **Done when:** 20 random seeds produce valid, different, drivable tracks in under 2 s each, and the determinism test
  passes.

## M4: Race loop

- Gates, laps, positions, missed gate, respawn, countdown and launch, finish, results, time trial ghosts.
- AI racing line, speed profile, controller, avoidance, skill.
- Headless validation drive in the generator.
- Minimal HUD.
- **Done when:** a full 3 lap race against 7 AI boats on a random seed works from menu to results, and the AI finishes
  every valid seed.

## M5: Drones and spectating

- Drone flight model, shots, director, render-to-texture views with per-view settings, spectator screen, fly-over,
  finish orbit.
- **Done when:** after finishing, the player can watch any racer live, swap feeds, and fly a free drone, at a stable
  frame rate with 4 feeds.

## M6: Seabed and secrets

- Scatter (plants, rocks, coral), plant sway, fish schools, secret sites and table, log book, unlocks.
- **Done when:** a lagoon track looks alive from the boat and the drones; secrets are found and logged.

## M7: Presentation

- Particles (spray, splashes), wake trails and wake waves, audio plugin + boat sounds, menus, settings, music.
- **Done when:** the game is playable start to finish without the editor and feels like a game.

## M8: Polish and extras

- Presets balance, AI personalities, seed of the day, boost decision, more secrets, time of day, camera options,
  performance pass.
- Stretch: second biome, split screen, replays, photo mode.

## Risks

| Risk                                              | Mitigation                                                  |
|---------------------------------------------------|-------------------------------------------------------------|
| The boat doesn't feel good                        | M1 before everything else; tuning tools; many small tests; presets as safety net |
| CPU and GPU waves differ                          | One function, a match test in CI                             |
| Transparent water + refraction is a big renderer change | Start with absorption only (depth based colour) and no refraction; add refraction after |
| Track generator makes bad tracks                  | Hard validation + AI test drive + reject and retry           |
| 4 drone feeds cost too much                       | Per-view feature toggles, half rate, lower resolution, fewer feeds as a setting |
| Scope creep (biomes, modes, multiplayer)          | v1 scope in [01_vision_and_pillars.md](01_vision_and_pillars.md); everything else is "later" |
