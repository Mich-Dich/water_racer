# Water plugin (`water`)

Squares of ocean for Gluttony, made to look a bit like Sea of Thieves' water: wind waves on a rolling swell, glowing
crests, foam, turquoise shallows with caustics, and a proper look from under the surface. One draw per square, detailed
where the camera is, the same surface on the CPU for whatever floats on it. An extension (no target); it runs
wherever it was built.

## Using it

Put a `water::ocean` ("Ocean" in the Inspector) on an entity with a transform:

```edax
ctx.world.spawn(GLT::render::transform{ .world = std::math::mat4x3::translation(std::math::vec3::make(0.0, 0.0, 0.0)) },
    water::ocean{ .size = 2048.0, .wind_speed = 9.0, .swell_height = 0.8 });
```

The square is centred on the entity, at its height (the water level); the entity's rotation and scale are left out.

| Group | Fields |
|---|---|
| | `preset`: a ready-made sea (below); picking one sets the waves and the look |
| Area | `size` (the square's side), `detail` (the cells at the camera, rounded to a power of 2), `resolution` (cells across a ring) |
| Waves | `wind_speed`, `wind_direction`, `fetch` (how far the wind blew over water), `depth` (shallow water slows long waves), `choppiness` (how sharp the crests are), `swell_height` / `swell_length` / `swell_direction` (long rolling waves from far away), `speed` (time), `seed` |
| Look | `water_color` (deep water), `absorption` (light taken per meter, per channel: red first, so shallow water is turquoise), `glow_color` / `glow` (light through crests with the sun behind them), `sky_horizon` / `sky_zenith` (what it reflects), `roughness`, `foam` (how much), `foam_start` (how steep a crest gets before it foams), `foam_size` (the patches' and streaks' size), `caustics` |

The colours have a colour picker (a click on the swatch). The material on the ocean's entity shows the same colours
and amounts: changing them there changes the ocean (the plugin copies an edit on the material back into the ocean).

**Presets:** `open_ocean` (the defaults: deep blue, a steady wind, a long swell), `tropical` (turquoise and clear, a
light swell), `calm_lagoon` (almost still, shallow and bright), `choppy_bay` (a strong wind over a short fetch:
short steep waves and whitecaps) and `storm` (a gale, a 3 m swell, grey water). Picking one sets its values; change
any of them and the ocean says `custom`.

The plugin gives the entity its mesh (`GLT::render::geometry`, not saved) and the material `water:surface` with the
ocean's values and the sun (the first directional light), every pass, and describes every ocean to the renderer in the
world's `GLT::render::water_volumes`.

The surface on the CPU (buoyancy, a boat's hull, splashes) is `water::sample(sea, x, z, seconds)`: the height over the
water level, the normal and the water's velocity at a world point. `water::sea_of(ocean)` makes the waves;
`seconds` is the session's `water::clock` times the ocean's `speed`.

## How it works

**The mesh** (`src/clipmap`): rings of cells around the camera, each ring's cells twice as big as the ring inside it
(a geometry clipmap, 10 rings of 64 × 64 cells for a 2 km square: 0.25 m cells at the camera, 128 m at the edge). It
is made once and never moved; every vertex carries its ring and its corner of its cell, and the material's `vertex()`:

1. puts each ring on its own grid at the camera (snapped to twice its cell size, so nothing swims),
2. collapses the cells a finer ring covers and those outside the square (their corners meet: no triangles),
3. slides every other vertex near a ring's outer edge onto its neighbour, so the edge is exactly the next ring's grid
   (no cracks, no popping),
4. moves the vertex with the waves, leaving out waves shorter than about four cells there (the normals show them).

The camera's place comes from the GPU (the contract's `camera_world`), so the detail follows every camera that looks at
the water: the editor's, the game's, several views at once, with nothing to do on the CPU per frame. One draw call;
about 160,000 vertices for a 2 km square, a quarter of them collapsed.

Hardware tessellation would also put detail near the camera, but the renderer has no tessellation stage, its cost
grows with the screen and its patches still need crack fixing; the rings are cheaper, work with the engine's
materials as they are, and leave the GPU's tessellator alone.

**The waves** (`src/ocean`): 16 Gerstner waves in fixed bands from 200 m down to 1.2 m move the surface, 16 ripples
(1.2 m down to 5 cm) only the normals show. The bands are the same for every wind: a wind sea spectrum (JONSWAP: the
wind's speed and fetch) only decides how high each band's wave is, so more wind makes the long waves grow out of the
calm, it never stretches the whole pattern. They spread around the wind (the short ones more) and are slowed by the
depth (w² = g k tanh(k d)). Every wave's
wave numbers are whole numbers of waves per 4096 m, so the surface repeats across the world's tiles: the GPU
evaluates it exactly however far from the origin the camera is, and the CPU (f64) gives the same surface. The waves'
phases are worked out on the CPU every pass from the plugin's clock and passed as material values.

**The surface** (`shader/water.material`): the normal per pixel from the waves and ripples (what is too small to see
roughens the surface instead). From above: Fresnel reflection of a sky gradient and of the sun (its glitter sharpens
and blurs with the roughness), crests that glow in `glow_color` where the sun is behind them, and foam where the crests are steep and high: the
crests' steepness at that pixel (so far crests foam too) eats into a pattern of streaks along the wind with holes in
it, so foam breaks into patches instead of fading as a whole; detail smaller than a few pixels fades to its average.
The material writes its depth first (`depth_write`): only the nearest layer of the water is drawn, so a near crest
hides the water behind it at low angles. From below: inside Snell's window (48.6° around straight up) the sky shows through,
outside it the surface mirrors the water (total internal reflection). The surface only adds what it reflects and
glows; what is behind it the renderer draws.

**The water** (the renderer, from `GLT::render::water_volumes`): whatever is under the surface is coloured by how much
water the light went through: on its way down from the sun and the sky (absorbed, red first) and on its way to the
camera (absorbed, and the water's own colour where it is thick), so a sandbank 1.5 m down is turquoise and the floor
12 m down is deep blue, and the waves' caustics play on it. Where the view goes down into the water and meets nothing,
it shows deep water. Under the surface (the camera's height against the waves at its place, on the CPU) the whole view
is seen through water instead of the air's fog, and the sky through the surface above.

**Not yet:** refraction (the renderer can't hand a material the scene behind it), reflections of the real sky and of
what stands around (no reflection probes), the waterline across the lens when the camera is half under, god rays,
particles (spray), boat wakes.

## Where it lives

The plugin builds wherever it is:

- **In a project** (`<project>/plugin/water`): `edaxc build` puts `water.so` into `<project>/build/plugin`, where the
  engine runs the project's own plugins (they need no entry in `project.edp`). The engine's core comes from
  `-Dengine=<path to Gluttony/core>` or the environment variable `GLT_ENGINE_CORE`:

  ```sh
  cd plugin/water
  GLT_ENGINE_CORE=/home/mich/workspace/Gluttony/core edaxc build
  ```

- **In the engine** (`Gluttony/plugin/water`): the engine's build walks it with the other plugins (core is
  `../../core`).

## Files

| File | Content |
|---|---|
| `src/plugin.ed` | The plugin: the Inspector entry, the material, each session's clock, the oceans' meshes, values and volumes; the demo |
| `src/ocean.edh/.ed` | `water::ocean`, the spectrum, the swell and the waves, `water::sample`, the material's values, the renderer's volume |
| `src/clipmap.edh/.ed` | The rings' mesh, and the shader's choice of cells on the CPU (for the test) |
| `shader/water.material` | The material: `vertex()` places the rings and moves them, `surface()` shades |
| `test/water_test.ed` | Without a window: the waves a wind makes (the same lengths for every wind), the swell, depth, the CPU surface, one ring over every point of the square, the material's values, presets and edits on the material, the renderer's surface |

In the engine: `core/src/render/water.edh` (the volumes and `water_height`), and in forward_plus `shader/common.glsl`
(`water_path`, `through_water`, `water_caustics`), `forward.frag` and `sky.frag`.

`edaxc test` runs the test (with `GLT_ENGINE_CORE` set as above). `GLT_WATER_DEMO=1` gives a session without a camera
a camera, a sun, a sandy floor 12 m down with a sandbank and rocks, and an ocean; `GLT_WATER_DEMO_VIEW=0..7` picks the
camera (low, high, towards the sun, down at the sandbank, under water along the floor, under water up at the surface, at
the buoys, at a boat's height). `GLT_WATER_DEMO_BUOYS=n` adds n buoys (dynamic bodies with the game code's `buoy`
script, so it needs the physics plugin and the game code), `GLT_WATER_DEMO_PRESET=<name>` gives the ocean a preset,
and with `GLT_TERRAIN_DEMO=1` the terrain plugin makes the floor instead.

## Floating things on it

Each pass the plugin puts every ocean into `GLT::render::water_volumes` with its waves as they are now, and
`GLT::render::water_height` gives the surface over any point (the one that is drawn). A physics step hook can read it
and push bodies up: the game code's `buoy` script (`code/src/buoy.edh`) does that for a buoy.
