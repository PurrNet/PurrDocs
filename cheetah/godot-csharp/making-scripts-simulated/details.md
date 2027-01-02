---
description: What timers, tweens, groups, autoloads and Godot's multiplayer become in a simulated script.
---

# What each part of Godot becomes

Start with [Convert scripts you already have](../making-scripts-simulated.md). This page is for looking things up.

## Everyday Godot

| In Godot | In a simulated script |
|---|---|
| `_PhysicsProcess(double delta)` | A `[Simulate]` method that uses `Match.DeltaTime`. See [Run code every tick](../../simulated-code/simulated-scripts.md#run-code-every-tick) |
| `_Process(double delta)`, to show things | The same. It can read the match, but not change it |
| `_Ready()`, to set fields of the match | A method with `[On<Events.Spawned>]` |
| `_Input`, `_UnhandledInput` | Read `Input` in a `[Simulate]` method. See [Player input](../../world/input/README.md) |
| `BodyEntered += Hit` | A method with a touch event. See [React to touches](../../world/physics/touches.md) |
| A script on a `CollisionShape3D` or `CollisionShape2D` that moves it | Make the node an `AnimatableBody3D` or `AnimatableBody2D` with the shape as its child, and move it from a script that extends `SimulatedAnimatableBody3D` or `SimulatedAnimatableBody2D` |
| `scene.Instantiate<Enemy>()` | The same. See [Spawning](../../simulated-code/spawning.md) |
| `GetTree().GetNodesInGroup("enemies")` | `FindAll<Enemy>()` |
| `await ToSignal(GetTree().CreateTimer(1), ...)` | The same, in an `async PurrTask` method. See [Waiting and timers](../../simulated-code/waiting-and-timers.md) |
| A `Timer` node | The `await` above, or a field that you count down |
| A tween or an `AnimationPlayer`, to show things | The same, inside `View(() => ...)` |
| A tween that moves a platform or a door | Move it in a `[Simulate]` method |
| An `AnimationPlayer` that your game depends on | [PurrAnimator](../../world/animation.md) |
| A `NavigationAgent3D` | [PurrNavigationAgent3D](../../world/navigation.md) |
| A button that changes the match | A [command](../../simulated-code/commands.md) |
| `Visible = false`, to turn a node off | `ProcessMode = ProcessModeEnum.Disabled` |
| An autoload that manages the game | A simulated node in the main scene. Its static fields belong to the whole match |

## Godot's multiplayer

| In Godot | In a simulated script |
|---|---|
| `MultiplayerSynchronizer` | Remove it. Every field is already the same for all players |
| `MultiplayerSpawner` | Remove it. A node that simulated code adds appears for everyone. For players, use a [player spawner](../../simulated-code/spawning.md) |
| `if (!IsMultiplayerAuthority()) return;` | Remove it. `Input` is already the owner's |
| `SetMultiplayerAuthority(id)` | `GiveOwnership(player)`. See [Ownership](../../simulated-code/ownership.md) |
| `[Rpc]` that asks the server | A [command](../../simulated-code/commands.md) |
| `[Rpc]` that tells everyone | Change a field. To play a sound or an effect, use an [event](../../simulated-code/events.md) |
| `ENetMultiplayerPeer` | `Session.OpenAsync()` and `Session.JoinAsync(code)`. See [Host, join and leave](../../multiplayer/where-a-match-is-played.md) |
