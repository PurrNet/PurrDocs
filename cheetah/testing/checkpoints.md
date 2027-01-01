---
description: Save the match in a test and load it again, so every test can start from the same moment.
---

# Save and restore the match

A *checkpoint* is the whole match, saved as bytes. Save one just before the moment you want to test, such as a boss fight. Every test can then load it and start right there.

For a Continue button in your game, see [Save the match to continue later](../simulated-code/saved-data/save-the-match.md).

## Save and load

{% tabs %}
{% tab title="Unity" %}
```csharp
var runner = PurrRunner.current;
var saved = runner.SaveCheckpoint(out var said);
Assert.IsNotNull(saved, said);

// ... play on ...

Assert.IsTrue(runner.LoadCheckpoint(saved, out said), said);
```

`saved` is a `byte[]`. `said` tells you why it didn't work.

Give each test the same start by keeping the bytes in a file:

```csharp
System.IO.File.WriteAllBytes("Assets/Tests/boss.save", saved);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var purr := root.get_node("Purr")
var saved: PackedByteArray = purr.save_checkpoint()    # Empty if it failed

# ... play on ...

if not purr.load_checkpoint(saved):
	return _end("FAIL: the match didn't load")
```

Give each test the same start by keeping the bytes in a file:

```gdscript
FileAccess.open("res://tests/boss.save", FileAccess.WRITE).store_buffer(saved)
```
{% endtab %}
{% tab title="Godot C#" %}
In your test, which is GDScript:

```gdscript
var purr := root.get_node("Purr")
var saved: PackedByteArray = purr.save_checkpoint()    # Empty if it failed

# ... play on ...

if not purr.load_checkpoint(saved):
	return _end("FAIL: the match didn't load")
```

Give each test the same start by keeping the bytes in a file:

```gdscript
FileAccess.open("res://tests/boss.save", FileAccess.WRITE).store_buffer(saved)
```

In C#, use `Session.SaveCheckpoint()` and `Session.LoadCheckpoint(saved)`.
{% endtab %}
{% tab title="Three.js" %}
With `window.sim` from [Set up a test project](setting-up.md):

```js
await page.evaluate(() => { window.saved = window.sim.saveCheckpoint(); });

// ... play on ...

const loaded = await page.evaluate(() => window.saved !== null && window.sim.loadCheckpoint(window.saved));
if (!loaded) throw new Error("the match didn't load");
```

`saveCheckpoint()` gives a `Uint8Array`, or `null` if it failed.
{% endtab %}
{% tab title="Unreal" %}
```cpp
UPurrMatch* Match = GEditor->PlayWorld->GetGameInstance()->GetSubsystem<UPurrMatch>();
TArray<uint8> Saved;
FString Said;
TestTrue(TEXT("saved"), Match->SaveCheckpoint(Saved, Said));

// ... play on ...

TestTrue(TEXT("loaded"), Match->LoadCheckpoint(Saved, Said));
```

`Said` tells you why it didn't work.

Give each test the same start by keeping the bytes in a file:

```cpp
FFileHelper::SaveArrayToFile(Saved, *(FPaths::ProjectDir() / TEXT("Boss.save")));
```
{% endtab %}
{% endtabs %}

Only the host can save and load, or a player on their own.

## Read the restored match

The objects take a few frames to appear, and they may be new ones. Find your character again, the way [your first test](README.md#write-a-small-test) does, before you read or press anything.

{% tabs %}
{% tab title="Unity" %}
The match also counts its ticks from 0 again, in `runner.status.verifiedTick`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
`Match.tick` goes on from the saved number. `purr.status.verified_tick` and [time travel](time-travel.md) count from 0 again.
{% endtab %}
{% endtabs %}

## Test that nobody gets a second character

After a load, the characters of players who aren't there any more are still in the match. If your game creates one for everybody who joins, a player who comes back can end up with two.

1. Save with two players.
2. Load on the host, and [open the match again](../simulated-code/saved-data/save-the-match.md#load-with-other-players).
3. Let the guest join, and count the characters on both. There have to be two.

If there are three, look for the player's character before you create one, as the spawner of [the first game](../getting-started/your-first-game.md#3-set-up-the-scene) does. A player who joins with an old number has [`rejoined`](../simulated-code/events/built-in-events.md#players-who-come-back) set, even if it's somebody else.

## Good to know

* **You can change your code and still load an old checkpoint.** Fields are matched by name.
{% tabs %}
{% tab title="Unity" %}
* **`CS0104` for `File`**: write `System.IO.File` in full. Cheetah has a `File` too.
{% endtab %}
{% endtabs %}

## Next

* [Save the match to continue later](../simulated-code/saved-data/save-the-match.md): put it away, and carry on another day.
* [Record, replay and go back in time](time-travel.md): play a match again, tick by tick.
