# Godot project reference

The user wants the local Godot documentation consulted throughout development.
Use the official clone at `$HOME/Documents/godot-docs` on this Mac. It contains
Sphinx source files in reStructuredText. Consult the relevant guide and class
reference before making implementation decisions or explaining engine behavior.

## Match the engine version

Check `config/features` in `project.godot` and the editor version if available.
At setup this project targeted **4.7**. The docs working tree was **master**
(4.9 development). Use the local **origin/4.7** Git ref for this project
(reviewed at 9adca4c1c). Read it directly without switching the user's branch.
Recheck the version if the project is upgraded. If the clone or matching ref
is unavailable, use the matching version of the official Godot docs online.

```sh
docs="$HOME/Documents/godot-docs"
ref=origin/4.7
git -C "$docs" show "$ref:conf.py" | grep godot_version
git -C "$docs" grep -in -e 'move_and_slide' "$ref" -- tutorials/physics classes/class_characterbody3d.rst
git -C "$docs" show "$ref:classes/class_characterbody3d.rst"
```

## Where to look

Paths below are relative to the selected Git ref. Use `classes/class_<lowercase_name>.rst`
for signatures, default values, inheritance, signals and caveats. Check the base
class when a member is inherited. Use the topic's `index.rst` to locate examples.

- **Scene structure** — `tutorials/best_practices/scene_organization.rst`,
  `autoloads_versus_regular_nodes.rst` in the same directory, and
  `getting_started/step_by_step/signals.rst`. Keep reusable scenes self-contained.
  Let a common parent wire siblings together. Use signals for events and reserve
  autoloads for genuinely shared systems. Children receive `_ready()` before parents.
- **Scripts and data** — `tutorials/scripting/gdscript/` covers typing, exports,
  warnings and style. See `tutorials/scripting/resources.rst` and Resource for
  caching. Shared definitions can be Resources. Keep mutable progress per instance
  so changing one object does not accidentally change every copy.
- **Input** — `tutorials/inputs/inputevent.rst` and
  `tutorials/inputs/controllers_gamepads_joysticks.rst`. Use InputMap actions.
  For gameplay events that menus should intercept, consider `_unhandled_input()`.
  For multiple players, check device assignment before relying on global polling.
- **Movement and interactions** — `tutorials/physics/`, CharacterBody2D/3D and
  Area2D/3D. Call `move_and_slide()` in physics processing with velocity in units
  per second. Apply delta to acceleration, not to that velocity argument.
  Area overlap lists update on physics steps. Use entry/exit signals when appropriate.
  For 3D, check `using_jolt_physics.rst` for backend differences.
- **UI and display** — `tutorials/ui/` and `tutorials/rendering/multiple_resolutions.rst`.
  The project initially used the Mobile renderer and canvas_items with expand.
  Test anchors and containers at different aspect ratios. Verify renderer support
  in `tutorials/rendering/renderers.rst` before choosing visual effects.
- **Later work** — See `tutorials/animation/`, `tutorials/audio/`,
  `tutorials/navigation/`, `tutorials/io/saving_games.rst`,
  `tutorials/scripting/debug/the_profiler.rst`, and `tutorials/export/`.

These are reference notes. The user has not yet chosen the game's dimensionality,
scripting language, target platforms or multiplayer design.
