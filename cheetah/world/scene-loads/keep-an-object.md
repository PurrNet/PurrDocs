---
description: Keep the score, a timer or a spawner when the match loads another level.
---

# Keep an object across loads

A load destroys everything in the old level. An object that you keep, such as the score, stays for the next level.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. A Three.js game has no scenes made in an editor, so its objects stay until you destroy them.
{% endhint %}
{% endtab %}
{% endtabs %}

The object is in the level, so loading the level again creates a second one. That copy has to destroy itself:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Score : SimulatedIdentity
{
    public int points;
    public bool kept;

    [On<Events.EarlySpawned>]
    void Setup()
    {
        foreach (var other in FindAll<Score>())
        {
            if (other == this || !other.kept) continue;
            Destroy(gameObject); // there is one already
            return;
        }
        kept = true;
        DontDestroyOnLoad(gameObject);
    }
}
```

Put `Score` on a root GameObject. Its children are kept with it.

## Read it from another object

For a moment, there can be two scores: the kept one, and the new level's copy. Use the one that has `kept` set:

```csharp
foreach (var score in FindAll<Score>())
    if (score.kept) score.points++;
```

If `Score` has a `[Simulate]` method, start it with `if (!kept) return;`.

## Good to know

* **A kept object gets no second `PlayerJoined`.** It already knows the players.
* **What a kept spawner created stays too.** It doesn't belong to a level. What a lobby's own spawner created is destroyed with the lobby.
* **You can also call it in `Awake`,** but not behind an `if` there. That stops the build (PCS0532).
* **An object under another one can't be kept.** The build stops and names both. Keep the root, or call `transform.SetParent(null)` on the line before.
* **Players who join later get the kept object too,** even if its first level is no longer loaded. A field that names another object of that level is `null` for them.
{% endtab %}
{% tab title="Godot" %}
{% code title="score.gd" %}
```gdscript
class_name Score
extends SimulatedIdentity

var points := 0


#@on(early_spawned)
func _setup() -> void:
	if Match.tick > 0:
		queue_free()   # there is one already
		return
	reparent(get_tree().root)
```
{% endcode %}

`reparent(get_tree().root)` keeps the node. This one is in the main scene, so any copy that spawns later comes from a second load.

## Good to know

* **Keep a node at the top of its scene,** a direct child of the scene's root. What is under it is kept with it. For any other node, the build stops and names the one to keep.
* **A kept node gets no second `player_joined`.** It already knows the players.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Score.cs" %}
```csharp
public partial class Score : SimulatedIdentity
{
    public int Points;
    public bool Kept;

    [On<Events.EarlySpawned>]
    void Setup()
    {
        foreach (var other in FindAll<Score>())
        {
            if (other == this || !other.Kept) continue;
            QueueFree(); // there is one already
            return;
        }
        Kept = true;
        Reparent(GetTree().Root);
    }
}
```
{% endcode %}

`Reparent(GetTree().Root)` keeps the node.

## Good to know

* **Keep a node at the top of its scene,** a direct child of the scene's root. What is under it is kept with it. For any other node, the build stops and names the one to keep.
* **A kept node gets no second `PlayerJoined`.** It already knows the players.
* **For a moment, there can be two scores.** When another object reads it, use the one that has `Kept` set.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Score.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Score.generated.h"

UCLASS()
class AScore : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Points = 0;
	UPROPERTY() bool bKept = false;

	ON(EarlySpawned) void Setup()
	{
		for (AScore* Other : Match::FindAll<AScore>())
		{
			if (Other == this || !Other->bKept) continue;
			Destroy(); // there is one already
			return;
		}
		bKept = true;
		Match::Keep(this);
	}
};
```
{% endcode %}

In a Blueprint, use the node **Match Keep**.

## Good to know

* **What is attached to a kept Actor is kept with it.** You can't keep an Actor that is attached to another one. Keep its parent, or detach it first.
* **A kept Actor gets no second `PlayerJoined`.** It already knows the players.
* **For a moment, there can be two scores.** When another Actor reads it, use the one that has `bKept` set.
* **`Match::Keep` is only for simulated Actors.** For anything else, use a Game Instance Subsystem.
{% endtab %}
{% endtabs %}

## Next

* [Load, restart and change levels](../scene-loads.md): move everyone to the next level.
* [Save data on a player's device](../../simulated-code/saved-data.md): keep progress after the game closes.
