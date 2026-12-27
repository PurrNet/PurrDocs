---
description: Keep a model smooth on screen when you place it yourself from a field of the match.
---

# Smooth a model you place yourself

When a prediction was wrong, the match corrects it at once. On screen, Cheetah eases the object to its right place, so nobody sees a jump. Simulated transforms and physics bodies get this without any code.

If you place a model yourself from a field, tell Cheetah that the field is a position or a rotation. Here the match knows where the tip of a crane is, and its hook follows:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Crane : SimulatedIdentity
{
    [Position] public Vector3 tip;
    [Rotation] public Quaternion turn = Quaternion.identity;
    public Transform hook;

    [View] void Show()
    {
        hook.localPosition = tip;
        hook.localRotation = turn;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="crane.gd" %}
```gdscript
class_name Crane
extends SimulatedIdentity

var tip := Vector3.ZERO
var turn := Quaternion.IDENTITY


func _ready() -> void:
	Simulated.position(tip)
	Simulated.rotation(turn)


func _process(_delta: float) -> void:
	var hook := $Hook as Node3D
	hook.position = tip
	hook.quaternion = turn
```
{% endcode %}

Put the marks at the top of `_ready()`, in the script that declares the fields.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Crane.cs" %}
```csharp
public partial class Crane : SimulatedIdentity
{
    [Position] public Vector3 Tip;
    [Rotation] public Quaternion Turn = Quaternion.Identity;
    [Export] public Node3D Hook;

    [View] void UpdateHook()
    {
        Hook.Position = Tip;
        Hook.Quaternion = Turn;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { position, Quat, rotation, Simulated, Vec3, view } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class Crane extends Simulated {
    @position tip = Vec3.zero;
    @rotation turn = Quat.identity;

    @view show(model: Object3D) {
        const hook = model.getObjectByName("Hook")!;
        const p = this.tip, q = this.turn;
        hook.position.set(p.x, p.y, p.z);
        hook.quaternion.set(q.x, q.y, q.z, q.w);
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Crane.h" %}
```cpp
UCLASS()
class ACrane : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(meta = (Position)) FVector Tip = FVector::ZeroVector;
	UPROPERTY(meta = (Rotation)) FQuat Turn = FQuat::Identity;
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Hook;

	ACrane()
	{
		Hook = CreateDefaultSubobject<USceneComponent>(TEXT("Hook"));
		Hook->SetupAttachment(RootComponent);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		Hook->SetRelativeLocationAndRotation(Tip, Turn);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Read the field directly each frame, as here. Smoothing of your own on top would make the hook lag.

## Teleport without easing

Tell the match that it is a jump, so it shows at once. See [Teleporting](../spawning.md#teleporting).

{% tabs %}
{% tab title="Unity" %}
```csharp
entity.Snap();
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
Simulated.snap(self)
```

You can also snap another node or one field: `Simulated.snap(other)`, `Simulated.snap(field)`.
{% endtab %}
{% tab title="Godot C#" %}
```csharp
Entity.Snap();
```
{% endtab %}
{% tab title="Three.js" %}
```ts
this.snap();
```
{% endtab %}
{% tab title="Unreal" %}
Call `TeleportTo`.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* **A position** can be a floating-point number or a vector. **A rotation** can be a quaternion, or an angle in radians.
* **Only the mark counts,** not the field's name. Unmarked numbers blend between ticks too, but jump when they are corrected.
* **How fast?** The error on screen halves every 75 ms.
* **With sharding or a prediction range,** the first marked position can also decide where the object is. If you mark a local offset, such as the crane's tip, mark the object's world position before it.
{% endtab %}
{% tab title="Unreal" %}
* **A position** can be an `FVector`, an `FVector2D` or a `float`. **A rotation** is an `FQuat`.
* **Only the mark counts,** not the field's name.
* **Softer or sharper?** Call `SetCorrectionSmoothing` on `UPurrMatch`. `1` is the default, `2` takes twice as long, and `0` jumps at once.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **A `[Verified]` component or singleton** in a view blends between confirmed ticks, and has no error to ease.
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](../views.md): the other ways to show things.
* [Moving bodies](../../world/physics/moving-bodies.md): move an object with physics.
