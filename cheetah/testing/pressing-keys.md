---
description: How a test holds and taps keys, moves the mouse, waits for something to happen and reads your scripts' values.
---

# Press keys and read the match

These are the pieces of a test, to add to [your first one](README.md#write-a-small-test).

## Hold a key

{% tabs %}
{% tab title="Unity" %}
A method in `editInput` runs each frame and changes what the player presses. Add it to press the key, and remove it to let go:

```csharp
PurrRunner.current.editInput += HoldD;
yield return new WaitForSeconds(1);
PurrRunner.current.editInput -= HoldD;
```

```csharp
static void HoldD(ref PurrEmbedInput input) => input.Hold("d");
```

Keys have names such as `"a"`, `"space"`, `"enter"`, `"leftArrow"`, `"leftShift"`, `"digit2"` and `"numpad2"`. `PurrInputReader.Keys` has them all.

Call `Hold` once for each key to press several. `Input.GetAxis` follows them: with Unity's defaults, `"d"` moves Horizontal to 1.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Send Godot a key event, and send another to let go:

```gdscript
_key(KEY_RIGHT, true)
await create_timer(1.0).timeout
_key(KEY_RIGHT, false)
```

```gdscript
func _key(key: Key, pressed: bool) -> void:
	var event := InputEventKey.new()
	event.keycode = key
	event.physical_keycode = key
	event.pressed = pressed
	Input.parse_input_event(event)
```

An action of your Input Map that uses the key follows it. Send key events, and not an `InputEventAction`, which may not reach the match.
{% endtab %}
{% tab title="Three.js" %}
```js
await page.keyboard.down("KeyD");
await page.waitForTimeout(1000);
await page.keyboard.up("KeyD");
```

Keys have the names of the browser's `KeyboardEvent.code`, such as `KeyW`, `ArrowLeft`, `Space` and `ShiftLeft`.
{% endtab %}
{% tab title="Unreal" %}
Press keys on the first player of the Play window. Send `IE_Released` to let go:

```cpp
static void SendKey(const FKey& Key, EInputEvent Event)
{
	APlayerController* Player = GEditor->PlayWorld->GetFirstPlayerController();
	Player->PlayerInput->InputKey(FInputKeyEventArgs(nullptr, INPUTDEVICEID_NONE, Key, Event, 1.0f, false, 0));
}
```

```cpp
SendKey(EKeys::D, IE_Pressed);
```

An action of Enhanced Input follows its key. You can also press the action itself, with `InjectInputForAction` on the player's `UEnhancedInputLocalPlayerSubsystem`.
{% endtab %}
{% endtabs %}

## Tap a key

{% tabs %}
{% tab title="Unity" %}
Hold it for one frame:

```csharp
PurrRunner.current.editInput += HoldSpace;
yield return null;
PurrRunner.current.editInput -= HoldSpace;
```
{% endtab %}
{% tab title="Godot / Godot C#" %}
Hold it for a tenth of a second, so the match sees it before you let go:

```gdscript
_key(KEY_SPACE, true)
await create_timer(0.1).timeout
_key(KEY_SPACE, false)
```
{% endtab %}
{% tab title="Three.js" %}
```js
await page.keyboard.press("Space");
```
{% endtab %}
{% tab title="Unreal" %}
Press it in one command, and let go in a later one. The wait between them needs `#include "Tests/AutomationCommon.h"`:

```cpp
AddCommand(new FFunctionLatentCommand([] { SendKey(EKeys::SpaceBar, IE_Pressed); return true; }));
AddCommand(new FWaitLatentCommand(0.1f));
AddCommand(new FFunctionLatentCommand([] { SendKey(EKeys::SpaceBar, IE_Released); return true; }));
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Move the mouse

```csharp
static void AimAndShoot(ref PurrEmbedInput input)
{
    input.mouseX = 640;         // From the top left of the screen
    input.mouseY = 200;
    input.mouseButtons |= 1;    // 1 is the left button, 2 the right, 4 the middle
}
```
{% endtab %}
{% tab title="Three.js" %}
## Move the mouse

```js
await page.mouse.move(640, 200);    // From the top left of the page
await page.mouse.down();
await page.mouse.up();
```
{% endtab %}
{% endtabs %}

## Wait for something

Wait for what you expect, with a time limit. A fixed wait can be too short on a slow computer.

{% tabs %}
{% tab title="Unity" %}
```csharp
var end = Time.realtimeSinceStartup + 5;
while (me.transform.position.x < 10)
{
    Assert.Less(Time.realtimeSinceStartup, end, "it never got there");
    yield return null;
}
```
{% endtab %}
{% tab title="Godot / Godot C#" %}
```gdscript
var end := Time.get_ticks_msec() + 5000
while me.position.x < 10.0:
	if Time.get_ticks_msec() > end:
		return _end("FAIL: it never got there")
	await process_frame
```
{% endtab %}
{% tab title="Three.js" %}
```js
await page.waitForFunction(() => window.check().find((m) => m.mine).x > 10, null, { timeout: 5000 });
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
AddCommand(new FUntilCommand([] { return FindMine() && FindMine()->GetActorLocation().Y > 1000; },
	[this] { AddError(TEXT("it never got there")); return true; }, 5));
```
{% endtab %}
{% endtabs %}

## Read the result

{% tabs %}
{% tab title="Unity" %}
Read your objects' fields and positions, as a HUD does:

```csharp
Assert.AreEqual(3, me.health);
Assert.AreEqual(10f, me.transform.position.x, 0.1f);
```
{% endtab %}
{% tab title="Godot" %}
Read your nodes' fields and positions, as a HUD does:

```gdscript
_end("PASS" if me.get("health") == 3 and absf(me.position.x - 10.0) < 0.1 else "FAIL")
```
{% endtab %}
{% tab title="Godot C#" %}
Read your nodes' fields by their C# name, and their positions:

```gdscript
_end("PASS" if me.get("Health") == 3 and absf(me.position.x - 10.0) < 0.1 else "FAIL")
```
{% endtab %}
{% tab title="Three.js" %}
Return what you need from the page's [`check()`](setting-up.md), and read it in the test:

```js
const me = (await page.evaluate(() => window.check())).find((m) => m.mine);
if (me.health !== 3 || Math.abs(me.x - 10) > 0.1) throw new Error(JSON.stringify(me));
```
{% endtab %}
{% tab title="Unreal" %}
Read your Actors' fields and places, as a HUD does:

```cpp
TestEqual(TEXT("health"), FindMine()->Health, 3);
TestEqual(TEXT("where it is"), FindMine()->GetActorLocation().Y, 1000.0, 10.0);
```
{% endtab %}
{% endtabs %}

Compare positions and other decimal numbers with a small tolerance. They're [smoothed between ticks](../simulated-code/views/smoothing.md), so what you read can be partway to its new value.

## Next

* [Exact timing and values](pressing-keys/details.md): repeated taps, commands and checks to the exact tick.
* [Run tests from the command line and CI](running-tests.md): on every change, with no window.
* [Test with two players](two-machines.md): a host and a guest in one test.
