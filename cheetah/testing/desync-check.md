---
description: Turn on the desync check to find code that doesn't give the same result on every machine.
---

# Find a desync

The desync check finds code that would make two machines disagree. You need only one machine. It runs every tick twice and names the field that came out differently the second time.

A *tick* is a fixed step of the match's time. A *desync* is when two machines get a different result for the same tick. The server then corrects one of them, and its player sees a jump.

## Turn it on

{% tabs %}
{% tab title="Unity" %}
```csharp
runner.SetDesyncCheck(true); // re-simulates each tick and logs any divergence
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

In a GDScript test of a C# game, call `purr.set_desync_check(true)` on the runner instead. See [Test a C# game from GDScript](pressing-keys.md#test-a-c-game-from-gdscript).
{% endtab %}
{% tab title="Three.js" %}
```ts
sim.setDesyncCheck(true);
```

To turn it on from the start, pass `desyncCheck: true` to `Simulation.load`. The [test hooks](setting-up.md) do this when the page's URL has `?desync`.
{% endtab %}
{% tab title="Unreal" %}
Tick **Project Settings > Plugins > PurrNet Cheetah > Debug > Desync Check**. Every match then starts with the check on.

To turn it on or off for the match that's running, from C++ or a Blueprint:

```cpp
GetGameInstance()->GetSubsystem<UPurrMatch>()->SetDesyncCheck(true);
```

A Shipping game never runs the check, whatever the setting says. `SetDesyncCheck` does nothing there.
{% endtab %}
{% endtabs %}

Then play. The check slows the game down, so turn it on only when you're looking for a problem, or in a test.

## Read the result

{% tabs %}
{% tab title="Unity" %}
The check logs every tick that came out differently.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Godot prints an error such as `Purr: Tick 148 gave a different result`, with the fields that differ when they're available. If nothing is wrong, it prints nothing.
{% endtab %}
{% tab title="Three.js" %}
A field that came out differently is reported as an error in the browser's console.
{% endtab %}
{% tab title="Unreal" %}
The Output Log says where the two runs of a tick came out differently, on `LogPurr` lines.
{% endtab %}
{% endtabs %}

To fix it, look at the code that writes that field. [Simulated scripts](../simulated-code/simulated-scripts.md) shows what is the same on every machine, and what is only on one.

## Make a test fail on a desync

{% tabs %}
{% tab title="Unity" %}
Turn the check on in the test's setup, once the runner exists. Check the test's log after the run.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In a `SceneTree` test, call `watch_match` once, after the runner has started and before you send input. End the test with `finish_test`. The test then fails on any problem the runner reports, including a desync:

```gdscript
var problems: Array[String] = []

func watch_match() -> void:
	var purr := root.get_node("Purr") as PurrRunner
	purr.logged.connect(func(kind: int, text: String) -> void:
		if kind == PurrRunner.Log.PROBLEM:
			problems.append(text))
	purr.set_desync_check(true)

func finish_test(assertion_failed: bool) -> void:
	quit(1 if assertion_failed or not problems.is_empty() else 0)
```
{% endtab %}
{% tab title="Three.js" %}
Make the test fail on console errors, as the [smallest test](README.md#the-smallest-test) does.
{% endtab %}
{% tab title="Unreal" %}
Turn the check on with the setting, or call `SetDesyncCheck(true)` once Play has started. Then fail the run on the plugin's errors and warnings. See [Run tests from the command line and CI](running-tests.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Limits

* The runner reports up to three mismatches each time you turn the check on.
* `Purr.status` doesn't say whether the check is on, or how many ticks passed.
* Changing the setting clears the live history. Turn it on before the part you want to record.
* The check needs a recorded input history. Sharded matches, and guests of a match with hidden state, keep only snapshots.
{% endtab %}
{% endtabs %}

## Next

* [Simulated scripts](../simulated-code/simulated-scripts.md): what you can write in simulated code.
* [Test with two machines](two-machines.md): compare the world on two real machines.
