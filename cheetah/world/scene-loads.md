---
description: Restart the level or move everyone to the next one, with your engine's own scene calls.
---

# Load, restart and change levels

To move everyone to another level, use your engine's own scene calls in simulated code. The level then loads on every machine at the same tick.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. A Three.js game has no scenes made in an editor. To start a new round, [put your objects back](scene-loads/reset-objects.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Restart, or go to the next level

This arena has a [command](../simulated-code/commands.md) for each, so a button can call them:

{% tabs %}
{% tab title="Unity" %}
```csharp
using UnityEngine.SceneManagement;

public class Arena : SimulatedIdentity
{
    [Command]
    public void Restart([Sender] PlayerID sender = default)
    {
        var level = SceneManager.GetActiveScene().buildIndex;
        SceneManager.LoadScene(level);
    }

    [Command]
    public void Next([Sender] PlayerID sender = default)
    {
        var level = SceneManager.GetActiveScene().buildIndex;
        SceneManager.LoadScene(level + 1);
    }
}
```

You can also load a scene by its name: `SceneManager.LoadScene("Race")`. Every scene you load must be in the **Scene List** of **File > Build Profiles**.
{% endtab %}
{% tab title="Godot" %}
{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity


#@command @sender
func restart(_sender: int) -> void:
	get_tree().reload_current_scene()


#@command @sender
func next(_sender: int) -> void:
	get_tree().change_scene_to_file("res://level_2.tscn")
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Arena.cs" %}
```csharp
public partial class Arena : SimulatedIdentity
{
    [Command]
    public void Restart([Sender] PlayerID sender = default)
    {
        GetTree().ReloadCurrentScene();
    }

    [Command]
    public void Next([Sender] PlayerID sender = default)
    {
        GetTree().ChangeSceneToFile("res://level_2.tscn");
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Arena.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Arena.generated.h"

UCLASS()
class AArena : public ASimulatedActor
{
	GENERATED_BODY()

public:
	COMMAND(WithSender) void Restart(FPlayerID Sender)
	{
		UGameplayStatics::OpenLevel(this,
			FName(*UGameplayStatics::GetCurrentLevelName(this)));
	}

	COMMAND(WithSender) void Next(FPlayerID Sender)
	{
		UGameplayStatics::OpenLevel(this, TEXT("Level2"));
	}
};
```
{% endcode %}

In a simulated graph, use **Open Level (by Name)** or **Open Level (by Object Reference)**.

A packaged game only has the levels you list. Add each one to **Project Settings > Packaging > List of maps to include in a packaged build**.
{% endtab %}
{% endtabs %}

The new level replaces the old one:

* **Everything in the old level is destroyed,** also what you spawned in it, such as the players' characters.
* **Every player joins again.** The new level's objects get `PlayerJoined` for each player. So the spawner that creates the characters does it again, and you write nothing for it.
* **The match continues.** The players, the match's clock and your static fields stay as they were.

## Load a level beside the current one

{% tabs %}
{% tab title="Unity" %}
A shop or a cellar can load beside the level, and unload again:

```csharp
using UnityEngine.SceneManagement;

public class Shop : SimulatedIdentity
{
    [Command]
    public void Open([Sender] PlayerID sender = default) =>
        SceneManager.LoadScene("ShopFloor", LoadSceneMode.Additive);

    [Command]
    public void Close([Sender] PlayerID sender = default) =>
        SceneManager.UnloadSceneAsync("ShopFloor");
}
```

Players don't join again for a scene like this. Its objects can find them with `FindAll<Player>()`.
{% endtab %}
{% tab title="Godot" %}
Godot has one current scene, so a change always replaces it. For a part that comes and goes, instantiate a scene and free it again:

{% code title="shop.gd" %}
```gdscript
class_name Shop
extends SimulatedIdentity

@export var floor_scene: PackedScene


#@command @sender
func open(_sender: int) -> void:
	var shop_floor := floor_scene.instantiate() as ShopFloor
	shop_floor.position = Vector3(40.0, 0.0, 0.0)
	add_sibling(shop_floor)


#@command @sender
func close(_sender: int) -> void:
	for shop_floor: ShopFloor in Simulated.find_all(ShopFloor):
		shop_floor.queue_free()
```
{% endcode %}

The root of that scene needs a simulated script, which can be empty. Everything under the root spawns with it.
{% endtab %}
{% tab title="Godot C#" %}
Godot has one current scene, so a change always replaces it. For a part that comes and goes, instantiate a scene and free it again:

{% code title="Shop.cs" %}
```csharp
public partial class Shop : SimulatedIdentity
{
    [Export] public PackedScene FloorScene;

    [Command]
    public void Open([Sender] PlayerID sender = default)
    {
        var floor = FloorScene.Instantiate<ShopFloor>();
        floor.Position = new Vector3(40, 0, 0);
        AddSibling(floor);
    }

    [Command]
    public void Close([Sender] PlayerID sender = default)
    {
        foreach (var floor in FindAll<ShopFloor>()) floor.QueueFree();
    }
}
```
{% endcode %}

The root of that scene needs a simulated script, which can be empty. Everything under the root spawns with it.
{% endtab %}
{% tab title="Unreal" %}
A shop or a cellar can load beside the level, and unload again:

{% code title="Shop.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Shop.generated.h"

UCLASS()
class AShop : public ASimulatedActor
{
	GENERATED_BODY()

public:
	COMMAND(WithSender) void Open(FPlayerID Sender)
	{
		UGameplayStatics::LoadStreamLevel(this, TEXT("ShopFloor"),
			true, false, FLatentActionInfo());
	}

	COMMAND(WithSender) void Close(FPlayerID Sender)
	{
		UGameplayStatics::UnloadStreamLevel(this, TEXT("ShopFloor"),
			FLatentActionInfo(), false);
	}
};
```
{% endcode %}

Players don't join again for a level like this. Its Actors can find them with `Match::FindAll<APlayer>()`. The level needs nothing in the **Levels** panel.
{% endtab %}
{% endtabs %}

## Good to know

* **The load happens at the end of the tick.** The rest of your method still runs in the old level.
* **Load in simulated code.** A menu or another ordinary script that loads a level does it for its own player only.
* **To keep the score or a timer,** [keep its object across loads](scene-loads/keep-an-object.md).
* **For a new round in the same level,** you can also [put some objects back](scene-loads/reset-objects.md) without a reload.

## Next

* [Scenes in a match](scenes.md): the first scene, and menus.
* [More about loading levels](scene-loads/details.md): wait for a load, and check which level is loaded.
* [Rooms, areas and levels](endless-worlds.md#rooms-areas-and-levels): choose between a level, a room and a chunk.
