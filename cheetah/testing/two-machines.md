---
description: Play a host and a guest on one computer in a test, and check that both see the same match.
---

# Test with two machines

A test can start two copies of your game on one computer, a host and a guest, and play them together. Use it for what one machine can't show: joining, leaving, another player's input and corrected predictions.

Check three things:

1. **The join worked on both sides.** The host sees the guest's player, and the guest sees its own.
2. **Input reaches the other machine.** The guest presses a key, and the host sees the result.
3. **Both machines have the same world.** A *tick* is a fixed step of the match's time. A tick is *verified* once the server has confirmed it. At the same verified tick, the world's *hash*, a short number made from the whole world, must be the same on both.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, Cheetah can't start a second machine for you. For the third check, call `SetPaused(true)` and `ShowTick(Tick)` with the same verified tick on both machines. Then compare `GetTravel().Hash`.
{% endhint %}

## Join two processes

Run two Unreal processes of the same build, and join them through a room. Use the game instance's `UPurrMatch` subsystem:

1. **On the host**, call `Open()` and wait until `GetRoom()` gives the room's code.
2. Pass the code to the other process. A file both can read is enough.
3. **On the guest**, call `Join(Code)`. Wait until `GetState()` is `EPurrSessionState::Connected` and `IsServer()` is false. If the join fails, `OnDisconnected` says why.
4. Read what each side shows, as on one machine. For example, check that the host has an Actor for the guest's player.

Without a world to tick the match, such as in a commandlet, each process calls `Advance(DeltaSeconds)` in its wait loops.

[Host and join in Unreal](../unreal/playing-together.md) explains rooms.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
The test runs in the editor and hosts the match. It starts a built player of the same project, which joins as the guest. The example plays the [arena shooter](../getting-started/arena-shooter.md) and compares the world on both. It needs a scene without a Lion transport. If you have one, see [Connect with Lion's UDP Transport](#connect-with-lions-udp-transport).

## 1. Let a built player join

Put this plain script on its **own root GameObject** in the game's first scene. Keep simulated scripts off that object and its children, or a search of the scene can find an old solo copy.

{% code title="CommandLineJoin.cs" %}
```csharp
using System;
using System.Collections;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;

public class CommandLineJoin : MonoBehaviour
{
    static bool attempted;

    static void Drive(ref PurrEmbedInput input) { input = default; input.Hold("d"); }

    IEnumerator Start()
    {
        var args = Environment.GetCommandLineArgs();
        var at = Array.IndexOf(args, "-join");
        if (attempted || at < 0 || at + 1 >= args.Length) yield break;
        attempted = true;
        DontDestroyOnLoad(gameObject);
        Session.Connect("127.0.0.1", int.Parse(args[at + 1]));
        var report = Array.IndexOf(args, "-report");
        if (report < 0 || report + 1 >= args.Length) yield break;

        var deadline = Time.realtimeSinceStartup + 45;
        while (Time.realtimeSinceStartup < deadline)
        {
            yield return null;
            var runner = PurrRunner.current;
            if (runner == null || runner.status.server != 0) continue;
            var players = FindObjectsByType<Player>(FindObjectsSortMode.None);
            if (players.Length != 2 || !Array.Exists(players, p => p.isOwner)) continue;

            runner.timeTravel = PurrTimeTravel.EditorAndPlayers;
            runner.KeepTicks();
            uint tick = runner.status.verifiedTick + 60;
            runner.editInput += Drive;
            while (runner.status.verifiedTick < tick && Time.realtimeSinceStartup < deadline)
                yield return null;
            runner.editInput -= Drive;
            if (runner.status.verifiedTick < tick || !runner.Pause()) break;
            yield return null;
            if (!runner.ShowTick(tick) || runner.travel.shown != tick || runner.travel.hash == 0) break;
            System.IO.File.WriteAllText(args[report + 1], $"{tick} {runner.travel.hash:X16}");
            Application.Quit(0);
            yield break;
        }
        Debug.LogError($"Guest failed to join or inspect the tick. {PurrRunner.current?.message}");
        Application.Quit(1);
    }
}
```
{% endcode %}

* `-join <port>` makes the player join the match on that port.
* `-report <file>` makes it wait for its own player and hold D. Then it writes a verified tick and the world's hash at that tick to the file.

Joining can load the scene again. `DontDestroyOnLoad` keeps the script alive, and `attempted` stops the new copy from joining a second time.

## 2. Write the test

{% code title="TwoMachineTests.cs" %}
```csharp
using System.Collections;
using System.Diagnostics;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class TwoMachineTests
{
    const int Port = 47613;
    PurrRunner runner;
    Process player;

    static string ReadShared(string path)
    {
        using var file = new System.IO.FileStream(path, System.IO.FileMode.Open,
            System.IO.FileAccess.Read, System.IO.FileShare.ReadWrite | System.IO.FileShare.Delete);
        using var reader = new System.IO.StreamReader(file);
        return reader.ReadToEnd();
    }

    [UnitySetUp]
    public IEnumerator Open()
    {
        yield return SceneManager.LoadSceneAsync("Arena");
        runner = Object.FindAnyObjectByType<PurrRunner>();
        if (runner == null) runner = new GameObject("Purr").AddComponent<PurrRunner>();
        Assert.IsTrue(runner.running, $"the match runs: {runner.message}");
    }

    [UnityTearDown]
    public IEnumerator Close()
    {
        if (player != null)
        {
            if (!player.HasExited) player.Kill();
            player.Dispose();
            player = null;
        }
        Object.Destroy(runner.gameObject);
        yield return null;
    }

    [UnityTest]
    public IEnumerator ABuiltPlayerJoins()
    {
        runner.timeTravel = PurrTimeTravel.EditorAndPlayers;
        runner.KeepTicks();
        Session.Open(Port); // listens on the port: no transport to add
        var exe = System.IO.Path.GetFullPath("Builds/Arena/Arena.exe");
        Assert.IsTrue(System.IO.File.Exists(exe), $"build the player into {exe} first");
        var report = System.IO.Path.GetFullPath($"peer-{System.Guid.NewGuid():N}.txt");
        var args = $"-batchmode -nographics -join {Port} -report \"{report}\" -logFile \"{report}.log\"";
        player = Process.Start(new ProcessStartInfo(exe, args)
        {
            UseShellExecute = false,
            CreateNoWindow = true,
        });

        var until = Time.realtimeSinceStartup + 60;
        while (Object.FindObjectsByType<Player>(FindObjectsSortMode.None).Length < 2)
        {
            Assert.IsFalse(player.HasExited, $"the player ended: see {report}.log");
            Assert.Less(Time.realtimeSinceStartup, until, $"a second player joined: {runner.message}");
            yield return null;
        }
        while (!player.HasExited)
        {
            Assert.Less(Time.realtimeSinceStartup, until, $"guest timed out: see {report}.log");
            yield return null;
        }
        Assert.AreEqual(0, player.ExitCode, $"see {report}.log");
        Assert.IsTrue(System.IO.File.Exists(report), $"Guest wrote no report. See {report}.log");
        var parts = ReadShared(report).Split(' ');
        var tick = uint.Parse(parts[0]);
        Assert.IsTrue(runner.status.verifiedTick >= tick && runner.travel.first <= tick);
        Assert.IsTrue(runner.Pause(), runner.travel.why);
        yield return null;
        Assert.IsTrue(runner.ShowTick(tick));
        Assert.AreEqual(tick, runner.travel.shown);
        Assert.AreEqual(parts[1], runner.travel.hash.ToString("X16"), $"world at tick {tick}");
    }
}
```
{% endcode %}

The guest chooses the tick after it has joined, so a slow launch can't miss it. The host records from the start. After the guest exits, the host reads the report and compares its world at that same tick.

This comparison works when both players see the full world.

## 3. Build the player and run

1. If the project is clean, or you changed the game, run `PurrNet.Cheetah.Editor.PurrBuild.Batch` in a separate editor run first ([the command](running-tests.md)). Unity then compiles the generated C# before it builds the player. Check the exit code: opening the editor alone can succeed even when the simulation has errors.
2. Build the player to `Builds/Arena/Arena.exe`, with **File > Build Profiles** or `BuildPipeline.BuildPlayer` in an editor script. Its scene list must include the scene with `CommandLineJoin`.
3. Run the test.

Build the player again after every change. It must come from the same scripts and scenes as the editor plays, or its join gives an error that says so. See [Fix a refused join](../multiplayer/refused-joins.md).

## Compare the same tick

If you write your own comparison, turn on time travel on both machines before the action. In a built test player, set `runner.timeTravel = PurrTimeTravel.EditorAndPlayers` and call `runner.KeepTicks()`.

Then agree on a tick:

* **If the machines can share a file**, one writes the tick and the other reads it, as above.
* **If they can't**, save `Match.tick` in the simulated join handler when the second player joins. In a fresh match, both tests can use that field plus the same offset. A join at tick 27 and an offset of 260 give tick 287 on both, whenever each test sees the join. Keep enough history for both to show that tick.
* **After you load a checkpoint**, share a future tick from the reopened host's history, such as `runner.status.verifiedTick + 260`. The game clock can start from a different number.

On each machine:

1. Wait, with a time limit, until `runner.status.verifiedTick` reaches the agreed tick.
2. Call `runner.Pause()`, yield a frame and call `runner.ShowTick(agreed)`.
3. Check that both calls succeeded and that `runner.travel.shown == agreed`.
4. Compare `runner.travel.hash`.

After `runner.Step()`, yield a frame before you read views.

## Connect with Lion's UDP Transport

`Session.Open(port)` needs no transport. With nothing else in the scene, it listens on that port, and `Session.Connect("127.0.0.1", port)` joins it with no relay.

With Lion's UDP Transport, change three things, so both machines use that transport:

1. Set `Port` to the transport's Server Port (default 5000).
2. Use `Session.Open()` on the host.
3. In `CommandLineJoin`, replace the `Session.Connect` line with `Session.Join("127.0.0.1:" + args[at + 1]);`.

See [Where a match is played](../multiplayer/where-a-match-is-played.md).

## Connect again after a checkpoint

In a standalone UDP test, call `Session.Open(port)` on the host again after it loads a checkpoint. Once the host is open, call `Session.Connect("127.0.0.1", port)` on a guest on the same machine. See [Save and restore the match](checkpoints.md).

## If the test fails

* **Check the join on both machines.** `runner.running` only says the runner has a match, and it can stay true after a refused join. Wait, with a time limit, until the host sees the second player and the guest sees its own. Wait for the entries of a list before you index it on the guest.
* **Look at the guest too.** If the connection fails before the request reaches the host, the host has no join to report. Catch exceptions from the guest's connection call as well as disconnect reasons. Add the guest's `runner.message` to its output: the reason can be there without being in `-logFile`.
* **Use a new log path for each run.** On Windows, another process may still hold the file. Open it with `FileAccess.Read` and `FileShare.ReadWrite | FileShare.Delete`, as `ReadShared` does for the report. The file can still be growing, so wait for the guest to exit before you read it.
* **Confirm the last action before you leave.** A guest can see its own predicted delivery before the host has accepted it. Wait for a verified delivery event, or for the host to report the new total, before `Session.Leave()`. Give the wait a time limit, and report the last `runner.status.verifiedTick`.
* **Clean up in teardown.** Destroy persistent objects the test made outside the runner. They can still hold the previous match's values.
* **Find missing build warnings.** `report.summary.totalWarnings` can count warnings that the editor log leaves out. Go through `report.steps` in the returned `BuildReport` and print each warning in `step.messages`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The test runs two Godot processes. The host opens the match and starts the guest itself. They connect over Godot's own UDP (`godot_network` on `Purr`), on `127.0.0.1`, so nothing leaves the machine.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Write the test

The example plays the [arena shooter](../getting-started/arena-shooter.md). The host opens the match, starts the client and watches for two players:

{% code title="tests/host.gd" %}
```gdscript
# tests/host.gd
extends SceneTree

const PORT := 47123


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
	_run.call_deferred()


func _run() -> void:
	var startup_deadline := Time.get_ticks_msec() + 30000
	while current_scene == null or Match.tick < 1:
		if Time.get_ticks_msec() >= startup_deadline:
			printerr("Timed out waiting for the main scene and the first match tick")
			quit(1)
			return
		await process_frame
	var purr := root.get_node("Purr")
	purr.bind_address = "127.0.0.1"
	purr.godot_network = true
	if not Session.open(PORT):
		quit(1)
		return
	var open_deadline := Time.get_ticks_msec() + 10000
	while not purr.status.get("open", false):
		if Time.get_ticks_msec() >= open_deadline:
			printerr("Host did not open: ", purr.status)
			quit(1)
			return
		await process_frame
	var client := OS.create_process(OS.get_executable_path(), ["--headless", "--path",
		ProjectSettings.globalize_path("res://"), "--script", "res://tests/client.gd"])
	var deadline := Time.get_ticks_msec() + 60000
	if client <= 0:
		quit(1)
		return
	var player_script := load("res://player.gd")
	var saw_both := false
	while OS.is_process_running(client) and Time.get_ticks_msec() < deadline:
		saw_both = saw_both or Simulated.find_all(player_script).size() == 2
		await process_frame
	if OS.is_process_running(client):
		OS.kill(client)
		quit(1)
		return
	var result := OS.get_process_exit_code(client)
	print("host saw both players: %s, client exit: %d" % [saw_both, result])
	quit(0 if saw_both and result == 0 else 1)
```
{% endcode %}

The client joins. It waits until it sees both players and owns one of them:

{% code title="tests/client.gd" %}
```gdscript
# tests/client.gd
extends SceneTree

const PORT := 47123


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
	_run.call_deferred()


func _run() -> void:
	var startup_deadline := Time.get_ticks_msec() + 30000
	while current_scene == null or Match.tick < 1:
		if Time.get_ticks_msec() >= startup_deadline:
			printerr("Timed out waiting for the main scene and the first match tick")
			quit(1)
			return
		await process_frame
	var purr := root.get_node("Purr")
	purr.bind_address = "127.0.0.1"
	purr.godot_network = true
	if not Session.join("127.0.0.1:%d" % PORT):
		quit(1)
		return
	var player_script := load("res://player.gd")
	# A solo player can already be owned while the connection is starting.
	var deadline := Time.get_ticks_msec() + 30000
	while Time.get_ticks_msec() < deadline:
		await process_frame
		if purr.status.get("state", 0) != 2 or purr.status.get("server", true):
			continue
		var players = Simulated.find_all(player_script)
		if players.size() != 2:
			continue
		for p: Node in players:
			if p.get("is_owner"):
				print("client joined as ", p.get("owner_id"))
				quit(0)
				return
	printerr("client didn't join: ", purr.status)
	quit(1)
```
{% endcode %}

[Build the game](running-tests.md), then run the host. It starts the client:

```
godot --headless --path . --script res://tests/host.gd
```
{% endtab %}
{% tab title="Godot C#" %}
## Write the test

The example plays [your first game](../getting-started/your-first-game.md). Both processes run the same script, and the guest gets a `guest` argument. Each checks that it sees two movers. For your own game, change the script path and the expected count, and check its scores or positions too.

{% code title="tests/host.gd" %}
```gdscript
extends SceneTree

const PORT := 45871
var mover_script: Script

func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
	_run.call_deferred()

func _run() -> void:
	mover_script = load("res://Mover.cs")
	var deadline := Time.get_ticks_msec() + 30000
	while current_scene == null or Match.tick < 1:
		if Time.get_ticks_msec() >= deadline:
			printerr("The solo match did not start")
			quit(1)
			return
		await process_frame
	var purr := root.get_node("Purr") as PurrRunner
	purr.bind_address = "127.0.0.1"
	purr.godot_network = true
	if OS.get_cmdline_user_args().has("guest"):
		if not Session.join("127.0.0.1:%d" % PORT):
			quit(1)
			return
		deadline = Time.get_ticks_msec() + 30000
		while Time.get_ticks_msec() < deadline:
			await process_frame
			if purr.status.get("state") == 2 and not purr.status.get("server", true) and _two_movers():
				print("guest sees both movers")
				quit(0)
				return
		printerr("Guest timed out: ", purr.status)
		quit(1)
		return

	if not Session.open(PORT):
		quit(1)
		return
	var open_deadline := Time.get_ticks_msec() + 10000
	while not purr.status.get("open", false):
		if Time.get_ticks_msec() >= open_deadline:
			printerr("Host did not open: ", purr.status)
			quit(1)
			return
		await process_frame
	var guest := OS.create_process(OS.get_executable_path(), ["--headless", "--path",
		ProjectSettings.globalize_path("res://"), "--script", "res://tests/host.gd", "--", "guest"])
	if guest <= 0:
		printerr("Could not start the guest")
		quit(1)
		return
	deadline = Time.get_ticks_msec() + 70000
	var seen := false
	while OS.is_process_running(guest) and Time.get_ticks_msec() < deadline:
		await process_frame
		seen = seen or _two_movers()
	if OS.is_process_running(guest):
		OS.kill(guest)
		printerr("Guest exceeded its deadline")
		quit(1)
		return
	var result := OS.get_process_exit_code(guest)
	print("Host saw both movers: ", seen, ", guest exit: ", result)
	quit(0 if seen and result == 0 else 1)

func _two_movers() -> bool:
	return Simulated.find_all(mover_script).size() == 2
```
{% endcode %}

[Build the game](running-tests.md), then run the host. It starts the guest:

```
godot --headless --path . --script res://tests/host.gd
```

From a GDScript test, `Simulated.find_all` accepts a C# script. It includes live nodes kept across scene changes.

To send more detail from the guest, write a file under `user://` and read it on the host after the guest exits successfully. Use a new file name for each run. Godot reads JSON numbers as floats, so convert small counters with `int(...)`. Write hashes and 64-bit IDs as strings from the start.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Good to know:

* **Set `bind_address` before `Session.open` and `Session.join`**, on both. It is the address Godot's network listens on. `"127.0.0.1"` is only this machine. `"*"`, the default, is every address of the machine.
* **Check that the guest is connected** before you look for its player: `purr.status.state == 2` and `not purr.status.server`. A solo player can already be owned while the connection starts.
* **If your game has spare player nodes**, count the ones that have an owner.
* **Save the disconnect reason** when it arrives.
* **Give the guest its own log** with `--log-file` when the host launches it.

## Compare the same tick on both machines

This function prints the world's hash at one tick:

```gdscript
func report_tick(agreed: int) -> void:
	var purr := root.get_node("Purr") as PurrRunner
	var deadline := Time.get_ticks_msec() + 10000
	while int(purr.status.get("verified_tick", -1)) < agreed and Time.get_ticks_msec() < deadline:
		await process_frame
	if int(purr.status.get("verified_tick", -1)) < agreed:
		printerr("Tick was never verified: ", agreed)
		quit(1)
		return
	if not purr.pause():
		printerr(purr.travel().why)
		quit(1)
		return
	await process_frame
	if not purr.show_tick(agreed) or purr.travel().shown != agreed:
		printerr("Could not show tick ", agreed)
		quit(1)
		return
	print("tick ", agreed, " hash ", purr.travel().hash)
	purr.resume()
```

1. Once connected, call `root.get_node("Purr").set_time_travel(10.0)` on each machine. Both then keep the last ten seconds.
2. On the host, choose a future tick, for example `int(root.get_node("Purr").status.verified_tick) + 240`. Send it to the client through a new test file or a test message.
3. Press different keys on each machine.
4. Wait, with a time limit, until both have verified that tick and still have it in their history.
5. Call `report_tick` on each with the same number, and compare the hashes.

Fail on a nonzero exit, a timeout, a missing report, or a different tick or hash. Capture stdout and stderr of both processes. A matching hash checks only that tick, and only works when both machines simulate the full world.

**After you load a checkpoint**, the history and `verified_tick` start again at zero, while `Match.tick` continues from the saved game. Use `travel().shown` to check the history tick.

**To compare node fields too**, wait while paused, with a time limit, for the state you expect. Read the fields before you resume. The screen can take several frames to catch up.

## Play over a network or the relay

* **On two computers**, leave `bind_address` as it is and join the host's address: `Session.join("192.168.1.20:47123")`.
* **Over PurrNet's relay**, the host calls `Session.open()`, and `Session.room` has the room a moment later. The guest calls `Session.join(room)`. Pass the room on the guest's command line, after `--`, and read it with `OS.get_cmdline_user_args()`.

## Start both processes from a script

A CI script can start both processes instead of the host. Keep the setup and join code above, and make these changes:

1. In the host, remove the `OS.create_process` call and the code that watches the child.
2. In the host, call `print("HOST_READY")` once `purr.status.get("open", false)` is true. Keep advancing frames until the guest joins. Call `quit(1)` if the time limit passes.
3. In the guest, replace the early success exit with a check of the game. Use a change only the guest can cause. For example, the guest pushes a switch, and both wait to see the door open.
4. Before the host closes, let it reset the puzzle and wait until the guest acknowledges the reset in the match. Print the switch count and the door state on each machine.

Your script then does this:

1. Start the host and read its output as it comes.
2. Start the guest when a complete `HOST_READY` line arrives.
3. Give each process its own log, and a time limit that covers startup and play.
4. Require that both exit with zero, both logs have the expected results, and neither log has a script error. Compare the values at each step of the game, because the machines may see them on different frames.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
The commands, with the client started once the host is ready:

```
godot --headless --path . --script res://tests/host.gd
godot --headless --path . --script res://tests/client.gd
```
{% endtab %}
{% tab title="Godot C#" %}
The commands, with the guest started once the host is ready:

```
godot --headless --path . --script res://tests/host.gd
godot --headless --path . --script res://tests/host.gd -- guest
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Measure frame time during a join

A join shouldn't make the game stutter. To measure it in a GDScript `SceneTree` test, call `process_frame.connect(sample_frame)` once, before you open or join:

```gdscript
var previous_us := -1
var longest_us := 0
var samples := 0

func sample_frame() -> void:
	var now := Time.get_ticks_usec()
	if previous_us >= 0:
		longest_us = maxi(longest_us, now - previous_us)
		samples += 1
	previous_us = now
```

Keep it connected through any function that waits for a tick. After the join, print `samples` and `longest_us` on each machine.

* The first signal only sets the starting point.
* Don't time the calls around a function that waits. At 60 ticks per second, waiting 60 ticks takes a second over many frames, and you would count it as one frame. Check that `samples` grows during the wait.
* To check that the sampler works, insert `OS.delay_msec(1000)` on the main thread in a separate headless run, and wait for the next frame. The sampler must catch the pause.
* Measure the connection time separately, from the join request to `state == 2`.

## Read the network counters

`purr.status` describes this machine. Get `purr` with `root.get_node("Purr") as PurrRunner`, and read it each frame once the match starts.

| `Purr.status` keys | Meaning |
|---|---|
| `state`, `player` | 0 offline, 1 connecting, 2 playing. Player numbers start at 1, with 0 for no player. |
| `server`, `open`, `room` | Whether this machine hosts, whether others can join it, and the room code or address (empty if unavailable). Solo play counts as hosting. |
| `verified_tick`, `predicted_tick` | Ticks confirmed by the server and ticks simulated here including prediction. Subtract the first from the second to get the current lead. |
| `delay_ticks`, `ping_ms` | Delay applied to local input in ticks and round-trip time to the server in milliseconds. |
| `again_ticks` | Total predicted ticks rerun this match after a wrong prediction. A single correction can rerun several ticks. |
| `resyncs` | Full worlds resent after a confirmed tick disagreed with the server. With hidden state this stays zero even if a fault exists. |
| `world_resends` | Other world resends, for example after falling behind or a build change. Includes all resends with hidden state. |
| `repairs` | Updates to the player's visible state accepted in place of a whole world or frame. Hidden information can make these necessary. |
| `sent_bytes`, `received_bytes` | Cumulative network traffic. Subtract two samples to measure an interval. |
| `disconnects`, `reason`, `message` | Count of disconnect events, reason code (`Session.Reason`) and optional explanation. A denied open can leave solo play running. Catch each event with `Session.disconnected`. |
| `quit` | The game requested an exit. |

A rise in `again_ticks` is normal when predicting other players' moves. If `resyncs` rises in a match where everyone sees the full world, look for [a desync](desync-check.md).
{% endtab %}
{% tab title="Three.js" %}
## Two browsers, one room

The [smallest test](README.md#the-smallest-test) already does this: a host page and a guest page in one room. It follows three rules:

* **Launch one browser for each machine.** In a tab in the background, `requestAnimationFrame` stops. The page then has no `sim.frame()`, no ticks and no input. So two tabs of one browser work only while both are in front.
* **Join with the host's code.** Wait until the host's `status.room` isn't empty. Then open the guest with `?join=CODE`, or with the page's own `?invite=CODE` from the [test hooks](setting-up.md). A manual join can run immediately after load.
* **Check that the guest is really a guest.** A solo page also reports `"connected"`, so check `!status.server`. The player number can arrive before the runner, so wait for `runners.some(r => r.mine)` before you read it.

## Compare the world on both pages

These functions compare the world's hash at the same tick:

```js
async function hashAt(page, tick) {
    try {
        await page.evaluate((t) => {
            const s = window.sim;
            if (t < s.travel.kept || t > s.travel.last || !s.pause() || !s.showTick(t))
                throw new Error(`Cannot inspect tick ${t} (kept ${s.travel.kept}, last ${s.travel.last})`);
        }, tick);
        const result = await page.waitForFunction((t) => {
            const { state, shown, hash } = window.sim.travel;
            return state === "paused" && shown === t && /^[0-9a-f]{16}$/.test(hash)
                && hash !== "0000000000000000" && hash;
        }, tick, { timeout: 5000 });
        return await result.jsonValue();
    } finally {
        // resume() switches the history cursor immediately. The next frame refreshes game fields.
        const frame = await page.evaluate(() => {
            if (!window.sim.travel.paused) return null;
            if (!window.sim.resume()) throw new Error("Cannot resume after inspecting a tick");
            return window.check().frames;
        });
        if (frame !== null)
            await page.waitForFunction(f => window.check().frames > f, frame, { timeout: 5000 });
    }
}

async function compare(host, guest) {
    const ends = await Promise.all([host, guest].map(page => page.evaluate(() => {
        const { state, last } = window.sim.travel;
        if (state !== "live") throw new Error(`Expected live history, got ${state}`);
        return last;
    })));
    const tick = Math.max(...ends) + 1;
    await Promise.all([host, guest].map(page => page.waitForFunction(t => {
        const { state, last } = window.sim.travel;
        return state === "live" && last >= t;
    }, tick, { timeout: 10000 })));
    const [a, b] = await Promise.all([hashAt(host, tick), hashAt(guest, tick)]);
    if (!a || a !== b) throw new Error(`Tick ${tick}: host ${a}, guest ${b}`);
}
```

1. Keep a history on both pages with `timeTravel: { keepSeconds: 10 }` in `Simulation.load`, and expose `window.sim` in the test build. The [test hooks](setting-up.md) do both.
2. Wait for the guest to join. It can't show ticks from before its own history starts.
3. Wait until both pages have received the same verified event, such as a delivery.
4. Call `await compare(host, guest)`. It picks a tick after both histories, and waits until both pages have recorded it.

* **Pause and select a tick before you read the hash.** While the match is live, `sim.travel.hash` can stay `"0000000000000000"`. Two such values prove nothing.
* **Don't pass `Match.tick` from an event to `showTick`.** It is the game's clock, and can select the wrong tick, especially after [the host changes](../multiplayer/where-a-match-is-played/when-the-host-leaves.md).
* **If the test times out**, print each page's `sim.status` and `sim.travel` together. They tell a failed join from a missing history.
* **If your game hides state**, check the shared fields, and what each player may see, instead of the hash.

## Test a slower connection

Add `&latency=80&jitter=10&loss=2` to the guest's URL, for example `?join=CODE&latency=80&jitter=10&loss=2`. Each direction then adds 80 ms, plus up to 10 ms at random, and drops 2% of packets on average.

* Start with latency alone. After several exchanges, `sim.status.ping` should show at least 160 ms.
* Before you call something a mismatch, compare a confirmed tick on both pages. A late frame or a smoothed position doesn't tell you how often the match corrected itself.
* `sim.status` has no counter for corrections on the web. To see which actions survived, log predicted and verified events separately. Match them by player and by the action's sequence number.
* A predicted event can repeat or disappear, so the verified list can be shorter. The difference isn't the number of corrections.

## Test without the internet

Rooms go through PurrLay, PurrNet's relay. Without a `projectKey` in `Simulation.load`, a room uses its anonymous development relay. You set up nothing, but the test needs the internet.

To test without it, run your own relay:

1. Start `npx purr-relay`, which comes with `@purrnet/vite`. It prints its address first, like `ws://192.168.1.20:5280`.
2. Give both pages that address, with `?host&relay=ws://...` and `?join=CODE&relay=ws://...`.

With `PURR_HIDDEN=1`, it listens only on this machine and prints `ws://127.0.0.1:5280`. `PORT=0` gives it any free port.

### Start a relay for one test

This function starts a relay on a free port, and stops it at the end even when a check fails. It is for a project installed with npm. Run it from the project root:

```js
import { spawn } from "node:child_process";
import { once } from "node:events";
import { createInterface } from "node:readline";

async function withRelay(play) {
    const child = spawn(process.execPath, ["node_modules/@purrnet/vite/bin/purr-relay.mjs"], {
        env: { ...process.env, PURR_HIDDEN: "1", PORT: "0" },
        stdio: ["ignore", "pipe", "inherit"], windowsHide: true
    });
    const lines = createInterface({ input: child.stdout });
    try {
        const [address] = await once(lines, "line", { signal: AbortSignal.timeout(10000) });
        await play("&relay=" + encodeURIComponent(address));
    } finally {
        lines.close();
        child.kill();
    }
}
```

1. Put your test inside `await withRelay(async suffix => { ... })`.
2. Add `suffix` to **both** queries in `open`, for example `await open(one, "?host&desync" + suffix)`.

## Test that the host leaves

With `purr({ hostMigration: true })`, a guest becomes the new host. This code adds a third machine and drops the host. It checks that exactly one of the two others became the host, and that both have the same world:

```js
const three = await launch();
try {
    const late = await open(three, `?join=${code}&desync`);
    const survivors = [guest, late];
    const roster = (page, count) => page.waitForFunction(n => {
        const { status, runners } = window.check();
        return status.state === "connected" && runners.length === n && runners.some(r => r.mine);
    }, count, { timeout: 30000 });
    await Promise.all([host, ...survivors].map(page => roster(page, 3)));
    await one.close(); // Drop the host. For a graceful leave, call Session.leave() on its page instead.
    await Promise.all(survivors.map(page => roster(page, 2)));
    const roles = await Promise.all(survivors.map(read));
    if (roles.filter(r => r.status.server).length !== 1) throw new Error("Expected one new host");
    const i = roles.findIndex(r => r.status.server);
    await compare(survivors[i], survivors[1 - i]);
} finally {
    await three.close();
}
```

Put it inside the `try` block of the smallest test, after the movement check. Give `Runner` a handler for players who leave, so both machines can see the old host's runner go. Keep frames running: it can take several seconds to notice a closed browser.

The new host starts a new history at tick zero, from the last verified world. The world's `Match.tick` and your scores continue. A guest might start its new history at tick 13, for example. So:

* Drop any tick you picked before the change.
* Compare only ticks that both pages have since the change, from the larger `kept` to the smaller `last`.
* If an event itself matters, compare its verified contents on both pages. `compare` checks the world slightly later.

### Test a host change in the middle of a turn

This example is a turn-based game for two. Player 1 has the amber seat and player 2 has jade. On `PlayerLeft`, the board sets the seat to zero and keeps the orders it already accepted.

1. Turn on [host migration](../multiplayer/where-a-match-is-played/when-the-host-leaves.md) and start a room with two players.
2. Return both seat numbers, the turn and the first order from `window.check()`, with `sim.status.server` and `sim.status.state`.
3. On turn 4, let amber choose tile 14. Don't send jade's move yet.
4. Wait until the guest sees that order on a verified tick. Then make the host leave.
5. On the guest, wait for the connection **and** for the empty seat. The page can become the server before the game handles `PlayerLeft`:

```js
await guest.waitForFunction(() => {
    const { server, state, amber, jade, turn, first } = window.check();
    return server && state === "connected" && amber === 0 && jade === 2 && turn === 4 && first === 14;
});
```

6. Send jade's move, and check that turn 5 has both orders. If the remaining player may control the empty seat, test that on turn 5.

## Test leaving and reconnecting

1. Call `Session.leave()` through the page's controls, and keep both pages running.
2. Wait until the leaving page is offline, and the other player sees the change from `Events.PlayerLeft`. Give each wait a time limit.
3. Close the first browser and reconnect with the same credentials.

Test a lost connection separately, by closing a browser without calling `Session.leave()`.

## Test two players who grab the same item

Two pages that press a button together can send inputs for different ticks. Each page samples on its own frames, and a guest's input has to reach the host. If the host wins every race on one machine, that isn't a rule that hosts win. There is also no fixed head start to give a guest.

So test the rule and the network separately.

**The rule:**

1. In a test match, put both hands in reach of one free parcel.
2. Let one simulated method try both grabs in the same tick.
3. Check that the first grab sets the holder before the second one reads it. Try both orders.

If your game needs another way to decide, collect both requests and choose the winner in code.

**The network:**

1. Hold the grab button on both pages.
2. Let the match announce the winning hand and the parcel in an [event](../simulated-code/events.md). Wait for the same verified result on both pages. A predicted grab can be corrected.
3. Check that exactly one hand holds the parcel, and that the parcel names that hand.
4. Repeat with latency on the guest, and with each player pressing first.

## Join a local dedicated server

Build both from the same project, with the same game settings: the page with `npm run build`, and the server with `npx purr-server build --release --out server-build`.

1. Start a relay with `withRelay`. Both browsers and the server use its address.
2. Launch the executable from `server-build` with `--port 7777 --frames 120000`. Choose a free UDP port. In the child process, set `PURR_HIDDEN=1`, and set `PURR_RELAY` to the relay's address.
3. Read stderr until a line starts with `purr: server room`. The code is the part before the semicolon. If the server exits early or takes too long, fail and print its log.
4. Join with the first browser, which asks for a match once. Give the second browser the room it got, including the match number:

```js
// Inside withRelay, with two browsers and serverCode from the server log
const first = await open(one, "?desync&join=" + encodeURIComponent(serverCode + "/0") + suffix);
await first.waitForFunction(() => {
    const { state, server, room } = window.check().status;
    return state === "connected" && !server && /\/[1-9]\d*$/.test(room);
});
const room = (await read(first)).status.room;
const second = await open(two, "?desync&join=" + encodeURIComponent(room) + suffix);
await second.waitForFunction(code => window.check().status.room === code &&
    window.check().runners.some(r => r.mine), room);
```

5. Check each player's private state from the other browser, as soon as it joins and after the first command.
6. Stop the server in `finally`, and wait for it to exit before you stop the relay. Keep it running until your last check.

* **If your game has no authenticator**, pass `--anonymous` to the executable. `npx purr-server run` adds it for you, unless you pass `--no-anonymous`.
* **If it has one**, set up each player's credentials before joining. The server runs the authenticator in its own process, so configure it there. A password set in the page's menu changes only that browser's copy.
* **Keep room support enabled**, because browsers need it.
* **Use your own time limit.** `--frames` counts passes of the server's loop, idle ones too. Each asks for a 1 ms wait and can take longer. The match's tick rate doesn't depend on it.

## Measure the first WebRTC join

Some browsers pause the page when it makes its first `RTCPeerConnection`. So Cheetah makes and closes a temporary one when the host first opens a WebRTC room. Open the room in the lobby, and the pause comes before the game starts, even if nobody joins. Guests, offline games and PurrLay rooms skip this.

To measure it:

1. Record the host's frame times from before it opens the room until the guest has joined.
2. Compare the first and the second join.
3. Repeat in a new browser.
{% endtab %}
{% endtabs %}

## Next

* [Find a desync](desync-check.md): find code that makes machines disagree, with one machine.
* [Record, replay and go back in time](time-travel.md): pause, show a tick and read the world's hash.
