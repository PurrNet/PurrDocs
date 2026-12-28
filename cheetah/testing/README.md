---
description: Write an automated test that starts your match, presses keys like a player and checks what happened.
---

# Test your game

A test plays your game like a player does. It starts the match, presses keys, waits, and checks what happened. You can run it as often as you like, with nobody at the keyboard.

## The smallest test

{% tabs %}
{% tab title="Unity" %}
This is a PlayMode test for the [arena shooter](../getting-started/arena-shooter.md). If you haven't built the arena, change the scene, the class names and the keys to those of your game.

1. [Set up a test project](setting-up.md). Your scripts need an assembly of their own, and the project needs Unity's Test Framework.
2. Save this in your tests folder:

{% code title="ArenaTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class ArenaTests
{
    PurrRunner runner;
    string held;
    bool tapSpace;

    // The keys the test holds, given to the match as this machine's input each frame
    void Press(ref PurrEmbedInput input)
    {
        input = default; // This test supplies all the devices
        if (held != null) Assert.IsTrue(input.Hold(held), $"Unknown key '{held}'");
        if (tapSpace)
        {
            Assert.IsTrue(input.Hold("space"));
            tapSpace = false; // Clear the request. Leave Space in this frame's input.
        }
    }

    [UnitySetUp]
    public IEnumerator Open()
    {
        yield return SceneManager.LoadSceneAsync("Arena");
        // Play makes the runner for you; a test makes its own
        runner = Object.FindAnyObjectByType<PurrRunner>();
        if (runner == null) runner = new GameObject("Purr").AddComponent<PurrRunner>();
        runner.editInput += Press;
        Assert.IsTrue(runner.running, $"the game loads: {runner.message}");
        Session.Start(); // a match of this machine's own, whatever the runner's start flags say
    }

    [UnityTearDown]
    public IEnumerator Close()
    {
        runner.editInput -= Press;
        Object.Destroy(runner.gameObject);
        yield return null;
    }

    [UnityTest]
    public IEnumerator TheHostsPlayerWalksRight()
    {
        // The match makes the host's player as it starts: wait for it
        Player me = null;
        var until = Time.realtimeSinceStartup + 10;
        while (me == null)
        {
            Assert.Less(Time.realtimeSinceStartup, until, "a player was made for the host");
            yield return null;
            foreach (var p in Object.FindObjectsByType<Player>(FindObjectsSortMode.None))
                if (p.isOwner) me = p;
        }

        var from = me.transform.position.x;
        held = "d";
        yield return new WaitForSeconds(1);
        held = null;
        Assert.Greater(me.transform.position.x, from + 2, "D moved the player right");
    }

    [UnityTest]
    public IEnumerator OneFrameOfSpaceFiresAShot()
    {
        var until = Time.realtimeSinceStartup + 10;
        while (!System.Array.Exists(Object.FindObjectsByType<Player>(FindObjectsSortMode.None), p => p.isOwner))
        {
            Assert.Less(Time.realtimeSinceStartup, until, "waiting for the host's player");
            yield return null;
        }
        tapSpace = true;
        while (Object.FindObjectsByType<Projectile>(FindObjectsSortMode.None).Length == 0)
        {
            Assert.Less(Time.realtimeSinceStartup, until, "waiting for the shot");
            yield return null;
        }
    }

    [UnityTest]
    public IEnumerator SpaceFiresAShotThatGoesAfterTwoSeconds()
    {
        yield return new WaitForSeconds(0.5f);
        held = "space";
        yield return new WaitForSeconds(0.2f);
        held = null;
        Assert.AreEqual(1, Object.FindObjectsByType<Projectile>(FindObjectsSortMode.None).Length, "one shot, however long Space is held");
        yield return new WaitForSeconds(2.5f);
        Assert.AreEqual(0, Object.FindObjectsByType<Projectile>(FindObjectsSortMode.None).Length, "the shot is gone after 2 seconds");
    }
}
```
{% endcode %}

3. Open **Window > General > Test Runner**, choose **PlayMode** and run the tests.

Each test loads the `Arena` scene and plays for a few seconds:

* `TheHostsPlayerWalksRight` holds D for a second and checks that the host's player moved right.
* `OneFrameOfSpaceFiresAShot` taps Space for one frame and waits for a shot.
* `SpaceFiresAShotThatGoesAfterTwoSeconds` holds Space. It checks that only one shot is fired, and that the shot is gone after two seconds.

What's new here:

* `PurrRunner` plays the match on this machine. Pressing Play makes one for you, but a test makes its own.
* `Session.Start()` starts the match, with no network. It does so whatever the start flags of a runner in the scene say.
* `runner.editInput` calls `Press` every frame, so the test can hold keys for this machine's player.
{% endtab %}
{% tab title="Godot" %}
This is a script Godot runs with `--script`, with no window and no editor. It plays the [arena shooter](../getting-started/arena-shooter.md). If you haven't built the arena, change the script path and the keys to those of your game.

Save this as `tests/test_arena.gd`:

{% code title="tests/test_arena.gd" %}
```gdscript
# tests/test_arena.gd
extends SceneTree

var failed := false


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
	Session.start()                 # A match of this process's own: the start flags don't start one for a test
	_run.call_deferred()


func _run() -> void:
	# The main scene and the match: both are there once the match has ticked
	var startup_deadline := Time.get_ticks_msec() + 30000
	while current_scene == null or Match.tick < 1:
		if Time.get_ticks_msec() >= startup_deadline:
			printerr("Timed out waiting for the main scene and the first match tick")
			quit(1)
			return
		await process_frame
	var purr := root.get_node("Purr")
	purr.set_time_travel(10.0)      # pause() is time travel's: keep the last ten seconds first

	# The match makes the host's player as it starts: wait for it
	# Resolve the script after autoloads are ready, even if it uses an Events singleton.
	var player_script := load("res://player.gd")
	var me: Node3D = null
	var deadline := Time.get_ticks_msec() + 10000
	while me == null and Time.get_ticks_msec() < deadline:
		await process_frame
		for p: Node3D in Simulated.find_all(player_script):
			if p.get("is_owner"):
				me = p
	if me == null:
		_check(false, "a player was made for the host")
		quit(1)
		return

	var from := me.position.x
	_key(KEY_D, true)
	await _ticks(60)                # a second of ticks
	_key(KEY_D, false)
	_check(me.position.x > from + 2.0, "D moves the player right")

	purr.pause()
	await process_frame
	var paused_at := Match.tick
	await _ticks(10, 1.0)
	_check(Match.tick == paused_at, "a paused match doesn't tick")
	purr.resume()
	if not failed:
		print("ARENA PASS")
	quit(1 if failed else 0)


# Waits until `count` more ticks have run, or `limit` seconds have passed
func _ticks(count: int, limit := 10.0) -> void:
	var until := Match.tick + count
	var deadline := Time.get_ticks_msec() + int(limit * 1000.0)
	while Match.tick < until and Time.get_ticks_msec() < deadline:
		await process_frame


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.physical_keycode = key
	event.keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)


func _check(ok: bool, what: String) -> void:
	print(("ok   " if ok else "FAIL ") + what)
	failed = failed or not ok
```
{% endcode %}

Then follow [Run tests from the command line and CI](running-tests.md). It has the script that builds the game and the commands to run, in order.

The test holds D for a second and checks that the player moved right. Then it pauses the match and checks that it stops ticking. A *tick* is a fixed step of the match's time.

It prints `ok` or `FAIL` for each check. When everything passed, it prints `ARENA PASS` and exits with code 0. On any failure it exits with code 1.
{% endtab %}
{% tab title="Godot C#" %}
This is a script Godot runs with `--script`, with no window and no editor. It plays the [arena shooter](../getting-started/arena-shooter.md). If you haven't built the arena, change the script name and the keys to those of your game.

The test is written in GDScript, because `godot --script` runs GDScript. Your game stays in C#. The keys the test presses reach your C# code like a player's keys, and `get("Field")` reads a C# field by its name.

Save this as `tests/drive.gd`:

{% code title="tests/drive.gd" %}
```gdscript
# tests/drive.gd
extends SceneTree

var failed := false


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
	Session.start()                 # A match of this process's own: the start flags don't start one for a test
	_run.call_deferred()


func _run() -> void:
	# The main scene and the match: both are there once the match has ticked, the host's player soon after
	var deadline := Time.get_ticks_msec() + 10000
	while _players().is_empty() and Time.get_ticks_msec() < deadline:
		await process_frame
	if _players().is_empty():
		_check(false, "a player was made for the host")
		quit(1)
		return

	var me: Node3D = _players()[0]
	var from := me.position.x
	_key(KEY_D, true)               # held across ticks, as a player holds it
	await _ticks(60)                # a second of ticks
	_key(KEY_D, false)
	_check(me.position.x > from + 2.0, "D moves the player right")
	_check(me.get("Health") == 3, "nobody hit the player")    # a C# field, by its name
	if not failed:
		print("ARENA PASS")
	quit(1 if failed else 0)


# The shooter's players: the nodes whose script is Player.cs
func _players() -> Array:
	if current_scene == null or Match.tick < 1:
		return []
	return current_scene.find_children("*", "RigidBody3D", true, false).filter(
		func(n: Node) -> bool: return n.get_script() != null and n.get_script().resource_path.ends_with("Player.cs"))


# Waits until `count` more ticks have run, or `limit` seconds have passed
func _ticks(count: int, limit := 10.0) -> void:
	var until := Match.tick + count
	var deadline := Time.get_ticks_msec() + int(limit * 1000.0)
	while Match.tick < until and Time.get_ticks_msec() < deadline:
		await process_frame


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.physical_keycode = key
	event.keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)


func _check(ok: bool, what: String) -> void:
	print(("ok   " if ok else "FAIL ") + what)
	failed = failed or not ok
```
{% endcode %}

Then follow [Run tests from the command line and CI](running-tests.md). It has the commands that build the C# assembly and the game, and run the test, in order.

The test holds D for a second. It checks that the player moved right and that nobody hit it.

It prints `ok` or `FAIL` for each check. When everything passed, it prints `ARENA PASS` and exits with code 0. On any failure it exits with code 1.
{% endtab %}
{% tab title="Three.js" %}
A web game's match runs in its page. So a test opens the page in a real browser with no window, and presses real keys. This one uses the `Runner` of the starter project (`npm create purr`) and [Playwright](https://playwright.dev). Any tool that drives Chrome headless works the same way.

1. [Set up a test project](setting-up.md). The page needs a few lines that let the test read the match, and you install Playwright.
2. Save this as `tests/play.mjs`:

{% code title="tests/play.mjs" %}
```js
// node tests/play.mjs: two machines, a real key, the match checked on both
import { chromium } from "playwright";
import { createServer } from "vite";

const server = await createServer({ server: { host: "127.0.0.1", port: 4173, strictPort: true } });
await server.listen();
const url = "http://127.0.0.1:4173/";
const launch = () => chromium.launch({ args: ["--mute-audio", "--enable-unsafe-swiftshader"] });
const errors = [];

async function open(browser, query) {
    const page = await browser.newPage();
    page.on("console", (m) => { if (m.type() === "error") errors.push(m.text()); });
    page.on("pageerror", (e) => errors.push(String(e)));
    await page.goto(url + query);
    await page.waitForFunction(() => typeof window.check === "function");
    return page;
}
const read = (page) => page.evaluate(() => window.check());

// One browser per machine: a tab in the background stops its frames, and with them its input
const one = await launch(), two = await launch();
try {
    const host = await open(one, "?host&desync");
    await host.waitForFunction(() => window.check().status.room !== "", null, { timeout: 30000 });
    const code = (await read(host)).status.room;
    const guest = await open(two, `?join=${code}&desync`);
    await guest.waitForFunction(() => window.check().status.state === "connected" && !window.check().status.server, null, { timeout: 30000 });
    for (const page of [host, guest]) {
        await page.waitForFunction(() => window.check().runners.length === 2 && window.check().runners.some((r) => r.mine));
    }

    // The guest holds D for half a second: its runner goes right on both machines
    const start = (await read(guest)).runners.find((r) => r.mine).x;
    await guest.keyboard.down("KeyD");
    await guest.waitForTimeout(500);
    await guest.keyboard.up("KeyD");
    await host.waitForFunction((x) => window.check().runners.some((r) => !r.mine && r.x > x + 1), start);

    if (errors.length) throw new Error(`the pages logged errors:\n${errors.join("\n")}`);
    console.log("ok: two machines, one room, the guest's move seen by the host");
} finally {
    await one.close();
    await two.close();
    await server.close();
}
```
{% endcode %}

3. Run `node tests/play.mjs`. It starts Vite's development server itself, which builds the game.

The test opens two machines in one room. The guest holds D, and the test checks that the host sees the guest's runner move. When it passes, it prints `ok: two machines, one room, the guest's move seen by the host`. Otherwise it throws with what went wrong, including any error either page logged.

`window.check()` reads the match through the `Simulation` that `Simulation.load` returned, as the page's HUD does. The page's own loop keeps calling `sim.frame()`, and the match ticks by the clock. You can't run the match from Node without a browser.
{% endtab %}
{% tab title="Unreal" %}
This is an Unreal Automation test. It plays the [Arena sample](../getting-started/arena-shooter.md). For a game of your own, change the level, the class names and the keys.

1. [Set up a test project](setting-up.md). The test goes in an editor module of your project.
2. Save this in that module:

{% code title="ArenaTest.cpp" %}
```cpp
#include "Editor.h"
#include "EngineUtils.h"
#include "GameFramework/PlayerController.h"
#include "GameFramework/PlayerInput.h"
#include "Hero.h"
#include "InputKeyEventArgs.h"
#include "Misc/AutomationTest.h"
#include "Tests/AutomationEditorCommon.h"

template <typename T>
static TArray<T*> All(UWorld* World)
{
	TArray<T*> Found;
	for (T* One : TActorRange<T>(World)) Found.Add(One);
	return Found;
}

struct FArenaPlay
{
	int32 Step = 0;
	double Since = 0; // When this step began
	FVector At = FVector::ZeroVector;
};
DEFINE_LATENT_AUTOMATION_COMMAND_TWO_PARAMETER(FArenaPlayed, FAutomationTestBase*, Test, TSharedRef<FArenaPlay>, Its);

bool FArenaPlayed::Update()
{
	const double Now = FPlatformTime::Seconds();
	if (!Its->Since) Its->Since = Now;
	const double Took = Now - Its->Since;
	UWorld* World = GEditor->PlayWorld;
	APlayerController* Player = World ? World->GetFirstPlayerController() : nullptr;
	const TArray<AHero*> Heroes = World ? All<AHero>(World) : TArray<AHero*>();
	if (!Player || Heroes.IsEmpty())
	{
		if (!Its->Step && Took < (World ? 120 : 5)) return false; // Play begins at the next frame, which takes as long as the build
		Test->AddError(TEXT("nobody has a hero"));
		return true;
	}
	AHero* Hero = Heroes[0];
	const auto Key = [Player](const FKey& Of, EInputEvent Event) { Player->PlayerInput->InputKey(FInputKeyEventArgs(nullptr, INPUTDEVICEID_NONE, Of, Event, 1.0f, false, 0)); };
	const auto Next = [this, Now] { Its->Step++; Its->Since = Now; return false; };
	switch (Its->Step)
	{
	case 0:
		if (Took < 1) return false;
		Test->TestTrue(TEXT("the one player has the one hero"), Heroes.Num() == 1 && Hero->IsOwner());
		Its->At = Hero->GetActorLocation();
		Key(EKeys::W, IE_Pressed);
		return Next();
	default:
		if (Took < 0.5) return false;
		Key(EKeys::W, IE_Released);
		Test->TestTrue(FString::Printf(TEXT("W walks away from the camera: %s"), *Hero->GetActorLocation().ToString()), Hero->GetActorLocation().X > Its->At.X + 100);
		return true;
	}
}

IMPLEMENT_SIMPLE_AUTOMATION_TEST(FArenaTest, "Purr.Arena", EAutomationTestFlags::EditorContext | EAutomationTestFlags::EngineFilter)

bool FArenaTest::RunTest(const FString&)
{
	FAutomationEditorCommonUtils::LoadMap(TEXT("/Game/Arena"));
	ADD_LATENT_AUTOMATION_COMMAND(FStartPIECommand(false));
	ADD_LATENT_AUTOMATION_COMMAND(FArenaPlayed(this, MakeShared<FArenaPlay>()));
	ADD_LATENT_AUTOMATION_COMMAND(FEndPlayMapCommand());
	return true;
}
```
{% endcode %}

3. Run it from Unreal's automation window, or [from a command line](running-tests.md).

The test opens the level, starts Play and waits for the player's hero. It holds W for half a second and checks that the hero walked away from the camera.

Starting Play builds the match first, as pressing **Play** does. So the first wait allows time for the build.

The project's [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) start the test's match too. With **Hosting Mode** on Consensus or Player Hosted, that is in this computer's test room, over the internet. To test alone, set it to **Single Player**.
{% endtab %}
{% endtabs %}

## Write your own

Every test follows the same steps:

1. **Start the match** in the scene, level or page your game plays.
2. **Wait** until what you need exists, such as the host's player. Give every wait a time limit, so a broken test fails instead of hanging.
3. **Press keys** for as long as a player would hold them.
4. **Wait** for some ticks, or for the result you expect.
5. **Read** the match's objects and check them.

[Press keys and read the match](pressing-keys.md) shows each step in detail.

## Which page do you need?

| You want to | Open |
|---|---|
| Prepare your project, so a test can reach your classes and start the match | [Set up a test project](setting-up.md) |
| Hold or tap keys, move the mouse, or read a position | [Press keys and read the match](pressing-keys.md) |
| Run tests without a window, on your machine or on every change | [Run tests from the command line and CI](running-tests.md) |
| Check that a host and a guest see the same thing | [Test with two machines](two-machines.md) |
| Find out why a character snaps back or a shot vanishes | [Find a desync](desync-check.md) |
| Start a test from a known state | [Save and restore the match](checkpoints.md) |
| Look at an earlier moment, or check that a whole match replays the same | [Record, replay and go back in time](time-travel.md) |

Start with one machine. It is enough for most of a game's rules. Use two for what only happens between machines, such as joining, leaving and wrong predictions.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, a test can't start a second machine for you. Start two processes of the project yourself, as [Test with two machines](two-machines.md) shows.
{% endhint %}
{% endtab %}
{% endtabs %}

## Why test a multiplayer game

Every machine in a match runs the same code and must get the same result every tick. When two machines disagree, the server corrects them. The player sees a jump: a character snaps back, or a shot vanishes.

These bugs are hard to find by hand, because they depend on timing. A test can repeat them. It can hold a key for exactly a second, or compare two machines at the same tick.
