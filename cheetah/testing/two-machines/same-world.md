---
description: Pause a host and a guest at the same tick in a test, and check that their whole worlds are the same.
---

# Check that both players have the same world

Every player's computer runs the whole match, so at the same tick both must have the same world. A *hash* is a short number made from that world. If two hashes are the same, everything in the world is.

[The desync check](../desync-check.md) finds most mistakes with one player, and names the field. Use this test when you want to be sure about two real players.

{% tabs %}
{% tab title="Unity" %}
## 1. Let the guest write down its world

A second script like [the guest of the first test](../two-machines.md), on its own GameObject:

{% code title="Assets/Game/CompareBot.cs" %}
```csharp
using System;
using System.Threading.Tasks;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;

// A build started with -compare plays for two seconds, and writes down its world
public class CompareBot : MonoBehaviour
{
    static bool started;

    async void Start()
    {
        if (started || !Environment.CommandLine.Contains("-compare")) return;
        started = true;
        DontDestroyOnLoad(gameObject);
        await Session.ConnectAsync("127.0.0.1", 47613);

        // A build keeps past ticks only when you ask
        var runner = PurrRunner.current;
        runner.timeTravel = PurrTimeTravel.EditorAndPlayers;
        runner.KeepTicks();
        runner.editInput += HoldD;
        await Task.Delay(2000);

        var tick = runner.status.verifiedTick;
        runner.Pause();
        runner.ShowTick(tick);
        await Task.Delay(100);
        System.IO.File.WriteAllText("guest.txt", $"{tick} {runner.travel.hash}");
        Application.Quit();
    }

    static void HoldD(ref PurrEmbedInput input) => input.Hold("d");
}
```
{% endcode %}

## 2. Compare it with the host's

{% code title="Assets/Tests/SameWorldTests.cs" %}
```csharp
using System.Collections;
using System.Diagnostics;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class SameWorldTests
{
    [UnityTest]
    public IEnumerator BothPlayersHaveTheSameWorld()
    {
        yield return SceneManager.LoadSceneAsync("Game");
        Session.Open(47613);

        // The guest plays, writes down its world and quits
        System.IO.File.Delete("guest.txt");
        var game = System.IO.Path.GetFullPath("Builds/Game.exe");
        var guest = Process.Start(game, "-batchmode -nographics -compare -logFile guest.log");
        var end = Time.realtimeSinceStartup + 30;
        while (!guest.HasExited && Time.realtimeSinceStartup < end) yield return null;
        if (!guest.HasExited) guest.Kill();
        Assert.IsTrue(System.IO.File.Exists("guest.txt"), "the guest wrote nothing. See guest.log");

        // The host's world at the same tick
        var said = System.IO.File.ReadAllText("guest.txt").Split(' ');
        var tick = uint.Parse(said[0]);
        var runner = PurrRunner.current;
        Assert.IsTrue(runner.Pause(), runner.travel.why);
        Assert.IsTrue(runner.ShowTick(tick));
        yield return null;
        Assert.AreEqual(said[1], runner.travel.hash.ToString(), $"the worlds differ at tick {tick}");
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
Like [the first test](../two-machines.md), this script runs twice. The guest writes its world to a file, and the host compares it with its own:

{% code title="tests/same_world.gd" %}
```gdscript
extends SceneTree

const REPORT := "user://guest.txt"


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	_run.call_deferred()


func _run() -> void:
	var purr := root.get_node("Purr")
	purr.godot_network = true
	purr.bind_address = "127.0.0.1"

	# The guest plays for two seconds, and writes down its world
	if "guest" in OS.get_cmdline_user_args():
		await Session.join_async("127.0.0.1:47123")
		Session.set_time_travel(10.0)
		_key(KEY_RIGHT, true)
		await create_timer(2.0).timeout
		var tick: int = purr.status.verified_tick
		var file := FileAccess.open(REPORT, FileAccess.WRITE)
		file.store_string("%d %s" % [tick, await _hash_at(tick)])
		file.close()
		quit()
		return

	# The host starts the guest, and waits until it's done
	if FileAccess.file_exists(REPORT):
		DirAccess.remove_absolute(REPORT)
	await Session.open_async(47123)
	Session.set_time_travel(10.0)
	var guest := OS.create_process(OS.get_executable_path(),
			["--headless", "--path", ProjectSettings.globalize_path("res://"),
			"--script", "res://tests/same_world.gd", "--", "guest"])
	var end := Time.get_ticks_msec() + 30000
	while OS.is_process_running(guest) and Time.get_ticks_msec() < end:
		await process_frame
	if not FileAccess.file_exists(REPORT):
		OS.kill(guest)
		print("FAIL: the guest wrote nothing")
		return quit(1)

	# The host's world at the same tick
	var said := FileAccess.get_file_as_string(REPORT).split(" ")
	var passed := await _hash_at(int(said[0])) == said[1]
	print("PASS" if passed else "FAIL: the worlds differ at tick " + said[0])
	quit(0 if passed else 1)


# The hash of the world at a tick
func _hash_at(tick: int) -> String:
	Session.pause()
	Session.show_tick(tick)
	await process_frame
	return Session.travel().hash


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)
```
{% endcode %}

`Session.set_time_travel` keeps the last ten seconds, so both can show a past tick.
{% endtab %}
{% tab title="Three.js" %}
Let the page keep its last ten seconds, in `src/main.ts`:

```ts
const sim = await Simulation.load(game, {
    scene, canvas, start: true,
    timeTravel: { keepSeconds: 10 },
});
```

Then add these to [the test with two players](../two-machines.md), and call `await compare(host, guest)` when something has happened:

```js
// The hash of a page's world at one tick
async function hashAt(page, tick) {
    await page.evaluate((t) => { window.sim.pause(); window.sim.showTick(t); }, tick);
    const hash = await page.waitForFunction((t) => {
        const { shown, hash } = window.sim.travel;
        return shown === t && !/^0*$/.test(hash) && hash;
    }, tick, { timeout: 5000 });
    await page.evaluate(() => window.sim.resume());
    return hash.jsonValue();
}

async function compare(host, guest) {
    // A tick that both pages will have
    const pages = [host, guest];
    const lasts = await Promise.all(pages.map((page) => page.evaluate(() => window.sim.travel.last)));
    const tick = Math.max(...lasts) + 1;
    for (const page of pages) await page.waitForFunction((t) => window.sim.travel.last >= t, tick);

    const [a, b] = await Promise.all([hashAt(host, tick), hashAt(guest, tick)]);
    if (a !== b) throw new Error(`At tick ${tick} the host has ${a}, and the guest ${b}`);
}
```
{% endtab %}
{% tab title="Unreal" %}
In both processes, keep past ticks from the start, pause at the same tick, and log the hash:

```cpp
Match->KeepTicks(10);               // Once the match runs
// ... play, and agree on a tick ...
Match->SetPaused(true);
Match->ShowTick(Tick);
// In the next frame
UE_LOG(LogTemp, Display, TEXT("%d %llx"), Match->GetTravel().Shown, Match->GetTravel().Hash);
```
{% endtab %}
{% endtabs %}

## Good to know

* **Choose a tick that the server has confirmed.** A guest's latest ticks are predictions, and those can differ.
* **A hash is 0 until you pause and show a tick.** Two zeros prove nothing.
* **Hidden state gives different worlds.** With [state you hide from a player](../../multiplayer/hiding-state.md), compare the fields that both can see instead.
* **After you load a checkpoint, or the host leaves, ticks count from 0 again.** Choose a new tick after that.

## Next

* [Find a desync](../desync-check.md): when the worlds differ.
* [Record, replay and go back in time](../time-travel.md): play a match again, tick by tick.
