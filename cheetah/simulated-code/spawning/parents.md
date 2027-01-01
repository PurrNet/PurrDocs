---
description: Attach a simulated object to another, so it moves with it, and take it off again.
---

# Put an object under another

Change an object's parent, and it moves with that parent. This rider sits on its seat as soon as it spawns:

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
        transform.SetParent(seat.transform, false);
        transform.localPosition = Vector3.up;   // above the seat
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="rider.gd" %}
```gdscript
class_name Rider
extends SimulatedIdentity

@export var seat: Seat


#@on(spawned)
func _mount() -> void:
	if seat == null:
		return
	reparent(seat, false)
	position = Vector3.UP   # above the seat
```
{% endcode %}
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
        Reparent(Seat, false);
        Position = Vector3.Up;   // above the seat
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="rider.ts" %}
```ts
import { Events, on, Simulated, Vec3 } from "@purrnet/cheetah";
import { Seat } from "./seat.js";

export class Rider extends Simulated {
    seat: Seat | null = null;

    @on(Events.Spawned) mount() {
        if (this.seat === null) return;
        this.setParent(this.seat, false);
        this.localPosition = Vec3.up;   // above the seat
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Rider.h" %}
```cpp
UCLASS()
class ARider : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<ASeat> Seat;

	ON(Spawned) void Mount()
	{
		if (!Seat) return;
		AttachToActor(Seat,
			FAttachmentTransformRules::SnapToTargetNotIncludingScale);
		SetActorRelativeLocation(FVector(0, 0, 100));   // above the seat
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

The parent changes at the end of the tick.

## Keep its place, or set a new one

{% tabs %}
{% tab title="Unity" %}
| Write | Where it ends up |
|---|---|
| `transform.SetParent(parent)` | It stays where it is in the world |
| `transform.SetParent(parent, false)` | At its `localPosition` under the parent. Use this if you set that position yourself |
| `transform.SetParent(null)` | It has no parent again, and stays where it is |

To read the result, use `transform.parent`, `transform.childCount` and `transform.GetChild(i)`.
{% endtab %}
{% tab title="Godot" %}
| Write | Where it ends up |
|---|---|
| `reparent(parent)` | It stays where it is in the world |
| `reparent(parent, false)` | At its `position` under the parent. Use this if you set that position yourself |
| `reparent(null)` | It leaves its parent, and stays where it is |

To read the result, use `get_parent()`, `get_child_count()` and `get_child(i)`.
{% endtab %}
{% tab title="Godot C#" %}
| Write | Where it ends up |
|---|---|
| `Reparent(parent)` | It stays where it is in the world |
| `Reparent(parent, false)` | At its `Position` under the parent. Use this if you set that position yourself (PCS0589) |
| `Reparent(null)` | It leaves its parent, and stays where it is |

To read the result, use `GetParent()`, `GetChildCount()` and `GetChild(i)`.
{% endtab %}
{% tab title="Three.js" %}
| Write | Where it ends up |
|---|---|
| `this.setParent(parent)` | It stays where it is in the world |
| `this.setParent(parent, false)` | At its `localPosition` under the parent. Use this if you set that position yourself (PTS0011) |
| `this.setParent(null)` | It has no parent again, and stays where it is |

`this.parent` is the parent. To spawn an object under another, write `Rider.spawn({ parent: seat, localPosition: Vec3.up })`.
{% endtab %}
{% tab title="Unreal" %}
| Rule | Where it ends up |
|---|---|
| `KeepWorldTransform` | It stays where it is in the level |
| `KeepRelativeTransform` | Its place now counts from the parent |
| `SnapToTargetNotIncludingScale` | At the parent's place |

To take it off again, call `DetachFromActor(FDetachmentTransformRules::KeepWorldTransform)`.

To read the result, use `GetAttachParentActor()` and `GetAttachedActors(Found)`.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **If you destroy the parent, its children are destroyed too.** Call `SetParent(null)` first for what should stay.
* **Set the local position after `SetParent(parent, false)`,** as above. After `SetParent(parent)`, it's an error (PCS0589).
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **You can't reparent a physics body,** or put a node under one.
{% endtab %}
{% tab title="Three.js" %}
* **A physics body can't be a parent or a child** (PTS0012).
{% endtab %}
{% tab title="Unreal" %}
* **An Actor that simulates physics doesn't move with its parent.** Call `SetSimulatePhysics(false)` before you attach it.
* **The match has no sockets.** To put a mesh on a socket, attach it in `Tick`.
* **If you destroy the parent, what is attached to it stays.** Destroy it too if it should go with it.
{% endtab %}
{% endtabs %}

* **The owner doesn't change** when you put an object under another. To give a player a weapon they pick up, also [make them its owner](../ownership.md#children-get-the-same-owner).

## Next

* [Teleport](teleporting.md): move an object somewhere else instantly.
* [Joints](../../world/physics/joints.md): connect two physics bodies.
