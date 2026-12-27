---
description: Move a simulated object to a new place at once, without a glide on screen.
---

# Teleport

On screen, an object glides from one tick's place to the next. After a respawn or a portal, it would slide across the whole level, so tell the match that it is a jump.

{% tabs %}
{% tab title="Unreal" %}
Call `TeleportTo(Location, Rotation)`. The Actor appears at its new place at once:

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

- To move another Actor, call `Other->TeleportTo(...)`.
- An Actor with a Purr Body arrives without pushing what is between, and keeps its speed.
{% endtab %}
{% tab title="Unity" %}
Move the object, then snap it in the same tick. It appears at its new place at once:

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

To snap another object, call `other.entity.Snap()`.
{% endtab %}
{% tab title="Godot" %}
Move the node, then snap it in the same tick. It appears at its new place at once:

{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

var home := Vector3.ZERO


func _ready() -> void:
	Simulated.on(tick, _fall)


func _fall(_delta: float) -> void:
	if position.y > -10.0:
		return
	position = home
	Simulated.snap(self)
```
{% endcode %}

To snap another simulated node, call `Simulated.snap(other)`.
{% endtab %}
{% tab title="Godot C#" %}
Move the node, then snap it in the same tick. It appears at its new place at once:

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

To snap another node, call `other.Entity.Snap()`.
{% endtab %}
{% tab title="Three.js" %}
Move the object, then snap it in the same tick. It appears at its new place at once:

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

To snap another object, call `other.snap()`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
{% hint style="info" %}
Call `Snap()` directly in a `[Simulate]`, `[On<T>]` or `[Command]` method. In a helper it can give an error (PCS0579).
{% endhint %}
{% endtab %}
{% tab title="Godot" %}
{% hint style="info" %}
Call `Simulated.snap` directly in a tick handler or a handler of the node's own signal. A helper can't snap, and neither can a handler of `Simulated.player_joined` or another signal of the whole match.
{% endhint %}
{% endtab %}
{% tab title="Godot C#" %}
{% hint style="info" %}
Call `Snap()` directly in a `[Simulate]`, `[On<T>]` or `[Command]` method. In a helper it can give an error (PCS0579).
{% endhint %}
{% endtab %}
{% endtabs %}

## Next

* [Smooth a model you place yourself](../views/smoothing.md): what happens when the server corrects a place.
* [Spawning objects](../spawning.md): make and destroy objects.
