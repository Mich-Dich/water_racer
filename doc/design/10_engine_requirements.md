# Engine requirements

What the game needs from Gluttony, what already exists (as of 2026-12-05), and how the game is split into plugins.

## 1. What exists

| Area        | State                                                                          |
|-------------|--------------------------------------------------------------------------------|
| Project     | `project.edp` + `content/` layout, launcher, editor with play modes            |
| World       | ECS, regions with local frames and f64 world positions, persistence            |
| Physics     | Jolt package (double precision) + physics plugin: colliders (box, sphere, capsule, cylinder, mesh), rigid bodies (still, kinematic, dynamic), contacts, rays, overlap, `add_force`, `add_impulse`, `set_velocity`, `velocity_of` (linear + angular) |
| Rendering   | Forward+ with materials, shadows, sky cube, exposure, SSAO, height fog, several views, instance culling |
| Assets      | Asset registry, mesh import (assimp), mesh optimizer, material system          |
| Tools       | Inspector, outliner, gizmo debug draw, profiler / tracing                      |
| Input       | Input config and templates                                                     |

## 2. Gaps

### 2.1 Physics (needed for milestone 0, blocking)

1. **Per-step forces.** Today forces are added between passes, and a pass runs up to 4 fixed steps. Buoyancy has to be
   computed **every fixed step** from the body's current pose. Needed: a **pre-step hook** on the simulation (a callback
   or an interface the game registers, called before each fixed step with the step's dt), with access to body state
   inside it. Jolt supports this through a `PhysicsStepListener`.
2. **Force at a point** (`add_force_at(entity, force, world_point)`) and **torque** (`add_torque`). Buoyancy samples,
   thrust and keel force all act at points.
3. **Body state read** inside the step: position, rotation, linear and angular velocity, and **velocity at a point**.
4. **Centre of mass offset and inertia override** on `rigid_body` (the boat's CoM is low and aft; trim moves it).
5. **Height field collider** (`collider` shape `height_field`) for the seabed. Jolt has `HeightFieldShape`.
6. **Tethers:** a distance or spring constraint between a body and a fixed world point (buoys, gate pillars). Jolt has
   `DistanceConstraint` with spring settings. The Jolt package already has joints; they need a component in Gluttony.
7. **Fixed step setting per session:** exists (`settings.fixed_step`); the game sets 1/120.
8. **Transform interpolation** for rendering between physics steps (listed as not done in the physics plugin). Without
   it the boat jitters at high refresh rates.

### 2.2 Rendering

1. **Transparent pass with scene colour and depth copy** (for refraction and absorption). The renderer roadmap has glass
   at R7; water needs the same base.
2. **Water surface material/pass:** clipmap grid, vertex displacement from the shared wave function (needs a way for a
   plugin to provide a shader include and a storage buffer for wake sources).
3. **Terrain from a height field** with material blending (sand, grass, rock, coral).
4. **Caustics projection** on opaque surfaces under water (a light cookie / projected texture in the forward shader,
   masked by depth below the surface).
5. **Particles** (R9) for spray and splashes.
6. **Render to texture views** with per-view settings (feature toggles, resolution, update rate) for drone feeds.
7. **Foliage/instance sway** in the vertex shader (plants).
8. **Decals or ribbons** for wake foam trails.
9. **SSR** (R8) improves water reflections; the sky cube is enough at first.

### 2.3 Other

1. **Audio:** none yet. A sound plugin on miniaudio (engine guide step 8): 3D sources, loops with pitch/volume control,
   one-shots, a mixer with buses (engine, effects, music, ambience).
2. **Gamepad input** with analog triggers and sticks, dead zones, rumble (landing and hits).
3. **Game UI:** HUD and menus. The editor UI exists; the game needs a runtime UI layer (could reuse the same widgets
   with a game style).
4. **Procedural content into regions** at run time (the track generator writes entities and a height field into a world
   that isn't saved, or saves it on request).
5. **Splines:** a small spline module (Catmull–Rom, arc length resampling, closest point query). Could go into
   `std::geometry` or the game.
6. **Deterministic random:** a seeded PRNG with streams (PCG or xoshiro) that doesn't use global state.

## 3. Plugin split

Like the engine's existing plugins: reusable parts as engine plugins, game specific code in the game.

| Plugin / module           | Reusable | Content                                                       |
|---------------------------|----------|---------------------------------------------------------------|
| `plugin/water` (Gluttony) | yes      | Sea state resource, surface function (Edax + GLSL), wake sources, floating helper (`float_body` with samples), water rendering pass |
| `plugin/terrain` (Gluttony) | yes    | Height field component: collider + render mesh + material blend |
| `plugin/audio` (Gluttony) | yes      | miniaudio based sound                                         |
| `water_racer` game plugin | no       | Boat model, track generator, race rules, AI, drones, HUD, menus |

Inside `water_racer`:
```
water_racer/
  project.edp
  content/
    boats/skiff.boat          tuning (text, hot reload)
    boats/skiff.mesh, ...
    track/biomes/lagoon.biome palettes and scatter rules
    secrets/                  meshes + the secret table
    config/input.cfg
  src/
    boat/       hull samples, hydrodynamics, propulsion, assists, control frames
    track/      layout, spline, sections, seabed, markers, decoration, secrets, bake
    race/       rules, gates, positions, respawn, modes, ghosts
    ai/         racing line, speed profile, controller
    drone/      flight model, shots, director, spectator screen
    ui/         HUD, menus, log book
  doc/design/   these documents
```

## 4. Components (first draft)

| Component         | Fields (short)                                                           |
|-------------------|--------------------------------------------------------------------------|
| `boat`            | preset asset, current control frame, steer angle, trim, rpm, wet fraction, planing factor |
| `float_samples`   | list of local points with area and normal (from the water plugin)        |
| `boat_controller` | source: player index / AI / replay                                       |
| `racer`           | name, colour, lap, next gate, position, finish time, penalties           |
| `drone`           | followed entity, shot, director state, view handle                       |
| `buoy`            | kind (edge left/right, slalom, turn marker), anchor point                 |
| `gate`            | index, plane, width                                                      |
| `secret`          | kind, found flag                                                         |

Resources: `track` (spline frames, sections, gates, seed), `race` (mode, state, clock, results), `sea_state` (water
plugin).
