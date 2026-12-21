---
description: Test a Cheetah match with a host and a guest on one computer, check that both see the same world, and test joins, leaves and host changes.
---

# Testing with two machines

Most of a game's rules can be tested with one machine. But some things only happen when several machines play
together: a guest joining, a guest's input reaching the host a little late, a prediction that gets corrected, the host
leaving. To test those, a test starts a second machine on the same computer and plays them against each other.

A two-machine test usually checks three things:

1. **The join worked on both sides.** The host sees the guest's player, and the guest sees its own.
2. **Input from one machine shows up on the other.** The guest presses a key and the host sees the result.
3. **Both machines have the same world.** At a tick both have verified (confirmed by the server), the world's hash is
   the same on both.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: a test helper that starts a second machine, and reading the world's hash at a verified
tick to compare two machines.
{% endhint %}

What you can do is run two Unreal processes of the same build and join them through a room, with the game instance's
`UPurrMatch` subsystem:

- **The host** calls `Open()`, waits for `GetRoom()` to give the room's code, and hands it to the other process (a file
  both can read is enough).
- **The guest** calls `Join(Code)` and waits until `GetState()` is `EPurrSessionState::Connected` and `IsServer()` is
  false. `OnDisconnected` says why, if the join fails.
- **Without a world** to tick the match (in a commandlet), each process steps its match by hand with
  `Advance(DeltaSeconds)` in its wait loops.

Then read what each side shows, as on one machine: for example, that the host has an Actor for the guest's player.
[Hosting and joining](../unreal/playing-together.md) covers rooms in Unreal.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A built player joins the editor

The editor's test hosts the match. A built player of the same project, started from the test with
`-batchmode -nographics`, joins it on this machine.

The player needs a way to join when it starts. Put this plain script on its **own root GameObject** in the game's
first scene. With `-join <port>` it joins the match on that port. With `-report <file>` as well, it waits for its owned
player, holds D, and writes a verified tick and the world's hash at that tick to the file.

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

Joining can replace the scene, so the script keeps itself alive through the load (`DontDestroyOnLoad`) and the new
copy skips the join (`attempted`). Keep simulated identities off the bot's root and its children, or a scene search can
find an old solo copy. The example uses a scene without a transport; for PurrNet's UDP Transport, see the changes
below.

The test hosts, starts the built player and compares the world at the tick the guest reported:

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

The host records from the start. The guest chooses a tick after joining, so a slow launch can't miss a fixed target.
The host reads the report after the guest exits and selects that same tick. Use this comparison for a match where both
players see the full world.

### Building the player

The player must be built from the same scripts and scenes as the editor plays, or its join is refused with a sentence
that says so (see [When a join is refused](../multiplayer/refused-joins.md)). Build it again after every change
(**File > Build Profiles**, or `BuildPipeline.BuildPlayer` in an editor script), with the scene that has
`CommandLineJoin` in its list. The test expects it at `Builds/Arena/Arena.exe`.

`BuildPipeline.BuildPlayer` builds the target's simulation too, and checks that the C# bindings Unity already compiled
match that build. On a clean project or after changing the game, run `PurrNet.Cheetah.Editor.PurrBuild.Batch` in a
separate editor run first, so Unity can compile the generated bindings before building the player. Opening the editor
alone can exit successfully even when the simulation has build errors, so check the exit code of `PurrBuild.Batch`.

If the player build reports warnings in `report.summary.totalWarnings` but the editor log leaves them out, go through
`report.steps` in the returned `BuildReport` and print each warning in `step.messages`. Then run the two-process test.

### Connecting

- **`Session.Open(port)` needs no transport.** With nothing else in the scene it listens on that port, and
  `Session.Connect("127.0.0.1", port)` joins it with no relay.
- **With PurrNet's UDP Transport**, set `Port` to the transport's Server Port (default 5000). Use `Session.Open()` on
  the host. In the bot, replace the `Session.Connect` line with `Session.Join("127.0.0.1:" + args[at + 1]);`, so both
  machines use the same transport. See [Where a match is played](../multiplayer/where-a-match-is-played.md).
- **In a standalone UDP test after loading a checkpoint**, call `Session.Open(port)` on the host again. Once the host is
  open, call `Session.Connect("127.0.0.1", port)` on a guest running on the same machine. See
  [Saving and restoring the match](checkpoints.md).

### Good to know

- **Check the join on both machines.** `runner.running` only tells you the runner has a match, and it can stay true
  after a refusal. Wait with a deadline for the host to see the second player and for the guest to see its owned player
  in that match. Wait for the expected list entries before indexing them on the guest. If the connection fails before
  the request reaches the host, the host has no join to report.
- **Capture what went wrong.** Catch exceptions from the guest's connection call as well as disconnect reasons. On
  failure, include the guest's `runner.message` in its test output: a refusal reason can appear there without Unity
  writing it to `-logFile`.
- **Use a fresh log path for each run.** On Windows, open it with `FileAccess.Read` and
  `FileShare.ReadWrite | FileShare.Delete` in case a writer still holds the file. `ReadShared` above does this for the
  report. It allows a concurrent writer, so wait for the guest to exit before treating the file as complete.
- **Confirm the last action before leaving.** A guest can see its own predicted delivery before the host has accepted
  it. Wait for a verified delivery event, or for the host to report the new total, before calling `Session.Leave()`.
  Give the wait a deadline and report the last `runner.status.verifiedTick`.
- **Clean up in teardown** any persistent objects the test created outside the runner. A surviving object can still
  hold the previous match's values.

### Comparing the same verified tick

Enable time travel on both machines before the action. In a built test player, set
`runner.timeTravel = PurrTimeTravel.EditorAndPlayers` and call `runner.KeepTicks()`.

The two machines need to agree on which tick to compare:

- **After a checkpoint restore**, share a future history tick such as `runner.status.verifiedTick + 260` from the
  reopened host. The game clock can have a different origin.
- **In a fresh match where the peers can't share a file**, save `Match.tick` in the simulated join handler when the
  second player joins. Both tests can then choose that field plus the same offset. For example, a join at tick 27 and
  an offset of 260 give tick 287 on both machines, regardless of when each test first sees the join. Keep enough
  history for both peers to inspect that tick.

Then, on each peer:

1. Wait with a deadline until `runner.status.verifiedTick` reaches the agreed tick.
2. Call `runner.Pause()`, yield a frame and call `runner.ShowTick(agreed)`.
3. Require both calls to succeed and `runner.travel.shown == agreed` before comparing `runner.travel.hash` for full
   worlds.

After `runner.Step()`, yield a frame before reading views.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Two Godots on one machine

Two Godot processes on one machine play one match over Godot's own UDP (`godot_network` on `Purr`), bound to
`127.0.0.1` so nothing leaves the machine. The host opens the match and starts the second process, each running a test
script of its own.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
The host waits for the match, opens it, starts the client and watches for two players:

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

The client joins and waits until it sees both players and owns one of them:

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

Run the host. It starts the client itself:

```
godot --headless --path . --script res://tests/host.gd
```
{% endtab %}
{% tab title="Godot C#" %}
For [your first game](../getting-started/your-first-game.md), save this as `tests/host.gd`. The second process runs
the same script with a `guest` argument. Both check for two live movers. From a GDScript test, `Simulated.find_all`
accepts a C# script and includes live nodes kept across scene changes. For your own game, change the script path and
the expected count, and check its scores or positions too.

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

Run the host. It starts the guest itself:

```
godot --headless --path . --script res://tests/host.gd
```

For a detailed guest report, write a file under `user://` and read it on the host after the guest exits successfully.
Use a fresh file name per run. Godot parses JSON numbers as floats, so convert small counters with `int(...)` and keep
hashes and 64-bit IDs as strings from the start.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
- **`bind_address`** is the address Godot's network listens on: `"*"`, every address of the machine (the default), or
  `"127.0.0.1"`, this machine alone. On one machine, set it on both, before `Session.open` and `Session.join`.
- **Check `purr.status.state == 2` and `not purr.status.server`** before selecting the guest's owned player. In games
  with spare player nodes, count assigned owners. Capture the disconnect reason when it arrives.
- **Give the guest its own log** with `--log-file` when launching it from the host.
- **On two computers**, leave `bind_address` as it is and join the host's address on the network:
  `Session.join("192.168.1.20:47123")`.
- **Over PurrNet's relay** instead, the host's `Session.open()` gives `Session.room` a moment later, and the joiner
  calls `Session.join(room)` with it. Pass the room on the joiner's command line, after `--`, and read it with
  `OS.get_cmdline_user_args()`.

## Launch each peer from a test runner

If a wrapper (your CI script, for example) must start both processes, keep the setup and join code above. Remove the
host's `OS.create_process` call and its child monitoring, and replace the guest's early success exit with a gameplay
check.

1. Once `purr.status.get("open", false)` is true, call `print("HOST_READY")` once. Keep advancing frames until the
   guest joins. Fail with `quit(1)` if the deadline expires.
2. Have the runner stream the host's output, and start the guest when a complete `HOST_READY` line arrives. Give each
   process a separate log and a timeout that covers startup and play.
3. Check a change only the guest can cause. For example, have the guest push a switch and wait for both peers to see
   the door open. Have the host reset the puzzle and wait for the guest to acknowledge the reset in the match before
   closing the host. Print the switch count and door state on each peer.
4. Require both exits to be zero, both logs to contain the expected results, and neither log to contain a script
   error. Compare the values at each milestone; the peers may observe them on different frames.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
Run the host first, then the client once the host is ready:

```
godot --headless --path . --script res://tests/host.gd
godot --headless --path . --script res://tests/client.gd
```
{% endtab %}
{% tab title="Godot C#" %}
Run the same script twice, passing `guest` to the second process once the host is ready:

```
godot --headless --path . --script res://tests/host.gd
godot --headless --path . --script res://tests/host.gd -- guest
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Read the network counters

In a `--script` test, get `var purr := root.get_node("Purr") as PurrRunner` and read `purr.status` each frame once the
match starts. The dictionary describes this machine. A rise in `again_ticks` is normal when predicting other players'
moves. Investigate a rise in `resyncs` in a full-world match.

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

## Measure frame time during a join

A join shouldn't make the game stutter. To measure it, call `process_frame.connect(sample_frame)` once in a GDScript
`SceneTree` test, before opening or joining. The first signal sets the baseline. Keep the sampler connected through
any helpers that wait for a tick.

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

Record `samples` and `longest_us` on each peer after the join.

- At 60 ticks per second, a helper that waits 60 ticks can take a second across many frames. Timing only the calls
  around that helper counts the whole wait as one frame. Check that the sample count advances during the wait.
- In a separate headless run, insert `OS.delay_msec(1000)` on the main thread and wait for the next frame, to confirm
  the sampler catches the pause.
- Measure connection time separately, from the join request to `state == 2`.

## Compare the same tick on both machines

Once connected, call `root.get_node("Purr").set_time_travel(10.0)` on each machine, so both keep a history of recent
ticks. Have the host send a future history tick (for example `int(root.get_node("Purr").status.verified_tick) + 240`)
to the client, through a fresh test file or a test message. After distinct inputs, wait with a timeout until both have
verified that tick and it's still in both histories. Then run this function on each side with the same number:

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

Capture stdout and stderr from both processes. Fail on either nonzero exit, a timeout, a missing report, or a
mismatched tick or hash when both machines simulate the full world. A matching hash checks only that snapshot.

After a checkpoint load, the history and `verified_tick` restart at zero while `Match.tick` continues from the saved
game. Use `travel().shown` to check the history tick. If you also compare node fields, wait with a deadline for the
expected game state while paused, then read the fields before resuming. The presentation can take several frames to
catch up.
{% endtab %}
{% tab title="Three.js" %}
## Two browsers, one room

The [smallest test](README.md#the-smallest-test) already plays two machines: a host page and a guest page in one room.
These are the rules it follows, and why.

- **One browser per machine.** Launch the browser once per machine, as the smallest test does. Two tabs of one browser
  are two machines only while both are in front: a tab in the background stops `requestAnimationFrame`, and with it its
  `sim.frame()`, its ticks and its input.
- **The guest joins with the host's code.** Wait until the host's `status.room` isn't empty, then open the guest with
  it, using either `?join=CODE` or the page's own `?invite=CODE` (see the
  [test hooks](setting-up.md)). A manual join can run immediately after load.
- **Check that the guest is really a guest.** A solo page also reports `"connected"`, so check `!status.server` on the
  guest. The player number can arrive before the owned entity, so wait for `runners.some(r => r.mine)` before reading
  that runner.

## The relay

Rooms go through PurrLay, PurrNet's relay. Without a `projectKey` in `Simulation.load`, a room uses PurrLay's anonymous
development relay: there's nothing to set up, but the test needs the internet.

A test with no internet runs a relay of its own. Start `npx purr-relay` (it comes with `@purrnet/vite` and prints its
address first, like `ws://192.168.1.20:5280`), and give both pages that address with the test hooks:
`?host&relay=ws://...` and `?join=CODE&relay=ws://...`. With `PURR_HIDDEN=1` it listens on this machine alone and
prints `ws://127.0.0.1:5280`. `PORT=0` gives it any free port.

### Run a relay for one test

For a project installed with npm, this helper starts a relay for one test, from the project root. Wrap the room test
in `await withRelay(async suffix => { ... })` and append `suffix` to **both** queries in `open`, for example
`await open(one, "?host&desync" + suffix)`. Each run gets a free loopback port and stops its own relay, even when an
assertion fails.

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

## Simulate a slower connection

Append `&latency=80&jitter=10&loss=2` to the guest's URL, for example `?join=CODE&latency=80&jitter=10&loss=2`. Each
direction then adds 80 ms plus up to 10 ms at random, and drops 2% of packets on average.

- Start with latency alone and check `sim.status.ping` after several exchanges. Expect at least 160 ms of round-trip
  delay.
- Compare a confirmed tick on both pages before judging a mismatch. A late frame or a smoothed position alone doesn't
  tell you how often the match rolled back.
- Web's `sim.status` has no rollback counter. To see which actions survived correction, log predicted and verified
  events separately, and match events by player and action sequence number. A predicted milestone can repeat or
  disappear, so the verified list can be shorter. The difference in counts does not measure rollback frequency.

## Measure the first WebRTC join separately

Some browsers pause the page the first time they construct an `RTCPeerConnection`. Cheetah creates and closes a
temporary peer when the host first opens a WebRTC room, so open the room in the lobby: the pause then happens before
gameplay, even if nobody joins. Guests, offline games and PurrLay rooms skip this warmup.

To measure it, start measuring the host's frame intervals before opening the room, and keep recording while the guest
joins. Compare the first and second joins, then repeat in a fresh browser.

## Compare a full-world snapshot

To check that two pages have the same world, compare the world's hash at the same tick on both.

Enable history on both pages with `timeTravel: { keepSeconds: 10 }` in `Simulation.load`, and expose `window.sim` in
the test build, as the [test hooks](setting-up.md) do. Wait for the guest to join before
choosing a tick: it can't inspect ticks before its own history starts. If the test times out, print each page's
`sim.status` and `sim.travel` together, to tell a failed join from missing history.

While live, `sim.travel.last` advances, but `sim.travel.hash` can stay `"0000000000000000"`. Two such values prove
nothing. Pause, select the same retained tick, and require a usable hash on each page.

Wait until both pages have heard the same verified milestone, such as a delivery. Then compare a snapshot **after** it:
pick a tick beyond both pages' current histories, and wait for both pages to record it. A tick from `Match.tick` in the
event is a game clock reading. Passing it directly to `showTick` can select the wrong snapshot, especially after
[host migration](../multiplayer/where-a-match-is-played/when-the-host-leaves.md).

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

For games with hidden state, check the shared fields and what each player is allowed to see instead.

## After the host leaves

With `purr({ hostMigration: true })`, the new host starts a fresh history at tick zero, from the last verified world.
The world's `Match.tick` and your scores continue. A guest might start its new history at tick 13, for example.

Only compare ticks from the same handover that both pages retain: between the larger `kept` and the smaller `last`,
inclusive. Discard any tick you picked before the handover. If the event itself matters, compare its verified payload
on both pages; the helper above checks the world slightly later.

In the Playwright script, put the following inside the `try` block after the movement check. It adds a third machine,
drops the host, and checks that exactly one survivor became the new host and that both survivors have the same world.
Use a `Runner` leave handler so both survivors can observe the old host's removal. Keep frames running: detecting a
closed browser can take several seconds.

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

### Test a host change mid-turn

Enable [host migration](../multiplayer/where-a-match-is-played/when-the-host-leaves.md) and start a room with just two
players. Suppose player 1 holds the amber seat and player 2 holds jade. The board clears a seat to zero on `PlayerLeft`
and keeps orders already accepted for the turn. Expose both seat numbers, the turn and the first order in
`window.check()`, alongside `sim.status.server` and `sim.status.state`.

On turn 4, have amber choose tile 14. Wait for the guest to see that order on a verified tick before the host leaves.
Keep jade's move pending. On the guest, wait for the seat to clear as well as for the connection to recover: the page
can become the server before the game handles `PlayerLeft`.

```js
await guest.waitForFunction(() => {
    const { server, state, amber, jade, turn, first } = window.check();
    return server && state === "connected" && amber === 0 && jade === 2 && turn === 4 && first === 14;
});
```

Now send jade's move and check that turn 5 reflects both orders. If the game lets the remaining player control the
vacant seat, test that permission on turn 5.

## Join a local dedicated server

Build the page with `npm run build` and the server with `npx purr-server build --release --out server-build`, from the
same project. Use the same game settings in both builds. In the relay helper above, use the address from the first
line for both browsers and for the server. Keep the server running through the last assertion.

1. Launch the executable from `server-build` with `--port 7777 --frames 120000`, setting `PURR_HIDDEN=1` and
   `PURR_RELAY` to the relay address in the child process. Choose a free UDP port. Keep room support enabled for
   browsers. For a game without an authenticator, pass `--anonymous` to the executable. The `npx purr-server run`
   wrapper adds it automatically for such games unless you pass `--no-anonymous`.
2. Read stderr until a line starts with `purr: server room`. Take the code before the semicolon. Fail on an early exit
   or a startup timeout, and include the server log.
3. Request a match once. Give the second browser the allocated room, including the match number. For an authenticated
   game, set up each player's credentials before joining. The server runs the authenticator in a separate process, so
   give it its own configuration there. A password set by the page's menu only changes that browser's copy.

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

Check each player's private state from the other browser as soon as it joins, and again after the first command. Stop
the server in `finally` and wait for it to exit before releasing the relay.

`--frames` counts passes through the server loop, including idle updates. Each pass requests a 1 ms wait and can take
longer, so use a separate wall-clock deadline for the test. The match's tick rate controls game time independently.

## Leaving and reconnecting

For a clean disconnect test, call `Session.leave()` through the page's controls and keep both pages running. Wait for
the leaving page to go offline and for the remaining player to see the roster change from `Events.PlayerLeft`. Give
each wait a timeout. Then close the first browser and reconnect with the same credentials.

Test an abrupt loss separately, by closing a browser without calling `Session.leave()`.

## Two players grab the same item

Two pages pressing a button together can send inputs for different ticks. Each page samples on its own frames, and a
guest's input has to reach the host. A host winning repeated races on loopback doesn't establish a host priority rule,
and there's no fixed head start to give a guest.

So test the rule and the network separately:

1. **The rule.** In a test match, put both hands in reach of one free parcel. Have one simulated method try both grabs
   in the same tick. Check that the first successful grab sets the holder before the second attempt reads it. Try both
   orders. If the game needs another tie-breaker, gather both requests and choose the winner explicitly.
2. **The network.** In two browsers, hold the grab button on both pages. Have the match announce the winning hand and
   parcel in an [event](../simulated-code/events.md). Wait for the same verified result on both pages. Check that
   exactly one hand holds the parcel and the parcel names that hand. Repeat with guest latency and with each player
   pressing first. A predicted grab can be corrected.
{% endtab %}
{% endtabs %}

## Next

- [The desync check](desync-check.md) finds code that makes machines disagree, with a single machine.
- [Recording, replaying and going back in time](time-travel.md) explains pausing, showing a tick and the world's hash.
