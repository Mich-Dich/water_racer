# Water

The water is both a physics input and the main visual. One rule holds everything together:

> **The surface is a pure function `surface(x, z, t)` that the CPU (physics) and the GPU (rendering) compute the same
> way.** What the player sees is exactly what the boat floats on.

## 1. Surface model

### 1.1 Waves

A sum of **Gerstner waves** (trochoidal), 4 to 8 of them:
- Each wave: direction, wavelength (1.5 to 20 m), amplitude, steepness (0 to 0.6), phase speed from deep-water
  dispersion `c = sqrt(g λ / 2π)` (the water is shallow, but using the deep-water speed looks fine and keeps it simple;
  an optional shallow factor `tanh(k·depth)` can slow waves over sandbanks).
- Amplitudes are small: a calm lagoon has a total height of 0.1 to 0.3 m, a "choppy" track up to 0.6 m.
- Wave sets per track come from the track seed and a **sea state** value (calm, light chop, choppy).

Gerstner waves move points horizontally, so the height at a given `(x, z)` needs an inverse. The physics uses 2 to 3
fixed-point iterations (start at `(x, z)`, subtract the horizontal offset, re-evaluate), which is accurate to a few mm.

`surface(x, z, t)` returns height, normal and the orbital velocity of the water at the surface (used for relative drag:
a boat on a wave crest is pushed forward a little).

### 1.2 Wakes and splashes (dynamic part)

Boats leave wakes; jumps make splashes. These are not part of the pure function. Two levels:

1. **v1: analytic wake waves.** Each boat emits a list of *wake sources* (position, time, strength) every 0.1 s. A wake is
   a short expanding ring/Kelvin-shaped bump that decays over 3 to 4 s. The surface function adds the sum of active wake
   bumps near the query point (spatial hash; at most 8 boats × 40 sources). Same code on CPU and GPU (sources in a
   storage buffer). Deterministic from the control frames.
2. **Later: a local height field** (simulated ripples around each boat, e.g. a 64 × 64 grid). Better looking, but then
   the CPU and GPU must share the grid. Only if v1 looks too poor.

### 1.3 Precision and world origin

The engine keeps world positions in f64 and regions in local frames. The wave function takes positions relative to the
**track origin** (f32 is enough: tracks are under 2 km across). Time is the race clock in seconds, wrapped every
`lcm`-friendly period (or kept as f64 on the CPU and passed as two floats to the GPU) to avoid jitter in long sessions.

## 2. Depth

- The seabed is a height field generated with the track (see [04_track_generation.md](04_track_generation.md)).
- Water level is `y = 0` everywhere. The seabed is between −2 m and −7 m in the playable area, rising to sandbanks and
  beaches (above 0) at the edges and in islands.
- The same height field is used by physics (a Jolt height field collider) and rendering (terrain mesh), and is passed to
  the water shader as a texture for depth based effects.

## 3. Look

Target: tropical clear water. You see the bottom clearly at 2 m, a bit hazy at 7 m, and colour shifts from bright
turquoise over sand to deep teal over the deeper channels.

| Effect                 | Method                                                          | Priority |
|------------------------|-----------------------------------------------------------------|----------|
| Surface geometry       | A camera centred grid (clipmap rings) displaced by the Gerstner function in the vertex shader | v1 |
| Normals                | Analytic from the waves + 2 scrolling detail normal maps        | v1 |
| Transparency + absorption | Beer–Lambert: colour = bottom colour × exp(−σ · path length), σ per channel (red absorbed most). Path length from the scene depth behind the water | v1 |
| Refraction             | Offset the read of the scene colour behind the water by the normal (screen space) | v1 |
| Reflection             | Sky cube (the renderer has one) + Fresnel; SSR later (renderer R8) | v1 sky, later SSR |
| Sun glitter            | Specular with a sharp lobe on the wave normals                  | v1 |
| Caustics               | Projected animated caustic texture on the seabed (light direction), fading with depth | v1 |
| Shore and object foam  | Where the water depth (scene depth − surface) is under ~0.3 m: foam texture. Also around buoys and gate pillars | v1 |
| Wake foam and trails   | A foam "trail" texture written along each boat's path (decal ribbon) | v1 |
| Spray                  | Particles from the hull's bow and on landing, from the prop when it breaks the surface | needs renderer R9 |
| Underwater view        | Only if a camera goes below the surface (drone close shots, capsizing): fog tint + caustics | later |
| Light shafts           | Volumetric light under water                                    | later |

The renderer does not have transparent passes with a scene colour copy yet. That is the first engine work for the water
(see [10_engine_requirements.md](10_engine_requirements.md)).

## 4. Shared code

- The wave parameters live in one struct (`water::sea_state`, per track) that is a resource in the world.
- A GLSL include (`water_surface.glsl`) and an Edax module (`water::surface`) implement the same function. A unit test
  evaluates both for a grid of points and times and checks that heights match within 1 mm (the GLSL side through a
  compute shader in a test).

## 5. Interface for the game

```
// pseudo interface
water::sample  surface_at(f32 x, f32 z, f64 t)   // height, normal, orbital velocity
f32            depth_at(f32 x, f32 z)            // water depth over the seabed at rest
void           add_wake(vec2 pos, vec2 dir, f32 strength, f64 t)
void           add_splash(vec2 pos, f32 strength, f64 t)
```

The water plugin knows nothing about boats. Buoys, debris and boats all float through the same buoyancy helper
(`water::float_body`: samples → forces), which lives in the water plugin so floating props come for free.
