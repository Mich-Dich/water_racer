# Race rules and flow

## 1. Modes

| Mode           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| Quick race     | Random or chosen seed, 1 to 7 AI boats, circuit or sprint                   |
| Seed of the day| The same seed for everyone each day (seed from the date). Best time stored locally; online board later |
| Time trial     | Alone against your ghost (and an optional "target" ghost). No AI            |
| Free roam      | Drive the track with no clock. Gates are off. For exploring and secrets     |
| Cup (later)    | 4 seeds in a row, points per race                                           |

## 2. Race flow

```
Menu ─► Track generation (loading) ─► Fly-over (drone camera along the track, skippable)
     ─► Grid: boats on the start pontoon, engines idle, countdown 3-2-1
     ─► Race ─► Finish ─► Spectating (drone feeds) ─► Results ─► Next / retry / menu
```

- **Start:** boats are held by a "start line" constraint until GO. Throttle held during the countdown builds rpm. A
  perfect launch window (rpm in the green zone at GO) gives a short boost; overrevving bogs the engine for 0.5 s.
- **Laps:** circuits 2 or 3 laps (from the length class), sprints 1 run.
- **Finish:** crossing the finish gate after all checkpoints. The player's boat drives on under AI control (slows down,
  circles in a finish area) while the camera goes to the drone feeds.
- **Race end:** when all boats have finished, or 30 s after the player finished if the last boat is far behind (its time
  is estimated from its distance and average speed, marked with `~`).

## 3. Gates and penalties

- Checkpoint gates must be passed in order. Passing a gate = crossing the plane between the pillars, inside the arch.
- **Missed gate:** a gate is missed when the boat is more than 40 m past its plane along the track without crossing it.
  Then:
  - The HUD shows an arrow back to the gate and a clear "Missed gate" message.
  - The player can go back and take it, or press respawn: placed at the missed gate, facing forward, at 8 m/s, plus a
    2 s time penalty.
- **Edge buoys:** hitting buoys only costs speed (physics). No time penalty: the physics is the penalty.
- **Cutting the track:** leaving the buoy lines is allowed (shortcuts exist), but checkpoint gates prevent big cuts.
- **Slalom buoys:** passing on the wrong side costs 1 s (shown as a small "+1 s" pop).

## 4. Respawn

- Hold respawn for 0.6 s (avoids accidents).
- Respawn point: the last passed gate's centre, or the last valid track position (sampled every 1 s while on track and
  upright), whichever is further along.
- Respawn places the boat 2 m above the water, upright, with speed 8 m/s along the track; ghosted (no collisions) for
  1.5 s so it can't be rammed.
- Automatic respawn offer: stuck (speed < 1 m/s while throttle > 50 % for 3 s), or out of bounds.

## 5. Positions

- Position along the track = distance along the spline of the projection of the boat onto it (the track frame lookup
  from [04_track_generation.md](04_track_generation.md)), plus lap × lap length. Ties break by last gate time.
- Checked against gates passed, so a boat in a shortcut or off track can't jump positions wrongly.

## 6. Boost (optional, decide in playtests)

Two variants to test; v1 may ship with one or none:
1. **Earned boost:** clean gate passes (through the middle third) and air time fill a meter. Boost = +30 % thrust for 2 s.
2. **Slipstream:** driving in another boat's wake behind it (but not hit by the crossing waves) gives less drag.

Variant 2 rewards using the water itself and fits the pillars better. Variant 1 is easier to read.

## 7. Results

- Table: position, name, total time, best lap, gates missed, penalties, top speed, air time.
- Buttons: retry same seed, next seed, watch replay (later), copy seed code.
- Time trial: ghost saved if it is a new best (control frames + seed + preset, a few KB).

## 8. Fairness and catch-up

- No rubber banding of physics. The AI may use light skill scaling (see [08_opponents.md](08_opponents.md)).
- All boats have the same preset choice set; AI picks presets that fit the track.
