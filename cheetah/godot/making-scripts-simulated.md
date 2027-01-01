---
description: Turn the scripts of your Godot game into simulated scripts with Make Simulated.
---

# Convert scripts you already have

**Make Simulated** turns your game's scripts into [simulated scripts](../simulated-code/simulated-scripts.md), so you don't start over. Convert your player's script first, then the others one by one.

## Convert a script

1. In the FileSystem dock, right-click the script and choose **Make Simulated**.
2. A window shows every change. Nothing is written yet.
3. Press **Apply**.
4. If the window lists something under **Left for you**, fix it. Each item says what to write instead. The **Cheetah** panel shows the same list until you're done.

For example, this script:

{% code title="player.gd" %}
```gdscript
class_name Player
extends CharacterBody3D

@export var speed = 5.0
var coins = 0
@onready var label = $Label3D


func _physics_process(_delta):
	velocity.x = Input.get_axis("ui_left", "ui_right") * speed
	velocity.z = Input.get_axis("ui_up", "ui_down") * speed
	move_and_slide()


func collect():
	coins += 1
	label.text = str(coins)
```
{% endcode %}

becomes this one:

{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedCharacterBody3D

@export var speed := 5.0
var coins := 0
@onready var _label = $Label3D


#@simulate
func _tick(_delta: float):
	velocity.x = Input.get_axis("ui_left", "ui_right") * speed
	velocity.z = Input.get_axis("ui_up", "ui_down") * speed
	move_and_slide()


func collect():
	coins += 1
	Simulated.view(func(): _label.text = str(coins))
```
{% endcode %}

The code is the same, but now it runs in the match. The label is only something to show, so it is inside [`Simulated.view`](../simulated-code/views.md), and its name starts with `_`.

## What to convert

* **Convert what belongs to the match:** players, enemies, shots, doors, pickups, the score and the round's clock.
* **Leave what only shows things:** the HUD, menus, cameras, sounds and particles. Their scripts can read the match.
* **Convert scripts together when they change each other,** such as a coin and the player who collects it.
* **Remove the networking you had.** Every field of a simulated script is already the same for all players.

## Good to know

* **You can convert a whole folder.** Scripts on a `Control`, a `Camera3D` or a `CanvasLayer` stay as they are.
* **An exported field with a sound or a label needs a `_` in its name.** Rename it yourself, then set it again in the Inspector, because the scene saved it under the old name.

## Next

* [What each part of Godot becomes](making-scripts-simulated/details.md): timers, tweens, groups, RPCs and more.
* [Spawning](../simulated-code/spawning.md): give each player an object of their own.
* [Player input](../world/input/README.md): see whose keys your script reads.
