# Presentation

## 1. Art direction

- **Stylized realistic:** clean shapes, saturated summer colours, real lighting (the forward+ renderer with sun shadows,
  sky, fog, exposure). Not low poly flat shading, not photoreal.
- **Readability first:** buoys and gates are the most saturated objects on screen (orange, red, green, yellow). The
  scenery uses softer colours so the course pops.
- **Water is the hero.** Most of the visual budget goes to it (see [03_water.md](03_water.md)).
- **Time of day:** morning, noon, afternoon, golden hour from the seed. Night later.
- **Boats:** a simple hull with a driver figure (seated, leans with roll, ducks on landings), number boards, the outboard
  that visibly turns with steering and tilts with trim. The motor turning is important feedback.

## 2. Race camera

The player's camera is separate from the drones (drones are for spectating).

- **Chase camera:** behind and above the boat, following the boat's *velocity direction* blended with its heading (so a
  slide shows the boat at an angle, which communicates the drift).
- Spring-damped position; the camera does *not* copy the boat's roll and only part of its pitch (horizon stays stable).
  The water bounce is visible in the boat, not in a shaking camera.
- **Speed feel:** FOV from 70° to 82° with speed; slight camera lowering at top speed.
- **Impact shake:** small and short on landings and hits, scaled by the impact; option to turn it off.
- **Alternative views:** a close chase, a bow camera (low, exciting, spray on the lens), and the drone view.
- Below the water surface the camera is never allowed (it is pushed above `surface + 0.5 m`).

## 3. Effects

- Bow spray and side sheets (particles) scaled with speed and wet fraction.
- Landing splash: ring of spray + a splash wave in the water.
- Wake trail: a foam ribbon.
- Prop wash: white water behind the motor, stronger with throttle.
- Water droplets on the camera lens in the bow view.
- Buoy hits: a small splash and the buoy dunking.

## 4. Audio

| Sound              | Driven by                                                     |
|--------------------|---------------------------------------------------------------|
| Engine             | rpm and load from the boat model: layered loops (idle, low, mid, high) cross-faded, pitch from rpm. Revs up when the prop leaves the water |
| Hull               | Slaps from per-sample impacts (wet fraction changes), hiss by speed, bigger thuds on landings |
| Water              | Spray, splashes, wake crossing                                |
| Buoys / gates      | Rubbery bump, inflated "boing" on gate pillars                |
| Drones             | Buzz near the camera                                          |
| Ambience           | Waves on the beach, seagulls, distant crowd at the start      |
| Music              | Upbeat, summery; lower in the race, louder in menus and results |

The engine has no audio yet. miniaudio through C interop is the plan from the engine guide; see
[10_engine_requirements.md](10_engine_requirements.md).

## 5. HUD

Minimal, at the screen edges:
- Top left: position (big), lap, total time, delta to best / to the boat ahead.
- Top right: minimap.
- Bottom right: speed, rpm arc, trim indicator, boost meter (if boost is in).
- Centre, only when needed: countdown, "Missed gate" with an arrow, "+1 s" pops, respawn hint.
- Next gate marker: an icon over the next gate in 3D with the distance.

## 6. Menus

- Main: Race, Time trial, Seed of the day, Free roam, Log book, Settings.
- Race setup: seed field (random button, paste code), track type, length, sea state, opponents, difficulty, preset,
  boat colour.
- The menu background is a drone shot of a live generated track with AI boats racing.
- Settings: controls (rebind), assists level, camera options, graphics, audio.
