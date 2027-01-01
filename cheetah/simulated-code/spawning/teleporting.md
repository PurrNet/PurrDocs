---
description: Move a simulated object to a new place instantly, for a respawn or a portal.
---

# Teleport

On screen, objects move smoothly from one tick to the next. So after a respawn or a portal, an object would slide across the whole level. Tell the match that it is a jump.

This crate falls off the level, and appears at its home again:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Crate : SimulatedIdentity
{
    public Vector3 home;

    [Simulate]
    void Fall()
    {
        if (transform.localPosition.y > -10) return;
        transform.localPosition = home;
        entity.Snap();
    }
}
```

Call `Snap()` in the same tick as the move. For another object, call `other.entity.Snap()`.
{% endtab %}
{% tab title="Godot" %}
{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

var home := Vector3.ZERO


#@simulate
func _fall(_delta: float) -> void:
	if position.y > -10.0:
		return
	position = home
	Simulated.snap(self)
```
{% endcode %}

Call `Simulated.snap` in the same tick as the move. For another simulated node, call `Simulated.snap(other)`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedIdentity
{
    public Vector3 Home;

    [Simulate]
    void Fall()
    {
        if (Position.Y > -10f) return;
        Position = Home;
        Entity.Snap();
    }
}
```
{% endcode %}

Call `Snap()` in the same tick as the move. For another node, call `other.Entity.Snap()`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="crate.ts" %}
```ts
import { simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Crate extends Simulated {
    home = Vec3.zero;

    @simulate fall() {
        if (this.position.y > -10) return;
        this.position = this.home;
        this.snap();
    }
}
```
{% endcode %}

Call `snap()` in the same tick as the move. For another object, call `other.snap()`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Crate.h" %}
```cpp
UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) FVector Home = FVector::ZeroVector;

	SIMULATE() void Fall()
	{
		if (GetActorLocation().Z > -1000) return;
		TeleportTo(Home, GetActorRotation());
	}
};
```
{% endcode %}

For another Actor, call `Other->TeleportTo(...)`. An Actor with a Purr Body arrives without pushing what is between, and keeps its speed.

Calls that take an `ETeleportType`, such as `SetActorLocation`, can teleport too. Pass `ETeleportType::TeleportPhysics`.
{% endtab %}
{% endtabs %}

## Next

* [Smooth a model you place yourself](../views/smoothing.md): make your own model follow the object.
* [Load, restart and change levels](../../world/scene-loads.md): move everyone to another level.
