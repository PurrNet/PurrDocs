---
description: Wait for a level to load, check which level is loaded, and see what simulated code can't do with scenes.
---

# More about loading levels

Start with [Load, restart and change levels](../scene-loads.md). This page is for looking things up.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. A Three.js game has no scenes made in an editor.
{% endhint %}
{% endtab %}
{% tab title="Unity" %}
## Wait for a load

Use `LoadSceneAsync` in a coroutine and `yield return` it:

```csharp
using System.Collections;
using UnityEngine.SceneManagement;

public class Door : SimulatedIdentity
{
    [Command]
    public void Enter([Sender] PlayerID sender = default) =>
        StartCoroutine(Travel());

    IEnumerator Travel()
    {
        yield return SceneManager.LoadSceneAsync(
            "Cellar", LoadSceneMode.Additive);
        // The cellar's objects are here now
    }
}
```

The coroutine continues in the next tick. If you replace the level instead, the old level's coroutines end.

## Check which scene is loaded

`SceneManager` works as in Unity. In simulated code, it reads the match's scenes, which are the same for everyone:

```csharp
using UnityEngine.SceneManagement;

public class Waves : SimulatedIdentity
{
    public int wave;

    [Simulate]
    void Count()
    {
        if (SceneManager.GetActiveScene().name != "Arena") return;
        if (SceneManager.GetSceneByName("ShopFloor").isLoaded) return;
        wave = 1 + (int)(Match.timeSinceLevelLoad / 30);
    }
}
```

| Write | What it is |
|---|---|
| `SceneManager.GetActiveScene()` | The level the match last loaded. At first, the scene it started in |
| `Match.timeSinceLevelLoad` | The match's time since that load. Use it instead of `Time.timeSinceLevelLoad` |
| `GetSceneByName`, `GetSceneByPath`, `GetSceneByBuildIndex`, `GetSceneAt` | A scene to read or keep in a field |
| `sceneCount`, `loadedSceneCount`, `sceneCountInBuildSettings` | How many scenes there are |
| `name`, `path`, `buildIndex`, `isLoaded`, `IsValid()` | What you can read from a `Scene` |

To find the objects of a scene, use `FindAll<T>()`.

## Move an object to another scene

An object that you move to another scene stays when its old scene is unloaded:

```csharp
using UnityEngine.SceneManagement;

public class Crate : SimulatedIdentity
{
    [Command]
    public void Deliver([Sender] PlayerID sender = default)
    {
        var shop = SceneManager.GetSceneByName("ShopFloor");
        if (shop.isLoaded)
            SceneManager.MoveGameObjectToScene(gameObject, shop);
    }
}
```

It must be a root object, as in Unity. A scene you load in this tick can be moved to from the next one.

## What you can't use in simulated code

| Instead of | Do this |
|---|---|
| `sceneLoaded`, `sceneUnloaded` or `activeSceneChanged` | Use `[On<Events.Spawned>]` and `[On<Events.Destroyed>]` on the scene's objects |
| `completed`, `isDone`, `progress` or `allowSceneActivation` | Write what follows after the `yield return` |
| `SetActiveScene`, `CreateScene`, `MergeScenes`, `GetRootGameObjects()` or `rootCount` | Find a scene's objects with `FindAll<T>()` |
| A load in a view or a local handler | Load in simulated code, or call a `[Command]` that does |

## Good to know

* **A scene name that isn't in the Scene List stops the build.** If you put the name together while the game runs, a wrong one logs an error and loads nothing.
* **A menu that you loaded additively stays open** when the match changes levels.
* **On screen, the new level can show a moment later.** For a short time, the old and the new camera can both exist. In a test, wait until the old camera is `null` before you use the new one.
{% endtab %}
{% tab title="Godot" %}
## Do something after a load

The scene changes at the end of the tick. The new scene's nodes get `spawned` then, and `player_joined` for each player at the start of the next tick. Put what follows a load in those functions.

## Check which scene is loaded

{% code title="waves.gd" %}
```gdscript
class_name Waves
extends SimulatedIdentity

var wave := 0


#@simulate
func _count(_delta: float) -> void:
	var level := get_tree().current_scene.scene_file_path
	if level != "res://arena.tscn":
		return
	wave = 1 + int(Match.time_since_level_load / 30.0)
```
{% endcode %}

| Write | What it is |
|---|---|
| `get_tree().current_scene.scene_file_path` | The scene the match last changed to. At first, the main scene |
| `get_tree().current_scene.name` | The name of its root node |
| `Match.time_since_level_load` | The match's time since that change |

Nothing else of `current_scene` works in simulated code. To find a scene's nodes, use `Simulated.find_all(Type)`.

## Name the scene to load

* **A path:** `change_scene_to_file("res://level_2.tscn")`. A wrong path stops the build. If you put the path together while the game runs, a wrong one prints an error and changes nothing.
* **A `PackedScene`:** `change_scene_to_packed(level)`, with an `@export var` from the Inspector or a `preload`.

The scene needs a simulated node in it. Its root can't be one, because such a scene is for code to instantiate.

## Good to know

* **You can't change the scene in `_ready`, `_process` or a `@local` function.** It would change for one player only, so it gives an error. Change it in a simulated function, or send a command.
* **In a test, compare `get_instance_id()`** of the current scene to see that a reload is done. The new root can have a generated name, such as `@Node2D@2`.
{% endtab %}
{% tab title="Godot C#" %}
## Do something after a load

The scene changes at the end of the tick. The new scene's nodes get `Spawned` then, and `PlayerJoined` for each player at the start of the next tick. Put what follows a load in those methods.

## Check which scene is loaded

{% code title="Waves.cs" %}
```csharp
public partial class Waves : SimulatedIdentity
{
    public int Wave;

    [Simulate]
    void Count()
    {
        var level = GetTree().CurrentScene.SceneFilePath;
        if (level != "res://arena.tscn") return;
        Wave = 1 + (int)(Match.TimeSinceLevelLoad / 30);
    }
}
```
{% endcode %}

| Write | What it is |
|---|---|
| `GetTree().CurrentScene.SceneFilePath` | The scene the match last changed to. At first, the main scene |
| `GetTree().CurrentScene.Name` | The name of its root node |
| `Match.TimeSinceLevelLoad` | The match's time since that change |

Nothing else of `CurrentScene` works in simulated code. To find a scene's nodes, use `FindAll<T>()`.

## Name the scene to load

* **A path:** `ChangeSceneToFile("res://level_2.tscn")`. A wrong path stops the build. If you put the path together while the game runs, a wrong one prints an error and changes nothing.
* **A `PackedScene`:** `ChangeSceneToPacked(level)`, with an `[Export]` field from the Inspector or `GD.Load<PackedScene>("res://level_2.tscn")`.

The scene needs a simulated node in it. Its root can't be one, because such a scene is for code to instantiate.

## Good to know

* **You can't change the scene in a view or a local handler.** It would change for one player only, so it gives an error. Change it in simulated code, or call a `[Command]`.
* **In a test, compare `GetInstanceId()`** of the current scene to see that a reload is done. The new root can have a generated name, such as `@Node2D@2`.
{% endtab %}
{% tab title="Unreal" %}
## Wait for a load

Wait one tick, and the new level's Actors are there:

{% code title="Door.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Door.generated.h"

UCLASS()
class ADoor : public ASimulatedActor
{
	GENERATED_BODY()

public:
	COMMAND(WithSender) void Enter(FPlayerID Sender) { Travel(); }

	FMatchTask Travel()
	{
		UGameplayStatics::LoadStreamLevel(this, TEXT("Cellar"),
			true, false, FLatentActionInfo());
		co_await Match::NextTick();
		// The cellar's Actors are here now
	}
};
```
{% endcode %}

In a simulated graph, what you wire after **Load Stream Level** or **Unload Stream Level** runs once it's done.

## Check which level is loaded

{% code title="Waves.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/LevelStreaming.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Waves.generated.h"

UCLASS()
class AWaves : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Wave = 0;

	SIMULATE() void Count()
	{
		if (UGameplayStatics::GetCurrentLevelName(this) != TEXT("Arena"))
			return;
		Wave = 1 + int32(Match::TimeSinceLevelLoad() / 30);
	}
};
```
{% endcode %}

| Write | What it is |
|---|---|
| `UGameplayStatics::GetCurrentLevelName(this)` | The level the match last opened |
| `Match::TimeSinceLevelLoad()` | The match's time since then |
| `UGameplayStatics::GetStreamingLevel(this, TEXT("ShopFloor"))->IsLevelLoaded()` | True if that level is loaded beside it |

To find the Actors of a level, use `Match::FindAll<T>()`.

## Name the level to open

Use its name in the Content Browser, `TEXT("Level2")`, or its path, `TEXT("/Game/Maps/Level2")`. Write the name in the call itself, because the build needs to know every level. To choose between levels, write one call for each.

## Good to know

* **Unreal shows a streamed level a moment later.** It loads in the background, and the match doesn't wait for it.
* **You can't open a level in `Tick`, `BeginPlay` or a local method** of a simulated class. It would leave the match on one machine, so it gives an error (PUE0006). Open it in a `SIMULATE` or `ON` method, or send a command.
* **Opening another level unloads every level you loaded beside the old one.**
{% endtab %}
{% endtabs %}

## Next

* [Keep an object across loads](keep-an-object.md): keep the score or a timer.
* [Timers and waiting](../../simulated-code/waiting-and-timers.md): other ways to wait in the match.
