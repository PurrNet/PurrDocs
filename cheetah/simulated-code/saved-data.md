---
description: Save a best score or a setting on one player's device, and save the match itself to continue it later.
---

# Save data on a player's device

Some values belong to one player's device: a best score, a volume setting, the last name they typed. Keep such a value in a *local* field, one that exists only on this machine. Save it to disk as you usually do in your engine.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
To save the match itself, for a **Continue** button, see the end of this page.
{% endtab %}
{% endtabs %}

## Save a best score

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The score is part of the match, the same on every machine. The best score is local. This script loads the best score when the object appears, and saves it whenever the score beats it:
{% endtab %}

{% tab title="Unreal" %}
A local field is a member with no `UPROPERTY`, such as `int32 HitsSeen = 0;` in the Arena sample's hero. Save it with Unreal's own save game or a config file, in local code (code that runs only on this machine).
{% endtab %}
{% endtabs %}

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

{% tabs %}
{% tab title="Unity" %}
What's new here:

- `[Local]` makes a field local.
- `OnEnable` and `Update` with no mark are plain C#. They run on each machine, so they can use `PlayerPrefs`.
- `OnEnable` runs when Unity shows the object. That includes a machine that joins the match later, so every player sees their own best score.
{% endtab %}

{% tab title="Godot" %}
What's new here:

- A name that starts with `_` makes a field local.
- `_process`, and the part of `_ready` after the `Simulated.*` lines, run on each machine. They can read and write a `ConfigFile` in `user://`.
{% endtab %}

{% tab title="Godot C#" %}
What's new here:

- `[Local]` makes a field local.
- `_Ready` and `_Process` with no mark are plain C#. They run on each machine, so they can use a `ConfigFile` in `user://`.
{% endtab %}

{% tab title="Three.js" %}
What's new here:

- `@local` makes a field local.
- A `@view` method runs on each player's page, so it can use `localStorage`.
{% endtab %}
{% endtabs %}

## Where you can use a local field

{% tabs %}
{% tab title="Unity / Godot C#" %}
Local code reads the match's values (the score) and writes local fields. The match's own methods (`[Simulate]`, `[On<T>]`, `[Command]`) can't read or write a local field. Each machine has a different value, so each would decide differently.
{% endtab %}

{% tab title="Godot" %}
Local code reads the match's values (the score) and writes local fields. Simulated code (code that is part of the match) can't read or write a local field. Each machine has a different value, so each would decide differently.
{% endtab %}

{% tab title="Three.js" %}
Local code reads the match's values (the score) and writes local fields. Simulated code (code that is part of the match) can't read or write a local field. Each page has a different value, so each would decide differently.
{% endtab %}

{% tab title="Unreal" %}
Local code reads the match's `UPROPERTY` fields and writes the members without one. The match's own methods (`SIMULATE`, `ON`, `COMMAND`) can't read or write a member without `UPROPERTY`. Each machine has a different value, so each would decide differently.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Local code is:

- A method with no mark, such as `OnEnable` or `Update`.
- A method marked `[On<T>, Local]`. Use it to compare when the match sends an event:

  ```csharp
  [On<GameOver>, Local]
  void OnGameOver(GameOver e)                         // the match sends `new GameOver { score = Score }`
  {
      if (e.score > highScore) { highScore = e.score; PlayerPrefs.SetInt("HighScore", highScore); }
  }
  ```

- A `View(...)` lambda. In a simulated method, use it for a line that only sets local fields: `View(() => shown = Score);`. It runs on each machine once the tick has run there.

A line that only shows, such as `scoreText.text = "Best: " + highScore;`, may also read the field.
{% endtab %}

{% tab title="Godot" %}
Local code is:

- `_process`.
- The part of `_ready` after the `Simulated.*` lines.
- A function connected with `Simulated.local`. Use it to compare when the match sends an event.

A line that only shows, such as a "Best:" label, may also read the field.
{% endtab %}

{% tab title="Godot C#" %}
Local code is:

- `_Ready` and `_Process` with no mark.
- A method marked `[On<T>, Local]`. Use it to compare when the match sends an event.
- A `View(...)` lambda. In a simulated method, use it for a line that only sets local fields: `View(() => shown = Score);`. It runs on each machine once the tick has run there.

A line that only shows, such as a "Best:" label, may also read the field.
{% endtab %}

{% tab title="Three.js" %}
Local code is:

- A `@view` method.
- An `@on(T) @local` method. Use it to compare when the match sends an event.

A line that only shows, such as a "Best:" label, may also read the field.
{% endtab %}

{% tab title="Unreal" %}
Local code is:

- `Tick` and `BeginPlay`.
- A `VIEW_CALL()` method that simulated code calls. Use it for a line that only shows. There is no `View(...)` lambda in C++.
- A method marked `ON(Event, Local) UFUNCTION()`. Use it when the match sends an event. The Arena sample's hero counts the hits it has seen:

  ```cpp
  ON(Damaged, Local) UFUNCTION() void ShowHit(const FDamaged& D);

  void AHero::ShowHit(const FDamaged& D)
  {
  	Flash = 0.25f;
  	HitsSeen++;
  }
  ```
{% endtab %}
{% endtabs %}

See [Showing the match on screen](views.md).

## Use a saved value in the match

Sometimes a saved choice changes the game, so every machine needs it. Send it as a [command](commands.md) from local code. The server takes it into the match, and every machine has it from then on.

{% tabs %}
{% tab title="Unity" %}
## Saving the match to disk

To let players continue a match later, save a *checkpoint*. It holds the server's world, the tick and the saving machine's player. Local fields and preferences are not in it.

Only the host can save. In a match you play alone, that's you. Use plain Unity code with a reference to `PurrNet.Cheetah.Runtime` and a running `PurrNet.Cheetah.Unity.PurrRunner`:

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

To load on the next launch:

1. Wait for `runner.running`, which says the game is loaded.
2. Load once from the menu. Loading starts a match from the checkpoint.

If this machine is already in a match of its own, the loaded one replaces it and clears its time travel history.

- Keep the file on the machine that will resume play.
- A launch set up to join another machine can't load a checkpoint.
- Always check the return value, even when the status message has text.
- The tick in the load message tells you when you saved. The new session counts from zero. If you save at tick 85 with three rescues left, the restored world starts with three rescues left. `runner.status.verifiedTick` counts ticks since loading.

### Wait for the restored scene

`LoadCheckpoint` can succeed before Unity shows the restored objects. You may still see the old objects, then an empty scene, then the restored objects with the same instance IDs.

Wait for the restored state before you send a command to a restored object. A command sent as soon as `LoadCheckpoint` returns can miss it.

In a test, change something visible after saving, and check for that change before loading:

1. Save with the gate closed.
2. Open the gate, and wait until it looks open.
3. Load.
4. Look the gate up again each frame until it exists and reads closed. Give the wait a deadline.

Don't check only that a gate exists: that can pass on the old scene.

### Load when other players are connected

Saving lets the other players keep playing. Loading ends the old session, so they have to join again:

1. On the host, load the checkpoint. If you opened the match from code, call `Session.Open(port)` again after it succeeds. Wait until `runner.status.open` is nonzero.
2. On each guest, call `Session.Connect(address, port)` again. The host sends the restored world.
3. Check ownership after they join. The checkpoint restores only the saving player's slot.

A guest can get the same `PlayerID` again by join order. To give a returning player their saved character, use a stable account ID.

**Offer guests a way to rejoin.** With a standalone direct connection and host migration off, a guest can receive `Session.Disconnected` with `ServerLeft` and an empty message. That alone can't tell them whether the host loaded a checkpoint.

**The save includes the guests' objects.** A rescuer who follows a route can keep moving after the load, even with no guest connected. The new session may not send `PlayerLeft` for players of the old one. If an order needs a connected player, pause or cancel it in your game logic.

### Load after an update

- Saving and loading both need a build with the game's data layout.
- After a code change, fields are matched by name, and some may reset.
- Keep a backup before you overwrite a save.
- Try a fresh launch with the player build you plan to ship.
{% endtab %}

{% tab title="Godot / Godot C#" %}
## Save the match

A [checkpoint](../testing/checkpoints.md) saves the match and restores it. Loading one can replace the nodes that show the match. After a successful load:

1. Drop the node references you kept.
2. Wait until the runner has shown the restored world.
3. Look up each node again by a stable game ID.
4. Reconnect any signals you connected by hand.

For example, an undo button can keep a gear's grid cell, and find the gear at that cell after the load. Keep the button on a plain UI node that survives the load.

- The scene root itself can be a `SimulatedIdentity` or `SimulatedIdentity2D`. A plain parent is optional.
- You can load more than once. Each load restores the saved hierarchy, including nested children spawned before the save.
{% endtab %}

{% tab title="Unreal" %}
## Saving the match to disk

To let players continue a match later, save a *checkpoint*. It holds the match's world, its tick and the player who saved it. Local fields are not in it.

`SaveCheckpoint` gives it as bytes. Put them in a `USaveGame`:

{% code title="PauseMenu.cpp" %}
```cpp
UCLASS()
class UMatchSave : public USaveGame { GENERATED_BODY() public: UPROPERTY() TArray<uint8> Match; };

// In a widget. Match is GetGameInstance()->GetSubsystem<UPurrMatch>()
void UPauseMenu::Save()
{
	UMatchSave* File = NewObject<UMatchSave>();
	FString Message;
	if (Match->SaveCheckpoint(File->Match, Message)) UGameplayStatics::SaveGameToSlot(File, TEXT("Continue"), 0);
	else Line->SetText(FText::FromString(Message));             // why it can't be
}

void UPauseMenu::Continue()
{
	const UMatchSave* File = Cast<UMatchSave>(UGameplayStatics::LoadGameFromSlot(TEXT("Continue"), 0));
	FString Message;
	if (File && !Match->LoadCheckpoint(File->Match, Message)) Line->SetText(FText::FromString(Message));
}
```
{% endcode %}

In a Blueprint, use **Save Checkpoint** and **Load Checkpoint** of Purr Match.

- **From a menu**, open the level first, and load once `Match->IsRunning()`. If the saved match is in another level, that level opens by itself.
- **Only the machine that runs the match's server can save it.** The others play on.
- **Loading ends the match for the others.** Open the room again, and they join it with its new code.
- **A few frames pass** until the Actors show what was loaded. Wait for the state you expect before you send a command.
- **After a code change**, fields are matched by name, and some may start again. `Message` says what was dropped. Keep the last save until a new one is written.
- **A player number can go to somebody else.** Only the player who saved is known to be the same person. See [Test that nobody gets a second character](../testing/checkpoints.md#test-that-nobody-gets-a-second-character).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## If you get an error

Using a local field in a simulated method gives an error at that line, such as `if (Score > highScore)` in a `[Simulate]` method. Move the line to local code, as above.

Setting a field from `PlayerPrefs` in simulated code gives an error too. The message names the lines to write: `[Local] int highScore;` and `void OnEnable() { highScore = PlayerPrefs.GetInt("HighScore", 0); }`.
{% endtab %}

{% tab title="Godot" %}
## If you get an error

Simulated code that names a `_` field gives an error (`PGD0074`). Move the line to `_process`, or drop the `_` if the field should be part of the match.
{% endtab %}

{% tab title="Godot C#" %}
## If you get an error

Using a `[Local]` field in a simulated method gives an error at that line. The message says where to write it instead.
{% endtab %}

{% tab title="Three.js" %}
## If you get an error

Simulated code that uses a `@local` field gives an error (`PTS0002`). Use the field in a `@view` method.
{% endtab %}

{% tab title="Unreal" %}
## If you get an error

A `SIMULATE`, `ON` or `COMMAND` method that uses a member without `UPROPERTY` gives an error (`PUE0006`). If the member should be part of the match, put `UPROPERTY()` before it. Otherwise move the line to local code.
{% endtab %}
{% endtabs %}

## Next

- [Showing the match on screen](views.md): views and local fields.
- [Commands: changing the match from UI](commands.md): send a saved choice into the match.
- [Save and restore the match](../testing/checkpoints.md): checkpoints in tests.
