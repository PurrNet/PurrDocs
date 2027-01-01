---
description: Keep a model smooth on screen when you place it yourself from a field of the match.
---

# Smooth a model you place yourself

When your machine guessed wrong, an object has to move to its right place. Cheetah moves it there smoothly, so you don't see a jump. For simulated objects and physics bodies, you don't have to do anything.

Do you place a model yourself, from a field of the match? Then mark the field as a position or a rotation. In this crane, the match knows where the tip is, and the hook follows it:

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

#@position
var tip := Vector3.ZERO
#@rotation
var turn := Quaternion.IDENTITY


func _process(_delta: float) -> void:
	var hook := $Hook as Node3D
	hook.position = tip
	hook.quaternion = turn
```
{% endcode %}

Write each mark on the line above its field.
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

Read the field every frame, as here. Don't smooth it yourself too, or the hook lags behind.

## Teleport without smoothing

When you move the object somewhere else on purpose, say so in your simulated code. See [Teleport](../spawning/teleporting.md).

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

You can also do it for another node, or for one field: `Simulated.snap(other)`, `Simulated.snap(field)`.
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
* **A number without a mark** is smooth between ticks too, but it jumps after a wrong guess.
* **To make corrections softer or faster,** change the [correction smoothing](../../multiplayer/settings/prediction.md#make-corrections-softer).
* **Do you use a [prediction range](../../multiplayer/settings/prediction.md#predict-only-what-is-near)?** The first marked position says where the object is. If you mark something inside the object, like the crane's tip, mark the object's own position before it.
{% endtab %}
{% tab title="Unreal" %}
* **A position** can be an `FVector`, an `FVector2D` or a `float`. **A rotation** is an `FQuat`.
* **To make corrections softer or faster,** change the [correction smoothing](../../multiplayer/settings/prediction.md#make-corrections-softer).
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](../views.md): the other ways to show things.
* [Push and move bodies](../../world/physics/moving-bodies.md): move an object with physics.
