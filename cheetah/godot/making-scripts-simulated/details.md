---
description: What timers, tweens, groups, autoloads and Godot's multiplayer become in a simulated script.
---

# What each part of Godot becomes

Start with [Convert scripts you already have](../making-scripts-simulated.md). This page is for looking things up.

## Everyday Godot

| In Godot | In a simulated script |
|---|---|
| `_physics_process(delta)` | A function marked `#@simulate`. See [Run code every tick](../../simulated-code/simulated-scripts.md#run-code-every-tick) |
| `_process(delta)`, to show things | The same. It can read the match, but not change it |
| `_ready()`, to set fields of the match | A function marked `#@on(spawned)` |
| `_input(event)`, `_unhandled_input(event)` | Read `Input` in a `#@simulate` function. See [Player input](../../world/input/README.md) |
| `body_entered.connect(_hit)` | `#@on(body_entered)` above `_hit`. If you connected it in the Node dock, disconnect it there |
| `$HitBox.body_entered.connect(...)` | A script on `HitBox` that extends `SimulatedArea3D` and calls its parent |
| A script on a `CollisionShape3D` or `CollisionShape2D` that moves it | Make the node an `AnimatableBody3D` or `AnimatableBody2D` with the shape as its child, and move it from a script that extends `SimulatedAnimatableBody3D` or `SimulatedAnimatableBody2D` |
| `scene.instantiate()` | `scene.instantiate() as Enemy`. See [Spawning](../../simulated-code/spawning.md) |
| `get_tree().get_nodes_in_group("enemies")` | `Simulated.find_all(Enemy)` |
| `await get_tree().create_timer(1.0).timeout` | The same |
| A `Timer` node | The `await` above, or a field that you count down |
| A tween or an `AnimationPlayer`, to show things | The same, inside `Simulated.view(func(): ...)` |
| A tween that moves a platform or a door | `position = position.move_toward(target, speed * delta)` in a `#@simulate` function |
| An `AnimationPlayer` that your game depends on | [PurrAnimator](../../world/animation.md) |
| A `NavigationAgent3D` | [PurrNavigationAgent3D](../../world/navigation.md) |
| A button that changes the match | A [command](../../simulated-code/commands.md) |
| `visible = false`, to turn a node off | `process_mode = Node.PROCESS_MODE_DISABLED` |
| An autoload that manages the game | A simulated node in the main scene. Its `static var`s belong to the whole match |

## Godot's multiplayer

| In Godot | In a simulated script |
|---|---|
| `MultiplayerSynchronizer` | Remove it. Every field is already the same for all players |
| `MultiplayerSpawner` | Remove it. A node that simulated code adds appears for everyone. For players, use a [player spawner](../../simulated-code/spawning.md) |
| `if not is_multiplayer_authority(): return` | Remove it. `Input` is already the owner's |
| `set_multiplayer_authority(id)` | `give_ownership(player)`. See [Ownership](../../simulated-code/ownership.md) |
| `multiplayer.get_unique_id()` | `owner_id` in the match, `is_owner` in code that only shows things |
| `@rpc` that asks the server | A [command](../../simulated-code/commands.md) |
| `@rpc` that tells everyone | Change a field. To play a sound or an effect, use an [event](../../simulated-code/events.md) |
| `ENetMultiplayerPeer` | `Session.open()` and `Session.join(code)`. See [Host, join and leave](../../multiplayer/where-a-match-is-played.md) |
| `multiplayer.peer_connected` | `Session.player_joined`. See [the events of the session](../../multiplayer/where-a-match-is-played/session.md#events) |

## Convert from a terminal

Run this in the project's folder:

```
# Show the changes to one script
godot --headless -s res://addons/purr/build/port.gd -- player.gd

# Write the changes to all scripts in a folder
godot --headless -s res://addons/purr/build/port.gd -- --write enemies
```

Add `--json` to read the output from a program. The exit code says how it went:

| Exit code | Meaning |
|---|---|
| 0 | There was nothing to change |
| 1 | A script couldn't be written |
| 2 | The command has a mistake |
| 3 | Everything is converted |
| 4 | Something is left for you to fix |
