# Vision and pillars

## Pitch

Summer, a turquoise lagoon, the engine screaming. You carve through a slalom of orange buoys, clip the inside of an
inflated gate, catch a wave off a sandbank and land with spray everywhere. Below you, through two metres of clear water,
a sunken fishing boat slides past. You cross the line third. Now you pick up the drone feed of the boat in fifth and
watch it miss the last gate.

## Pillars

1. **The boat feels alive.** Floating, leaning, planing, sliding and bouncing come from a real (simplified) buoyancy and
   drag model, not from canned animation. The player always understands why the boat did what it did.
2. **Easy to drive, hard to master.** Throttle and steering are enough to finish. Weight shifting (trim), drifting and
   using waves and wakes are what make you fast.
3. **Clear water, readable course.** The track is always readable: buoy lines show the edges, gates show the way. The
   seabed is shallow and visible, which makes the world feel tangible and gives depth cues for speed.
4. **Every seed is a new track.** Tracks are generated from a seed: endless variety, shareable as a short code, and a
   "seed of the day" for everyone.
5. **Nothing to do is never the case.** Finished early? Watch the others through their drones. Between races? Explore and
   find wrecks and secrets.
6. **Small and finishable.** One boat class, one environment family, a handful of modes. Depth over breadth.

## Scope

In scope for version 1:
- One boat class (a small outboard racing skiff) with 3 to 4 tuning presets that change the feel (e.g. *grip*,
  *drift*, *heavy*, *light*). Cosmetic colours and numbers.
- Procedural lagoon tracks: circuits and point-to-point.
- Modes: quick race, time trial (ghost), seed of the day, free roam.
- AI opponents (up to 7).
- Racer drones and the spectator screen.
- Seabed decoration and secrets, a log book of found secrets.
- Keyboard and gamepad.

Later (the design keeps them possible, nothing is built for them in v1):
- Local split screen.
- Network multiplayer.
- More boat classes (jet ski, hydrofoil).
- Weather (rain, stronger wind and waves), night races with lit buoys.
- A track editor that starts from a seed.

## What the game is not

- Not a simulation. Real boats are slow to respond and hard to stop; this game cheats where it makes driving more fun
  (see assists in [02_boat_handling.md](02_boat_handling.md)).
- Not open ocean. No big swells, no deep water. The water is shallow, warm and mostly calm.
- Not combat racing. No weapons. Contact between boats exists (bumping, wake), but it is a side effect.

## Target feelings per moment

| Moment              | The player should feel                                          |
|---------------------|-----------------------------------------------------------------|
| Standing start      | Tension; the boat bobs, the engine idles, the bow lifts on launch |
| Getting on the plane| Relief and speed: the bow drops, the boat accelerates and gets light |
| Long sweeper        | Flow: leaning in, holding a line, small throttle corrections   |
| Hairpin             | Skill: lift, turn hard, the stern slides, power out             |
| Chop and wakes      | Rhythm: the hull slaps, small hops, spray                      |
| Jump off a sandbank | Joy: air time, controlled landing, a big splash                |
| Missed gate         | Clear fault, small cost, quick recovery                        |
| Finish              | Satisfaction, then curiosity: "how are the others doing"        |
