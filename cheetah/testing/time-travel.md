---
description: Pause a match, drag it back to an earlier moment and go on from there. Save a recording, and check that it replays the same.
---

# Record, replay and go back in time

Did something odd just happen? Pause the match, drag it back, and look at that moment again. You can go on from there, or save a recording.

## Go back while you play

{% tabs %}
{% tab title="Unity" %}
Open **Tools > PurrNet Cheetah > Time Travel** and press Play. Pause, then drag the slider.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Press Play and open the debugger's **Time Travel** tab. Pause, then drag the slider.
{% endtab %}
{% tab title="Three.js" %}
There's no window for it. Call these in the browser's console, with [`window.sim`](setting-up.md):

```js
sim.setTimeTravel(10);         // Keep the last ten seconds
sim.pause();
sim.showTick(sim.travel.last - 60);    // One second back
sim.resume();
```
{% endtab %}
{% tab title="Unreal" %}
Open **Tools > Cheetah Time Travel** and press Play. Pause, then drag the slider.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
| Button | What it does |
|---|---|
| **Pause**, **Resume** | Stops at the latest tick, and goes on |
| **Back**, **Step** | Shows the tick before, or the next one |
| **Continue From Here** | The match goes on from the tick you see. The later ones are dropped, for every player |
| **Save Recording...** | Saves the match from its start, as a `.purrrec` file |
| **Open Recording...** | Replays such a file, and checks that every tick comes out the same |
{% endtab %}
{% endtabs %}

A pause stops only what you see. If others are in the match, it goes on for them, and Resume takes you to the latest tick. To pause the game for everyone, use [the match's time scale](../simulated-code/time-scale.md).

## Test that a match replays the same

A match must give the same result every time. This test plays for two seconds, saves a recording, and replays it:

{% tabs %}
{% tab title="Unity" %}
{% code title="Assets/Tests/ReplayTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class ReplayTests
{
    [UnityTest]
    public IEnumerator TheMatchReplaysTheSame()
    {
        yield return SceneManager.LoadSceneAsync("Game");
        Session.Start();
        yield return new WaitForSeconds(2);     // Play something here

        // Save the recording
        var runner = PurrRunner.current;
        Assert.IsTrue(runner.Pause(), runner.travel.why);
        var recording = runner.Recording();
        var last = runner.travel.last;

        // Replay it to its last tick
        Assert.IsTrue(runner.Replay(recording), runner.travel.refused);
        Assert.IsTrue(runner.ShowTick(last));
        yield return null;
        Assert.AreEqual(last, runner.travel.checkedTo);
        Assert.AreEqual(0u, runner.travel.differs, "the first tick that came out differently");
    }

    // The next test starts with its own runner
    [UnityTearDown]
    public IEnumerator End()
    {
        Object.Destroy(PurrRunner.current.gameObject);
        yield return null;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
{% code title="tests/test_replay.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	Session.start()
	_run.call_deferred()


func _run() -> void:
	await process_frame
	Session.set_time_travel(10.0)              # Keep ten seconds, once the match runs
	await create_timer(2.0).timeout            # Play something here

	# Save the recording
	if not Session.pause():
		return _end("FAIL: " + str(Session.travel().why))
	var recording := Session.recording()
	var last: int = Session.travel().last

	# Replay it to its last tick
	if not Session.replay(recording) or not Session.show_tick(last):
		return _end("FAIL: " + str(Session.travel().refused))
	await process_frame
	var travel := Session.travel()
	var same: bool = travel.checked == last and travel.differs == 0
	_end("PASS" if same else "FAIL: tick %d came out differently" % travel.differs)


func _end(result: String) -> void:
	print(result)
	quit(0 if result == "PASS" else 1)
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Start the page with `timeTravel: { keepSeconds: 10 }` in `Simulation.load`. Then, in [your test](README.md#write-a-small-test), after it has played for a while:

```js
// Save the recording, and replay it to its last tick
const { last, checked, differs } = await page.evaluate(() => {
    const sim = window.sim;
    sim.pause();
    const recording = sim.recording(), last = sim.travel.last;
    sim.replay(recording);
    sim.showTick(last);
    sim.frame();
    return { last, ...sim.travel };
});
if (checked !== last || differs !== 0) throw new Error(`tick ${differs} came out differently`);
```
{% endtab %}
{% tab title="Unreal" %}
Once Play runs in [your test](README.md#write-a-small-test), and after it has played for a while:

```cpp
UPurrMatch* Match = GEditor->PlayWorld->GetGameInstance()->GetSubsystem<UPurrMatch>();

// Save the recording
TestTrue(TEXT("paused"), Match->SetPaused(true));
const FString File = FPaths::ProjectSavedDir() / TEXT("match.purrrec");
TestTrue(TEXT("saved"), Match->SaveRecording(File));
const int32 Last = Match->GetTravel().Last;

// Replay it to its last tick
FString Why;
TestTrue(TEXT("replays"), Match->Replay(File, Why));
TestTrue(TEXT("shows the last tick"), Match->ShowTick(Last));
```

And in the next frame:

```cpp
TestEqual(TEXT("checked every tick"), Match->GetTravel().Checked, Last);
TestEqual(TEXT("the first tick that came out differently"), Match->GetTravel().Differs, 0);
```
{% endtab %}
{% endtabs %}

If a tick came out differently, [the desync check](desync-check.md) names the field.

## Choose how far back you can go

{% tabs %}
{% tab title="Unity" %}
Your runner keeps the last 10 seconds ready, in the editor. Set **Keep Seconds** on it to change that. You can go back further too, but it takes longer.

Set **Time Travel** to **Editor And Players**, and builds record too. A tester can then send you a recording with a bug report, from `runner.SaveRecording(path)`.
{% endtab %}
{% tab title="Godot" %}
In a script or a test, nothing is kept until you ask. `Purr.set_time_travel(10.0)` keeps the last ten seconds ready. Call it once the match runs.
{% endtab %}
{% tab title="Godot C#" %}
In a script or a test, nothing is kept until you ask. `Session.SetTimeTravel(10f)` keeps the last ten seconds ready. Call it once the match runs.
{% endtab %}
{% tab title="Three.js" %}
Nothing is kept until you ask. `sim.setTimeTravel(10)` keeps the last ten seconds, and `timeTravel: { keepSeconds: 10 }` in `Simulation.load` does it from the start.
{% endtab %}
{% tab title="Unreal" %}
The window's **Keep** sets how many seconds are ready, 10 at first. You can go back further too, but it takes longer.

A packaged game keeps nothing until you call `KeepTicks(10)` on `UPurrMatch`, once the match runs.
{% endtab %}
{% endtabs %}

## Next

* [Every call and value of time travel](time-travel/details.md): the whole list, for each engine.
* [Find a desync](desync-check.md): when a character snaps back or a shot vanishes.
* [Change the game while you play](while-you-play.md): edit objects and values while the match runs.
