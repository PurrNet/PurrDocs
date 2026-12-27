---
description: Put a simulated object under another, so it moves with it.
---

# Put an object under another

Change an object's parent, and it moves with that parent. Here a rider climbs onto its seat as soon as it is spawned:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Rider : SimulatedIdentity
{
    public Seat seat;

    [On<Events.Spawned>]
    void Mount()
    {
        if (seat == null) return;
        // False: keep its place under the new parent
        transform.SetParent(seat.transform, false);
        transform.localPosition = Vector3.up;
    }
}
```

- The parent changes at the end of the tick.
- With `false`, you set the object's place under the new parent. Without it, the object keeps its place in the world.
- To take the object out again, make the same call with `null` as the parent.
- `transform.parent`, `transform.childCount` and `transform.GetChild(i)` read the result.
{% endtab %}
{% tab title="Godot" %}
{% code title="rider.gd" %}
```gdscript
class_name Rider
extends SimulatedIdentity

@export var seat: Seat


func _ready() -> void:
	Simulated.on(spawned, _mount)


func _mount() -> void:
	if seat == null:
		return
	# False: keep its place under the new parent
	reparent(seat, false)
	position = Vector3.UP
```
{% endcode %}

- The parent changes at the end of the tick.
- With `false`, you set the node's place under the new parent. Without it, the node keeps its place in the world.
- To take the node out again, call `reparent(null)`.
- Physics bodies can't be reparented.
- `get_parent()`, `get_child_count()` and `get_child(i)` read the result.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Rider.cs" %}
```csharp
public partial class Rider : SimulatedIdentity
{
    [Export] public Seat Seat;

    [On<Events.Spawned>]
    void Mount()
    {
        if (Seat == null) return;
        // False: keep its place under the new parent
        Reparent(Seat, false);
        Position = Vector3.Up;
    }
}
```
{% endcode %}

- The parent changes at the end of the tick.
- With `false`, you set the node's place under the new parent. Without it, the node keeps its place in the world.
- To take the node out again, make the same call with `null` as the parent.
- Physics bodies can't be reparented.
- Writing `Position` after `Reparent(p)` gives an error (PCS0589). Write `Reparent(p, false)`.
- `GetParent()`, `GetChildCount()` and `GetChild(i)` read the result.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export class Seat extends Simulated {
    riders: i32 = 0;
}

export class Rider extends Simulated {
    seat: Seat | null = null;

    @on(Events.Spawned) mount() {
        if (this.seat === null) return;
        // False: keep its place under the new parent
        this.setParent(this.seat, false);
        this.localPosition = Vec3.up;
    }
}
```

- The parent changes at the end of the tick.
- With `false`, you set the object's place under the new parent. Without it, the object keeps its place in the world.
- To take the object out again, make the same call with `null` as the parent.
- A physics body can't be a parent or a child (PTS0012).
- Writing `localPosition` after `setParent(p)` gives an error (PTS0011). Write `setParent(p, false)`.
- `this.parent` reads the parent. `spawn({ parent, localPosition })` makes an object under another.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Rider.h" %}
```cpp
UCLASS()
class ASeat : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Riders = 0;
};

UCLASS()
class ARider : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<ASeat> Seat;

	ON(Spawned) void Mount()
	{
		if (!Seat) return;
		AttachToActor(Seat, FAttachmentTransformRules::SnapToTargetNotIncludingScale);
		// On the seat, from now on
		SetActorRelativeLocation(FVector(0, 0, 100));
	}
};
```
{% endcode %}

- The parent changes at the end of the tick.
- `KeepWorldTransform` keeps the Actor's place in the level. `KeepRelativeTransform` uses its place as one on the parent. The two `SnapToTarget` rules put it at the parent's own place.
- To take it off again, call `DetachFromActor(FDetachmentTransformRules::KeepWorldTransform)`.
- An Actor whose Purr Body simulates physics isn't carried. Call `SetSimulatePhysics(false)` before you attach it.
- The match has no sockets. Attach a mesh to one in `Tick`.
{% endtab %}
{% endtabs %}

## Next

* [Ownership](../ownership.md#children-get-the-owner-too): children get their parent's owner.
* [Scenes and levels](../../world/scenes.md): more about parents and scenes.
