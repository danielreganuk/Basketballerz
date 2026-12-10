# Basketballerz

A basketball game built with **Godot 4.4+** and **GDScript**. This file is the source of truth for how code is written in this repo. Cursor rules in `.cursor/rules/` mirror it.

## Project status
- Engine: Godot 4.x (see `config/features` in `project.godot`). Renderer: Forward+ (switch to Mobile/Compatibility if targeting web/low-end).
- Language: statically typed GDScript. No C# unless decided otherwise.
- Godot is **not** guaranteed to be on PATH. Check with `godot --version`; if missing, ask the user for the executable path rather than guessing.

## Commands
Replace `godot` with the full executable path if needed.
- Open editor: `godot --editor --path .`
- Run game: `godot --path .`
- Headless script/parse check: `godot --headless --path . --check-only --script res://path/to/script.gd`
- Import assets / validate project loads: `godot --headless --path . --import --quit`
- Run tests (GUT, once installed in `addons/gut`): `godot --headless --path . -s addons/gut/gut_cmdln.gd -gdir=res://tests -gexit`
- Lint/format (gdtoolkit, `pip install gdtoolkit==4.*`): `gdlint scripts/ tests/` and `gdformat scripts/ tests/`

After editing GDScript, run the import/parse check if Godot is available and report any errors. Never claim a scene "works" without having run it; say so if you couldn't.

## Directory layout
```
scenes/        .tscn files, grouped by kind: actors/, ui/, levels/
scripts/       .gd files; autoload/ (singletons), components/ (reusable nodes), resources/ (custom Resource classes)
resources/     .tres data files (stats, configs, themes)
assets/        raw art/, audio/, fonts/ (no code here)
tests/         GUT tests, mirror scripts/ structure
addons/        third-party plugins only
```
- A scene and its main script share a name and live together or in parallel folders: `scenes/actors/player.tscn` ↔ `scripts/actors/player.gd` (or the script sits next to the scene if the team prefers; be consistent).
- Never put project files inside `.godot/` (generated, git-ignored).

## Naming conventions
| Thing | Style | Example |
|---|---|---|
| Files, folders | `snake_case` | `ball_handler.gd`, `main_menu.tscn` |
| `class_name`, nodes in scene tree | `PascalCase` | `BallHandler`, `ScoreLabel` |
| Functions, variables | `snake_case` | `func pass_ball()` |
| Private members/methods | leading `_` | `_cooldown`, `_update_aim()` |
| Constants, enum values | `CONSTANT_CASE` | `MAX_SPEED`, `State.DRIBBLING` |
| Enum names | `PascalCase` | `enum State { IDLE, DRIBBLING }` |
| Signals | `snake_case`, **past tense** | `scored`, `ball_picked_up` |
| Booleans | `is_`/`has_`/`can_` | `is_airborne` |
| Input actions | `snake_case` | `move_left`, `shoot` |

## GDScript style (enforced)
- **Static typing everywhere**: typed vars, params, and return types. Use `:=` only when the type is obvious from the right-hand side. Never leave `func foo(x):` untyped. The project raises untyped/unsafe warnings; treat them as errors.
- Tabs for indentation. Max line length 100. Two blank lines between functions.
- Code order in a script: `@tool` → `class_name` → `extends` → doc comment (`##`) → signals → enums → constants → `@export` vars → public vars → private vars → `@onready` vars → `_init`/`_ready`/`_process`/`_physics_process` → public methods → private methods → signal callbacks (`_on_<node>_<signal>`).
- Use `##` doc comments for public API; `#` only for non-obvious *why*. No commented-out code.
- Prefer `StringName` (`&"action"`) for hot-path names; use typed arrays (`Array[Player]`) and typed dictionaries (`Dictionary[String, int]`, 4.4+).
- Use `@export` (with `@export_range`, `@export_group`) for designer-tunable values rather than hard-coding. No magic numbers; name them as constants or exports.
- Use `@onready var x: Sprite2D = %Sprite` with **unique names (`%Name`)** or `$Path`, typed. Do not fetch nodes with `get_node()` in `_process`.
- Use `await` and `Signal`s; never busy-wait. Use `Tween` (`create_tween()`) for animation of properties, `Timer` nodes or `get_tree().create_timer()` for delays.
- `assert()` for programmer-error invariants; `push_error()` / `push_warning()` for recoverable problems. No bare `print()` left in committed code (use a debug flag or remove).
- Use `is_instance_valid()` before touching nodes that may have been freed; use `queue_free()`, never `free()` on in-tree nodes.
- Avoid `get_parent()` chains and `get_tree().root.get_node(...)` paths.

## Architecture principles
1. **Scenes are the unit of reuse.** Build small, self-contained scenes that work when run alone (F6). A scene must not assume what its parent is.
2. **"Call down, signal up."** A parent may call methods on children; children emit signals and never reach up to the parent or siblings. Wire cross-node connections in the parent or via an event bus.
3. **Composition over inheritance.** Prefer small component nodes (`HealthComponent`, `HitboxComponent`, `BallHandler`) attached as children over deep `extends` chains. Inheritance depth ≤ 2.
4. **Data in Resources.** Player stats, team rosters, difficulty, tuning values: custom `Resource` classes (`class_name PlayerStats extends Resource`) with `@export` fields, saved as `.tres`. Treat shared resources as immutable at runtime; call `.duplicate()` before mutating per-instance.
5. **Autoloads sparingly.** Only for truly global services (e.g. `EventBus`, `GameState`, `AudioManager`, `SceneManager`, `Settings`). Autoloads must not depend on a particular scene. Do not put gameplay logic that belongs on a node into an autoload.
6. **Event bus for decoupled global events**: a `EventBus` autoload containing only typed signals (no logic), e.g. `signal score_changed(team: int, points: int)`.
7. **State machines** for characters/game flow: an `enum State` plus `match`, or node-based states when states grow complex. No boolean-flag soup.
8. **Separate logic from presentation**: game rules (scoring, shot probability, clock) in plain `RefCounted`/`Node` scripts that can be unit-tested without a scene; visuals/audio react to signals.
9. **Don't hand-edit `.tscn`/`.tres` for anything non-trivial.** They're text, but ids and sub-resource references are easy to corrupt. Small, careful edits (property values, script paths) are OK; structural changes should be done in the editor or via a script. Never change `uid://` values by hand.
10. Keep `project.godot` edits minimal and deliberate (input map, autoloads, layers, display); they are easy to merge-conflict.

## Physics, input, and game loop
- Movement/physics code goes in `_physics_process(delta)`; visuals/UI in `_process(delta)`. Always multiply by `delta`. Never use frame-rate-dependent logic.
- Use `CharacterBody2D`/`3D` for controlled actors, `RigidBody` for the ball (apply forces/impulses in `_integrate_forces`, don't set `position` directly on a rigid body), `Area` for hoops/zones/triggers.
- Name and use **physics layers/masks** (defined in `project.godot` `[layer_names]`); never leave everything on layer 1 with mask 1. Document new layers there.
- Input: define actions in the Input Map and use `Input.get_vector()`, `Input.is_action_pressed(&"shoot")`. Never hard-code keycodes in gameplay. Handle discrete events in `_unhandled_input(event)` (so UI can consume input first), and support gamepad as well as keyboard from the start.
- Avoid `get_node()`/`find_child()`/group lookups per frame; cache references. Use groups (`add_to_group`) for loose categories (`"players"`, `"hoops"`).
- Pause with `get_tree().paused`; set `process_mode` on nodes that must run while paused (menus) or stop (gameplay).
- For fixed gameplay tuning (jump arc, shot power) expose exports and test by playing, not guessing.

## Performance
- Don't allocate in hot loops (`_process`/`_physics_process`): reuse arrays/vectors, avoid creating nodes per frame. Pool frequently spawned nodes (particles, popups).
- Prefer signals/timers over polling. Disable processing (`set_process(false)`) on idle nodes.
- Use `preload()` for constant resource paths known at parse time, `load()`/`ResourceLoader.load_threaded_request()` for large or dynamic scenes.
- Use `MultiMeshInstance`, `TileMapLayer`, atlas textures, and `Sprite` batching rather than hundreds of individual heavy nodes. Profile with the editor's Profiler/Monitors before optimizing.

## Assets and imports
- Commit `.import` files and `.uid` files (Godot 4.4+); do **not** commit `.godot/`.
- Pixel art: set import Filter to *Nearest*, disable mipmaps, project stretch mode `canvas_items` (set per project). Audio: WAV for short SFX, OGG for music/loops.
- Keep source files (Aseprite, PSD, Blender) out of `assets/` or in a clearly separate `art_source/` folder excluded from export.
- Large binaries: consider Git LFS before the repo grows.

## UI
- Build UI with `Control` nodes, containers (`VBoxContainer`, `MarginContainer`, …) and anchors, not absolute positions. Use a shared `Theme` resource for fonts/colors/styleboxes. Make UI scenes independent of game state; they bind to signals/`GameState`.
- All user-visible strings via `tr("KEY")` once localization is set up.

## Testing
- Use GUT (`addons/gut`) for unit tests; tests live in `tests/` and are named `test_<subject>.gd`, functions `test_<behavior>`.
- Test rules/logic scripts (scoring, clock, stat math, state transitions) headlessly. Scene/feel behavior is verified by running the game.
- Keep logic testable: pass dependencies in rather than reaching for autoloads inside pure logic.

## Version control
- Small, focused commits with imperative messages (`Add shot arc preview`). Don't commit `.godot/`, exports, or secrets.
- `.tscn`/`.tres` are text and diff well; avoid editor churn (accidental node reorder, resaving untouched scenes). Review scene diffs before committing.
- Branch off `main`; one feature per branch.

## Working rules for Claude
- Read the existing script and scene before changing them. Match surrounding style.
- Prefer the smallest change that solves the problem; don't refactor unrelated code or add speculative abstractions.
- When adding a feature, state which scenes/scripts/resources/input actions/autoloads/layers it touches.
- If a change requires editor work (assigning a script to a node, connecting a signal, setting an import option, building a scene), say exactly what to do in the editor, or do it by careful text edit if it is simple.
- Before adding an autoload, plugin, or new top-level directory, ask.
- Don't invent Godot API. If unsure whether a method/property exists in the targeted Godot version (4.x APIs differ from 3.x: e.g. `@export`, `@onready`, `CharacterBody2D`, `super()`, `Signal.connect(callable)`), say so or check the docs: https://docs.godotengine.org/en/stable/
- Do not use Godot 3 syntax (`export var`, `onready var`, `yield`, `KinematicBody2D`, `connect("sig", self, "method")`).
