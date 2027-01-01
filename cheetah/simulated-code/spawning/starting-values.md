---
description: Set the fields, the place and the owner of an object as you spawn it.
---

# Set starting values

Set an object's values right where you spawn it. They replace the ones from its prefab, scene or class.

{% tabs %}
{% tab title="Unity" %}
```csharp
var place = new Vector3(0, 1, 0);
var crate = Instantiate(cratePrefab, place, Quaternion.identity);
crate.level = 3;
crate.GiveOwnership(player);
```

`cratePrefab` can be a field of your class's type, or a `GameObject`.
{% endtab %}
{% tab title="Godot" %}
Set them before you add the node:

```gdscript
var crate := crate_scene.instantiate() as Crate
crate.level = 3
crate.give_ownership(player)
add_child(crate)
```

The last line decides where the node goes:

| Line | The new node's parent |
|---|---|
| `add_child(crate)` | This node. The crate moves with it |
| `add_sibling(crate)` | This node's parent. The crate doesn't move with this node |
| `course.add_child(crate)` | `course`, another simulated node |

`position` is relative to that parent.
{% endtab %}
{% tab title="Godot C#" %}
Set them before you add the node:

```csharp
var crate = CrateScene.Instantiate<Crate>();
crate.Level = 3;
crate.GiveOwnership(player);
AddChild(crate);
```

The last line decides where the node goes:

| Line | The new node's parent |
|---|---|
| `AddChild(crate)` | This node. The crate moves with it |
| `AddSibling(crate)` | This node's parent. The crate doesn't move with this node |
| `Course.AddChild(crate)` | `Course`, another simulated node |

`Position` is relative to that parent.
{% endtab %}
{% tab title="Three.js" %}
Pass them in the `spawn` call. It takes the class's fields, and `position`, `rotation`, `owner` and `parent`:

```ts
const crate = Crate.spawn({
    level: 3,
    position: new Vec3(0, 1, 0),
    owner: player,
});
```

You can also set a field after the call: `crate.level = 3;`.
{% endtab %}
{% tab title="Unreal" %}
```cpp
ACrate* Crate = Match::Spawn<ACrate>(Place);
Crate->Level = 3;
Crate->GiveOwnership(Player);
```

To spawn a class you pick in the Details panel, often a Blueprint, use a `TSubclassOf` field:

```cpp
UPROPERTY(EditAnywhere) TSubclassOf<ACrate> CrateClass;

ACrate* Crate = Match::Spawn(CrateClass, GetActorLocation());
```

In a Blueprint, use the node **Match Spawn**. See [Blueprints](../../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

## Work out a value from the others

Do that in the object's own script, when it spawns. This runs before its first tick, and sees the values you set above:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Crate : SimulatedIdentity
{
    public int level = 1;
    public int health;

    [On<Events.EarlySpawned>]
    void Setup() => health = 10 * level;
}
```

Don't use Unity's `Awake` for this. It runs before you set the values.
{% endtab %}
{% tab title="Godot" %}
{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

@export var level := 1
var health := 0


#@on(early_spawned)
func _setup() -> void:
	health = 10 * level
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedIdentity
{
    [Export] public int Level = 1;
    public int Health;

    [On<Events.EarlySpawned>]
    void Setup() => Health = 10 * Level;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="crate.ts" %}
```ts
import { Events, on, Simulated, type i32 } from "@purrnet/cheetah";

export class Crate extends Simulated {
    level: i32 = 1;
    health: i32 = 0;

    @on(Events.EarlySpawned) setup() {
        this.health = 10 * this.level;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Crate.h" %}
```cpp
UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) int32 Level = 1;
	UPROPERTY() int32 Health = 0;

	ON(EarlySpawned) void Setup() { Health = 10 * Level; }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
{% version range="<=0.58.0" %}
* **You can't read the new object's fields yet, or call its methods.** That works from the end of the tick (PCS0524). Use the method above instead.
{% endversion %}
{% version range=">0.58.0" %}
* **You can use the new object right away:** read its fields, call its methods and use its children.
{% endversion %}
* **To use it on a later tick,** keep it in a field: `lastCrate = crate;`.
* **You can't copy an object of the match** (PCS0523). Instantiate a prefab instead.
{% endtab %}
{% tab title="Godot" %}
{% version range="<=0.58.0" %}
* **You can't call the new node's functions yet, or use the nodes under it.** That works from the end of the tick (PGD0065). Use the function above instead.
{% endversion %}
{% version range=">0.58.0" %}
* **You can use the new node right away:** call its functions, and use the nodes in its exported fields.
{% endversion %}
* **To use it on a later tick,** keep it in a field after you add it: `last_crate = crate`.
* **Set only the position, or only the rotation,** and the node keeps the other one from its scene.
* **Don't add a node under a physics body.** It wouldn't move with the body.
{% endtab %}
{% tab title="Godot C#" %}
{% version range="<=0.58.0" %}
* **Keep these lines together.** Decide whether to spawn, and work out any value, before `Instantiate`.
* **You can't call the new node's methods yet, or use the nodes under it.** That works from the end of the tick (PCS0524). Use the method above instead.
{% endversion %}
{% version range=">0.58.0" %}
* **You can call the new node's methods right away.** The nodes under it work from the end of the tick (PCS0524).
* **Always add the node,** or free it with `QueueFree()` (PGC0003).
{% endversion %}
* **To use it on a later tick,** keep it in a field after you add it: `LastCrate = crate;`.
* **Put the scene field on the node that spawns.** Another node's field, such as `Arena.CrateScene`, gives an error (PGC0003).
* **Set only the position, or only the rotation,** and the node keeps the other one from its scene.
* **Don't add a node under a physics body.** It wouldn't move with the body.
{% endtab %}
{% tab title="Three.js" %}
{% version range="<=0.58.0" %}
* **You can't call the new object's methods yet.** That works from the end of the tick (PTS0002). Use the method above instead.
{% endversion %}
{% version range=">0.58.0" %}
* **You can call the new object's methods right away.**
{% endversion %}
* **To use it on a later tick,** keep it in a field: `this.lastCrate = crate;`.
{% endtab %}
{% tab title="Unreal" %}
{% version range="<=0.58.0" %}
* **You can't call the new Actor's methods yet, or use its wheels, colliders and constraints.** That works from the end of the tick (PUE0010). Use the method above instead.
{% endversion %}
{% version range=">0.58.0" %}
* **You can use the new Actor right away:** call its methods, and use its wheels, colliders and constraints.
{% endversion %}
* **To use it on a later tick,** keep it in a `UPROPERTY`: `LastCrate = Crate;`.
* **The place** can also have a rotation, or be a whole `FTransform`.
* **An empty `TSubclassOf`** spawns nothing and gives `nullptr`.
{% endtab %}
{% endtabs %}

* **To set something up only once in a match,** set a flag in a field when you do it. A check such as `age == 0` can miss the host, who joins at the end of the first tick.

## Next

* [Find other objects](finding-objects.md): use an object that already spawned.
* [Put an object under another](parents.md): change its parent later.
