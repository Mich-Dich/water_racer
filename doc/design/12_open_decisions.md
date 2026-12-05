# Open decisions

Choices that are not made yet. Each has a suggestion; most should be decided by playtesting.

| # | Decision                                   | Options                                              | Suggestion                          |
|---|--------------------------------------------|------------------------------------------------------|-------------------------------------|
| 1 | Boost                                      | none / earned meter / slipstream                     | Try slipstream first (uses the water); fall back to none |
| 2 | Boat class                                 | outboard skiff / jet ski / hydroplane                | Outboard skiff: the turning motor is clear feedback |
| 3 | Penalty for missed gates                   | go back / respawn + time / disqualify                | Go back or respawn + 2 s            |
| 4 | Buoys as physics bodies or static          | dynamic tethered / static soft colliders             | Dynamic tethered (it's fun to hit them); static if too costly |
| 5 | Wake simulation                            | analytic wake sources / local height field           | Analytic first                      |
| 6 | Physics step                               | 1/60 / 1/120                                          | 1/120 for the boat; check cost with 8 boats + buoys |
| 7 | Buoyancy method                            | sample columns / clipped hull volume                 | Sample columns                      |
| 8 | Track crossing (bridges, over/under)       | never / later                                        | Never in v1                         |
| 9 | Laps per circuit                           | fixed 3 / by length                                  | By length (target 2–4 min per race) |
| 10| Secret detection                           | proximity + view / stop over it / photo with drone   | Proximity + view; photo mode later as a bonus |
| 11| Multiplayer later                          | split screen / network / both                        | Split screen first (no netcode); keep control frames deterministic for network |
| 12| Game UI                                    | reuse editor widgets with a game style / separate UI | Reuse the editor's UI with a game theme |
| 13| Spline and PRNG location                   | std / Gluttony core / game                           | PRNG streams and splines in std (useful everywhere) |
| 14| Name of the game                           | "Water Racer" (working title)                        | Decide later                        |
