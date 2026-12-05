# Seabed and secrets

The shallow, clear water is a window. The seabed makes speed readable (things rush past under you), makes the world feel
real, and rewards curiosity.

## 1. Biomes

A track has one biome (from the seed or chosen). Each biome is a palette of seabed materials, decoration sets, shore
props and water colour.

| Biome      | Seabed                         | Water colour          | Shore / above water               |
|------------|--------------------------------|-----------------------|-----------------------------------|
| Lagoon     | White sand, seagrass, coral    | Bright turquoise      | Palm islands, huts on stilts      |
| Reef coast | Coral, rocks, sand channels    | Turquoise to deep blue| Cliffs, a lighthouse              |
| Mangrove   | Dark sand, roots, mud, leaves  | Green, less clear (visibility 4 m) | Mangrove walls, wooden walkways |
| Harbour    | Concrete, chains, debris, mussels | Grey-green         | Piers, cranes, moored boats       |
| Lake (later)| Pebbles, reeds, logs          | Clear blue-green      | Pine forest, a jetty              |

The lagoon is the v1 biome. The others are a stretch goal (most of the work is assets, the generator only needs the
palette).

## 2. Seabed content

- **Ground:** height field with a material blend (sand, seagrass, rock, coral by depth, slope and noise). Sand ripples by
  normal map.
- **Plants:** instanced, with simple vertex sway (water current), placed by the scatter. They don't collide.
- **Rocks:** a set of 8 to 12 meshes, random scale and rotation. Big ones collide.
- **Life:** fish schools (boids, simple, 20 to 50 fish as instances), a few rays gliding along the bottom, crabs on
  beaches. They flee from boats (a cheap radius check). Pure decoration.
- **Speed cues:** dense small features (grass, shells) along the corridor so the bottom streams by at speed.

## 3. Secrets

Each track has 3 to 6 **secret sites** (see track generation). A site gets one secret from a weighted table. A secret is
**found** when the player's boat (or free drone) passes within 10 m of it and it's in view, or by stopping over it.

### Secret table

| Secret                   | Rarity    | Notes                                                       |
|--------------------------|-----------|-------------------------------------------------------------|
| Small wreck (rowing boat, fishing boat) | common | Lying tilted on the sand, fish around it      |
| Anchor and chain         | common    |                                                             |
| Treasure chest           | common    | Lid half open, a glint of gold                              |
| Sunken car               | uncommon  | An old convertible, plants growing out                      |
| Old aircraft             | uncommon  | A small seaplane, one wing broken off                       |
| Big wreck                | rare      | A sailing ship's hull, parts above water in shallow spots   |
| Stone head / statue      | rare      | Half buried, mysterious                                     |
| Giant rubber duck        | rare      | Floating, not sunken, behind an island                      |
| Message in a bottle      | uncommon  | Floats; picking it up shows a short message (lore, jokes, dev notes) |
| Sunken drone             | uncommon  | One of the racing drones; "someone flew too low"            |
| Gluttony/Edax logo       | very rare | Carved into a rock or drawn by coral, a developer signature |
| Sunken racing boat       | rare      | Old model of the player's boat, with a number              |
| Submarine periscope      | very rare | Moves away when approached                                  |
| Beach volleyball net, underwater | uncommon | A beach that "sank"                               |

Rules:
- Never on the racing line, never in the corridor if it collides. Visible from the track in at least one spot (the
  generator checks with a ray from a few track frames).
- A rare secret appears in at most 1 in 5 seeds, very rare in 1 in 50. The player sees on the results screen
  "Secrets found 2/4" so they know there is more.

### Log book

- Menu page with all secret types (silhouettes for not found), with the seed where each was first found and the date.
- Finding all common ones unlocks a boat colour; rare ones unlock decals, the very rare ones a boat skin.
- Secrets found during a race count too (it's fun to spot something at 80 km/h), but free roam is the main way.

## 4. Visibility rules

- The water shader's absorption decides how far you see. Lagoon: 2 m depth = clear, 7 m = visible but blue. Objects
  deeper than ~9 m are basically invisible, which is why the playable depth is 2 to 7 m.
- At grazing angles the Fresnel reflection hides the bottom; looking down (drone top-down shots) shows it best. Secrets
  are placed where the race camera looks steeply enough (closer to the track) or at the end of a free roam detour.
