---
description: Make an object for each player, remove it when they leave, and spawn or destroy anything else.
---

# Spawning objects

Your simulated code can make and destroy objects while the game runs: a character for each player, a projectile, a pickup. You spawn an object once in your code, and it appears on every machine.

## Give each player an object

When a player joins, make their object and give it to them. They become its [owner](ownership.md): the player whose input moves it.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/1V-UXE8Xg5U" when="available" %}

**Without code**, use the **Player Spawner** component:

1. Put a simulated class on your player prefab.
2. Add the component to an object in the scene: **Add Component > PurrNet Cheetah > Player Spawner**.
3. Set its **Player Prefab**. You can also add **Spawn Points**, which it uses in turn.
4. A player's object goes when they leave. To keep it, turn off **Despawn On Leave**.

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
        var player = Instantiate(playerPrefab, new Vector3(joined * 4, 1, 0), Quaternion.identity);
        // Its values: the lines right after Instantiate
        player.number = joined;
        // Its owner: their input steers it
        player.GiveOwnership(e.player);
        joined++;
    }
}
```

Set its fields and its owner on the lines directly after `Instantiate`.
{% endtab %}
{% tab title="Godot" %}
**Without code**, use the **PurrPlayerSpawner3D** node (**PurrPlayerSpawner2D** in a 2D game):

1. Put a simulated script on the root of your player scene.
2. Add the node to your main scene.
3. Drag the player scene into its **Player Scene**. You can also add **Spawn Points**, such as `Marker3D` nodes, which it uses in turn.
4. A player's node goes when they leave. To keep it, turn off **Despawn On Leave**.

**With code**, write your own spawner:

{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity

@export var player_scene: PackedScene
var joined := 0


#@on(Simulated.player_joined)
func _on_player_joined(player: int) -> void:
	# 1. give it its type
	var p := player_scene.instantiate() as Player
	# 2. set it up: its place, its fields, its owner
	p.position = Vector3(joined * 4.0, 1.0, 0.0)
	p.number = joined
	p.give_ownership(player)
	# 3. add it
	add_child(p)
	joined += 1
```
{% endcode %}

Set everything on the node before you add it.
{% endtab %}
{% tab title="Godot C#" %}
**Without code**, use the **PurrPlayerSpawner3D** node (**PurrPlayerSpawner2D** in a 2D game):

1. Put a simulated script on the root of your player scene.
2. Add the node to your main scene.
3. Drag the player scene into its **Player Scene**. You can also add **Spawn Points**, such as `Marker3D` nodes, which it uses in turn.
4. A player's node goes when they leave. To keep it, turn off **Despawn On Leave**.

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
        // 1. give it its type
        var player = PlayerScene.Instantiate<Player>();
        // 2. set it up: its place, its fields, its owner
        player.Position = new Vector3(Joined * 4f, 1f, 0f);
        player.Number = Joined;
        player.GiveOwnership(e.Player);
        // 3. add it
        AddChild(player);
        Joined += 1;
    }
}
```
{% endcode %}

Set everything on the node before you add it.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Arena extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        // Its fields, its place and its owner
        Player.spawn({
            number: Arena.joined,
            position: new Vec3(Arena.joined * 4, 1, 0),
            owner: e.player,
        });
        Arena.joined += 1;
    }
}
```

Set everything in the `spawn` call.
{% endtab %}
{% tab title="Unreal" %}
**Without code**, drag a **Purr Player Spawner** into the level from **Place Actors > PurrNet Cheetah**. In its Details:

* **Player Class**: what each player gets, a simulated class or a Blueprint of one. They own it.
* **Spawn Points**: where players appear, in turn. Drag each mark in the level. The marks move with the spawner. With none, players appear at the level's Player Starts. With none of those, they appear at the spawner.
* **Despawn On Leave** (on by default): a player's Actor is destroyed when they leave. Turn it off to keep it for them until they come back.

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

`Join` is declared `ON(PlayerJoined) void Join(FPlayerID Player);`. Set the fields and the owner on the lines directly after `Match::Spawn`.
{% endtab %}
{% endtabs %}

Every machine shows the new object from the end of the *tick*, a fixed step of the match's time. [Set starting values](spawning/starting-values.md) has more on those lines.

## Remove it when they leave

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
In the Unreal sample, the arena that spawned the heroes removes them:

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

{% tabs %}
{% tab title="Unity" %}
The spawner that needs no code does this for you.
{% endtab %}
{% tab title="Godot" %}
The spawner that needs no code does this for you.
{% endtab %}
{% tab title="Godot C#" %}
The spawner that needs no code does this for you.
{% endtab %}
{% tab title="Unreal" %}
The spawner that needs no code does this for you.
{% endtab %}
{% endtabs %}

## Destroy an object

You destroy any other object the same way. It goes at the end of the tick, on every machine.

{% tabs %}
{% tab title="Unity" %}
- This object: `Destroy(gameObject)`
- Another object: `Destroy(other.gameObject)`
- An `Entity` you hold: `entity.Destroy()`
{% endtab %}
{% tab title="Godot" %}
- This node: `queue_free()`
- Another simulated node: `other.queue_free()`
{% endtab %}
{% tab title="Godot C#" %}
- This node: `QueueFree()`, which is the same as its entity's `Destroy()`
- Another simulated node: `other.QueueFree()`
- An `Entity` you hold: `Destroy(entity)` or `entity.Destroy()`
{% endtab %}
{% tab title="Three.js" %}
- This object: `this.destroy()`
- Another object: `other.destroy()`
{% endtab %}
{% tab title="Unreal" %}
- This Actor: `Destroy()`
- Another Actor: `Other->Destroy()`
- The Actor of a simulated component: `GetOwner()->Destroy()`

You can't use `delete`.
{% endtab %}
{% endtabs %}

* **From a HUD or a view,** send a [command](commands.md) that destroys it. Only simulated code can.
* **For an explosion or a sound as it goes,** hear its destroyed event in a [local handler](events.md#play-a-sound-or-an-effect).

## Next

* [Find other objects](spawning/finding-objects.md): the nearest target, or every player.
* [Put an object under another](spawning/parents.md): a rider on a seat.
* [Teleport](spawning/teleporting.md): move an object without a glide.
* [Ownership](ownership.md): give, take and check who controls an object.
