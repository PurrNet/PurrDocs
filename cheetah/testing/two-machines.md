---
description: Let one test play a host and a guest on one PC, and check that the host sees what the guest does.
---

# Test with two players

Some things need a second player: joining, leaving, and seeing what someone else does. This test starts a host and a guest on one PC. The guest holds a key, and the host has to see its character move.

It plays [Your first game](../getting-started/your-first-game.md). To play yourself with a second window, see [its last step](../getting-started/your-first-game.md#5-add-a-second-player).

{% tabs %}
{% tab title="Unity" %}
The test runs in the editor and hosts. The guest is a build of your game.

## 1. Let a build play as the guest

Put this ordinary script on an empty GameObject in your scene:

{% code title="Assets/Game/GuestBot.cs" %}
```csharp
using System;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;

// A build started with -guest joins the test's match and holds D
public class GuestBot : MonoBehaviour
{
    static bool started;

    async void Start()
    {
        if (started || !Environment.CommandLine.Contains("-guest")) return;
        started = true;
        DontDestroyOnLoad(gameObject);
        var result = await Session.ConnectAsync("127.0.0.1", 47613);
        if (result.ok) PurrRunner.current.editInput += HoldD;
        else Debug.LogError(result.message);
    }

    static void HoldD(ref PurrEmbedInput input) => input.Hold("d");
}
```
{% endcode %}

Joining can load the scene again. `DontDestroyOnLoad` keeps the script, and `started` stops the new copy.

## 2. Write the test

{% code title="Assets/Tests/TwoPlayerTests.cs" %}
```csharp
using System.Collections;
using System.Diagnostics;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class TwoPlayerTests
{
    [UnityTest]
    public IEnumerator TheHostSeesTheGuestMove()
    {
        yield return SceneManager.LoadSceneAsync("Game");
        Session.Open(47613);

        var game = System.IO.Path.GetFullPath("Builds/Game.exe");
        var guest = Process.Start(game, "-batchmode -nographics -guest -logFile guest.log");
        var moved = false;
        try
        {
            // The guest's character has to move here too, within 30 seconds
            var end = Time.realtimeSinceStartup + 30;
            while (!moved && Time.realtimeSinceStartup < end)
            {
                yield return null;
                foreach (var mover in Object.FindObjectsByType<Mover>(FindObjectsSortMode.None))
                    if (!mover.isOwner && mover.transform.position.x > 5) moved = true;
            }
        }
        finally
        {
            if (!guest.HasExited) guest.Kill();
        }
        Assert.IsTrue(moved, "the guest's character didn't move. See guest.log");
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

## 3. Build your game and run the test

Build your game as `Builds/Game.exe`, and run the test. Build again after each change to a script or a scene: a guest with an older game can't join.
{% endtab %}
{% tab title="Godot" %}
The same script runs twice. The host starts the guest, and both use Godot's own network on this computer.

{% code title="tests/two_players.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	_run.call_deferred()


func _run() -> void:
	# Use Godot's own network, on this computer only
	var purr := root.get_node("Purr")
	purr.godot_network = true
	purr.bind_address = "127.0.0.1"

	# The guest joins, and holds the right arrow
	if "guest" in OS.get_cmdline_user_args():
		await Session.join_async("127.0.0.1:47123")
		_key(KEY_RIGHT, true)
		await create_timer(30).timeout
		quit()
		return

	# The host opens the match, and starts the guest
	await Session.open_async(47123)
	var guest := OS.create_process(OS.get_executable_path(),
			["--headless", "--path", ProjectSettings.globalize_path("res://"),
			"--script", "res://tests/two_players.gd", "--", "guest"])

	# The guest's character has to move here too
	var passed := await _other_player_moves()
	OS.kill(guest)
	print("PASS" if passed else "FAIL: the guest's character didn't move")
	quit(0 if passed else 1)


func _other_player_moves() -> bool:
	var script := load("res://mover.gd")
	var end := Time.get_ticks_msec() + 30000
	while Time.get_ticks_msec() < end:
		await process_frame
		for mover: Node3D in Simulated.find_all(script):
			if not mover.get("is_owner") and mover.position.x > 5.0:
				return true
	return false


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)
```
{% endcode %}

Run it like any test. It starts the guest itself:

```bash
godot --headless --path . --script res://tests/two_players.gd
```
{% endtab %}
{% tab title="Godot C#" %}
The same script runs twice. The host starts the guest, and both use Godot's own network on this computer.

{% code title="tests/two_players.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	_run.call_deferred()


func _run() -> void:
	# Use Godot's own network, on this computer only
	var purr := root.get_node("Purr")
	purr.godot_network = true
	purr.bind_address = "127.0.0.1"

	# The guest joins, and holds the right arrow
	if "guest" in OS.get_cmdline_user_args():
		await Session.join_async("127.0.0.1:47123")
		_key(KEY_RIGHT, true)
		await create_timer(30).timeout
		quit()
		return

	# The host opens the match, and starts the guest
	await Session.open_async(47123)
	var guest := OS.create_process(OS.get_executable_path(),
			["--headless", "--path", ProjectSettings.globalize_path("res://"),
			"--script", "res://tests/two_players.gd", "--", "guest"])

	# The guest's character has to move here too
	var passed := await _other_player_moves()
	OS.kill(guest)
	print("PASS" if passed else "FAIL: the guest's character didn't move")
	quit(0 if passed else 1)


func _other_player_moves() -> bool:
	var script := load("res://Mover.cs")
	var end := Time.get_ticks_msec() + 30000
	while Time.get_ticks_msec() < end:
		await process_frame
		for mover: Node3D in Simulated.find_all(script):
			if not mover.get("IsOwner") and mover.position.x > 5.0:
				return true
	return false


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)
```
{% endcode %}

Run it like any test. It starts the guest itself:

```bash
godot --headless --path . --script res://tests/two_players.gd
```
{% endtab %}
{% tab title="Three.js" %}
The test opens your page in two browsers. The host opens a room, and the guest joins with its code.

{% code title="tests/two_players.mjs" %}
```js
import { chromium } from "playwright";
import { createServer } from "vite";

const server = await createServer({ server: { port: 4173 } });
await server.listen();

// A browser for each player: a tab in the background doesn't run the match
const browsers = [await chromium.launch(), await chromium.launch()];
async function open(browser, query) {
    const page = await browser.newPage();
    await page.goto("http://localhost:4173/" + query);
    return page;
}

try {
    // The host opens a room, and the guest joins with its code
    const host = await open(browsers[0], "?host");
    await host.waitForFunction(() => window.sim?.status.room);
    const code = await host.evaluate(() => window.sim.status.room);
    const guest = await open(browsers[1], "?join=" + code);

    // Both see two characters
    for (const page of [host, guest])
        await page.waitForFunction(() => window.check?.().length === 2);

    // The guest's character has to move on the host's page too
    const from = await host.evaluate(() => window.check().find((m) => !m.mine).x);
    await guest.keyboard.down("ArrowRight");
    await host.waitForFunction((x) => window.check().find((m) => !m.mine).x > x + 1, from);
    console.log("ok: the host sees the guest's character move");
} finally {
    for (const browser of browsers) await browser.close();
    await server.close();
}
```
{% endcode %}

It needs the lines of [Set up a test project](setting-up.md) in your page. `?host` and `?join=` work on every page that uses Cheetah.

Run it with `node tests/two_players.mjs`. The room uses PurrNet's relay, so you need the internet, but no account. You can also [run the relay yourself](two-machines/more.md#test-without-the-internet).
{% endtab %}
{% tab title="Unreal" %}
One Unreal process plays as one player, so a test in the editor can't start the second. Start your game twice instead, and test each side in its own process.

Press **Play** once in your level, which builds the match. Then run this twice:

```
UnrealEditor MyGame.uproject /Game/Game -game -windowed -ResX=960 -ResY=540
```

Both windows are in one match, and show both players.

To join them from your code, turn off the [start flags](../multiplayer/where-a-match-is-played/start-without-a-menu.md). Then open a port in one process, and connect in the other:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
if (FParse::Param(FCommandLine::Get(), TEXT("guest"))) Match->ConnectTo(TEXT("127.0.0.1"), 7777);
else Match->Open(7777);
```

Add `-guest` to the second command. The guest has joined when `GetState()` is `EPurrSessionState::Connected` and `IsServer()` is false. If it can't join, `OnDisconnected` says why.
{% endtab %}
{% endtabs %}

## Good to know

* **Wait for the character, not only for the connection.** A player is connected a moment before their character appears.
* **A guest sees its own action first.** Before you close a guest, wait until the host sees the result too.
{% tabs %}
{% tab title="Unity" %}
* **The guest doesn't join?** `guest.log` says why. [When you can't join](../multiplayer/refused-joins.md) explains the reasons.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **The guest doesn't join?** Add `"--log-file", "guest.log"` to its arguments, before `"--script"`, and read why.
{% endtab %}
{% endtabs %}

## Next

* [Check that both players have the same world](two-machines/same-world.md): compare every value in one line.
* [More tests with two players](two-machines/more.md): a slow network, a host who leaves, two players who grab the same thing.
* [Find a desync](desync-check.md): often easier, as it needs only one player.
