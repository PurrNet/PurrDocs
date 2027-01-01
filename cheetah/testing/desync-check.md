---
description: Turn on the desync check to find the field that doesn't come out the same for every player.
---

# Find a desync

A *desync* is when two players' computers get a different result for the same moment. The server then corrects one of them, and that player sees a jump: a character snaps back, or a shot vanishes.

The desync check finds the cause, and you need only one player. It runs every tick twice, and names the field that came out differently.

## Turn it on

{% tabs %}
{% tab title="Unity" %}
```csharp
PurrRunner.current.SetDesyncCheck(true);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
Purr.set_desync_check(true)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
Session.SetDesyncCheck(true);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
sim.setDesyncCheck(true);
```

Or have it on from the start, with `desyncCheck: true` in `Simulation.load`.
{% endtab %}
{% tab title="Unreal" %}
Tick **Project Settings > Plugins > PurrNet Cheetah > Debug > Desync Check**.

To turn it on for one match, call this, from C++ or a Blueprint:

```cpp
GetGameInstance()->GetSubsystem<UPurrMatch>()->SetDesyncCheck(true);
```

A Shipping game never runs the check.
{% endtab %}
{% endtabs %}

Then play. The check slows your game down, so turn it off when you're done.

## Read the result

{% tabs %}
{% tab title="Unity" %}
The Console names each tick that came out differently, and the fields. It says nothing if all is well.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The Output panel shows an error such as `Purr: Tick 148 gave a different result`, with the fields. It says nothing if all is well.
{% endtab %}
{% tab title="Three.js" %}
The browser's console shows an error with the field. It says nothing if all is well.
{% endtab %}
{% tab title="Unreal" %}
The Output Log shows an error on a `LogPurr` line, with the fields. It says nothing if all is well.
{% endtab %}
{% endtabs %}

Then look at the code that writes that field. It reads something that isn't the same for everyone, such as the computer's clock or a value from an ordinary script. [Simulated scripts](../simulated-code/simulated-scripts.md) shows what you can use instead.

## Make a test fail on a desync

{% tabs %}
{% tab title="Unity" %}
Turn the check on in your test, once the match has started. It logs a desync as an error, and Unity's test runner fails a test that logs one.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Collect what the runner reports, and fail if there's anything. In [your test](README.md#write-a-small-test):

```gdscript
var problems: Array[String] = []


# Call this once, after the match has started
func _watch() -> void:
	var purr := root.get_node("Purr") as PurrRunner
	purr.logged.connect(func(kind: int, text: String) -> void:
		if kind == PurrRunner.Log.PROBLEM:
			problems.append(text))
	purr.set_desync_check(true)


func _end(result: String) -> void:
	print(result, "\n".join(problems))
	quit(0 if result == "PASS" and problems.is_empty() else 1)
```
{% endtab %}
{% tab title="Three.js" %}
[The first test](README.md#write-a-small-test) fails on every error in the browser's console. So you only need to turn the check on in your page:

```ts
const sim = await Simulation.load(game, {
    scene, canvas, start: true,
    desyncCheck: new URLSearchParams(location.search).has("desync"),
});
```

Then open the page with `?desync`.
{% endtab %}
{% tab title="Unreal" %}
Turn on the setting, or call `SetDesyncCheck(true)` once Play has started. An error in the Output Log fails the test, and that includes a desync.
{% endtab %}
{% endtabs %}

## Good to know

* **It helps with real players too.** Turn it on for a guest, and it names the fields each time the server corrects that guest.
* **You get three reports at most.** Turn the check off and on again for more.
* **Turn it on before you record.** Changing it clears what [time travel](time-travel.md) has kept.
* **It can't check everything.** It skips a guest that you [hide state from](../multiplayer/hiding-state.md), and a world split between servers with [`shards`](../multiplayer/settings.md).

## Next

* [What you can write in simulated scripts](../simulated-code/simulated-scripts.md): shared and local fields.
* [Check that two real players have the same world](two-machines/same-world.md): compare every value in one line.
