---
description: Save the match in a test and load it again, so you can return to the same state.
---

# Save and restore the match

A *checkpoint* is the host's world, saved as bytes. A test can save one, play on, and load it to return to the same state.

## Save and load

{% tabs %}
{% tab title="Unity" %}
```csharp
byte[] checkpoint = runner.SaveCheckpoint(out string said); // `said` is a status message even on success; check `checkpoint != null`
// ... advance the match and mutate state ...
bool restored = runner.LoadCheckpoint(checkpoint, out string loadSaid);
```

* `SaveCheckpoint` returns the bytes, or `null` if it failed.
* `LoadCheckpoint` returns `true` when the match was restored.
* Both fill their `out` text with a status or error sentence.
{% endtab %}
{% tab title="Godot" %}
```gdscript
var saved := Purr.save_checkpoint()          # empty on a guest or if saving failed
# ... the match goes on ...
var restored := Purr.load_checkpoint(saved)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
byte[] saved = Session.SaveCheckpoint();     // null on a guest or if saving failed
// ... the match goes on ...
bool restored = Session.LoadCheckpoint(saved);
```

In a GDScript test of a C# game, use `purr.save_checkpoint()` and `purr.load_checkpoint(bytes)` on the runner. See [Test a C# game from GDScript](pressing-keys.md#test-a-c-game-from-gdscript).
{% endtab %}
{% tab title="Three.js" %}
```ts
const saved = sim.saveCheckpoint();          // null when it can't
// ... the match goes on ...
const restored = saved !== null && sim.loadCheckpoint(saved);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
TArray<uint8> Checkpoint;
FString Said;
bool bSaved = Match->SaveCheckpoint(Checkpoint, Said);      // Said says why where it's false
// ... advance the match and mutate state ...
bool bRestored = Match->LoadCheckpoint(Checkpoint, Said);
```

`Match` is the game instance's `UPurrMatch`. Each call returns `false` when it can't be done, and the text says why.

The level's Actors show the saved match from the next frame. To keep a checkpoint on disk, see [Saving the match to disk](../simulated-code/saved-data.md#saving-the-match-to-disk).
{% endtab %}
{% endtabs %}

Always check the return value before you test the restored world.

Loading starts a new session on this machine. It has the saved world and only the player who saved it. You can load a checkpoint after a code change: fields are matched by name.

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Read the restored match

Loading rebuilds the scene, so the nodes you held before are gone. Until the rebuild is done, you can still see the old frame, the tick can read zero, and a search can find no simulated nodes.

1. Drop your old node references.
2. Wait, with a time limit, for the new node and for a field you saved.
3. Check that the match advances.
4. Find the scene's nodes again before you compare their fields.
{% endtab %}
{% tab title="Three.js" %}
## Read the restored match

After `loadCheckpoint`, read fields at the next `sim.frame()`. The entity list can be empty until then. Guard early reads (`runners[0]?.x`), or wait for the entity again.
{% endtab %}
{% endtabs %}

## Ticks start again at zero

A *tick* is a fixed step of the match's time. The new session counts its ticks from zero. The world keeps what it saved, so a timer in the world continues from its saved value.

{% tabs %}
{% tab title="Unity" %}
Wait for the next frame before you read `runner.status.verifiedTick`. The tick in the load message is the save's tick in the previous session.

`LoadCheckpoint` also clears the old Time Travel recording.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In a GDScript test, two counters now differ. `Match.tick` continues from the saved world, and `purr.status.verified_tick` starts at zero. For example, load a save from tick 17 and play two ticks. `Match.tick` can read 19 while `verified_tick` reads 2.

To show such a tick with [time travel](time-travel.md):

1. Call `purr.set_time_travel(10.0)` once the first match runs, before you save. The setting survives the load, but the history starts again.
2. After the load, check that the tick is between `purr.travel().first` and `purr.travel().last`. Without recording, `last` can stay at zero while the match advances.
3. Call `purr.show_tick(2)`.
{% endtab %}
{% endtabs %}

## Load with other players connected

Loading on the host ends a direct connection. Test it in this order:

1. Load on the host, and check that the guest disconnects.
2. Open the restored match again.
3. Reconnect the guest.
4. Compare a saved field on both machines.

{% tabs %}
{% tab title="Unity" %}
In a standalone UDP test, call `Session.Open(port)` again on the host after loading. Once the host is open, call `Session.Connect("127.0.0.1", port)` on a guest on the same machine. See [Saving the match to disk](../simulated-code/saved-data.md#saving-the-match-to-disk).
{% endtab %}
{% endtabs %}

To [compare the whole world](two-machines.md) after a restore, pick a tick from the reopened host's history. Don't use the game clock, because it can start from a different number.

## Test that nobody gets a second character

A saved object keeps its owner's player number, even when that player isn't in the new session. The *owner* is the player whose input moves an object. If your join code always spawns something, a returning player can end up with two.

For example, two players have one boat each, and you save:

1. Load on the host, and check **before you open the match again**. Both boats and their owner numbers are there, but only the saving player is connected. The load sends no `PlayerLeft` for the absent guest, so the number of boats doesn't tell you who is connected.
2. A new guest joins, and can get the old player number 2. If every join spawns a boat, both machines now see three boats, with owners 1, 2 and 2.
3. If the guest gets a different number, the old boat stays until your game removes it or gives it to someone.

To avoid this for boats that anyone in the same slot may use, look for that slot's boat before you spawn one.

{% tabs %}
{% tab title="Godot C#" %}
This join handler on a dock does it. It counts the join even when the boat already exists. `Joined` counts joins, `Port` selects the starting row, and `BoatScene` is the dock's exported boat scene.

```csharp
[On<Events.PlayerJoined>]
void Join(Events.PlayerJoined e)
{
    var seat = Joined;
    Joined += 1;
    foreach (var existing in FindAll<Boat>())
    {
        if (existing.OwnerId == e.Player) return;
    }

    var boat = BoatScene.Instantiate<Boat>();
    boat.Position = new Vector3(seat * 3f, 0f, Port * 10f);
    boat.Seat = seat;
    boat.GiveOwnership(e.Player);
    AddSibling(boat);
}
```
{% endtab %}
{% endtabs %}

When player number 2 joins again, check on both machines that there are two boats, one per owner. Check that boat 2 kept its saved seat.

{% hint style="warning" %}
A reused player number doesn't prove it's the same person. For private characters or inventory, keep the match closed until you have removed guest control of the saved objects. Check a stable account ID before you give control back.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
## If you get an error

`CS0104` means your script imports both `System.IO` and `PurrNet.Cheetah`, and a name is in both. Write `System.IO.File`, `System.IO.Path` and `System.IO.Directory` in full. You can also alias each name, as in `using File = System.IO.File;`.
{% endtab %}
{% endtabs %}

## Next

* [Record, replay and go back in time](time-travel.md)
* [Save data on a player's device](../simulated-code/saved-data.md)
