---
description: How a Cheetah test starts the match, presses keys and moves the mouse, waits for ticks, and reads what the match did.
---

# Pressing keys and reading the match

A test does what a player does: it holds keys, taps them, moves the mouse, and watches the game. This page explains
how each of those works in a test, using the [smallest test](README.md#the-smallest-test) as the example, and the
details that matter once your tests go beyond holding one key.

## Starting the match

{% tabs %}
{% tab title="Unity" %}
The **runner** (`PurrRunner`) is what plays the match on this machine. When you press Play, Cheetah adds one for any
scene with a simulated script. A test loads its scene itself, so it adds the runner itself too, as the `Open` method
of the smallest test does.

`runner.running` is true once the match has started, and `runner.message` says why it hasn't when it hasn't.

**Before sending a command to a scene object**, wait for `target != null && target.entity != default`, with a
deadline, just as the smallest test waits for its player. The runner can start before that object represents an
entity in the match. After a scene change, look the object up again.
{% endtab %}
{% tab title="Godot / Godot C#" %}
- **Open the main scene with `change_scene_to_file`**, and run the test from `_run.call_deferred()`: `Purr` isn't
  ready inside `_initialize()`. The match takes its nodes from the current scene. A scene you add with
  `root.add_child(...)` isn't the current scene, so the match runs without its nodes and nobody's player is made.
- **Reach `Purr` with `root.get_node("Purr")`.** Godot reads a `--script` file before it adds the autoloads, so the
  name `Purr` isn't known there. `Match`, `Session` and `Simulated` are classes and work as they are.
{% endtab %}
{% tab title="Three.js" %}
A test starts the match by opening the page. One page on its own (no `?host`) is a match of one player, which is
enough to test most of a game's rules. The [smallest test](README.md#the-smallest-test) opens two, as a host and a
guest; [Testing with two machines](two-machines.md) explains that part.
{% endtab %}
{% tab title="Unreal" %}
A test starts the match by opening the level and starting Play in the editor, as the
[smallest test](README.md#the-smallest-test) does with `FAutomationEditorCommonUtils::LoadMap` and
`FStartPIECommand`. Play builds the match first, so give the first wait room for the build: Play begins at the frame
after it.

The game instance's `UPurrMatch` subsystem (`GetGameInstance()->GetSubsystem<UPurrMatch>()`) says how the match is
doing: `IsRunning()`, `GetTick()` and `GetState()`. When it can't start, the Output Log says why.

Code with no world to tick the match, such as a commandlet, steps it by hand with `Advance(DeltaSeconds)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
**Load your own autoload's scripts with `load(...)`**, for the same reason as `Purr`: the autoload isn't there yet when
Godot reads the test's own file. This includes indirect dependencies. If `ArenaManager` uses an autoload through
another class, a type annotation, `as ArenaManager` or `preload` can pull it in too soon. Load the scene inside the
deferred function and use a base type there:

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

{% tabs %}
{% tab title="Godot C#" %}
## Driving a C# game from GDScript

The test is GDScript, so a few things are spelled differently from your game's C#:

- **`Match.tick`** is GDScript's name for C#'s `Match.Tick`.
- **A `[Command]` is sent from C#.** A GDScript `call` runs the method's body on this machine alone. Give the scene a
  plain C# node for the test to call, whose method calls the command.
- **Local ownership**: use `player.get("IsOwner")`. Godot can't pass the C# `PlayerID` struct to GDScript, so
  `player.get("OwnerId")` returns `null` even for an owned player. For the owner's number, use the C# helper in
  [Simulated scripts](../simulated-code/simulated-scripts.md). `purr.status.player` identifies this machine's player,
  which can differ from the owner.

Once the match starts, get the runner with `var purr := root.get_node("Purr") as PurrRunner` in the `SceneTree` test.
The C# examples in this chapter call C#'s `Session`. In a GDScript test, use these equivalents:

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

GDScript's `Session` has no desync or checkpoint methods. Call the runner directly for those.
{% endtab %}
{% endtabs %}

## Pressing keys

{% tabs %}
{% tab title="Unity" %}
Keys go through `runner.editInput`, in PlayMode and in built players alike, including headless bots. The smallest
test subscribes its `Press` method, which sets the keys it wants held on this machine's input each frame.

- **Each runner frame starts with a fresh read of the real devices.** Set `input = default;` first if the test should
  ignore them.
- **Call `Hold` for each key** of a chord, every frame you want it held. `Hold` returns false for a name it doesn't
  know. Use the exact spelling in `PurrInputReader.Keys`, for example `"a"`, `"digit2"` for the top row, `"numpad2"`,
  `"space"`, `"enter"`, `"leftArrow"`, `"leftShift"` and `"leftCtrl"`. Neither `"2"` nor `"Alpha2"` names a key here.
- **Axes** use the project's Input Manager bindings. With the defaults, hold `"a"` for Horizontal -1 or `"d"` for +1.
- **The mouse** goes the same way, in the same callback. `input.mouseX` and `input.mouseY` are the pointer, in the
  screen's logical pixels from its **top** left (y goes down, unlike `Input.mousePosition`). `input.mouseButtons` is
  the held buttons, a bit each: left `1`, right `2`, middle `4`. `input.mouseButtons |= 1;` holds the left button.
- **For a guest**, edit the guest runner's input and wait for its owned player to appear. Check that player's
  movement before testing a collision or handoff. An object nobody owns reads the host's input.

### One-frame taps

A one-frame tap works when the key is still held at the end of the runner's edit. That's why the smallest test's
`Press` clears its `tapSpace` request but leaves Space in that frame's input.

All `editInput` subscribers edit the same input by reference, in the order they subscribed, and only the final value
reaches the game. If a scene bot and a PlayMode test both subscribe `Press`, the first call resets `tapSpace` and the
second clears Space with `input = default;`. Subscribe once. If a guest bot shares the scene, subscribe it only when
launching as a guest. Returning early from `Start` still leaves `Update` running.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Press keys with an `InputEventKey` that has `physical_keycode`, `keycode` and `pressed` set, and give it to
`Input.parse_input_event(event)`, as the smallest test's `_key` function does. The event reaches the match and
Godot's `Input` alike, so an action bound in the Input Map reads it too, as the input of this machine's player.
Release what you press.

- **Use physical key events.** An `InputEventAction` alone may leave the simulated input unchanged.
- **With buffered input**, `Input.is_physical_key_pressed(key)` can still return the old state in the frame that calls
  `Input.parse_input_event(event)`. Wait until you observe the press before scheduling its release, and give the test
  a timeout in case the key never changes.
- **For a headless HUD test**, set `root.size = Vector2i(1280, 720)` in your `SceneTree` script and wait for the
  controls to lay out before calling `root.push_input(event)`. Check the target's `get_global_rect()`. The default
  headless window can be only 64 by 64 pixels.
{% endtab %}
{% tab title="Three.js" %}
Keys are named as `KeyboardEvent.code` names them (`KeyW`, `ArrowLeft`, `Space`, `ShiftLeft`), which is how the
game's `devices.keyboard` reads them. A key held across frames (`keyboard.down`, then `keyboard.up`) moves for as long
as it's held. A press and release between two frames (`page.keyboard.press("Space")`) still gives the next local
sample a `down`.

On a guest, that sample can reach the server after its tick, and a predicted change can then disappear. Check the
result on the host as well as the guest. For a discrete request such as loading cargo, use an
[owner-only command](../simulated-code/commands.md) and check that the boat is still at the dock when the command
runs.

**The mouse** is `page.mouse.move(x, y)`, `page.mouse.down()` and `page.mouse.up()`, in the page's pixels. The game
reads `devices.mouse.position` on the canvas, from its bottom left.
{% endtab %}
{% tab title="Unreal" %}
The match reads the devices of the game instance's first local player, so a test presses keys through that player's
`PlayerInput`, as the smallest test's `Key` helper does:

```cpp
const auto Key = [Player](const FKey& Of, EInputEvent Event) { Player->PlayerInput->InputKey(FInputKeyEventArgs(nullptr, INPUTDEVICEID_NONE, Of, Event, 1.0f, false, 0)); };
Key(EKeys::W, IE_Pressed);
// ... later ...
Key(EKeys::W, IE_Released);
```

They reach the match as this machine's player's keys: `Input::IsKeyDown(EKeys::W)` in a `SIMULATE(WithOwner)` method
reads them. Release what you press.

To read another player controller's devices, call `UseInputOf(PlayerController)` on the `UPurrMatch` subsystem.
{% endtab %}
{% endtabs %}

### Repeated taps and holds

A frame can run zero ticks or several, and the match samples input once a tick. That makes exact key timing in a test
less obvious than it looks.

{% tabs %}
{% tab title="Unity" %}
Repeated taps need a clear sample between presses. A sample that started held still counts as pressed even if you
released the key during it. Wait for the simulated press counter to advance, release, then wait for the simulated
release (`GetKeyUp`) before pressing again. In a local match you can also wait for two more simulation ticks after
releasing. A single beat change can merge repeated taps into one hold.

There is no fixed minimum in milliseconds. Use a real-time timeout and assert the game's result, since the tick that
receives a key or command can affect a physics outcome.
{% endtab %}
{% tab title="Godot / Godot C#" %}
When testing a hold, log the physical key state and the axis you submit each frame, and in the match, count the ticks
with a nonzero axis. A press queued at tick 87 may first move the player at tick 88. If tick 107 is the first idle
tick, that gives 19 movement ticks. Compare the host and guest over the same confirmed ticks.

- **For an exact 20-tick movement test**, start a counter on the first press in the match and drive movement from that
  counter. Test keyboard delivery separately.
- **To check six taps**, count six press edges in the match. Log the tick of each press and release.
- **Auto-repeat**: one frame can advance several ticks, so a held action with auto-repeat may move twice before your
  test releases it.
- **For navigation**, wait for the cell you want rather than counting key calls.
- **Allow time for input and blending.** Releasing a key at a displayed angle can overshoot it by several ticks, so
  test a range. To check that a pendulum has settled, require both a small angle and a low speed over several
  consecutive ticks. A single slow sample can be the top of a swing.
{% endtab %}
{% tab title="Three.js" %}
Ticks run by the clock, so a slow machine runs fewer frames in a second. Hold a key for as long as a player would, then
wait for the result rather than counting frames, as the next section describes.
{% endtab %}
{% endtabs %}

## Waiting

Give every wait a time limit, so a test that goes wrong ends with a failure instead of hanging.

{% tabs %}
{% tab title="Unity" %}
Wait by frames or seconds (`yield return null`, `WaitForSeconds`). The match runs its ticks in between.
{% endtab %}
{% tab title="Godot / Godot C#" %}
**Wait for ticks, not frames.** Without a window, frames come much faster than ticks. The smallest test's `_ticks`
helper waits until `Match.tick` has advanced by a given count, or a time limit has passed.
{% endtab %}
{% tab title="Three.js" %}
**Wait for state, not for time.** Use `page.waitForFunction(...)` until the value you expect is there, with a time
limit, rather than a fixed sleep followed by a check.
{% endtab %}
{% tab title="Unreal" %}
A latent Automation command waits by returning `false` from `Update` until it's done. Keep the time a step began and
compare it with `FPlatformTime::Seconds()`, as the smallest test does, and fail with an error once the limit has
passed. `GetTick()` on the `UPurrMatch` subsystem counts the ticks the match has run, predicted ones included.
{% endtab %}
{% endtabs %}

## Reading what the match did

A test reads the match the way a HUD does: the simulated objects' fields and positions, as this frame shows them.
Reading changes nothing in the match.

Between ticks, an object's position is drawn gliding from where it was to where the match now has it (see
[What only this machine shows](../simulated-code/views.md)). That smoothing is what a player sees, and it means a
value read from the screen can be partway between two ticks. Keep it in mind when you check exact numbers.

{% tabs %}
{% tab title="Unity" %}
Integer and bool fields update immediately. `float` and `Vector3` fields interpolate across frames between ticks. So in
high-frame-rate headless tests (`-batchmode -nographics`), a newly set float, such as a cooldown jumping from `0` to
`3.0`, may read a tiny blended value on its first frame unless the field is marked `[Snap]`
(for example `[Snap] public float stunTimer;`). Transforms glide between ticks the same way unless snapped
(`entity.Snap()` in an `[On<T>]` handler).

**Read the fields you want directly**, for example `board.seats`. Cheetah uses those reads to decide which values to
copy to Unity. Reflection alone can return the starting value even after the match has changed it. Cheetah tracks each
field separately: a direct read of `board.seats` lets reflection see its updated value too, but doesn't cause
`board.score` to update. For a privacy test, read the same fields on both runs and include any displayed values
derived from the secret.
{% endtab %}
{% tab title="Godot / Godot C#" %}
- **A guest can show a tiny change in position** even while the simulated body is still.
- **A `Vector3` field you set alongside a finished flag** can still show an intermediate value when the flag first
  becomes true, even in solo play. For a checkpoint test, compare the positions in simulation, or record integer
  millimetres there and read those fields from the test.
- **For a display check**, choose a tolerance in the scene's units and wait for the position to stay within it for
  several frames, with a timeout. After a correction, a guest can still be easing toward the target 20 ticks later.
- **A float read from a node can still be blending** when a collision count changes. For an exact impact check, record
  the result in simulation as an integer in the units the test needs, such as rounded pixels per second, and assert
  that value after the collision.
- **To test an exact hold**, store the first paused position in the simulation. On each later paused tick, increment a
  counter if the position differs. Check that the counter stays zero and that the match actually ran the expected
  number of paused ticks.
- **Count game messages once.** A simulated print can appear on both native stderr and Godot's stdout. In a headless
  test, connect to `root.get_node("Purr").logged` and count each `(kind, text)` with `kind == PurrRunner.Log.GAME`.
  Two events can print identical text, so keep both signal calls.
{% endtab %}
{% tab title="Three.js" %}
**Wait for the displayed result.** A discrete flag such as "finished" can change while a float or position is still
interpolating. For a race that stops four runners at 300 m, wait for both conditions on each page:

```js
await page.waitForFunction(() => {
    const { finished, runners } = window.check(); // expose the finish count and each distance in the hook
    return finished === 4 && runners.length === 4 && runners.every(r => Math.abs(r.distance - 300) < 0.001);
});
```

When teleporting a runner, call `this.snap()` directly in the `@simulate`, `@command` or `@on` method. If a helper
resets the runner, have it return a flag so the caller can snap.
{% endtab %}
{% tab title="Unreal" %}
Read the simulated Actors in the play world (`GEditor->PlayWorld`), for example with `TActorRange<AHero>`. Each frame,
an Actor gets its place and its `UPROPERTY` fields from the match, and `IsOwner()` says whether it's this machine's
player's. A field without `UPROPERTY` is this machine's, and the match never writes it.

Read only. Writing a match field from a test changes nothing in the match: the next frame puts the match's values
back. To ask the match for a change, send a command, as the arena's HUD does with
`Arena->SendCommand<&AArena::Restart>()`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A target to shoot at

To test hits, give the test something to hit: a scene of its own with a `Player` placed in it that nobody owns. An
object nobody owns reads the host's keys, so set its `speed` to 0 in the Inspector to keep it standing still. Put that scene in the build's scene list too.

The match plays the scenes that are open when the runner starts. The build's first scene isn't loaded unless it's one
of them, and that includes a match the test starts again.
{% endtab %}
{% endtabs %}

## Next

- [Running tests from the command line and CI](running-tests.md)
- [Testing with two machines](two-machines.md)
