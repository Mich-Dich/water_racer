# Boat handling

The most important document. The boat is a single dynamic rigid body in the physics plugin (Jolt). The game adds forces
and torques every physics step from a small hydrodynamics model. Nothing is animated: lean, pitch, bobbing and planing
all come out of the model. Assists are extra forces on top, tuned per preset, and can be turned down.

## 1. Goals

- **Floats convincingly at rest.** Bobs on small waves, settles in about 2 s after a disturbance, rolls slightly when
  hit from the side.
- **Responds immediately.** Steering input changes the turn within one step (1/120 s). Throttle changes thrust at once;
  the speed follows with believable inertia.
- **Planes.** Below about 6 m/s the boat ploughs, bow high, lots of drag. Above it, the bow drops, the wetted area shrinks
  and the boat gets light and fast.
- **Carves and slides.** At speed, turning leans the boat into the turn. With hard input the stern breaks loose and
  slides; letting off the throttle or counter steering catches it.
- **Reacts to the surface.** Waves, wakes and sandbanks lift and drop the boat. Jumps happen naturally from fast boats
  over wave crests and ramps.
- **Never frustrating.** The boat does not capsize for good, does not get stuck on the bottom, and recovers from any
  landing quickly.

## 2. The boat body

| Property            | Start value          | Note                                              |
|---------------------|----------------------|---------------------------------------------------|
| Length × beam       | 4.2 m × 1.7 m        | small racing skiff                                |
| Mass                | 350 kg               | boat + driver + engine                            |
| Centre of mass      | 0.2 m above keel, 0.4 m behind middle | engine weight at the stern       |
| Inertia             | from a box of the hull's size, then scaled per axis | roll inertia lower → lively lean |
| Collider            | convex hull of the hull (or a box + a capsule for the bow) | used for boat-boat, buoys, rocks, bottom |
| Gravity factor      | 1.0                  |                                                   |
| Damping in Jolt     | 0 (linear and angular) | all damping comes from the water model         |

The rigid body is never put to sleep while racing (`allow_sleeping = false`).

## 3. Buoyancy

### 3.1 Sample points

The hull is described by a set of **buoyancy samples**: points on the hull's bottom and sides, each with an area and a
normal. About 24 to 40 samples are enough (a grid of 6 × 4 on the bottom, plus side rows). They are authored once for
the boat model (or generated from the hull mesh by the game's import step).

Per sample, every step:
1. Transform the sample to world space.
2. Ask the water for the surface height `h(x, z, t)` and the surface velocity at that point (see [03_water.md](03_water.md)).
3. Depth `d = h - y` (positive: under water). Clamp to `[0, d_max]` where `d_max` is the hull's height at that sample.
4. Buoyant force `F = ρ g · d · A_sample · k_buoyancy`, upwards, applied at the sample point.

This is a column approximation of Archimedes: cheap, stable, and good enough for a small hull. Applying it *at the
sample points* is what makes the boat roll and pitch on waves without any extra code.

`k_buoyancy` is tuned so that the boat at rest sits at its design waterline (about 0.15 m draft). Rule:
`ρ g · draft · A_total · k = m g`.

### 3.2 Why not exact submerged volume

Clipping the hull mesh against the water every step (as in the well known "boat physics" articles) gives more exact
results but costs more and is harder to keep stable. The sample method can be upgraded later without changing anything
else: the interface stays "forces at points".

### 3.3 Stability

- **Damping at the samples.** Each submerged sample also gets a damping force against its own vertical velocity relative
  to the water: `F_d = -c_heave · v_rel_y · A_sample · wet_fraction`. This is what stops endless bobbing.
- **Fixed step.** Buoyancy runs in the physics step, not per frame. The physics step for this game is **1/120 s**
  (4 steps max per frame), set in the session's `GLT::physics::settings`.
- **Clamp per step.** A sample's force is clamped so it cannot add more than a set change of vertical speed per step
  (protects against huge forces after a deep landing).

## 4. Hydrodynamic drag

Water resists motion very differently along the boat's axes. That difference *is* the handling: low drag forward, high
drag sideways (keel effect), so the boat goes where it points, and slides when that grip is overcome.

Velocities are taken relative to the water (water surface velocity from the wave model, plus current if a track has
one), in the boat's local frame: `u` forward, `v` sideways, `w` up.

| Force               | Formula (per wet fraction `s` of the hull)        | Purpose                           |
|---------------------|---------------------------------------------------|-----------------------------------|
| Forward drag        | `-(a_x u + b_x u|u|) · s`                          | top speed, coasting               |
| Lateral grip        | `-(a_y v + b_y v|v|) · s · grip(β)`                | keel; turns the boat's velocity toward its heading |
| Vertical damping    | per sample, see 3.3                               | settling                          |
| Angular damping     | `-c_roll ω_x`, `-c_pitch ω_z`, `-c_yaw ω_y` (· s)  | stops spinning, sets how lively the lean is |
| Air drag            | `-k_air · v|v|` (always)                          | small; matters in jumps           |

`s` (wet fraction) is the share of samples under water. Drag disappears in the air and comes back on landing, which is
what makes landings feel like an impact.

### 4.1 Grip curve (sliding)

`grip(β)` depends on the slip angle `β = atan2(v, u)`. It rises linearly up to a peak at `β_peak` (about 8°) and then
falls to `grip_slide` (about 0.45 of peak). Like a tyre, but softer. The fall after the peak is what lets the stern break
loose and slide; the remaining grip is what lets the player catch it.

The lateral force is applied at a point behind the centre of mass (the **keel centre**, about 0.6 m behind it). That way
lateral grip also produces a yaw torque that turns the bow into the direction of travel (weathervane effect), which is
what keeps the boat stable when going straight.

## 5. Planing

Planing is modelled as a **speed dependent lift and drag change**, not as a separate state:

- `p = smoothstep(v_plane_start, v_plane_full, u)` with about 4 m/s and 8 m/s.
- **Hydrodynamic lift:** `F_lift = k_lift · u² · s · p`, upward, applied near the middle of the hull's bottom. It raises
  the boat so that fewer samples are wet; the drag (which scales with `s`) drops by itself.
- **Pitch moment:** below planing speed a nose up torque (bow rises, "ploughing"); it fades out with `p`, so the bow drops
  when the boat gets on the plane. That bow drop is a key "feel" moment and should be strong and clear.
- **Porpoising** (rhythmic pitch oscillation at high speed) is a real effect; a little of it is good feel, too much is
  annoying. The pitch damping is the control for it.

## 6. Propulsion

An outboard motor at the stern.

- **Thrust point:** the propeller position (stern, about 0.4 m below the hull's bottom line). Thrust is applied there,
  along the motor's direction (turned by steering, see below).
- **Prop in water:** thrust only while the prop point is under the surface. Out of the water (jump, big wave) thrust drops
  to 0 and the engine *revs up* (audio). This gives the classic "engine screams in the air" moment for free.
- **Thrust curve:** `T = T_max · throttle · (1 - u / u_max_thrust)` with a floor, so thrust is highest at low speed.
- **Reverse:** throttle below 0 gives up to 40 % thrust backwards. Used for getting off rocks and turning on the spot.
- **Engine rpm** is a simulated value (spring toward a target from throttle and load); it drives audio and HUD, and a
  small torque reaction (the boat rolls a bit when you hit the throttle).
- **Boost** (optional, see [05_race_rules_and_flow.md](05_race_rules_and_flow.md)): extra thrust for a short time.

## 7. Steering

The outboard turns: the thrust vector turns with it, up to ±30°. Because the thrust point is far behind the centre of
mass, turning the motor creates a yaw torque. That is the real mechanism and it feels right: no throttle, little
steering.

Additions on top:
- **Rudder effect** of the motor's leg: a lateral force at the stern proportional to `u² · sin(steer)`, so steering also
  works when coasting at speed.
- **Steer speed:** the motor angle follows the input at a limited rate (about 240°/s), faster when returning to centre.
- **Speed sensitive range:** full ±30° at low speed, down to ±18° at top speed (the player still gets full stick travel).
- **Lean into turns:** the lateral grip force acts below the centre of mass, which by itself rolls the boat *out* of the
  turn (like a car). Racing boats lean *in*. So a **banking torque** is added: `τ_roll = -k_bank · yaw_rate · u`,
  clamped. This is the single most important "looks right" cheat.

## 8. Trim (weight shift)

The second stick axis (or keys) moves the driver's weight forward and back and trims the motor:

- **Trim down / weight forward:** bow down, more wetted area, more grip, tighter turns, lower top speed.
- **Trim up / weight back:** bow up, less wetted area, less drag, higher top speed, looser turns; in the air it pitches
  the nose up.
- Implemented as a shift of the centre of mass offset (± 0.3 m) plus a small change of the thrust angle. In the air it is
  a pitch torque (air control).

Trim is optional to finish a race, but it is the main skill tool: trim down into corners, trim up on straights, level
for landings.

## 9. Contact with the world

| Contact              | Behaviour                                                              |
|----------------------|------------------------------------------------------------------------|
| Seabed (sand)        | Normal Jolt contact with high friction, plus a strong drag while the hull touches. The track corridor is always at least 2 m deep, so this only happens off track. |
| Rocks                | Jolt contact, restitution 0.3. A bump, not a wall of death.           |
| Buoys                | Buoys are light dynamic bodies on a tether (see [04_track_generation.md](04_track_generation.md)). Hitting one pushes it away and costs a little speed. |
| Gate pillars         | Inflated: soft, bouncy (restitution 0.6, low mass ratio clamp). Never stop the boat dead. |
| Other boats          | Jolt contact; mass is equal, so bumping is fair. Each boat also leaves a wake (waves) that others feel. |
| Beaching (sandbank top above water) | The boat slides on its hull with high friction; reverse gets it off. Respawn is offered after 3 s stuck. |

## 10. Assists

All are forces or torques on top of the model; each has a strength per preset and a global "assist level" option.

| Assist              | What it does                                                         | Default |
|---------------------|----------------------------------------------------------------------|---------|
| Self righting       | Torque toward upright, grows with tilt beyond 35°. A boat on its side flips back in under 1 s. | on |
| Capsize recovery    | If upside down for 1.5 s: lift and turn upright over 0.5 s (animated reset, no menu). | on |
| Air control         | Pitch (trim axis) and small yaw/roll (steer) torque in the air, so landings can be lined up. | medium |
| Landing help        | On touchdown, if the boat is within 20° of level, the vertical impact is softened and forward speed is kept. | medium |
| Slide catch         | When slip angle exceeds peak and the player counter steers, grip recovers faster. | low |
| Heading hold        | When going straight with no input, a small yaw torque cancels drift from waves. | low |
| Speed floor on plane| Once planing, small bumps can't drop the boat off the plane. | low |

## 11. Input

| Action          | Gamepad                 | Keyboard        |
|-----------------|-------------------------|-----------------|
| Throttle        | Right trigger (analog)  | W / Up          |
| Reverse / brake | Left trigger            | S / Down        |
| Steer           | Left stick X            | A D / Left Right |
| Trim            | Left stick Y (or right stick Y) | Shift / Ctrl, or Q E |
| Boost           | A / Cross               | Space           |
| Respawn         | hold Y / Triangle       | hold R          |
| Look back       | Right stick click       | C               |
| Camera          | Right stick             | mouse           |

Keyboard steering is digital: it is ramped (0 → full in 0.12 s, back in 0.08 s) so the boat doesn't twitch.

The boat consumes one **control frame** per physics step: `throttle`, `steer`, `trim`, `boost`. Player, AI and replays
all produce the same control frames. That keeps AI fair, makes ghosts and replays a list of control frames plus a seed,
and keeps network play possible later.

## 12. Presets

The same model, different numbers.

| Preset   | Character                                 | Main changes                                    |
|----------|-------------------------------------------|-------------------------------------------------|
| Grip     | Planted, precise, forgiving               | higher `grip_slide`, stronger heading hold      |
| Drift    | Stern slides easily, fast if controlled   | low `β_peak`, low `grip_slide`, strong slide catch |
| Heavy    | Smooth over chop, slow to change direction| mass 450 kg, higher inertia, more pitch damping |
| Light    | Fast, jumpy, nervous                      | mass 280 kg, less damping, more air time        |

## 13. Tuning workflow

The tuning is where most of the time of the project should go. So it gets tools early:

- **All parameters in one asset** (`content/boats/skiff.boat`, text, reflected). Hot reload: saving the file changes the
  running boat.
- **Inspector panel** for the boat component, with live sliders while driving (the editor's play mode).
- **Debug drawing** (the engine's gizmo debug draw): samples (green dry, blue wet, size = force), thrust vector, lateral
  force at the keel centre, velocity, slip angle, wet fraction, planing factor `p`.
- **Telemetry graph** (last 10 s): speed, slip angle, wet fraction, pitch, roll, rpm, input. Exportable as CSV.
- **Test lake**: a flat, large, 4 m deep area with a slalom, a circle of buoys, a ramp, a wave machine (adjustable
  amplitude) and a timing line. Fixed seed. All tuning happens here before any track generation exists.
- **Feel checklist** (run after every big change):
  1. Drop the boat from 1 m: it settles in under 2 s with no more than 2 visible bounces.
  2. Full throttle from rest: on the plane in 2 to 3 s, bow drop clearly visible.
  3. Top speed reached in about 8 s; top speed about 22 m/s (≈ 80 km/h) for the grip preset.
  4. Full lock at top speed: leans in 10° to 15°, turn radius about 25 m, stern starts sliding with trim up.
  5. Hairpin at 10 m/s with lift and power: 180° in under 3 s.
  6. Wave of 0.4 m at speed: small hop, no capsize.
  7. Jump off a 1 m ramp at top speed: lands within 20° of level without input; with input, a clean landing.
  8. Side impact by another boat: rolls, recovers, keeps going.

## 14. Physics step order (per fixed step)

1. Read the control frame for the step.
2. Update steering angle, trim and rpm (rate limited).
3. Sample the water at the buoyancy samples, the keel centre and the prop.
4. Add buoyancy + damping per sample, drag, lift, thrust, rudder, banking, trim, assists.
5. Jolt steps.
6. Read back state (wet fraction, contact events) for audio, effects and the camera.

Forces have to be added **inside each fixed step**, not once per frame. See [10_engine_requirements.md](10_engine_requirements.md):
the physics plugin needs a pre-step hook, force-at-point and torque.
