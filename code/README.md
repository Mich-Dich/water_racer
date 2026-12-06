# Game code

The scripts of this project, built into one plugin, `game` (`../build/plugin/game.so`). The engine runs it with the
plugins `project.edp` names; the editor builds it again when a file here changes and reloads it while it runs.

| Folder | Language | A script is                                                                      |
|--------|----------|----------------------------------------------------------------------------------|
| `src/` | Edax     | a class with `@GLT::script::behaviour` that implements `GLT::script::script`      |
| `c/`   | C        | a struct and its hook functions, registered with `GLT_SCRIPT_CLASS`              |
| `cpp/` | C++      | a class derived from `glt::script`, described with `GLT_SCRIPT ... GLT_END`      |

New scripts come from the Content browser (`+` › Script). Attach them to entities in the Inspector (Scripts › Add
script); their editable fields show there and are saved with the entity.

`src/scripts.edh` imports every module of `src/` so `plugin.ed` sees their classes; the editor writes it before each
build. Building by hand (`edaxc build` here) after adding a module: add its import there.

Fields:

- editable (`@GLT::script::editable`, `GLT_FLAG_EDITABLE`, `GLT_EDITABLE`): shown in the Inspector, saved with the
  entity.
- persist (`@GLT::script::persist`, `GLT_FLAG_PERSIST`, `GLT_PERSIST`): kept when the code is reloaded.
- every other field starts from the class's defaults again after a reload.

Scripts talk to each other in every language: messages (`ctx.send`, `glt_send`), calls by name (`ctx.call`, `glt_call`),
values on an entity's board (`ctx.set_value`, `glt_set_number`), and typed access between Edax scripts
(`ctx.script<T>(entity)`, `GLT::script::ref<T>`). See the engine's `core/src/script/script.edh`,
`core/include/gluttony/script.h` and `script.hpp`.

## Scripts

| Script | What it does |
|---|---|
| `buoy` (`src/buoy.edh/.ed`) | Floats its entity as a ball of `radius`. Each physics step it looks at the water once, over the ball's middle (`GLT::render::water_at`: the height and the normal): lift from the submerged part of the ball (the cap's share of the volume, `t² (3 − 2t)` with `t` the wet share of the diameter, exact on flat water), damping against moving through the water (`damping`, 1 = no overshoot), drag against sliding (`drag`), and a righting torque that turns the ball's up towards the water's normal (`lean` of it, `upright` how fast) instead of a real low center of mass. `debug` draws the forces as lines: lift blue, damping yellow, drag red, the water's normal cyan, the righting torque magenta (1 m per the buoy's weight) |

A buoy: rigid body mass 350 kg, a sphere or cylinder collider of radius 0.5, the script's defaults (radius 0.5). It
floats about two thirds under (its middle 0.1 m under the water); a lighter one rides higher (150 kg: its middle
0.17 m over the water). The script's values are in meters, after the entity's scale.
