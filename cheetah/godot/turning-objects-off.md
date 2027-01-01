---
description: Turn a node off for every player with process_mode, hide one on screen, and make a pool.
---

# Turn nodes on and off

Set `process_mode` in simulated code to turn a node off for every player. It stays in the match with all its values, and its simulated code doesn't run until it's on again.

To only hide a node, set `visible` in [local code](../simulated-code/views.md) and leave `process_mode` alone.

## Turn a node off

{% code title="lamp.gd" %}
```gdscript
class_name Lamp
extends SimulatedIdentity

@export var partner: Lamp
var ticks := 0


#@simulate
func _blink(_delta: float) -> void:
	ticks += 1
	if ticks == 30:
		process_mode = Node.PROCESS_MODE_DISABLED
	if ticks == 60 and not partner.can_process():
		partner.process_mode = Node.PROCESS_MODE_INHERIT
```
{% endcode %}

A node that turned itself off can't turn itself on, as its code no longer runs. Another node has to do it.

While a node is off:

* Its simulated code doesn't run, and neither does that of the nodes under it, except those set to Always.
* Events and commands still reach it, and other nodes can use its fields and functions.
* `Simulated.find_all` still finds it.
* It's still drawn, as in Godot. Hide it with `visible`.

{% hint style="info" %}
**The change happens at the end of the tick.** `process_mode` reads the new value right away, and `can_process()` changes in the next tick.
{% endhint %}

## Make a pool

Turn a node off before you add it, and it waits until you need it:

{% code title="shot.gd" %}
```gdscript
class_name Shot
extends SimulatedIdentity

var left := 0.0


#@simulate
func _fly(delta: float) -> void:
	position += -transform.basis.z * 20.0 * delta
	left -= delta
	if left <= 0.0:
		process_mode = Node.PROCESS_MODE_DISABLED    # back in the pool
```
{% endcode %}

{% code title="gun.gd" %}
```gdscript
class_name Gun
extends SimulatedIdentity

@export var shot_scene: PackedScene


#@on(spawned)
func _fill() -> void:
	for i in 10:
		var shot := shot_scene.instantiate() as Shot
		shot.process_mode = Node.PROCESS_MODE_DISABLED
		add_sibling(shot)


#@simulate
func _fire(_delta: float) -> void:
	if not Input.is_action_just_pressed("fire"):
		return
	for shot: Shot in Simulated.find_all(Shot):
		if shot.process_mode == Node.PROCESS_MODE_DISABLED:
			shot.position = position
			shot.left = 2.0
			shot.process_mode = Node.PROCESS_MODE_INHERIT
			break
```
{% endcode %}

## Physics

* **A body that is off leaves the physics.** Nothing touches it, and it doesn't fall. To keep it solid, set its **Disable Mode** in the Inspector to anything but Remove.
* **On again, it's where it was.** A 3D body keeps the speed it had, and a 2D body starts still.
* **A `RayCast3D` or `RayCast2D` that is off** keeps what it last hit.
* **A body you add under a node that is off** isn't turned off with it. Set the body's own `process_mode`.

## Good to know

* **A node saved with Process > Mode on Disabled starts off**, with everything under it.
* **`process_mode` in local code** turns the node off on that machine only.
* **`PROCESS_MODE_WHEN_PAUSED` gives an error** (`PGD0131`). To pause the match, see [Pause and slow motion](../simulated-code/time-scale.md).
* **A `SimulatedComponent` has no `process_mode`.** Set it on the node it's under.

## Next

* [Spawn objects](../simulated-code/spawning.md): give each player an object of their own.
* [Show the match on screen](../simulated-code/views.md): play sounds, sparks and the score for each player.
* [Pause and slow motion](../simulated-code/time-scale.md): stop or slow down every wait.
