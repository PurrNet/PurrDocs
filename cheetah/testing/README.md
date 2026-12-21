---
description: Write automated tests that play your Cheetah match the way a player does, and catch code that would make machines disagree.
---

# Testing your game

A Cheetah test plays the match the way a player would. It starts the match, presses keys, lets ticks run and then
reads what the match did: where a player ended up, how many shots are in flight, whose score went up. The match runs
exactly the same way in a test as it does when you press Play, so what a test reads is what a player gets.

This chapter shows how to write those tests, run them without a window (on your machine or in CI), play two machines
against each other, and use the tools Cheetah gives you for finding problems that only appear when several machines
play together.

## Why test a simulated game

Every machine in a match runs the same simulated code and must reach the same result every tick. When two machines
disagree, the server corrects them, and the player sees it as a jump: a character that snaps back, a shot that
vanishes. These bugs are hard to catch by hand, because they depend on timing and on what each machine happened to
predict.

A test makes them repeatable. It can hold a key for exactly a second, play two machines on one computer, compare the
world on both at the same tick, or replay a whole match and check that every tick comes out the same. Most of a game's
rules can be checked with a single machine, and the multiplayer cases with two, all without anyone at the keyboard.

## What Cheetah gives you

- **A test that drives the real match.** Keys a test presses reach your simulated code as a player's input, and the
  test reads the result from the match's objects as a HUD would. See
  [Pressing keys and reading the match](pressing-keys.md).
- **Headless runs.** Tests run with no window and no editor, from a command line or a CI job. See
  [Running tests from the command line and CI](running-tests.md).
- **Two machines in one test.** A host and a guest on one computer, joined over the local network or a relay of your
  own. See [Testing with two machines](two-machines.md).
- **The desync check**, which runs every tick twice and names the field that came out differently. See
  [The desync check](desync-check.md).
- **Checkpoints**, which save the match as bytes and load it again. See
  [Saving and restoring the match](checkpoints.md).
- **Recordings and time travel**: record every tick, show an earlier one, replay a recording and check that each tick
  comes out the same. See [Recording, replaying and going back in time](time-travel.md).

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, the desync check and time travel (the **Cheetah Time Travel** window, recordings and replays) are there.
Cheetah has no test helpers of its own for Unreal yet: no checkpoints, no way to read the world's hash from a test,
and nothing that starts a second machine for you. Unreal's own Automation tests play the match, as the next section
shows.
{% endhint %}
{% endtab %}
{% endtabs %}

## The smallest test

The examples in this chapter play the [arena shooter](../getting-started/arena-shooter.md), except on the web, where
they use the `Runner` from the starter project. If you haven't built the arena yet, the tests still show the shape
of a test for your own game: change the scene, the class names and the keys.

{% tabs %}
{% tab title="Unity" %}
A Unity test is a PlayMode test (Unity Test Framework). It loads your scene, starts the match, presses keys and reads
what happened. Before it compiles, your game's scripts need an assembly of their own and the project needs the Test
Framework: [Setting up a project for tests](setting-up.md) shows both.

This test class has three tests. The first holds D for a second and checks the host's player moved right. The second
taps Space for one frame and waits for a shot. The third holds Space and checks that it fires only one shot, and that
the shot is gone two seconds later.

{% code title="ArenaTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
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
        Assert.IsTrue(runner.running, $"the match runs: {runner.message}");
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

Open **Window > General > Test Runner**, choose **PlayMode** and run them. Each test loads the `Arena` scene, plays for
a few seconds and passes when the match did what it expected.
{% endtab %}
{% tab title="Godot" %}
A Godot test is a script Godot runs with `--script`, with no window and no editor. It opens the main scene, presses
keys, waits for ticks and reads what the match did. This one checks that the arena's player walks right when D is
held, and that a paused match stops ticking.

{% code title="tests/test_arena.gd" %}
```gdscript
# tests/test_arena.gd
extends SceneTree

var failed := false


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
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

Before you run it, build the game (`tests/build_game.gd`): the whole command chain is in
[Running tests from the command line and CI](running-tests.md). The test prints `ok` or `FAIL` for each check, then
`ARENA PASS` when everything passed, and exits with code 0, or 1 on any failure.
{% endtab %}
{% tab title="Godot C#" %}
A Godot test is a script Godot runs with `--script`, with no window and no editor. It opens the main scene, presses
keys, waits for ticks and reads what the match did.

The test script is GDScript, because `godot --script` runs GDScript. It reads your C# nodes' fields by name with
`get("Field")`, and the keys it presses reach your C# code as a player's, so a C# game is tested just like a GDScript
one. This one checks that the arena's player walks right when D is held and that nobody hit it.

{% code title="tests/drive.gd" %}
```gdscript
# tests/drive.gd
extends SceneTree

var failed := false


func _initialize() -> void:
	change_scene_to_file(ProjectSettings.get_setting("application/run/main_scene"))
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

Before you run it, build the C# assembly and the game: the whole command chain is in
[Running tests from the command line and CI](running-tests.md). The test prints `ok` or `FAIL` for each check, then
`ARENA PASS` when everything passed, and exits with code 0, or 1 on any failure.
{% endtab %}
{% tab title="Three.js" %}
A web game's match runs in its page, so a test plays the game the way a player does: the built page in a real
browser with no window, real key presses, and the match read back through the `Simulation` that `Simulation.load`
returned, just as the page's HUD reads it. There is no separate simulator to drive from Node. The page's own loop
calls `sim.frame()`, the match ticks by the clock, and the test waits for the state it expects.

The examples use the starter's `Runner` (from `npm create purr`), one per player, moved with WASD, and
[Playwright](https://playwright.dev). Any tool that drives Chrome headless works the same way.

This test opens two machines in one room. The guest holds D, and the test checks that the host sees the guest's
runner move. It needs a few test hooks in the page first, and a build:
[Setting up a project for tests](setting-up.md) shows both.

{% code title="tests/play.mjs" %}
```js
// node tests/play.mjs, after npm run build: two machines, a real key, the match checked on both
import { chromium } from "playwright";
import { preview } from "vite";

const server = await preview({ preview: { port: 4173, strictPort: true } });
const url = "http://localhost:4173/";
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

Run it with `node tests/play.mjs` after `npm run build`. It prints
`ok: two machines, one room, the guest's move seen by the host`, or throws with what went wrong, including anything
either page logged as an error.
{% endtab %}
{% tab title="Unreal" %}
The match plays in an Automation test exactly as it does when you press Play. An Unreal test is an Automation test in an editor module of your project ([Setting up a project for tests](setting-up.md)).
It opens the level, starts Play in the editor, presses keys through the player's `PlayerInput`, and reads the
simulated Actors as a HUD would. This one plays the [Arena sample](../getting-started/arena-shooter.md): it waits for
the player's hero, holds W for half a second, and checks that the hero walked away from the camera.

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

Starting Play builds the match first, as pressing Play does, so the first wait allows for the build. Run the test from
Unreal's automation window or from a command line ([Running tests from the command line and CI](running-tests.md)).
{% endtab %}
{% endtabs %}

Every test follows the same pattern, whatever your engine:

1. **Start the match** in the scene or page your game plays.
2. **Wait** until what you need exists, such as the host's own player. Give every wait a time limit, so a test that
   goes wrong fails instead of hanging.
3. **Press keys** for as long as a player would hold them.
4. **Wait for ticks** (or for the state you expect), then **read** the match's objects and check them.

[Pressing keys and reading the match](pressing-keys.md) explains each of these in detail.

## Where to go next

- [Setting up a project for tests](setting-up.md)
- [Pressing keys and reading the match](pressing-keys.md)
- [Running tests from the command line and CI](running-tests.md)
- [Testing with two machines](two-machines.md)
- [The desync check](desync-check.md)
- [Saving and restoring the match](checkpoints.md)
- [Recording, replaying and going back in time](time-travel.md)
