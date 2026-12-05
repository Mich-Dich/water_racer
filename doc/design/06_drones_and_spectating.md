# Drones and spectating

Every boat has a drone that follows it. The drones exist in the world: small quadcopters you can see over the other
boats. They are the in-world reason for every camera that is not the player's own: the spectator feeds, the fly-over
before the start, the finish shots and replays.

## 1. The drone

- A small model (about 0.5 m) with spinning rotors, a coloured light in the boat's colour, and a gimbal camera.
- **Not a physics body** for collisions with boats (it flies above them). It is a kinematic entity driven by a steering
  model, so its motion looks like flying (lag, banking), not like a camera rig.
- It avoids terrain (islands, palms, rocks above water) with a few ray casts and stays above 2 m over the water.
- Sound: a soft buzz, audible only when close (fly-by moments).

## 2. Motion model

The drone has a position and velocity and flies toward a **target point** with a critically damped spring plus a max
speed and max acceleration. It banks (roll) with its lateral acceleration, which looks like real drone flight.

The camera on the gimbal looks at a **look target** with its own spring (slower), so the image is smooth even when the
boat bounces.

## 3. Shot types

The drone picks a shot; each defines the target and look target relative to the boat and the track.

| Shot        | Target point                                              | Look at                    |
|-------------|-----------------------------------------------------------|----------------------------|
| Chase       | 9 m behind, 4 m up, along the boat's *velocity* (not heading, so slides show) | Boat + 15 m ahead |
| High chase  | 15 m behind, 10 m up                                       | Boat + 25 m ahead          |
| Side track  | 12 m to the side (outside of the current turn), 3 m up    | Boat                       |
| Top down    | 25 m above                                                | Boat, rotated with the track |
| Fly-by      | A point on the track ahead; the drone waits there and pans as the boat passes | Boat |
| Low water   | 1 m above the water, ahead of the boat, flying backwards  | Boat                       |
| Orbit       | Circle around the boat (finish area)                       | Boat                       |

## 4. Auto director

When a feed is not controlled by the viewer, the drone's **director** picks shots:
- Default chase; switch every 6 to 12 s.
- Before a jump section → low water or side track (jump shots).
- Before a hairpin → top down or high chase.
- When another boat is within 15 m → side track framing both (battle shot).
- After finishing → orbit.
- Never switch during a jump or a collision; never switch to a shot that needs a position blocked by terrain.

## 5. Spectator screen

Opens when the player finishes (and from the pause menu in free roam / after a crash out, later).

```
┌───────────────────────────────┬──────────────┐
│                               │  feed 2      │
│        main feed              ├──────────────┤
│   (selected racer)            │  feed 3      │
│                               ├──────────────┤
│                               │  feed 4      │
├───────────────────────────────┴──────────────┤
│  Positions ▸ 1 Ana  2 You ✓  3 Bo  4 ...   minimap │
└──────────────────────────────────────────────┘
```

- **Main feed:** the selected racer, full quality.
- **Side feeds:** 3 smaller feeds at lower resolution and lower update rate (e.g. 30 Hz, half resolution).
- **Selection:** left/right cycles racers; a button swaps a side feed into the main view; "auto" mode lets the director
  pick the most interesting racer (closest battle, about to finish, big jump coming).
- **Shot control:** the viewer can lock a shot type for the main feed (chase, side, top down, free).
- **Free drone:** the viewer can take control of a drone and fly freely (twin stick). Good for exploring the track and
  looking at secrets while waiting.
- **Overlay per feed:** racer name, position, speed, gap to the racer ahead, a small "LIVE" tag and drone ID (it's a
  drone feed: slight lens look, timestamp, maybe a little compression grain as a style choice).
- **Minimap:** track outline, all boats, the selected one highlighted.

## 6. Other uses

- **Fly-over:** before the start, a drone flies the track (a spline offset above it) while the track name, seed and
  difficulty are shown.
- **Finish cam:** the player's own drone does a short orbit when crossing the finish line before the spectator screen.
- **Rear view:** during the race, "look back" switches to the player's drone looking backwards from the front.
- **Replays (later):** replays are just control frames re-simulated; the drones re-fly and the director re-cuts.
- **Photo mode (later):** a free drone, paused simulation.

## 7. Rendering cost

Up to 4 views at once (1 main + 3 small). The renderer already has several views (the editor uses 7). The side feeds:
- render at 1/4 of the screen area each and at half rate (alternate frames),
- skip expensive passes (SSAO off, simpler water: no refraction, lower wave detail, fewer decoration instances),
- share shadow maps where possible (same sun, cascades fit the main camera only; side feeds use a coarse cascade).

Only active feeds render. During the race (one main camera) the drones fly but don't render anything.
