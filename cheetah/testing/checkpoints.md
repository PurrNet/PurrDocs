---
description: Save the Cheetah match as a checkpoint and load it again in a test, and what changes for ticks, players and connections when you do.
---

# Saving and restoring the match

A checkpoint saves the host's world as bytes. Loading it starts a new session on this machine with that world, and
with the player who saved it. In a test, that lets you put the match into a known state, play on, and come back to
the same state again, or check that a save restores what it should.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: the plugin has no call to save the match as a checkpoint or load one. To go back to an
earlier state of a match on this machine, use time travel's **Continue From Here**
([Recording, replaying and going back in time](time-travel.md)).
{% endhint %}
{% endtab %}
{% endtabs %}

## Saving and loading

{% tabs %}
{% tab title="Unity" %}
```csharp
byte[] checkpoint = runner.SaveCheckpoint(out string said); // `said` is a status message even on success; check `checkpoint != null`
// ... advance the match and mutate state ...
bool restored = runner.LoadCheckpoint(checkpoint, out string loadSaid);
```

- `SaveCheckpoint(out string said)` returns a complete deterministic binary snapshot (a `byte[]`, non-null on success)
  and fills `said` with a status or error sentence.
- `LoadCheckpoint(bytes, out string said)` returns `true` when the match was restored.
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

In a GDScript test of a C# game, use `purr.save_checkpoint()` and `purr.load_checkpoint(bytes)` on the runner (see
[Pressing keys and reading the match](pressing-keys.md)).
{% endtab %}
{% tab title="Three.js" %}
```ts
const saved = sim.saveCheckpoint();          // null when it can't
// ... the match goes on ...
const restored = saved !== null && sim.loadCheckpoint(saved);
```
{% endtab %}
{% endtabs %}

After a code change, the loader matches fields by name. Check the return value before testing the restored world.

## Ticks start at zero

**Session ticks start at zero after a load.** The world keeps everything it saved, though: a timer stored in the world
keeps its saved value, even if the new session has only run for two ticks since loading.

{% tabs %}
{% tab title="Unity" %}
`LoadCheckpoint` clears the old Time Travel recording. Wait for the next frame before reading
`runner.status.verifiedTick`. The tick in the load message identifies the save in the previous session.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In a GDScript driver, `Match.tick` continues from the saved world. After loading a save from tick 17 and advancing two
ticks, `Match.tick` can read 19 while `purr.status.verified_tick` reads 2.

To inspect that tick, call `purr.set_time_travel(10.0)` once the original match is running, before you save. The
setting survives the load, but the history starts over. Check that the new window, from `purr.travel().first` through
`purr.travel().last`, includes 2 before calling `purr.show_tick(2)`. Without recording, `last` can stay at zero while
the match advances.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Reading the restored match

Loading rebuilds the scene. A successful call can still show the old frame. During the rebuild, the tick can read zero
and a search can return no simulated nodes.

Discard old node references. Wait with a deadline for the new node and a field you saved, then check that the restored
match advances. Reacquire the scene nodes before comparing their fields.
{% endtab %}
{% tab title="Three.js" %}
## Reading the restored match

After `loadCheckpoint`, read fields at the next `sim.frame()`. The entity list can be empty until then, so guard early
reads (`runners[0]?.x`) or wait for the entity again.
{% endtab %}
{% endtabs %}

## Checkpoints with other machines

For a direct connection, loading on the host ends the old connection. Test that the guest disconnects, open the
restored match again, then reconnect the guest. Compare a saved field on both machines after the guest joins.

{% tabs %}
{% tab title="Unity" %}
In a standalone UDP test, call `Session.Open(port)` again on the host after loading. Once the host is open, call
`Session.Connect("127.0.0.1", port)` on a guest running on the same machine. See
[Saving the match to disk](../simulated-code/saved-data.md#saving-the-match-to-disk).
{% endtab %}
{% endtabs %}

To compare the world on both machines after a restore, share a tick from the reopened host's history rather than a
game-clock reading, because the game clock can have a different origin. See
[Testing with two machines](two-machines.md).

### One boat per player number

Here's a case worth testing. Save with two players and one boat each. Load on the host and check **before reopening**.
Only the saving player is in the new session, but both boats and their owner numbers are still in the world. The load
sends no `PlayerLeft` for the absent guest, so counting boats can't tell you who is connected.

A new guest can get the old player number. If every join spawns a boat, both peers can now see three boats, with
owners 1, 2 and 2. For shared boats that anyone in the same slot may use, check for that slot's boat before spawning.
If the guest gets a different number, the old boat stays in the world until your game retires or reassigns it.

{% tabs %}
{% tab title="Godot C#" %}
In a dock's simulated join handler, count the join even when the boat already exists. Here `Joined` counts joins,
`Port` selects the starting row and `BoatScene` is the dock's exported boat scene.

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

When player number 2 joins again, check on both peers that there are two boats, one per owner, and that boat 2 kept its
saved seat.

{% hint style="warning" %}
A reused player number can't identify a returning person. For private characters or inventory, keep the match closed
until you have removed guest control of saved objects, and verify a stable account ID before granting control again.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
## Good to know

If your test or editor script imports both `System.IO` and `PurrNet.Cheetah`, spell out `System.IO.File`,
`System.IO.Path` and `System.IO.Directory` to avoid `CS0104`. You can also alias each name, as in
`using File = System.IO.File;`.
{% endtab %}
{% endtabs %}

## Next

- [Recording, replaying and going back in time](time-travel.md)
- [What this machine saved](../simulated-code/saved-data.md)
