---
description: Save the whole match to a file, and load it again from a Continue button.
---

# Save the match to continue later

For a **Continue** button, save a *checkpoint*. It holds the whole match: every simulated object and its fields. [Local fields](../saved-data.md) aren't in it.

Only the host can save, or a player on their own.

## Save and load

{% tabs %}
{% tab title="Unity" %}
```csharp
public class PauseMenu : MonoBehaviour
{
    static string File => Application.persistentDataPath + "/match.save";

    public void Save()
    {
        var match = PurrRunner.current.SaveCheckpoint(out string message);
        if (match != null) System.IO.File.WriteAllBytes(File, match);
        else Debug.LogError(message);
    }

    public void Continue()
    {
        if (!System.IO.File.Exists(File)) return;
        byte[] match = System.IO.File.ReadAllBytes(File);
        if (!PurrRunner.current.LoadCheckpoint(match, out string message))
            Debug.LogError(message);
    }
}
```

From a menu, wait until `PurrRunner.current` isn't null and its `running` is true. Then load once.
{% endtab %}

{% tab title="Godot" %}
{% code title="pause_menu.gd" %}
```gdscript
extends Control

const FILE := "user://match.save"


func _on_save_pressed() -> void:
	var saved: PackedByteArray = Purr.save_checkpoint()
	if saved.is_empty():
		return      # the Output panel says why
	FileAccess.open(FILE, FileAccess.WRITE).store_buffer(saved)


func _on_continue_pressed() -> void:
	if not FileAccess.file_exists(FILE):
		return
	Purr.load_checkpoint(FileAccess.get_file_as_bytes(FILE))
```
{% endcode %}

`load_checkpoint` returns `false` if it couldn't load, and the Output panel says why.
{% endtab %}

{% tab title="Godot C#" %}
```csharp
public partial class PauseMenu : Control
{
    const string File = "user://match.save";

    public void Save()
    {
        byte[] match = Session.SaveCheckpoint();
        if (match == null) return;      // the Output panel says why
        using var file = FileAccess.Open(File, FileAccess.ModeFlags.Write);
        file.StoreBuffer(match);
    }

    public void Continue()
    {
        if (!FileAccess.FileExists(File)) return;
        Session.LoadCheckpoint(FileAccess.GetFileAsBytes(File));
    }
}
```

`LoadCheckpoint` returns `false` if it couldn't load, and the Output panel says why.
{% endtab %}

{% tab title="Three.js" %}
A checkpoint is a `Uint8Array`. This keeps it in `localStorage`. `sim` is what `Simulation.load` gave you:

{% code title="pause-menu.ts" %}
```ts
import type { Simulation } from "@purrnet/cheetah";

export function save(sim: Simulation) {
    const match = sim.saveCheckpoint();
    if (match === null) return;     // the console says why
    localStorage.setItem("match", JSON.stringify([...match]));
}

export function continueMatch(sim: Simulation) {
    const saved = localStorage.getItem("match");
    if (saved !== null) sim.loadCheckpoint(new Uint8Array(JSON.parse(saved)));
}
```
{% endcode %}

`localStorage` holds about 5 MB. Use IndexedDB for a large match. `loadCheckpoint` returns `false` if it couldn't load, and the console says why.
{% endtab %}

{% tab title="Unreal" %}
{% code title="PauseMenu.cpp" %}
```cpp
UCLASS()
class UMatchSave : public USaveGame
{
	GENERATED_BODY()
public:
	UPROPERTY() TArray<uint8> Match;
};

// Match is GetGameInstance()->GetSubsystem<UPurrMatch>()
void UPauseMenu::Save()
{
	UMatchSave* File = NewObject<UMatchSave>();
	FString Message;
	if (Match->SaveCheckpoint(File->Match, Message))
	{
		UGameplayStatics::SaveGameToSlot(File, TEXT("Continue"), 0);
	}
	else
	{
		Line->SetText(FText::FromString(Message));
	}
}

void UPauseMenu::Continue()
{
	const UMatchSave* File = Cast<UMatchSave>(
		UGameplayStatics::LoadGameFromSlot(TEXT("Continue"), 0));
	FString Message;
	if (File && !Match->LoadCheckpoint(File->Match, Message))
	{
		Line->SetText(FText::FromString(Message));
	}
}
```
{% endcode %}

In a Blueprint, use **Save Checkpoint** and **Load Checkpoint** of Purr Match.

`Message` also says which fields a code change dropped, when the load worked.

From a menu, open the level first, and load once `Match->IsRunning()` is true. If the saved match is in another level, that level opens by itself.
{% endtab %}
{% endtabs %}

Loading starts a new match from the saved one, and replaces the match you're in. A game that was started to join another machine can't load one.

## After you load

{% tabs %}
{% tab title="Unity" %}
* **The objects take a few frames to appear.** You can still see the old ones, then an empty scene, then the restored ones. Wait until you see the state you expect before you send a command, or it can miss its object.
* **Ticks count from zero again.** `runner.status.verifiedTick` counts from the load.
{% endtab %}

{% tab title="Godot / Godot C#" %}
* **The nodes may be new ones.** Drop the references you kept, wait until the match shows, and find each node again by an ID you gave it. Reconnect the signals you connected from code.
* **Keep the menu outside the match.** A plain UI node survives the load.
{% endtab %}

{% tab title="Three.js" %}
* **Read fields after the next `sim.frame()`.** Until then the list of objects can be empty.
{% endtab %}

{% tab title="Unreal" %}
* **The Actors take a few frames to appear.** Wait until you see the state you expect before you send a command, or it can miss its Actor.
{% endtab %}
{% endtabs %}

## Load with other players

Saving doesn't disturb the others. Loading ends the match for them, so they have to join again:

{% tabs %}
{% tab title="Unity" %}
1. On the host, load the checkpoint. If you opened the match from code, call `Session.Open(port)` again, and wait until `runner.status.open` isn't zero.
2. On each guest, call `Session.Connect(address, port)` again.

A guest's `Session.Disconnected` can say `ServerLeft` with an empty message, which doesn't tell them that you loaded a save. Offer them a button to rejoin.
{% endtab %}

{% tab title="Godot / Godot C# / Three.js / Unreal" %}
1. On the host, load the checkpoint, and open the room again.
2. The others join it with its new code.
{% endtab %}
{% endtabs %}

The saved match still has the other players' objects, and no "player left" event arrives for them. When a player joins, the match sees them as [someone who came back](../events/built-in-events.md#players-who-come-back).

**Only the player who saved is known to be the same person.** The others get their numbers in the order they join, so a friend may come back as somebody else, with what that player had. If that matters, [store what a person owns by their account](../../multiplayer/who-may-join/details.md#when-a-player-number-is-reused).

## Good to know

* **A save survives a code change.** Fields are matched by name, and some may start again with their first value.
* **Keep the last save until the new one is written.** Before you release an update, load an old save in the build you'll ship.

## Next

* [Built-in events](../events/built-in-events.md): when players join, leave and come back.
* [Save and restore in a test](../../testing/checkpoints.md): start each test from the same moment.
