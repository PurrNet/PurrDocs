---
description: Set the fields, the place and the owner of an object as you spawn it.
---

# Set starting values

You give a new object its values as part of the spawn. They replace the ones from its prefab, scene or class.

{% tabs %}
{% tab title="Unity" %}
Set its fields, its transform, its body and its owner after `Instantiate`:

```csharp
var player = Instantiate(playerPrefab, new Vector3(0, 1, 0), Quaternion.identity);
player.number = joined;
player.GiveOwnership(e.player);
```

The code that made the object can also keep it in a field, to use it on a later tick.

{% version range=">0.58.0" %}
That code can use the new object at once, as any other: read its fields, call its methods and use its children.
{% endversion %}

{% version range="<=0.58.0" %}
Until the end of the tick, that code can't read the new object's fields or call its methods (PCS0524). Do the rest in an `[On<Events.EarlySpawned>]` method of the object's own.
{% endversion %}

The object's own `[On<Events.EarlySpawned>]` and `[On<Events.Spawned>]` methods see these values. Unity's `Awake` runs before you set them.
{% endtab %}
{% tab title="Godot" %}
Make it, set it up, and add it:

```gdscript
var p := player_scene.instantiate() as Player
p.number = joined
p.give_ownership(player)
add_child(p)
```

The line that adds the node decides its parent:

| Line | The new node's parent | Its `position` is from |
|---|---|---|
| `add_child(p)` | This node | This node |
| `add_sibling(p)` | This node's parent | The parent |
| `course.add_child(p)`, `course` another simulated node | `course` | `course` |

A child moves with its parent. If it shouldn't move with its spawner, use `add_sibling`.

After that line, you can keep the new node in a field to use it on a later tick: `last_player = p`.

{% version range=">0.58.0" %}
The code that made the node can use it at once, as any other: call its functions, and use the nodes in its exported fields (`p.gun.ammo = 3`).
{% endversion %}

{% version range="<=0.58.0" %}
Before you add the node, you can only set it up. Until the end of the tick, you can't call its functions or use the nodes under it (PGD0065). Do the rest in an `#@on(early_spawned)` function of its own.
{% endversion %}
{% endtab %}
{% tab title="Godot C#" %}
Make it, set it up, and add it:

```csharp
var player = PlayerScene.Instantiate<Player>();
player.Number = Joined;
player.GiveOwnership(e.Player);
AddChild(player);
```

{% version range=">0.58.0" %}
The code that made the node can use it at once, as any other, and call its methods. The nodes under it can't be used before the end of the tick (PCS0524).

Once it's made, always add it, or free it with `QueueFree()` (PGC0003).
{% endversion %}

{% version range="<=0.58.0" %}
Keep these lines together. Decide whether to spawn, and work out any value, before `Instantiate<T>()`. Until the end of the tick, you can't call the node's methods or use the nodes under it (PCS0524).
{% endversion %}

`AddChild` puts it under this node, and it moves with it. `AddSibling` puts it beside this node.
{% endtab %}
{% tab title="Three.js" %}
Pass them in the `spawn` call. It takes the class's fields, `position`, `rotation`, `owner` and `parent`:

```ts
Player.spawn({ number: 1, position: new Vec3(4, 1, 0), owner: e.player });
```

You can also set its fields, its place and its body after `spawn` (`puck.body.velocity = new Vec3(3, 0, 0)`), and keep it in a field to use it on a later tick.

{% version range=">0.58.0" %}
The code that spawned the object can also call its methods at once.
{% endversion %}

{% version range="<=0.58.0" %}
Until the end of the tick, you can't call the new object's methods (PTS0002). Do the rest in an `@on(Events.EarlySpawned)` method of its own.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
Set its fields, its place, its body and its owner after `Match::Spawn`:

```cpp
AHero* Hero = Match::Spawn<AHero>(At);
Hero->Number = Joined;
Hero->GiveOwnership(Player);
```

The code that spawned the Actor can also keep it in a field, to use it on a later tick.

{% version range=">0.58.0" %}
That code can use the new Actor at once, as any other: call its methods, and use its wheels, colliders and constraints.
{% endversion %}

{% version range="<=0.58.0" %}
Until the end of the tick, you can't call the new Actor's methods or use its wheels, colliders and constraints (PUE0010). Do the rest in an `ON(EarlySpawned)` method of its own.
{% endversion %}

To spawn a class picked in the Details panel, often a Blueprint, keep it in a `TSubclassOf` field:

```cpp
UPROPERTY(EditAnywhere) TSubclassOf<ARunner> Runner;

ARunner* One = Match::Spawn(Runner, GetActorLocation());
```

In a Blueprint, the node is **Match Spawn**. See [Blueprints](../../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **The prefab field** can have your class's type or be a `GameObject`.
* **You can't copy an object that is already in the match** (PCS0523). Instantiate a prefab instead.
{% endtab %}
{% tab title="Godot" %}
* **Its place** comes from the scene, unless you set it. You can set only the position or only the rotation, and the other keeps the scene's value.
* **Under a physics body,** the new node doesn't move with it. It stays at the top of the scene.
* **A spawner and what it spawns shouldn't look each other up.** That cycle can crash Godot 4.7.2 at exit. Put what both need, such as a scoreboard, in a third script.
* **A handler of `player_joined` or `player_left`** that uses `await` can't change its node after it (PGD0054). See [Events](../events.md#send-an-event-to-the-whole-match).
{% endtab %}
{% tab title="Godot C#" %}
* **The scene field** must be on the node that spawns. Another node's field, such as `arena.PlayerScene`, gives an error (PGC0003).
* **To use the node later,** save it in a field after you add it: `AddSibling(crate); Hooked = crate;`.
* **Its place** comes from the scene, unless you set it. You can set only the position or only the rotation, and the other keeps the scene's value.
* **A `SimulatedComponent` child** shares its root's entity. Leave an exported reference from the root to it empty. If the child needs an entity of its own, make it a `SimulatedIdentity`.
{% endtab %}
{% tab title="Three.js" %}
* **You can pass the new object** to another `spawn` right away.
{% endtab %}
{% tab title="Unreal" %}
* **The place** can also have a rotation (`FRotator` or `FQuat`), or be a whole `FTransform`.
* **An empty `TSubclassOf`** spawns nothing and gives `nullptr`.
* **`GetWorld()->SpawnActor`** gives an error in simulated code. Use `Match::Spawn`.
{% endtab %}
{% endtabs %}

* **To set something up only once,** keep a flag in a simulated field, and set it when you make the objects. A check such as `age == 0` can miss the host, who joins at the end of the first tick.

## Next

* [Spawning objects](../spawning.md): an object for each player.
* [Ownership](../ownership.md): who controls it.
