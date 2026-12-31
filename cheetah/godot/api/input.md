---
description: "API reference of Cheetah for Godot. A player's keys, buttons, pointer and camera, as the match has them."
---

# Input and camera

To learn how to use this, read [Player input](../../world/input/README.md).

## SimulatedInput

`class SimulatedInput extends RefCounted`

What a player does, set by a plain script and read by the match each tick. Extend it with a field for each thing the match needs: numbers, bools, vectors, enums and nodes of the match. A game may have several (`Move`, `Aim`), each set on its own, and a function takes those it wants.

```gdscript
class_name Aim
extends SimulatedInput
```

```gdscript
var yaw := 0.0
var fire := false
```

Set it in a plain script's `_process`, where the mouse and the camera are:

```gdscript
aim.yaw -= mouse.x * 0.003
aim.fire = Input.is_action_pressed("fire")
Purr.set_input(aim)
```

Take it as a parameter in simulated code. It is the input of the player who owns the node, on every machine:

```gdscript
func _step(_delta: float, aim: Aim) -> void:
    quaternion = Quaternion(Vector3.UP, aim.yaw)
```

A field that says what happened, like how many steps the mouse wheel turned or that a button was pressed, adds up between two ticks and is in one of them alone. Say which on the line above it:

```gdscript
#@accumulate
var steps := 0
```

A field whose name starts with `_` stays on this machine.

## PlayerCamera

`class PlayerCamera extends RefCounted`

A player's camera as their input says, every tick: where it is, how it's turned and its lens. Every input carries the camera of the player's viewport, so simulated code reads any player's, to cull or aim by what that player sees. Read it in a tick, a handler or a command with `PlayerCamera.of`.

| Property | What it is |
|---|---|
| `position = Vector3.ZERO` | Where the camera is, to a tenth of a millimetre. |
| `rotation = Quaternion.IDENTITY` | How it's turned, to 1/16777216 of a turn about each axis. |
| `fov = 0.0` | The vertical field of view in degrees, to a hundredth (a camera keeping its width has it converted). |
| `aspect = 0.0` | The viewport's width over its height, to 1/10000. |
| `near = 0.0` | The near clip plane's distance, to the millimetre. |
| `far = 0.0` | The far clip plane's distance, to the millimetre. |
| `orthographic = false` | Whether the camera is orthogonal. |
| `size = 0.0` | The orthogonal view's height, to the millimetre (a camera keeping its width has it converted). |

| Method | What it does |
|---|---|
| `static of(player: int) -> PlayerCamera` | The player's camera as their input in this tick says: zeros before their first input, and where their viewport has no current Camera3D. In a 2D match it's what their viewport shows of the canvas: [`position`](attributes.md#position) is its middle and `size` its height, in pixels. A player who isn't in the match gives the host's. |
