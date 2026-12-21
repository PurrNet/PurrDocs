---
description: Keep what this machine saved, such as a best score or a volume, in local fields the match never reads, and save the match itself to disk.
---

# What this machine saved

Some values belong to one machine only: a best score, a volume setting, the last name the player typed. Each player's machine has its own copy, saved on its own disk. The match, on the other hand, has to be the same on every machine, so it can't read a value that differs from one machine to the next.

Keep such a value in a local field. A local field belongs to this machine: the match doesn't keep it, send it or check it. You read and write it in this machine's code, which can read the match's values too.

{% tabs %}
{% tab title="Unity" %}
A local field is a field marked `[Local]`. `PlayerPrefs` holds what this machine saved.
{% endtab %}

{% tab title="Godot" %}
A local field is a field whose name starts with `_`. A `ConfigFile` in `user://` holds what this machine saved.
{% endtab %}

{% tab title="Godot C#" %}
A local field is a field marked `[Local]`. A `ConfigFile` in `user://` holds what this machine saved.
{% endtab %}

{% tab title="Three.js" %}
A local field is a field marked `@local`. `localStorage` holds what this page saved.
{% endtab %}

{% tab title="Unreal" %}
A local field is a member with no `UPROPERTY`, such as the Arena sample hero's `int32 HitsSeen = 0;`. What this machine saved is Unreal's own: a save game or a config file, read and written in this machine's code.

{% hint style="info" %}
Not available in Unreal yet: saving the match itself to disk and loading it back, which the other engines have at the end of this page.
{% endhint %}
{% endtab %}
{% endtabs %}

## Keeping a best score

This game manager keeps the match's score, and a best score that is this machine's own. It loads the best score when the object appears, and saves it whenever the score beats it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class GameManager : SimulatedIdentity
{
    public int Score { get; private set; }
    [Local] int highScore;

    void OnEnable()                                     // no mark: plain C#, on each machine that shows the object
    {
        highScore = PlayerPrefs.GetInt("HighScore", 0);
    }

    void Update()                                       // no mark: plain C#
    {
        if (Score > highScore)
        {
            highScore = Score;
            PlayerPrefs.SetInt("HighScore", highScore);
        }
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="game_manager.gd" %}
```gdscript
class_name GameManager
extends SimulatedIdentity

const SAVED := "user://saved.cfg"

var score := 0
var _high_score := 0                                    # starts with _: this machine's


func _ready() -> void:
	Simulated.on(tick, _play)
	var saved := ConfigFile.new()                       # after the bindings: this machine's code
	if saved.load(SAVED) == OK:
		_high_score = saved.get_value("best", "high_score", 0)


func _play(_delta: float) -> void:
	score += 1


func _process(_delta: float) -> void:                   # this machine's, every frame
	if score > _high_score:
		_high_score = score
		var saved := ConfigFile.new()
		saved.set_value("best", "high_score", _high_score)
		saved.save(SAVED)
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
public partial class GameManager : SimulatedIdentity
{
    const string Saved = "user://saved.cfg";

    public int Score;
    [Local] int highScore;

    public override void _Ready()                       // no mark: plain C#, on each machine
    {
        var saved = new ConfigFile();
        if (saved.Load(Saved) == Error.Ok) highScore = (int)saved.GetValue("best", "high_score", 0);
    }

    public override void _Process(double delta)         // no mark: plain C#, every frame
    {
        if (Score > highScore)
        {
            highScore = Score;
            var saved = new ConfigFile();
            saved.SetValue("best", "high_score", highScore);
            saved.Save(Saved);
        }
    }
}
```
{% endtab %}

{% tab title="Three.js" %}
```ts
import { local, Simulated, view, type i32 } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class GameManager extends Simulated {
    score: i32 = 0;
    @local highScore = -1;                              // this machine's; -1 until read

    @view keepBest(model: Object3D) {                   // the page's, every frame
        if (this.highScore < 0) this.highScore = Number(localStorage.getItem("highScore") ?? 0);
        if (this.score > this.highScore) {
            this.highScore = this.score;
            localStorage.setItem("highScore", String(this.highScore));
        }
    }
}
```
{% endtab %}
{% endtabs %}

## Who may read a local field

- **This machine's code** reads the match's values (the score) and writes this machine's fields. A line that only shows, such as a label reading "Best: " and the best score, may read the field too.
- **The match's own code never reads or writes it.** Comparing the score with the best score in simulated code would make each machine decide differently, so it's refused at that line, and the message says where to write it instead. Put the test in this machine's code, as above. Or, to compare at the moment the match sends an event, use a local event handler: it hears the event on this machine, and the event carries what it needs.
- **When every machine needs the value**, such as a choice the player saved that changes the game, send it as a [command](commands.md) from this machine's code. The server takes it into the match, and every machine has it from then on.

{% tabs %}
{% tab title="Unity" %}
In Unity:

- `OnEnable` with no mark runs on each machine as Unity shows the object, including on a machine that joins the match later, so every player's screen has its own best score. `Update` with no mark is plain C# too.
- A line that only shows, such as `scoreText.text = "Best: " + highScore;`, may read the field.
- The simulation's own methods (`[Simulate]`, `[On<T>]`, `[Command]`) never read or write it: `if (Score > highScore)` in one of them is refused at that line. To compare as the match sends an event, use a method marked `[On<T>, Local]`:

  ```csharp
  [On<GameOver>, Local]
  void OnGameOver(GameOver e)                         // the match sends `new GameOver { score = Score }`
  {
      if (e.score > highScore) { highScore = e.score; PlayerPrefs.SetInt("HighScore", highScore); }
  }
  ```

- A line of a simulated method that only sets this machine's fields can be wrapped where it stands: `View(() => shown = Score);` runs on each machine once the tick has run there.
- Setting a field from `PlayerPrefs` on a line the simulation runs is refused, and the message names the lines to write: `[Local] int highScore;` and `void OnEnable() { highScore = PlayerPrefs.GetInt("HighScore", 0); }`.
{% endtab %}

{% tab title="Godot" %}
In GDScript, the body of `_ready` after the `Simulated.*` bindings, `_process`, and a function connected with `Simulated.local` all run on this machine, and the match never reads them. Simulated code that names a `_` field is refused (`PGD0074`): move the line to `_process`, or drop the `_`.
{% endtab %}

{% tab title="Godot C#" %}
In Godot C#, `_Ready` and `_Process` with no mark are plain C#, run on each machine. The simulation's own methods (`[Simulate]`, `[On<T>]`, `[Command]`) never read or write a `[Local]` field: such a line is refused, and the message says where to write it. To compare as the match sends an event, use a method marked `[On<T>, Local]`.

A line of a simulated method that only sets this machine's fields can be wrapped where it stands: `View(() => shown = Score);` runs on each machine once the tick has run there.
{% endtab %}

{% tab title="Three.js" %}
A `@view` method and an `@on(T) @local` method are the page's. Simulated code that reads or writes a `@local` field is refused (`PTS0002`): use it in a `@view` method.
{% endtab %}

{% tab title="Unreal" %}
In Unreal:

- `Tick`, `BeginPlay` and a method marked `ON(Event, Local) UFUNCTION()` are this machine's. They read the match's `UPROPERTY` fields and write the members without one.
- The match's own methods (`SIMULATE`, `ON`, `COMMAND`) never read or write a member without `UPROPERTY`: such a line is refused (`PUE0006`), and the message says to put `UPROPERTY()` before it if it should be the match's. To compare as the match sends an event, use a local handler, as the Arena sample's hero counts the hits it has seen:

  ```cpp
  ON(Damaged, Local) UFUNCTION() void ShowHit(const FDamaged& D);

  void AHero::ShowHit(const FDamaged& D)
  {
  	Flash = 0.25f;
  	HitsSeen++;
  }
  ```

- There is no `View(...)` lambda in C++. A line that only shows goes in a local handler, or in a `VIEW_CALL()` method that simulated code calls.
{% endtab %}
{% endtabs %}

See [What only this machine shows](views.md) for more about this machine's code.

{% tabs %}
{% tab title="Unity" %}
## Saving the match to disk

Local fields are for this machine's own values. To save the match itself, for a **Continue** button for example, save a checkpoint on the host (in solo play too). A checkpoint contains the server's world, the tick, and the saving machine's player. Local fields and preferences stay on each machine.

Use plain Unity code with a reference to `PurrNet.Cheetah.Runtime` and a running `PurrNet.Cheetah.Unity.PurrRunner`:

```csharp
// In a menu method taking a PurrRunner runner and a bool load.
var path = System.IO.Path.Combine(Application.persistentDataPath, "islands.checkpoint");
try
{
    if (load)
    {
        if (!System.IO.File.Exists(path)) return;
        var bytes = System.IO.File.ReadAllBytes(path);
        if (!runner.LoadCheckpoint(bytes, out var reason)) Debug.LogError(reason);
    }
    else
    {
        var bytes = runner.SaveCheckpoint(out var reason);
        if (bytes == null) { Debug.LogError(reason); return; }
        System.IO.File.WriteAllBytes(path, bytes);
    }
}
catch (System.IO.IOException error) { Debug.LogError(error.Message); }
catch (System.UnauthorizedAccessException error) { Debug.LogError(error.Message); }
```

On the next launch, start locally, wait for `runner.running`, then load once from the menu. Loading replaces the local match and clears its time travel history.

- Only the host can save, so keep the file on the machine that will resume play.
- A launch set up to join another machine can't load a checkpoint.
- The tick in the load message tells you when you saved. The new session counts from zero: if you save at tick 85 with three rescues left, the restored world starts with three rescues left, and `runner.status.verifiedTick` counts ticks since loading.

### Waiting for the restored scene

A successful `LoadCheckpoint` doesn't mean Unity has displayed the restored objects yet. You may still see the old objects, then an empty scene, then the restored objects with the same instance IDs. Wait for the restored state before you send a command to a restored object: a command sent as soon as `LoadCheckpoint` returns can miss it.

In a test, change a visible value after saving and check for that change before loading. For example, save with the gate closed, open it, and wait until it looks open. After loading, look the gate up again each frame until it exists and reads closed, and give the wait a deadline. Checking only that a gate exists can pass on the old scene.

### When other players are connected

Saving lets other players keep playing. Loading ends the old session. For a standalone direct connection with host migration off, guests can receive `Session.Disconnected` with `ServerLeft` and an empty message, and that reason alone can't tell them whether the host loaded a checkpoint. Offer a way to rejoin.

The save includes the guests' simulated objects. A rescuer following a route can keep moving after the load, even with no guest connected. The restored world starts a new session, so don't depend on a `PlayerLeft` event from the previous session to clear those orders. Pause or cancel outstanding orders in your game logic if they need a connected player.

To bring everyone back:

1. On the host, after `LoadCheckpoint` succeeds, call `Session.Open(port)` again if you opened the match from code. Wait until `runner.status.open` is nonzero.
2. On each guest, call `Session.Connect(address, port)` again. The host sends the restored world.
3. Check ownership after joining. The checkpoint only restores the saving player's slot. A guest can get the same `PlayerID` again by join order, so use a stable account ID if you need to give a returning player their saved character.

### Good to know

- Both saving and loading need a build with the game's data layout.
- Check the return value, even when the status message has text.
- After a code change, fields are matched by name, and some may reset. Keep a backup before you overwrite a save, and try a fresh launch with the player build you plan to ship.
{% endtab %}

{% tab title="Godot / Godot C#" %}
## Saving the match

A [checkpoint](../testing/checkpoints.md) restores the match, and Godot can replace the nodes that display it.

- The scene root itself can be a `SimulatedIdentity` or `SimulatedIdentity2D`. A plain parent is optional.
- Repeated loads restore the saved hierarchy, including nested children spawned before the save.
- After a successful load, discard cached node references, wait until the runner has shown the restored world, then look up each node again by a stable game ID. Reconnect any signals you wired by hand.

For example, an undo button can keep a gear's grid cell, and find the gear at that cell after the restore. Keep the button on a plain UI node that survives the load.
{% endtab %}
{% endtabs %}

## Next

- [What only this machine shows](views.md): views and local fields.
- [Commands and ownership](commands.md): sending a saved choice into the match.
- [Saving and restoring the match](../testing/checkpoints.md): checkpoints in tests.
