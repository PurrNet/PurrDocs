---
description: Repeated taps, commands to scene objects, C# games driven from GDScript, and checks to the exact tick or value.
---

# Exact timing and values

[Press keys and read the match](../pressing-keys.md) is enough for most tests. This page is for a test that needs an exact tick or an exact number.

## Know what a frame and a tick are

A *tick* is a fixed step of the match's time. The match reads the keys once each tick. One frame can run no tick, one, or several, so a key you press now can take effect a tick later.

{% tabs %}
{% tab title="Unity" %}
* **Several taps** need a frame with the key up between them. More than one tap before the next tick counts as one, so wait until your game has counted a tap before you send the next.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Wait for ticks, not frames.** Without a window, frames come much faster than ticks. This waits for some ticks, with a time limit:

```gdscript
func _ticks(count: int, limit := 10.0) -> void:
	var until := Match.tick + count
	var end := Time.get_ticks_msec() + int(limit * 1000.0)
	while Match.tick < until and Time.get_ticks_msec() < end:
		await process_frame
```

* **Several taps** need the key seen as pressed, and then as released, before the next. Count them in simulated code, and wait for the count.
{% endtab %}
{% tab title="Three.js" %}
* **A tap by a guest** can reach the host after its tick, and what the guest predicted then disappears. Check the result on the host too. For a single action, such as loading cargo, use a [command](../../simulated-code/commands.md).
{% endtab %}
{% tab title="Unreal" %}
* **Wait for ticks** with `GetTick()` on the match. It counts predicted ticks too:

```cpp
UPurrMatch* Match = GEditor->PlayWorld->GetGameInstance()->GetSubsystem<UPurrMatch>();
```
{% endtab %}
{% endtabs %}

* **To move for exactly 20 ticks**, start a counter in simulated code on the first press, and move while it runs.
* **To check an angle or a speed**, allow a range. The object keeps moving for a few ticks after you let go.
* **To check that something has settled**, ask for a low speed over several ticks in a row. A pendulum is slow at the top of its swing too.

## Read an exact value

Whole numbers and booleans are exact. Decimal numbers and positions are smoothed between ticks, so a cooldown that jumps from 0 to 3 can read as a small number for a frame. To read the exact value:

{% tabs %}
{% tab title="Unity" %}
* Mark a field `[Snap]`, and it isn't smoothed: `[Snap] public float stunTimer;`
* Call `entity.Snap()` in simulated code when you teleport an object.
* Read the field itself, and not through reflection. Cheetah copies the fields your code reads, and doesn't see a read by reflection.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* Store the result in simulated code as a whole number, such as millimetres, and read that field.
* To check that something stands still, store its position in simulated code, and count the ticks in which it differs.
{% endtab %}
{% tab title="Three.js" %}
* Call `this.snap()` in the `@simulate`, `@command` or `@on` method that teleports an object.
* Wait for a flag and the position together. A "finished" flag can change while the position is still on its way.
{% endtab %}
{% tab title="Unreal" %}
* Store the result in simulated code as an `int32`, and read that field.
* Read fields that are a `UPROPERTY`. The match doesn't change others.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Send a command

A test can call a `[Command]` as your UI does. An object of the scene is ready once it has an entity, so wait for that first:

```csharp
var door = Object.FindAnyObjectByType<Door>();
var end = Time.realtimeSinceStartup + 5;
while (door.entity == default)
{
    Assert.Less(Time.realtimeSinceStartup, end, "the door isn't in the match");
    yield return null;
}
door.Open();
```

## Test a hit

Put a second character in a scene for tests, and leave it without an owner. An object that nobody owns reads the host's keys, so it would walk along. Mark its method `[Simulate, With<Owner>]`, and it stands still.

## Good to know

* **Ignore the real keyboard and mouse** with `input = default;` as the first line of your `editInput` method.
* **Add each `editInput` method once.** All of them change the same input, in the order you added them. An `input = default;` in the second removes the keys of the first.
{% endtab %}
{% tab title="Godot" %}
## Click a button

A window without a screen can be 64 by 64 pixels. Give it a size, wait for the layout, and send the click:

```gdscript
root.size = Vector2i(1280, 720)
await process_frame
await process_frame
var click := InputEventMouseButton.new()
click.button_index = MOUSE_BUTTON_LEFT
click.position = button.get_global_rect().get_center()
click.pressed = true
root.push_input(click)
```

Send it again with `pressed = false` to let go.

## Load a script that uses an autoload

Godot reads the test's file before your autoloads exist. One of your types, `as ArenaManager` or `preload` in the test can load a script too soon. Use `load(...)` in the deferred function, with a type of Godot's:

```gdscript
func _run() -> void:
	var arena: Node = load("res://main.tscn").instantiate()
	print(arena.get_node("ArenaManager").get("score"))
```

## Good to know

* **Open your scene with `change_scene_to_file`.** The match takes its nodes from the current scene, and one you add with `root.add_child` isn't that.
* **Get the runner with `root.get_node("Purr")`.** The name `Purr` doesn't exist yet when Godot reads the test. `Match`, `Session` and `Simulated` do.
* **Count what the game prints** with the runner's `logged` signal. In the output, one line can appear twice.
{% endtab %}
{% tab title="Godot C#" %}
## Test a C# game from GDScript

The test is GDScript, so some names differ from your game's C#. Get the runner with `var purr := root.get_node("Purr") as PurrRunner`, after the match has started.

| In C# | In the test |
|---|---|
| `Match.Tick` | `Match.tick` |
| `Session.SetDesyncCheck(true)` | `purr.set_desync_check(true)` |
| `Session.SaveCheckpoint()` | `purr.save_checkpoint()`, empty when it fails |
| `Session.LoadCheckpoint(bytes)` | `purr.load_checkpoint(bytes)`, false when it fails |
| `Session.SetTimeTravel(60f)` | `Session.set_time_travel(60.0)` |
| `Session.Pause()`, `Session.Resume()` | `Session.pause()`, `Session.resume()` |
| `Session.Recording()`, `Session.Replay(bytes)` | `Session.recording()`, `Session.replay(bytes)` |
| `Session.ShowTick(tick)`, `Session.EndReplay()` | `Session.show_tick(tick)`, `Session.end_replay()` |
| `Session.Travel().Checked` | `Session.travel().checked` |

* **To send a `[Command]`**, add a C# node to the scene with a method that calls the command, and call that method from the test. A command that GDScript calls itself runs on this computer only.
* **To see who owns a node**, read `player.get("IsOwner")`. `OwnerId` is always `null` here, because Godot can't pass a C# struct to GDScript.

## Click a button

A window without a screen can be 64 by 64 pixels. Give it a size, wait for the layout, and send the click:

```gdscript
root.size = Vector2i(1280, 720)
await process_frame
await process_frame
var click := InputEventMouseButton.new()
click.button_index = MOUSE_BUTTON_LEFT
click.position = button.get_global_rect().get_center()
click.pressed = true
root.push_input(click)
```

Send it again with `pressed = false` to let go.

## Good to know

* **Open your scene with `change_scene_to_file`.** The match takes its nodes from the current scene, and one you add with `root.add_child` isn't that.
* **Count what the game prints** with the runner's `logged` signal. In the output, one line can appear twice.
{% endtab %}
{% tab title="Three.js" %}
## Good to know

* **Read `sim.status.state` to see whether a page is in a match.** `Session.onDisconnected` tells you when a player has left or was refused.
* **An `@dev` command needs a debug build.** Without one, the test fails with "is not a function". See [Cheats and developer tools](../../simulated-code/developer-tools.md).
{% endtab %}
{% tab title="Unreal" %}
## Good to know

* **To change the match, send a command**, as your UI does. A field you set from the test has the match's value again on the next frame.
* **A second player controller on this computer** can be the match's input: call `UseInputOf(PlayerController)` on `UPurrMatch`.
{% endtab %}
{% endtabs %}

## Next

* [Find a desync](../desync-check.md): when a character snaps back or a shot vanishes.
* [Record, replay and go back in time](../time-travel.md): play a match again, tick by tick.
