---
description: Create an object for each player, remove it when they leave, and spawn or destroy anything else.
---

# Spawning objects

Objects you spawn in simulated code appear on every machine: a character for each player, a projectile, a pickup.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/1V-UXE8Xg5U" when="available" %}
{% endtab %}
{% endtabs %}

## Give each player an object

When a player joins, create their character and give them [ownership](ownership.md) of it, so they can control it.

{% tabs %}
{% tab title="Unity" %}
**Without code**, use the **Player Spawner** component:

1. Add **PurrNet Cheetah > Player Spawner** to an object in the scene.
2. Set its **Player Prefab**. The prefab needs a simulated script. You can also add **Spawn Points**, which players use one after another.

When a player leaves, their object is removed. To keep it, turn off **Despawn On Leave**.

**With code**, write your own spawner:

```csharp
public class Arena : SimulatedIdentity
{
    // A prefab, set in the Inspector
    public Player playerPrefab;
    public int joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var place = new Vector3(joined * 4, 1, 0);
        var player = Instantiate(playerPrefab, place, Quaternion.identity);
        player.number = joined;
        player.GiveOwnership(e.player);
        joined++;
    }
}
```

Set the fields and the owner right after `Instantiate`.
{% endtab %}
{% tab title="Godot" %}
**Without code**, use the **PurrPlayerSpawner3D** node (**PurrPlayerSpawner2D** in a 2D game):

1. Add the node to your main scene.
2. Set its **Player Scene**. The scene's root needs a simulated script. You can also add **Spawn Points**, such as `Marker3D` nodes, which players use one after another.

When a player leaves, their node is removed. To keep it, turn off **Despawn On Leave**.

**With code**, write your own spawner:

{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity

@export var player_scene: PackedScene
var joined := 0


#@on(Simulated.player_joined)
func _on_player_joined(player: int) -> void:
	var p := player_scene.instantiate() as Player
	p.position = Vector3(joined * 4.0, 1.0, 0.0)
	p.number = joined
	p.give_ownership(player)
	add_child(p)
	joined += 1
```
{% endcode %}

Set the fields and the owner before you add the node.
{% endtab %}
{% tab title="Godot C#" %}
**Without code**, use the **PurrPlayerSpawner3D** node (**PurrPlayerSpawner2D** in a 2D game):

1. Add the node to your main scene.
2. Set its **Player Scene**. The scene's root needs a simulated script. You can also add **Spawn Points**, such as `Marker3D` nodes, which players use one after another.

When a player leaves, their node is removed. To keep it, turn off **Despawn On Leave**.

**With code**, write your own spawner:

{% code title="Arena.cs" %}
```csharp
public partial class Arena : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public int Joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var player = PlayerScene.Instantiate<Player>();
        player.Position = new Vector3(Joined * 4f, 1f, 0f);
        player.Number = Joined;
        player.GiveOwnership(e.Player);
        AddChild(player);
        Joined += 1;
    }
}
```
{% endcode %}

Set the fields and the owner before you add the node.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Arena extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        Player.spawn({
            number: Arena.joined,
            position: new Vec3(Arena.joined * 4, 1, 0),
            owner: e.player,
        });
        Arena.joined += 1;
    }
}
```

{% endtab %}
{% tab title="Unreal" %}
**Without code**, drag a **Purr Player Spawner** into the level from **Place Actors > PurrNet Cheetah**:

| In its Details | What it does |
|---|---|
| **Player Class** | The simulated class, or a Blueprint of one, that each player gets and owns |
| **Spawn Points** | Where players appear, one after another. Drag the marks in the level. Without any, players appear at the level's Player Starts, or else at the spawner |
| **Despawn On Leave** | Destroys a player's Actor when they leave. Turn it off to keep it until they come back |

**With code**, write your own spawner. This is the arena of the Unreal sample:

{% code title="Arena.cpp" %}
```cpp
void AArena::Join(FPlayerID Player)
{
	const FVector At = Corner(Joined);
	AHero* Hero = Match::Spawn<AHero>(At, FVector(-At.X, -At.Y, 0).Rotation());
	Hero->Number = Joined;
	Hero->Home = At;
	Hero->GiveOwnership(Player);
	Joined++;
}
```
{% endcode %}

`Join` is declared `ON(PlayerJoined) void Join(FPlayerID Player);`. Set the fields and the owner right after `Match::Spawn`.
{% endtab %}
{% endtabs %}

The object appears at the end of the *tick*, a fixed step of the match's time. For more about its fields, see [Set starting values](spawning/starting-values.md).

## Remove it when they leave

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
The ready-made spawner does this for you. In your own spawner, add this:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Player : SimulatedIdentity
{
    public int number;

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        if (owner == e.player) Destroy(gameObject);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedIdentity

var number := 0


#@on(Simulated.player_left)
func _on_player_left(player: int) -> void:
	if owner_id == player:
		queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Player.cs" %}
```csharp
public partial class Player : SimulatedIdentity
{
    public int Number;

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        if (OwnerId == e.Player) QueueFree();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="player.ts" %}
```ts
import { Events, on, Simulated, type i32 } from "@purrnet/cheetah";

export class Player extends Simulated {
    number: i32 = 0;

    @on(Events.PlayerLeft) static leave(e: Events.PlayerLeft) {
        for (const player of Player.findAll()) {
            if (player.owner === e.player) player.destroy();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
In the Unreal sample, the arena spawns the heroes and also removes them:

{% code title="Arena.cpp" %}
```cpp
void AArena::Leave(FPlayerID Player)
{
	for (AHero* Hero : Match::FindAll<AHero>())
	{
		if (Hero->OwnerId == Player) Hero->Destroy();
	}
}
```
{% endcode %}

`Leave` is declared `ON(PlayerLeft) void Leave(FPlayerID Player);`.
{% endtab %}
{% endtabs %}

## Destroy an object

Destroy objects in simulated code. They disappear on every machine at the end of the tick.

{% tabs %}
{% tab title="Unity" %}
| Write | What it destroys |
|---|---|
| `Destroy(gameObject)` | This object |
| `Destroy(other.gameObject)` | Another object |
| `entity.Destroy()` | An object you stored as an `Entity` |
{% endtab %}
{% tab title="Godot" %}
| Write | What it destroys |
|---|---|
| `queue_free()` | This node |
| `other.queue_free()` | Another simulated node |
{% endtab %}
{% tab title="Godot C#" %}
| Write | What it destroys |
|---|---|
| `QueueFree()` | This node |
| `other.QueueFree()` | Another simulated node |
| `entity.Destroy()` | An object you stored as an `Entity` |
{% endtab %}
{% tab title="Three.js" %}
| Write | What it destroys |
|---|---|
| `this.destroy()` | This object |
| `other.destroy()` | Another object |
{% endtab %}
{% tab title="Unreal" %}
| Write | What it destroys |
|---|---|
| `Destroy()` | This Actor |
| `Other->Destroy()` | Another object |
| `GetOwner()->Destroy()` | The Actor of a simulated component |
{% endtab %}
{% endtabs %}

* **From a HUD or a view,** send a [command](commands.md) that destroys it.
* **To play an explosion or a sound,** use a [local handler](events.md#play-a-sound-or-an-effect) for the object's destroyed event.

## Next

* [Find other objects](spawning/finding-objects.md): the nearest target, or every player.
* [Put an object under another](spawning/parents.md): attach a rider to a seat.
* [Teleport](spawning/teleporting.md): move an object somewhere else instantly.
* [Ownership](ownership.md): decide who controls an object.
