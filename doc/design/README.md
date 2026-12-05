# Water Racer: design documents

A small, fun boat racing game for the Gluttony engine. Boats race on procedurally generated tracks in shallow, clear
water. Floating buoys and inflated gates mark the course. A drone follows every racer, so a player who has finished can
watch the others' feeds. The seabed is 2 to 7 m deep and always visible: sand, plants, rocks, and hidden things to find.

**The boat's feel is the most important part of the game.** If driving the boat on an empty lake is not fun, nothing
else matters. Every other system is built around that.

## Documents

| File                                                  | Content                                                      |
|-------------------------------------------------------|--------------------------------------------------------------|
| [01_vision_and_pillars.md](01_vision_and_pillars.md) | The pitch, the pillars, scope, what the game is not          |
| [02_boat_handling.md](02_boat_handling.md)           | Buoyancy, hydrodynamics, propulsion, steering, assists, tuning |
| [03_water.md](03_water.md)                           | The water surface model (shared by physics and rendering), looks |
| [04_track_generation.md](04_track_generation.md)     | Procedural track: spline, sections, buoys, gates, seabed     |
| [05_race_rules_and_flow.md](05_race_rules_and_flow.md) | Modes, gates, penalties, respawn, positions, the race loop |
| [06_drones_and_spectating.md](06_drones_and_spectating.md) | Racer drones, camera behaviour, the spectator screen  |
| [07_seabed_and_secrets.md](07_seabed_and_secrets.md) | Biomes, plants and rocks, wrecks, easter eggs, the log book  |
| [08_opponents.md](08_opponents.md)                   | AI racers that drive with the same physics as the player     |
| [09_presentation.md](09_presentation.md)             | Art direction, camera, audio, HUD and menus                  |
| [10_engine_requirements.md](10_engine_requirements.md) | What Gluttony has, what is missing, how the game is split into plugins |
| [11_milestones.md](11_milestones.md)                 | Build order from a floating box to the finished game         |
| [12_open_decisions.md](12_open_decisions.md)         | Choices that are still open                                  |

## Short version

- **Genre:** arcade boat racing, physics driven, short races (2 to 4 minutes).
- **Players:** 1 local player against up to 7 AI boats at first. Split screen and network play are later options; the
  design keeps them possible (deterministic track from a seed, input driven boats).
- **Core loop:** pick a seed (or the seed of the day) → race → finish → watch the others through their drones → results
  → next race. Between races: explore a track freely and find secrets.
- **Feel targets:** the boat sits *on* the water, not in it. It leans into turns, rises onto the plane at speed, slaps
  over chop, carves with the stern sliding out, and lands jumps with a splash. Controls respond within one physics step.
