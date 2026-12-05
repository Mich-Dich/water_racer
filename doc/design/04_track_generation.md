# Track generation

A track is fully defined by a **seed** and a few **settings** (length class, track type, sea state, biome). The same seed
gives the same track on every machine. A seed is shown as a short code, e.g. `LAGOON-7F3K-92QX`.

## 1. Pipeline

```
seed ─► 1 layout ─► 2 racing spline ─► 3 sections ─► 4 validation ─► 5 seabed ─► 6 markers
                                                                   ─► 7 decoration ─► 8 secrets ─► 9 bake to regions
```

Every stage uses its own random stream derived from the seed (`hash(seed, stage_id)`), so changing one stage's code
does not change the results of the others.

## 2. Layout

Two track types:
- **Circuit** (2 to 3 laps): a closed loop.
- **Sprint** (point to point): from a start beach to a finish line.

Circuit layout:
1. Pick `N` (8 to 14) control points on a noisy circle/ellipse with a target radius from the length class
   (short ≈ 900 m per lap, medium ≈ 1500 m, long ≈ 2200 m).
2. Push points in and out with noise to make bays and peninsulas.
3. Optional **cross-over avoidance**: tracks never cross themselves in v1 (no bridges over water).

Sprint layout: a random walk of control points with a mean direction, so the track meanders across a lagoon or along a
coast or river.

## 3. Racing spline

- Catmull–Rom (centripetal) through the control points, then resampled at even arc length (every 2 m) into a list of
  **track frames**: position, tangent, left vector, curvature, width, distance along the track.
- **Curvature limit:** the minimum turn radius is 18 m (tighter than that is unplayable for the boat). Points that
  break it are moved outward and the spline is rebuilt (up to N iterations).
- **Width:** 24 to 40 m, varying smoothly along the track; narrower in "channel" sections, wider at the start and in
  sweepers.
- **Separation:** any two parts of the track that are not neighbours along it must be at least `width + 30 m` apart, so
  buoy lines never touch and there is room for scenery between them.

## 4. Sections

The spline is cut into sections, and each gets a type. The type decides width, markers, seabed features and decoration.

| Section     | Shape / features                                                   | Markers                               |
|-------------|--------------------------------------------------------------------|---------------------------------------|
| Start/finish| Long straight, wide                                                | Big start gate, starting pontoon      |
| Straight    | Low curvature                                                      | Sparse buoys                          |
| Sweeper     | Long curve, radius 40–100 m                                        | Buoys on the outside, a gate at the apex |
| Hairpin     | Radius 18–25 m, 150°–180°                                          | Buoys dense, a turn-marker buoy (big) |
| Chicane     | S bend                                                             | Gates offset left/right               |
| Slalom      | Straight with alternating single buoys to pass on the given side   | Coloured slalom buoys                 |
| Channel     | Narrow (16–20 m), between sandbanks or mangroves                   | Natural edges + fewer buoys           |
| Jump        | A ramp: a sandbank or a floating ramp, then a landing zone         | Gate after the landing                |
| Wave field  | Bigger local waves (a sea state boost over a stretch)              | Warning flags                         |
| Shortcut    | An optional narrow side branch, risky (shallow, rocks), slightly shorter | Only a pair of small buoys at the entry |

Rules:
- A grammar picks section types with weights and constraints: no two hairpins in a row, a straight before a jump, at
  most one shortcut per lap, a slalom only on low curvature.
- Section types follow the spline's curvature (a hairpin is placed where the spline already turns tightly, not forced).

## 5. Validation and rating

After generation, a track is checked:
- Curvature, width and separation limits.
- **Driving test:** an AI boat drives the racing line with the real physics, headless, at 4× speed. If it can't finish or
  gets stuck, the seed is rejected and the generator tries `hash(seed, attempt)`. The visible seed stays the same.
- **Rating:** lap time of the AI, number of tight turns, jumps → a difficulty of 1 to 5 stars shown in the menu.

## 6. Seabed

A height field covering the track's bounds plus 200 m, 1 m per sample (a 2 km track is a 2400 × 2400 grid; split into
the world's regions).

1. **Base:** low frequency noise, depth 4 to 7 m.
2. **Track corridor:** along the spline, the seabed is pushed to between −2.5 m and −5 m (smooth fall-off over the track
   width). The corridor is never shallower than 2 m, so racing never touches the bottom.
3. **Edges:** outside the buoy lines the seabed may rise: sandbanks, reefs, islands. Within 10 m of the buoy lines it
   stays below −1.5 m (going wide is slow, not deadly).
4. **Features from sections:** ramps (sandbank rising to +0.3 m with a smooth lip), channel banks (above water), shortcut
   shallows (−0.8 to −1.2 m with rocks).
5. **Detail:** ripples in sand (normal map + small noise), erosion-like channels.

The height field is used for:
- the Jolt height field collider,
- the terrain mesh (with material blend: sand, seagrass, rock, coral by depth and slope),
- the water shader's depth texture,
- the decoration scatter.

## 7. Markers

### Buoys
- Placed on both edges along the track every 12 to 25 m (denser in curves: spacing from curvature).
- Colours: **left edge red, right edge green** in race direction (like real channel marks; also helps colour blind
  players because they have different shapes: cylinders on one side, cones on the other).
- Each buoy is a **light dynamic body** (15 kg), floating through the water plugin, held by a soft spring (tether) to an
  anchor on the seabed. Hit by a boat it ducks, swings away and comes back.
- Buoys have a small light on top in later night races.

### Gates
- Inflated arches (two pillars, an arch, a banner) across the track.
- **Checkpoint gates** every 150 to 300 m and at key points (apex of a sweeper, after a jump). Must be passed in order.
- Pillars float, anchored like buoys but stiffer. Soft and bouncy on contact.
- The next gate is highlighted (colour pulse); the one after is shown dimmed. Missed gate: see
  [05_race_rules_and_flow.md](05_race_rules_and_flow.md).

### Other
- Start pontoon with the grid positions, finish gate, flags at wave fields, arrow boards before hairpins.

## 8. Decoration

Placed with Poisson disk sampling per category, filtered by depth, slope and distance to the track:

| Category              | Where                               | Density   |
|-----------------------|-------------------------------------|-----------|
| Seagrass, kelp-like plants | Sand, 2–6 m                    | high      |
| Coral clusters        | Reef edges, 1.5–4 m                 | medium    |
| Rocks (small/medium)  | Anywhere, more near slopes          | medium    |
| Big rocks (above water) | Outside the corridor              | low       |
| Starfish, shells      | Sand                                | low       |
| Fish schools          | Moving, around reefs and wrecks     | a few per section |
| Shore: palms, huts, piers, spectator boats | Beaches and islands | low |

Nothing solid (rocks, wrecks) is placed inside the corridor or within 5 m of the buoy lines. Plants inside the
corridor are fine (they don't collide).

## 9. Secrets

See [07_seabed_and_secrets.md](07_seabed_and_secrets.md). The generator reserves 3 to 6 **secret sites** per track:
places off the racing line, visible from the track, often at the end of a shortcut or behind an island.

## 10. Baking

The generated track is written into the engine's world as regions (one region per 256 m tile): the height field part,
entities for buoys, gates and decoration (instanced), and the track data (spline frames, gates, sections) as a resource.

Generation runs on a worker thread while the menu shows a loading animation. Target: under 2 s for a medium track. A
generated track can be **saved** as a normal world (for the editor and for later hand editing).

## 11. Determinism

- All generation uses integer seeded random streams (no `std` random with global state, no time).
- Floating point: the generator's output is snapped (positions to 1 cm) before use, so tiny differences between
  compilers can't change decisions.
- A test generates 100 seeds and compares a hash of the result against stored values.
