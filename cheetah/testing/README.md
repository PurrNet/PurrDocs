---
description: Play your game with two players on one PC, and write a test that presses the keys for you.
---

# Test your game

Two windows on one PC show you what another player sees. [Add a second player](../getting-started/your-first-game.md#5-add-a-second-player) has the steps for your engine.

A **test** plays the game for you. It starts a match, presses keys like a player would, and checks what happened. You can run it after every change.

## Write a small test

This test plays [Your first game](../getting-started/your-first-game.md). It holds a key for a second and checks that the character moved.

{% tabs %}
{% tab title="Unity" %}
1. [Set up a test project](setting-up.md): an assembly for your game, and one for the tests.
2. Save this as `Assets/Tests/MoverTests.cs`:

{% code title="MoverTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class MoverTests
{
    [UnityTest]
    public IEnumerator HoldingDMovesTheCharacter()
    {
        yield return SceneManager.LoadSceneAsync("Game");
        Session.Start();    // A match for one player

        // Wait for this player's character, for at most ten seconds
        Mover me = null;
        var end = Time.realtimeSinceStartup + 10;
        while (me == null && Time.realtimeSinceStartup < end)
        {
            yield return null;
            foreach (var mover in Object.FindObjectsByType<Mover>(FindObjectsSortMode.None))
                if (mover.isOwner) me = mover;
        }
        Assert.IsNotNull(me, "no character appeared");

        // Hold D for a second
        var from = me.transform.position.x;
        PurrRunner.current.editInput += HoldD;
        yield return new WaitForSeconds(1);
        PurrRunner.current.editInput -= HoldD;
        Assert.Greater(me.transform.position.x, from + 2);
    }

    static void HoldD(ref PurrEmbedInput input) => input.Hold("d");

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

3. Open **Window > General > Test Runner**, pick **PlayMode** and press **Run All**.

`"Game"` is the name of your scene. It needs a runner, as [step 3](../getting-started/your-first-game.md#3-set-up-the-scene) of your first game says.
{% endtab %}
{% tab title="Godot" %}
1. Save this as `tests/test_move.gd`:

{% code title="tests/test_move.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	Session.start()    # A match for one player
	_run.call_deferred()


func _run() -> void:
	# Wait for this player's character, for at most ten seconds
	var me: Node3D = null
	for i in 600:
		await create_timer(1.0 / 60).timeout
		for mover: Node3D in Simulated.find_all(load("res://mover.gd")):
			if mover.get("is_owner"):
				me = mover
		if me != null:
			break
	if me == null:
		return _end("FAIL: no character appeared")

	# Hold the right arrow for a second
	var from := me.position.x
	_key(KEY_RIGHT, true)
	await create_timer(1.0).timeout
	_key(KEY_RIGHT, false)
	_end("PASS" if me.position.x > from + 2.0 else "FAIL: it didn't move")


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)


func _end(result: String) -> void:
	print(result)
	quit(0 if result == "PASS" else 1)
```
{% endcode %}

2. Press **F5** once and stop, so the game is built.
3. Run it from a terminal in your project's folder. `godot` is your Godot program:

```bash
godot --headless --path . --script res://tests/test_move.gd
```

It prints `PASS`, or what went wrong. A test script loads your scripts with `load("res://mover.gd")` and reads their fields with `get`.
{% endtab %}
{% tab title="Godot C#" %}
The test itself is a small GDScript file. It works with your C# scripts.

1. Save this as `tests/test_move.gd`:

{% code title="tests/test_move.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	change_scene_to_file("res://main.tscn")
	Session.start()    # A match for one player
	_run.call_deferred()


func _run() -> void:
	# Wait for this player's character, for at most ten seconds
	var me: Node3D = null
	for i in 600:
		await create_timer(1.0 / 60).timeout
		for mover: Node3D in Simulated.find_all(load("res://Mover.cs")):
			if mover.get("IsOwner"):
				me = mover
		if me != null:
			break
	if me == null:
		return _end("FAIL: no character appeared")

	# Hold the right arrow for a second
	var from := me.position.x
	_key(KEY_RIGHT, true)
	await create_timer(1.0).timeout
	_key(KEY_RIGHT, false)
	_end("PASS" if me.position.x > from + 2.0 else "FAIL: it didn't move")


func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)


func _end(result: String) -> void:
	print(result)
	quit(0 if result == "PASS" else 1)
```
{% endcode %}

2. Press **F5** once and stop, so the game is built.
3. Run it from a terminal in your project's folder. `godot` is your Godot program:

```bash
godot --headless --path . --script res://tests/test_move.gd
```

It prints `PASS`, or what went wrong. The test reads your C# fields with `get`, by their C# name.
{% endtab %}
{% tab title="Three.js" %}
1. [Set up a test project](setting-up.md): install Playwright, and add a few lines the test reads.
2. Save this as `tests/play.mjs`:

{% code title="tests/play.mjs" %}
```js
import { chromium } from "playwright";
import { createServer } from "vite";

const server = await createServer({ server: { port: 4173 } });
await server.listen();
const browser = await chromium.launch({ args: ["--mute-audio"] });
try {
    const page = await browser.newPage();
    const errors = [];
    page.on("console", (m) => { if (m.type() === "error") errors.push(m.text()); });
    page.on("pageerror", (e) => errors.push(String(e)));
    await page.goto("http://localhost:4173");

    // Wait for this page's character
    const mine = () => window.check?.().find((m) => m.mine);
    await page.waitForFunction(mine);
    const from = (await page.evaluate(mine)).x;

    // Hold the right arrow until the character has moved
    await page.keyboard.down("ArrowRight");
    await page.waitForFunction((x) => window.check().find((m) => m.mine).x > x + 1, from);
    await page.keyboard.up("ArrowRight");

    if (errors.length) throw new Error(errors.join("\n"));
    console.log("ok: the right arrow moves the character");
} finally {
    await browser.close();
    await server.close();
}
```
{% endcode %}

3. Run it:

```bash
node tests/play.mjs
```

It starts Vite itself, which builds your game. It opens a browser with no window, and prints `ok` or the error.
{% endtab %}
{% tab title="Unreal" %}
1. [Set up a test project](setting-up.md): one line in your game's `Build.cs`.
2. Save this beside `Runner.cpp`:

{% code title="RunnerTests.cpp" %}
```cpp
#include "Runner.h"

#include "EngineUtils.h"
#include "GameFramework/PlayerController.h"
#include "GameFramework/PlayerInput.h"
#include "Misc/AutomationTest.h"

#if WITH_EDITOR && WITH_DEV_AUTOMATION_TESTS
#include "Editor.h"
#include "Tests/AutomationEditorCommon.h"

// This player's character. Null until the match has one
static ARunner* FindMine()
{
	if (!GEditor->PlayWorld) return nullptr;
	for (TActorIterator<ARunner> It(GEditor->PlayWorld); It; ++It)
		if (It->IsOwner()) return *It;
	return nullptr;
}

static void SendKey(const FKey& Key, EInputEvent Event)
{
	APlayerController* Player = GEditor->PlayWorld->GetFirstPlayerController();
	Player->PlayerInput->InputKey(FInputKeyEventArgs(nullptr, INPUTDEVICEID_NONE, Key, Event, 1.0f, false, 0));
}

IMPLEMENT_SIMPLE_AUTOMATION_TEST(FRunnerMoves, "MyGame.HoldingDMovesTheCharacter",
	EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)

bool FRunnerMoves::RunTest(const FString& Parameters)
{
	// Each command waits its turn, over as many frames as it needs
	const TSharedRef<double> From = MakeShared<double>(0);
	AddCommand(new FEditorLoadMap(TEXT("/Game/Game")));
	AddCommand(new FStartPIECommand(false));
	AddCommand(new FUntilCommand([] { return FindMine() != nullptr; },
		[this] { AddError(TEXT("no character appeared")); return true; }, 30));
	AddCommand(new FFunctionLatentCommand([From]
	{
		if (!FindMine()) return true;
		*From = FindMine()->GetActorLocation().Y;
		SendKey(EKeys::D, IE_Pressed);
		return true;
	}));
	AddCommand(new FUntilCommand([From] { return FindMine() && FindMine()->GetActorLocation().Y > *From + 100; },
		[this] { AddError(TEXT("holding D didn't move it")); return true; }, 5));
	AddCommand(new FEndPlayMapCommand());
	return true;
}
#endif
```
{% endcode %}

3. Build, then open **Tools > Session Frontend > Automation**, tick `MyGame` and press **Start Tests**.

`/Game/Game` is your level. An error in the Output Log fails the test too. Set the [Hosting Mode](../multiplayer/README.md#hosting-mode) to **Single Player** to test without the internet.
{% endtab %}
{% endtabs %}

## Good to know

* **Give every wait a time limit.** Then a broken game fails the test, and doesn't hang it.
* **One player is enough for most rules.** Use [two players](two-machines.md) for what happens between them, such as joining and leaving.

## Next

* [Press keys and read the match](pressing-keys.md): taps, the mouse and values of your scripts.
* [Run tests from the command line and CI](running-tests.md): on every change, with no window.
* [Test with two players](two-machines.md): a host and a guest in one test.
* [Find a desync](desync-check.md): when a character snaps back or a shot vanishes.
