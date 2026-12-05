# Opponents (AI)

AI boats drive with **the same physics and the same control frames** as the player. They only decide inputs. That keeps
races fair, means every tuning change to the boat applies to the AI too, and makes the headless track validation
possible.

## 1. Racing line

- Computed once per track from the spline: a minimum curvature line inside the track width (iterative smoothing within
  the edges, keeping 4 m from the buoys), then gates are forced as waypoints (through their middle).
- A **speed profile** along the line: from curvature and the boat's tuned grip (`v_max = sqrt(a_lat · r)`), then forward
  and backward passes for acceleration and braking limits. Calibrated by letting a boat drive the test lake's circles at
  increasing speeds and recording the grip limit per preset.

## 2. Controller

Per AI boat, every step:
1. **Look ahead** on the line: a point at distance `L = 8 m + 0.8 s · speed`.
2. **Steer:** a PD controller on the angle between the boat's velocity direction and the direction to the look ahead
   point (velocity, not heading, so it handles slides).
3. **Throttle:** compare the speed with the profile's speed at a point ~1.5 s ahead; lift or reverse to slow down.
4. **Trim:** from the profile: down in corners, up on straights, level before jumps.
5. **Avoidance:** if another boat is ahead within 15 m and slower, shift the target line left or right (choose the side
   with more room and the inside of the next turn). Don't steer into boats beside you.
6. **Recovery:** stuck or off line by more than half the track width → steer back to the nearest line point; respawn
   with the same rules as the player.

## 3. Skill

Each AI racer has a skill profile (0 to 1) that changes:
- **Line accuracy:** noise added to the target line (smooth noise, not jitter).
- **Speed margin:** the fraction of the profile speed it aims for (0.85 to 1.0).
- **Reaction delay:** 0 to 0.25 s on input changes.
- **Mistakes:** a small chance per section to take a corner too fast or miss a slalom side.
- **Shortcuts:** high skill AIs use shortcuts sometimes.
- **Boost / launch use.**

Difficulty settings pick the skill range of the field (easy 0.2–0.5, normal 0.4–0.75, hard 0.7–1.0).

**Light catch-up (option, default on for easy and normal):** an AI far ahead of the player gets a slightly lower speed
margin, one far behind a slightly higher one, within its skill range. No extra thrust, no physics changes.

## 4. Personalities

Racers get names, colours and small biases: an aggressive one blocks the inside, a careful one never shortcuts, a
"drifter" uses the drift preset. Mostly flavour, and it gives the spectator feeds stories to follow.
