---
description: How a test starts the match, presses keys, moves the mouse, waits, and reads what happened.
---

# Press keys and read the match

A test plays the game and checks the result. This page takes the [smallest test](README.md#the-smallest-test) apart, step by step. Exact timing and exact values come after that.

## Start the match

{% tabs %}
{% tab title="Unity" %}
Load your scene, then add a `PurrRunner`, as the `Open` method of the smallest test does. The *runner* plays the match on this machine. Pressing Play adds one for you, but a test that loads its own scene adds its own.

`runner.running` is true once the game is loaded and can play a match. If it isn't, `runner.message` says why.

Then call `Session.Start()`. It starts a match of this machine's own, with no network, whatever the start flags of a runner in the scene say.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Open the main scene with `change_scene_to_file`.** The match takes its nodes from the current scene. A scene you add with `root.add_child(...)` isn't the current scene, so the match runs without its nodes and makes no player.
* **Then call `Session.start()`,** which starts the match. The project's [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) don't start one for a `--script` run.
* **Run the test from `_run.call_deferred()`.** `Purr` isn't ready inside `_initialize()`.
* **Get `Purr` with `root.get_node("Purr")`.** Godot reads a `--script` file before it adds the autoloads, so the name `Purr` isn't known there. `Match`, `Session` and `Simulated` are classes, so you can use them as they are.
{% endtab %}
{% tab title="Three.js" %}
Open the page. With the [test hooks](setting-up.md), a page without `?host` or `?join` starts a match with one player, which is enough for most of a game's rules.

The smallest test opens two pages, a host and a guest. [Test with two machines](two-machines.md) explains that part.
{% endtab %}
{% tab title="Unreal" %}
Open the level with `FAutomationEditorCommonUtils::LoadMap`, then start Play with `FStartPIECommand`. Play builds the match first and begins at the frame after the build. So give the first wait enough time.

The project's [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) start the match, as when you press Play. To test with no network, set **Hosting Mode** to **Single Player**. Or clear the flags, and call `Start()` on the subsystem below once Play has begun.

The game instance's `UPurrMatch` subsystem tells you how the match is doing: `GetState()` and `GetTick()`. Get it with `GetGameInstance()->GetSubsystem<UPurrMatch>()`. If the match can't start, the Output Log says why.
{% endtab %}
{% endtabs %}

## Hold a key

{% tabs %}
{% tab title="Unity" %}
Add a method to `runner.editInput`, like `Press` in the smallest test. It runs every frame and changes this machine's input. It works in PlayMode and in built players, including headless bots.

1. Set `input = default;` to ignore the real keyboard and mouse. Each frame starts with a fresh read of them.
2. Call `input.Hold("d")` in every frame you want the key held. For several keys, call it once for each.

`Hold` returns false for a name it doesn't know. `PurrInputReader.Keys` has the exact names, such as `"a"`, `"space"`, `"enter"`, `"leftArrow"`, `"leftShift"` and `"leftCtrl"`. The 2 of the top row is `"digit2"`, and `"numpad2"` is the one on the number pad. `"2"` and `"Alpha2"` don't work.

Axes use the bindings of the project's Input Manager. With the defaults, `"a"` gives Horizontal -1 and `"d"` gives +1.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Make an `InputEventKey`, set its `physical_keycode`, `keycode` and `pressed`, and pass it to `Input.parse_input_event(event)`. The `_key` function of the smallest test does this. Release what you press.

The event reaches both the match and Godot's `Input`, as the input of this machine's player. An action bound in the Input Map reads it too.

Use physical key events. An `InputEventAction` alone may not change the match's input.
{% endtab %}
{% tab title="Three.js" %}
Use `page.keyboard.down("KeyD")` and `page.keyboard.up("KeyD")`. The key counts as held in between.

Keys have the names of `KeyboardEvent.code`, such as `KeyW`, `ArrowLeft`, `Space` and `ShiftLeft`. The game's `devices.keyboard` uses the same names.
{% endtab %}
{% tab title="Unreal" %}
Press keys through the `PlayerInput` of the first local player:

```cpp
const auto Key = [Player](const FKey& Of, EInputEvent Event) { Player->PlayerInput->InputKey(FInputKeyEventArgs(nullptr, INPUTDEVICEID_NONE, Of, Event, 1.0f, false, 0)); };
Key(EKeys::W, IE_Pressed);
// ... later ...
Key(EKeys::W, IE_Released);
```

They reach the match as the keys of this machine's player. `Input::IsKeyDown(EKeys::W)` in a `SIMULATE(WithOwner)` method reads them. Release what you press.
{% endtab %}
{% endtabs %}

## Wait

Give every wait a time limit, so a broken test fails instead of hanging.

{% tabs %}
{% tab title="Unity" %}
Wait for frames or seconds, with `yield return null` or `WaitForSeconds`. The match runs its ticks in between. A *tick* is a fixed step of the match's time.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Wait for ticks, not frames. A *tick* is a fixed step of the match's time. Without a window, frames come much faster than ticks. The `_ticks` function of the smallest test waits until `Match.tick` has advanced, or a time limit has passed.
{% endtab %}
{% tab title="Three.js" %}
Wait for the result you expect, with `page.waitForFunction(...)` and a time limit. Don't sleep for a fixed time and then check. A slow machine runs fewer frames in a second.
{% endtab %}
{% tab title="Unreal" %}
A latent Automation command waits by returning `false` from `Update` until it's done. Store the time the step began and compare it with `FPlatformTime::Seconds()`, as the smallest test does. Fail with an error once the limit has passed.

To wait for ticks, read `GetTick()` on the `UPurrMatch` subsystem. A *tick* is a fixed step of the match's time. The count includes predicted ticks.
{% endtab %}
{% endtabs %}

## Read the result

Read the fields and positions of your simulated objects, as a HUD does. Reading changes nothing in the match.

{% tabs %}
{% tab title="Unity" %}
Read the fields you want directly, for example `board.seats`. Cheetah uses those reads to decide which values to copy to Unity.
{% endtab %}
{% tab title="Godot" %}
Find nodes with `Simulated.find_all(script)` and read their fields and positions.
{% endtab %}
{% tab title="Godot C#" %}
Read a C# field by its name, with `node.get("Health")`.
{% endtab %}
{% tab title="Three.js" %}
Return what you need from `window.check()`, the [test hook](setting-up.md) in your page.
{% endtab %}
{% tab title="Unreal" %}
Read the simulated Actors in the play world (`GEditor->PlayWorld`), for example with `TActorRange<AHero>`. Each frame, an Actor gets its place and its `UPROPERTY` fields from the match. `IsOwner()` says whether it belongs to this machine's player.

Writing a match field from a test does nothing: the next frame puts the match's value back. To change the match, send a command, as the arena's HUD does with `Arena->SendCommand<&AArena::Restart>()`. A field without `UPROPERTY` is only on this machine, and the match never writes it.
{% endtab %}
{% endtabs %}

**Positions are smoothed.** Between two ticks, an object is drawn gliding from its old position to its new one. A value you read can be partway. So compare with a tolerance, or wait until the value arrives. [Showing the match on screen](../simulated-code/views.md) explains the smoothing.

{% tabs %}
{% tab title="Three.js" %}
A flag such as "finished" can change while a position is still gliding. This race stops four runners at 300 m, so the test waits for both conditions on each page:

```js
await page.waitForFunction(() => {
    const { finished, runners } = window.check(); // expose the finish count and each distance in the hook
    return finished === 4 && runners.length === 4 && runners.every(r => Math.abs(r.distance - 300) < 0.001);
});
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Tap a key

Hold the key for one frame. `Press` in the smallest test does it: it clears its `tapSpace` request, but leaves Space in that frame's input. The key must still be held when your method ends.

To tap again, release and wait for the match to see the release. See [Exact timing](#exact-timing).
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Tap a key

Press the key, wait until the match has seen it, then release it. With buffered input, `Input.is_physical_key_pressed(key)` can still return the old state in the frame that calls `Input.parse_input_event(event)`. Give the wait a time limit, in case the key never changes.
{% endtab %}
{% tab title="Three.js" %}
## Tap a key

Use `page.keyboard.press("Space")`. Even a press and release between two frames gives the next local sample a `down`.

On a guest, that sample can reach the server after its tick. A predicted change can then disappear, so check the result on the host too. For a single request, such as loading cargo, use an [owner-only command](../simulated-code/commands.md). When the command runs, check that the boat is still at the dock.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Move the mouse

Set it in the same `editInput` method:

* `input.mouseX` and `input.mouseY` are the pointer, in the screen's logical pixels from its **top** left. Y goes down, unlike `Input.mousePosition`.
* `input.mouseButtons` has one bit for each held button: left `1`, right `2`, middle `4`. `input.mouseButtons |= 1;` holds the left button.

## Test a hit

Make a scene with a target: a `Player` that nobody owns. The *owner* is the player whose input moves an object. An object nobody owns reads the host's keys, so set its `speed` to 0 in the Inspector to keep it still. Add the scene to the build's scene list too.

The match plays the scenes that are open when the runner starts, also when the test starts the match again. The build's first scene isn't loaded unless it's one of them.
{% endtab %}
{% tab title="Three.js" %}
## Move the mouse

Use `page.mouse.move(x, y)`, `page.mouse.down()` and `page.mouse.up()`, in the page's pixels. The game reads `devices.mouse.position` on the canvas, from its bottom left.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
## Test a C# game from GDScript

The test is GDScript, so a few names differ from your game's C#. Get the runner once the match starts, with `var purr := root.get_node("Purr") as PurrRunner`. Then use these:

| C# game | GDScript test |
|---|---|
| `Session.SetDesyncCheck(true)` | `purr.set_desync_check(true)` |
| `Session.SaveCheckpoint()` | `purr.save_checkpoint()` returns an empty byte array on failure |
| `Session.LoadCheckpoint(bytes)` | `purr.load_checkpoint(bytes)` returns a boolean |
| `Session.SetTimeTravel(60f)` | `Session.set_time_travel(60.0)` |
| `Session.Pause()`, `Session.Resume()` | `Session.pause()`, `Session.resume()` |
| `Session.Recording()`, `Session.Replay(bytes)` | `Session.recording()`, `Session.replay(bytes)` |
| `Session.ShowTick(tick)`, `Session.EndReplay()` | `Session.show_tick(tick)`, `Session.end_replay()` |
| `Session.Travel().Checked` | `Session.travel().checked` |

GDScript's `Session` has no desync or checkpoint methods, so call those on the runner.

* **`Match.tick`** is C#'s `Match.Tick`.
* **Send a `[Command]` from C#.** A GDScript `call` runs the method only on this machine. Add a plain C# node to the scene, with a method that calls the command, and let the test call that method.
* **Check who owns a node** with `player.get("IsOwner")`. `player.get("OwnerId")` returns `null` even for an owned player, because Godot can't pass the C# `PlayerID` struct to GDScript. For the owner's number, use the C# helper in [Fix common errors](../simulated-code/simulated-scripts/errors.md).
* **`purr.status.player`** is this machine's player, who may not be the owner.
{% endtab %}
{% endtabs %}

## Exact timing

The match samples input once a tick. A frame can run zero ticks or several. So "one frame" and "one tick" are not the same, and a key you press now may work a tick later.

Hold keys for as long as a player would, and check the game's result.

{% tabs %}
{% tab title="Unity" %}
**For repeated taps**, the match must see a sample without the key between two presses. A sample that started held still counts as pressed, even if you released the key during it. Do this for each tap:

1. Press, and wait for the press counter in your simulated code to advance.
2. Release, and wait for the release in simulated code (`GetKeyUp`). In a local match, you can wait for two more ticks instead.

If you wait for only one change of a beat, several taps can become one hold. There is no fixed minimum in milliseconds. Use a real-time limit and check the game's result, since the tick that receives a key or command can change a physics outcome.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **To move for exactly 20 ticks**, start a counter in the match on the first press, and move while it runs. Test the keyboard separately.
* **To check a hold**, log the physical key state and the axis you send each frame. In the match, count the ticks with a nonzero axis. A press queued at tick 87 may first move the player at tick 88. If tick 107 is the first idle tick, that is 19 ticks of movement. Compare the host and the guest over the same confirmed ticks.
* **To check six taps**, count six presses in the match, and log the tick of each press and release.
* **With auto-repeat**, a held action may move twice before your test releases it, because one frame can run several ticks.
* **To test navigation**, wait for the cell you want. Don't count key calls.
* **To check an angle**, test a range. If you release a key at the angle you see, the object can turn for several more ticks.
* **To check that a pendulum has settled**, require a small angle and a low speed for several ticks in a row. One slow sample can be the top of a swing.
{% endtab %}
{% tab title="Three.js" %}
Ticks run by the clock. Hold the key for as long as a player would, then wait for the result. Don't count frames.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Exact values

* **`int` and `bool` fields** update at once.
* **`float` and `Vector3` fields** glide between ticks. A cooldown that jumps from `0` to `3.0` may read as a tiny value on its first frame. You see this most in headless tests, which run many frames. Mark the field `[Snap]` to turn it off, for example `[Snap] public float stunTimer;`.
* **Positions** glide too, unless you call `entity.Snap()` in an `[On<T>]` handler.
* **Reflection** alone can return the starting value even after the match has changed it. Read the field directly as well. Cheetah tracks each field separately: reading `board.seats` doesn't update `board.score`.
* **In a privacy test**, read the same fields on both runs. Include any displayed values that come from the secret.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Exact values

A float or `Vector3` you read from a node can still be gliding, even after a flag or a counter that changed in the same tick. This happens in solo play too.

* **For an exact check**, store the result in the match as an integer, then read that field. For example, use rounded pixels per second for an impact, or millimetres for a position. You can also compare the positions in simulated code.
* **For a check of what's drawn**, choose a tolerance in the scene's units. Wait until the position stays within it for several frames, with a time limit. After a correction, a guest can still be moving toward the target 20 ticks later. It can also show a tiny change while the body is still.
* **To check that something holds still**, store the first paused position in the match. On each later paused tick, add one to a counter if the position differs. Check that the counter stays zero, and that the expected number of paused ticks ran.
{% endtab %}
{% tab title="Three.js" %}
## Exact values

When you teleport a runner, call `this.snap()` so it doesn't glide. Call it directly in the `@simulate`, `@command` or `@on` method. If a helper resets the runner, let it return a flag so the caller can snap.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Details

* **Before you send a command to a scene object**, wait for `target != null && target.entity != default`, with a time limit. The runner can start before that object is part of the match. After a scene change, find the object again.
* **For a guest**, edit the guest runner's input and wait for its own player to appear. Check that this player moves before you test a collision or a handoff.
* **Subscribe to `editInput` once.** All subscribers edit the same input, in the order they subscribed, and only the final value reaches the game. If a scene bot and a test both subscribe `Press`, the first call clears `tapSpace` and the second clears Space with `input = default;`.
* **If a guest bot shares the scene**, subscribe it only when launching as a guest. Returning early from `Start` still leaves `Update` running.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Details

* **To click a HUD in a headless test**, set `root.size = Vector2i(1280, 720)` in your `SceneTree` script. The default window can be only 64 by 64 pixels. Wait for the controls to lay out, check the target's `get_global_rect()`, then call `root.push_input(event)`.
* **To count game messages**, connect to `root.get_node("Purr").logged` and count each `(kind, text)` with `kind == PurrRunner.Log.GAME`. In the output, one simulated print can appear twice, on native stderr and on Godot's stdout. Two events can print the same text, so count both signal calls.
{% endtab %}
{% tab title="Unreal" %}
## Details

* **To read another player controller's devices**, call `UseInputOf(PlayerController)` on the `UPurrMatch` subsystem. The match normally reads those of the game instance's first local player.
* **Without a world to tick the match**, such as in a commandlet, step it yourself with `Advance(DeltaSeconds)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
### If your scene uses an autoload of your own

Godot reads the test's file before your autoloads exist. A type annotation, `as ArenaManager` or `preload` can then load a script too soon. This also happens when `ArenaManager` uses the autoload only through another class.

Load the scene with `load(...)` inside the deferred function, and use a base type there:

```gdscript
extends SceneTree

func _initialize() -> void:
	_run.call_deferred()

func _run() -> void:
	var arena: Node = load("res://main.tscn").instantiate()
	root.add_child(arena)
	var manager: Node = arena.get_node("ArenaManager")
	print(manager.get("score"))
	quit()
```
{% endtab %}
{% endtabs %}

## Next

* [Run tests from the command line and CI](running-tests.md)
* [Test with two machines](two-machines.md)
