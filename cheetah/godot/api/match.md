---
description: "API reference of Cheetah for Godot. The match, what lives in it, and how it runs."
---

# Match, entities and settings

To learn how to use this, read [What every simulated object has](../../simulated-code/simulated-scripts/members.md), [Spawning objects](../../simulated-code/spawning.md) or [Match settings](../../multiplayer/settings.md).

## Match

`class Match extends Object`

The match clock, the same on every machine:

```gdscript
Match.time_scale = 0.0          # pauses the match (0 to 1, set in simulated code)
var step := Match.delta_time    # the tick's length, scaled by Match.time_scale
var now := Match.time           # the match's scaled time in seconds
var since := Match.time_since_level_load   # ...since the match last changed scene
var tick := Match.tick          # the current tick number
Match.finish()                  # ends the match for everyone after this tick (simulated code)
```

| Property | What it is |
|---|---|
| `static time_scale: float` | The match's time scale: 0 pauses, 1 is full speed. Only simulated code can set it. |
| `static delta_time: float` | The tick's length in seconds, scaled by `Match.time_scale`. |
| `static fixed_delta_time: float` | The length of a tick and fixed step in seconds, without `Match.time_scale`. |
| `static time: float` | The match's time in seconds since it started, scaled by `Match.time_scale`. |
| `static time_since_level_load: float` | The match's time in seconds since it last changed scene (`change_scene_to_file`, `change_scene_to_packed`, `reload_current_scene` in simulated code), and since it started before the first change. Unity's `Time.timeSinceLevelLoad`, in the match's time. |
| `static fixed_time: float` | The match's time at the last fixed step in seconds. |
| `static unscaled_delta_time: float` | The tick's length in seconds, without `Match.time_scale`. |
| `static unscaled_time: float` | Seconds since the match started, without `Match.time_scale`. |
| `static tick: int` | The current tick number, counting from 0. |
| `static dt: float` | The length of a tick in seconds. |
| `static t: float` | Seconds since the match started. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `static finish() -> void` | Ends the match for everyone: this tick is its last, and what is left of the tick still runs. Only simulated code can call it. Say what the match came to in static variables with `#@match_result` above them. |
{% endversion %}

## Simulated

`class Simulated extends Object`

What simulated code and this machine's code call of the match. What runs a function is said in a comment on the line above it, in a simulated script:

```gdscript
#@simulate                                           # runs every tick (add @after(_aim) / @before(_aim) for an order)
#@on(damaged)                                        # handles a signal in the match
#@on(damaged) @local                                 # handles it on this machine, as predicted
#@on(damaged) @local @verified                       # handles it on this machine, once the server confirms it
#@on_changed(hp)                                     # runs when a field changes (with @local and @verified too)
#@command @with_ownership                            # a command its owner sends (@sender: anyone, and it is told who)
```

These are calls, in any script:

```gdscript
Simulated.send_command(arena.rename, [3])            # sends a command from this machine
Simulated.local(player.damaged, _flash)              # hears a node's signal from a script that isn't simulated
Simulated.verified(player.damaged, _score)           # ...once the server confirms it
Simulated.view(func(): ...)                          # runs once on this machine after the tick
Simulated.view_verified(func(): ...)                 # runs once the server confirms the tick
Simulated.native(Terrain.scale, heights)            # synchronous, without a running match
var made = await Simulated.worker(build, seed)       # runs a function on a worker thread of this machine
var task := Simulated.start_worker(build, seed)      # ...by a handle: task.priority, task.cancel(), task.done
Simulated.worker_priority(build, Simulated.URGENT)   # the priority of every start of a worker
for enemy: Enemy in Simulated.find_all(Enemy):       # every node of a simulated class
for scene: PackedScene in Simulated.scenes(Item):    # every scene of the project with one at its root
```

| Property | What it is |
|---|---|
| `static player_joined: Signal` | Emitted when a player joins or leaves. Write `#@on(Simulated.player_joined)` above a function that handles it in the match, and `#@on(Simulated.player_joined) @local` above one for this machine. A handler of a join takes the player, and may take whether they were in this match before: `func _join(player: int, rejoined: bool)`. |
| `static player_left: Signal` | Emitted when a player leaves. Handle it like `player_joined`. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `static tick: Signal` | The tick signal for [`SimulatedSystem`](#simulatedsystem) scripts. Connect it in `static func _ready()` with `Simulated.on(Simulated.tick, fn)`. |
{% endversion %}

| Method | What it does |
|---|---|
| `static snap(target: Variant) -> void` | Skips smoothing for an entity or a field on this tick, for example after a teleport. Simulated code only: `Simulated.snap(self)`, `Simulated.snap(other)` or `Simulated.snap(field)`. |
| `static local(source: Variant, fn: Callable) -> void` | Runs a function on this machine when a match signal is emitted, as predicted: for a script that isn't simulated, like a HUD that hears a player's signal. In a simulated script, write `#@on(damaged) @local` on the line above the function. |
| `static verified(source: Variant, fn: Callable) -> void` | Runs a function on this machine when a match signal is emitted, once the server confirms it: for a script that isn't simulated. In a simulated script, write `#@on(damaged) @local @verified` on the line above the function. |
| `static command(fn: Callable) -> _Command` | `Simulated.command(fn).dev().local()` lets this machine's console call a typed method of a script that isn't simulated. In a simulated script, write `#@command @with_ownership`, `#@command @sender` or `#@command @dev @local` on the line above the function. |
| `static send_command(fn: Callable, values: Array = []) -> bool` | Sends a command to a node, with its values in order:<br>`Simulated.send_command(arena.rename, [3])`<br>`Simulated.send_command(arena.restart)`<br>A command of a .purr file that no node is sent is of its namespace: `Simulated.send_command(Duel.restart, [3])`. |
| `static worker(fn: Callable, ...values: Array) -> Variant` | Runs a function of a simulated script on one of the game's worker threads, and gives what it returns when it is done, while this machine's frames go on. Await it in this machine's code (`_process`, a local handler, a plain script), never in simulated code:<br>`var heights: PackedFloat32Array = await Simulated.worker(build_heights, seed, 32)`<br>`` var names: Array`String` = await Simulated.worker(Terrain.biome_names, seed)   # a `static func`, from any script ``<br>The function has only what it is passed, up to eight values, and returns one. Without a match it uses an independent queue. Missing compiled code reports an error and returns null. |
| `static start_worker(fn: Callable, ...values: Array) -> SimulatedTask` | Starts a worker as `Simulated.worker` does, and gives its task at once: to hurry it, stop it, or await it later.<br>`var task := Simulated.start_worker(build_heights, seed, 32)`<br>`task.priority = Simulated.URGENT      # this start; also moves work that still waits for a thread`<br>`task.cancel()                         # one that waits never starts; one that runs stops soon`<br>`_heights = await task.done            # a later frame, with what the function returned`<br>`done` is never emitted in the frame that started the worker, so a later line that awaits it hears it; `task.finished` and `task.value` say the same to code that didn't await. What awaits a cancelled task never goes on. |
| `static worker_priority(fn: Callable, level: int) -> void` | The priority of every later start of a worker, unless a start says its own (`task.priority`). It is this machine's: call it in `_ready`, or in any of this machine's code, never in simulated code.<br>`Simulated.worker_priority(build_heights, Simulated.BACKGROUND)`<br>`` Simulated.worker_priority(Terrain.biome_names, Simulated.URGENT)   # a `static func`, from any script ``<br>A node's class's own is used first, then that of each class it extends. |
| `static view(fn: Callable) -> void` | Runs a lambda once on this machine after the tick. Simulated code only. |
| `static view_verified(fn: Callable) -> void` | Runs a lambda once on this machine after the server confirms the tick. Simulated code only. |
| `static find_all(type: Script) -> Array` | Every node of a simulated class in the match. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `static scenes(type: Script) -> Array[PackedScene]` | Every scene of the project whose root is of a simulated class, or of one that extends it, by their paths' order. The build finds them where simulated code calls this, or loads a scene by a path worked out as the game runs. |
{% endversion %}

| Method | What it does |
|---|---|
| `static rewind_3d() -> PhysicsDirectSpaceState3D` | The 3D physics world as the owning player saw it, for lag-compensated hits. Simulated code only: `var space := Simulated.rewind_3d()`. Returns null when `cheetah/max_rewind` is 0 or that time isn't kept. |
| `static rewind_2d() -> PhysicsDirectSpaceState2D` | The 2D physics world as the owning player saw it, for lag-compensated hits. Simulated code only: `var space := Simulated.rewind_2d()`. Returns null when `cheetah/max_rewind` is 0 or that time isn't kept. |
| `static native(fn: Callable, ...values: Array) -> Variant` | Runs compiled code synchronously. A packed array belongs to the caller, including every write. |

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `static position(field: Variant) -> void` | Smooths prediction corrections of a float or vector field in views. Call it at the top of `_ready()`. |
| `static absolute(field: Variant) -> void` | In the `_init` of the script that extends SimulatedInput: while another player's input is late and guessed, the guess keeps this field as it was last, however long it goes on. For where something is or which one (an aim, a weapon chosen): `Simulated.absolute(target)`. The build reads it. |
| `static dont_extrapolate(field: Variant) -> void` | In the `_init` of the script that extends SimulatedInput: while another player's input is late and guessed, the guess has this field at its default from the first tick, so a jump isn't held down for others: `Simulated.dont_extrapolate(jump)`. The build reads it. |
{% endversion %}

{% version range="[0.52.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `static precision(field: TrackedTransform, metres: float) -> void` | In the `_init` of the script that extends SimulatedInput: how fine a TrackedTransform is sent, in metres, from 0.0001 (a tenth of a millimetre, which it is without this) to 0.1: `Simulated.precision(left_foot, 0.01)`. Its rotation is coarser with it, down to about a third of a degree. The build reads it. |
{% endversion %}

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `static rotation(field: Variant) -> void` | Smooths corrections of a Quaternion or an angle in radians along the shortest turn. Call it at the top of `_ready()`. |
{% endversion %}

{% version range="[0.47.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `static match_result(value: Variant, ...more: Array) -> void` | What the match came to: static variables of this script, named at the top of `_ready()` in one call for the whole game, like `Simulated.match_result(winner, scores)`. Simulated code sets them in any tick. A finished match's result is what they were when it ended, `{"winner": ..., "scores": {...}}`, and a replay reads the same one back. |
{% endversion %}

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `static changed(field: Variant, fn: Callable) -> _Order` | Runs a function in the match when a simulated field changes. Call it at the top of `_ready()`. The function takes `()`, `(new_value)` or `(old_value, new_value)`. |
| `static changed_local(field_name: String, fn: Callable) -> void` | Runs a function on this machine when a simulated field changes, as predicted. Pass the field's name: `Simulated.changed_local("heat", _on_heat_local)`. |
| `static changed_verified(field_name: String, fn: Callable) -> void` | Runs a function on this machine when a simulated field changes, once the server confirms it. Pass the field's name: `Simulated.changed_verified("heat", _on_heat_verified)`. |
| `static on(sig: Variant, fn: Callable) -> _Order` | Runs a function in the match when a signal is emitted. Call it at the top of `_ready()`. Static systems select a node's signal with `func(p: Probe): return p.poked`. |
| `static view_call(fn: Callable) -> void` | Declares a view call at the top of `_ready()`: a local function (`_play_hit`) that simulated code calls. The call is sent with the tick, and each machine runs the function once after it, with the values it was handed. |
| `static view_call_verified(fn: Callable) -> void` | A view call that waits until the server confirms the tick. |
{% endversion %}

| Constant | What it means |
|---|---|
| `NORMAL = 0` | A worker's priority, for `Simulated.worker_priority` and a task's `priority`: urgent work starts before normal work, and background work last. |
| `URGENT = 1` | A worker that starts before the ones with normal priority. |
| `BACKGROUND = 2` | A worker that starts once nothing more urgent waits. |

### Simulated._Command

`class Simulated._Command extends RefCounted`

Says who may send a command: the result of `Simulated.command(...)`.

| Method | What it does |
|---|---|
| `with_sender() -> _Command` | Anyone sends the command, and its first parameter is who did. `#@command @sender` in a simulated script. |
| `dev() -> _Command` | Keeps the command to development builds: a release export has none of it. |
| `with_ownership() -> _Command` | Only the node's owner sends the command. `#@command @with_ownership` in a simulated script. |
| `secret() -> _Command` | Keeps the command on the server. No other player gets what it was called with, even one who sees its node. They get its results, of what they can see. In a game that hides nothing it changes nothing. |
| `local() -> void` | Lets this machine's console call the method, on this machine alone. Call it last, after [`dev()`](attributes.md#dev). |

## SimulatedComponent

`class SimulatedComponent extends Node`

Simulated data added to an entity by a child node of a simulated node. Its typed fields belong to the same entity as its parent, so you can combine several without inheritance. This machine's code (`_process`, `_ready`, view lambdas) can read them every frame.

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary` | The entity this component belongs to: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Property | What it is |
|---|---|
| `alive = false` | Whether the entity is still in the match. |
| `owner_id = 0` | The ID of the player who owns the entity, or 0 for none. |
| `is_owner = false` | Whether this machine's player owns the entity. Not for simulated code. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this component belongs to: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedIdentity

`class SimulatedIdentity extends Node3D`

A node simulated in the match. Its typed fields are match state, the same on every machine. The line above a function says what runs it in the match: `#@simulate` (every tick), `#@on(damaged)` (a signal) or `#@command @with_ownership` (its owner's machine sends it). `_process`, functions with [`@local`](attributes.md#local) and [`Simulated.view`](#simulated) run only on this machine. See addons/purr/docs/getting-started.md.

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Property | What it is |
|---|---|
| `alive = false` | Whether the entity is still in the match. A destroyed node is hidden first, since a rollback can bring it back. |
| `is_owner = false` | Whether this machine's player owns the entity. Not for simulated code. |
| `owner_id = 0` | The ID of the player who owns the entity, or 0 for none. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Method | What it does |
|---|---|
| `give_ownership(player: int) -> void` | Gives this node to `player`. Simulated code only. |
| `remove_ownership() -> void` | Removes this node's owner. Simulated code only. |

| Signal | When it happens |
|---|---|
| `tick(delta: float)` | The simulation's tick. Write `#@simulate` above a function to run it every tick. |
| `early_spawned()` | Emitted when the entity is created, before its first tick. Handle it with `#@on(early_spawned)`. |
| `spawned()` | Emitted when the entity is created or destroyed. Write `#@on(spawned)` above a function that handles it in the match, and `#@on(spawned) @local` above one for this machine. |
| `destroyed()` | Emitted when the entity is destroyed. Handle it with `#@on(destroyed)`, like `spawned`. |
| `shown()` | Emitted when this machine starts or stops showing the entity. Handle them with `#@on(shown) @local`. |
| `hidden()` | Emitted when this machine stops showing the entity. Handle it with `#@on(hidden) @local`. |

## SimulatedIdentity2D

`class SimulatedIdentity2D extends Node2D`

A 2D node simulated in the match, without a physics body. Its typed fields are match state, the same on every machine. The line above a function says what runs it in the match: `#@simulate` (every tick), `#@on(damaged)` (a signal) or `#@command @with_ownership` (its owner's machine sends it). `_process`, functions with [`@local`](attributes.md#local) and [`Simulated.view`](#simulated) run only on this machine. See addons/purr/docs/getting-started.md.

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Property | What it is |
|---|---|
| `alive = false` | Whether the entity is still in the match. A destroyed node is hidden first, since a rollback can bring it back. |
| `is_owner = false` | Whether this machine's player owns the entity. Not for simulated code. |
| `owner_id = 0` | The ID of the player who owns the entity, or 0 for none. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Method | What it does |
|---|---|
| `give_ownership(player: int) -> void` | Gives this node to `player`. Simulated code only. |
| `remove_ownership() -> void` | Removes this node's owner. Simulated code only. |

| Signal | When it happens |
|---|---|
| `tick(delta: float)` | The simulation's tick. Write `#@simulate` above a function to run it every tick. |
| `early_spawned()` | Emitted when the entity is created, before its first tick. Handle it with `#@on(early_spawned)`. |
| `spawned()` | Emitted when the entity is created or destroyed. Write `#@on(spawned)` above a function that handles it in the match, and `#@on(spawned) @local` above one for this machine. |
| `destroyed()` | Emitted when the entity is destroyed. Handle it with `#@on(destroyed)`, like `spawned`. |
| `shown()` | Emitted when this machine starts or stops showing the entity. Handle them with `#@on(shown) @local`. |

## SimulatedSystem

`class SimulatedSystem extends Object`

Match code that isn't attached to a node. Its static functions run on every node with the components they take:

```gdscript
class_name CrateSystems
extends SimulatedSystem
```

```gdscript
#@simulate @before(Stages.PHYSICS)
static func hop(crate: Crate, delta: float) -> void:
    crate.height += delta
```

```gdscript
#@on(Crate.body_entered)
static func _hit(other: Node3D, crate: Crate) -> void:
    ...
```

Order handlers with `@before(...)` or `@after(...)` and a function, a class, [`Stages.TICK`](events.md#stages), [`Stages.ANIMATION`](events.md#stages) or [`Stages.PHYSICS`](events.md#stages). `#@on(Crate.body_entered) @local` runs on this machine. Signal values come before components. `static func _process(delta: float, crate: Crate)` runs on this machine for each matching node every frame. Other static functions are helpers.

## SimulatedAnimatableBody2D

`class SimulatedAnimatableBody2D extends AnimatableBody2D`

An AnimatableBody2D simulated in the match. Simulated code moves it and it pushes dynamic bodies. Its CollisionShape2D and CollisionPolygon2D children are its shapes. See addons/purr/docs/getting-started.md.

It has everything [`SimulatedIdentity2D`](#simulatedidentity2d) has, and:

| Property | What it is |
|---|---|
| `rewind = false` | Records this body for [`Simulated.rewind_2d()`](#simulated). Needs `cheetah/max_rewind` above 0. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedAnimatableBody3D

`class SimulatedAnimatableBody3D extends AnimatableBody3D`

An AnimatableBody3D simulated in the match. Simulated code moves it and it pushes dynamic bodies. Its CollisionShape3D children are its shapes.

It has everything [`SimulatedIdentity`](#simulatedidentity) has, and:

| Property | What it is |
|---|---|
| `rewind = false` | Records this body for [`Simulated.rewind_3d()`](#simulated). Needs `cheetah/max_rewind` above 0. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

| Signal | When it happens |
|---|---|
| `joint_broke(other: Node3D, force: Vector3, torque: Vector3)` | Emitted when a joint of this body breaks, because it was pulled or turned too hard. `other` is the body it held this one to. |

## SimulatedArea2D

`class SimulatedArea2D extends Area2D`

An Area2D simulated in the match. Write `#@on(body_entered)` or `#@on(body_exited)` above the function that handles it. See addons/purr/docs/getting-started.md.

It has everything [`SimulatedIdentity2D`](#simulatedidentity2d) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedArea3D

`class SimulatedArea3D extends Area3D`

An Area3D simulated in the match. Write `#@on(body_entered)` or `#@on(body_exited)` above the function that handles it.

It has everything [`SimulatedIdentity`](#simulatedidentity) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedCharacterBody2D

`class SimulatedCharacterBody2D extends CharacterBody2D`

A CharacterBody2D simulated in the match. In simulated code, use `velocity`, `move_and_slide()`, `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()`, `get_floor_normal()` and `get_wall_normal()` as in Godot. A moving platform takes it along. It needs exactly one CollisionShape2D or CollisionPolygon2D child. See addons/purr/docs/getting-started.md.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedCharacterBody3D

`class SimulatedCharacterBody3D extends CharacterBody3D`

A CharacterBody3D simulated in the match. In simulated code, use `velocity`, `move_and_slide()`, `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()`, `get_floor_normal()` and `get_wall_normal()` as in Godot. A moving platform takes it along. Its CollisionShape3D child is its shape.

It has everything [`SimulatedIdentity`](#simulatedidentity) has, and:

| Property | What it is |
|---|---|
| `rewind = false` | Records this body for [`Simulated.rewind_3d()`](#simulated). Needs `cheetah/max_rewind` above 0. |

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedRigidBody2D

`class SimulatedRigidBody2D extends RigidBody2D`

A RigidBody2D simulated in the match, the same on every machine. Godot's own physics never moves it. In simulated code, use `linear_velocity`, `angular_velocity`, `apply_impulse`, `apply_force` and similar. Its CollisionShape2D and CollisionPolygon2D children are its shapes. See addons/purr/docs/getting-started.md.

It has everything [`SimulatedAnimatableBody2D`](#simulatedanimatablebody2d) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedRigidBody3D

`class SimulatedRigidBody3D extends RigidBody3D`

A RigidBody3D simulated in the match, the same on every machine. Godot's own physics never moves it. In simulated code, use `linear_velocity`, `angular_velocity` and `apply_central_impulse`. Its CollisionShape3D children are its shapes.

It has everything [`SimulatedAnimatableBody3D`](#simulatedanimatablebody3d) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

## SimulatedVehicleBody3D

`class SimulatedVehicleBody3D extends VehicleBody3D`

A VehicleBody3D simulated in the match, the same on every machine: a car on its VehicleWheel3D children. Godot's own physics never moves it. In simulated code, set `engine_force`, `steering` and `brake`, here or on one wheel. Its CollisionShape3D children are its shapes.

It has everything [`SimulatedAnimatableBody3D`](#simulatedanimatablebody3d) has, and:

{% version range="<0.57.0" %}
| Property | What it is |
|---|---|
| `entity: Dictionary = {}` | The entity this node shows: {birth, lineage}. Empty until the match creates it. |
{% endversion %}

{% version range=">=0.52.0" %}
## TrackedTransform

`class TrackedTransform extends RefCounted`

Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a field of your [`SimulatedInput`](input.md#simulatedinput). It's sent in small steps, a tenth of a millimetre unless `#@precision(0.01)` says coarser. On a bad connection it stays where it was last known, and other players' follow their motion for a moment. Set it from the tracked node's own [`position`](attributes.md#position) and `quaternion`, so it's relative to the play area.

```gdscript
var left_hand := TrackedTransform.new()
```

```gdscript
rig.left_hand.position = left_controller.position
rig.left_hand.rotation = left_controller.quaternion
Purr.set_input(rig)
```

| Property | What it is |
|---|---|
| `position: Vector3` | Where it is, to a tenth of a millimetre unless `#@precision(0.01)` says coarser. |
| `rotation: Quaternion` | How it's turned, to about a hundredth of a degree. |

| Method | What it does |
|---|---|
| `values() -> Dictionary` | Its fields by name, as the runner gives them to the match. |
{% endversion %}

## SimulatedTask

`class SimulatedTask extends RefCounted`

One start of a worker, which [`Simulated.start_worker`](#simulated) gives: what to await, and how to hurry or stop the work.

```gdscript
var task := Simulated.start_worker(build_heights, world_seed, 32)
task.priority = Simulated.URGENT      # this start; also moves work that still waits for a thread
task.cancel()                         # one that waits never starts; one that runs stops soon
_heights = await task.done            # a later frame, with what the function returned
```

| Property | What it is |
|---|---|
| `priority: int` | [`Simulated.NORMAL`](#simulated), [`Simulated.URGENT`](#simulated) or [`Simulated.BACKGROUND`](#simulated): its worker's own ([`Simulated.worker_priority`](#simulated)) until it is set. Setting it also moves work that still waits for a thread. |
| `finished: bool` | True from when `done` is emitted. For code that didn't await it in time: `if not task.finished: await task.done`. |
| `value: Variant` | What the function returned, once `finished`: what `done` was emitted with. `null` before. |
| `cancelled: bool` | True once `cancel()` stopped it. |

| Method | What it does |
|---|---|
| `cancel() -> void` | Stops it: work that waits for a thread never starts, work that runs stops soon, and `done` is never emitted, so what awaits it never goes on. Nothing happens to one that finished, was cancelled, or whose game stopped. |

| Signal | When it happens |
|---|---|
| `done(made: Variant)` | Emitted once with what the function returned, as the type it returns, on a later frame than the one that started the worker: code that starts one and awaits it on a later line always hears it. Never emitted after `cancel()`, nor where the game stopped. |
