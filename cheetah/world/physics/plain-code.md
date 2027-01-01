---
description: Read a 3D body's speed or place from a HUD, a camera or another script that isn't simulated.
---

# Physics outside simulated code

A HUD or a camera can show what the match's bodies do. It can read them, but it can't change them. Change bodies in [simulated code](moving-bodies.md).

## Show a body's speed

{% tabs %}
{% tab title="Unity" %}
Read the `PurrRigidbody` from any script:

```csharp
public class Speedometer : MonoBehaviour
{
    public PurrRigidbody car;
    public UnityEngine.UI.Text label;

    void Update() =>
        label.text = $"{car.linearVelocity.magnitude:0} m/s";
}
```

| On | You can read |
|---|---|
| `PurrRigidbody` | `position`, `rotation`, `linearVelocity`, `angularVelocity`, `mass`, `centerOfMass`, `isKinematic`, `useGravity`, the dampings, `IsSleeping()` |
| `PurrCharacterController` | `isGrounded`, `velocity`, `collisionFlags` |
| `PurrWheelCollider` | `rpm`, `GetGroundHit` and its other members |
| A 3D joint | `currentForce`, `currentTorque`, and `angle` and `velocity` of a hinge |

If a plain script sets one of these, nothing changes, and the Console tells you what to write instead.

## Use Unity's own physics

Unity's own physics keeps running. A Unity `Rigidbody` is good for things that only this player sees, such as debris or a ragdoll. It lands on the level, and passes through the bodies of the match.

To let it hit those bodies too, or to find them with a plain `Physics.Raycast`, such as a mouse ray in `Update`, set **Physics Mirror** on the runner:

| Physics Mirror | What Unity's physics sees | Cost |
|---|---|---|
| **Off** (the default) | Only the level | None |
| **When Asked** | Everything | Only in a frame with a query |
| **Every Frame** | Everything. Use it for the Physics Debugger | In every frame where something moved |

## Good to know

* **`OnCollisionEnter` in a plain script** runs only when a Unity `Rigidbody` touches the object. For touches of the match, use the marked messages in [Collisions and triggers](touches.md).
* **With the mirror on, the match's bodies are static to Unity.** Debris that rests on one isn't carried along.
* **With the mirror off,** a plain script can't read the `bounds` of a simulated body's collider. A wall that your simulated code turns off still stops debris.
* **Choose the mirror before the match starts.** A change only reaches objects that are shown after it.
{% endtab %}
{% tab title="Godot" %}
Copy the value into a field in simulated code:

{% code title="car.gd" %}
```gdscript
class_name Car
extends SimulatedRigidBody3D

var speed := 0.0


#@simulate
func _measure(_delta: float) -> void:
	speed = linear_velocity.length()
```
{% endcode %}

Then read the field in the HUD:

{% code title="speedometer.gd" %}
```gdscript
extends Label

@export var car: Car


func _process(_delta: float) -> void:
	text = "%.1f m/s" % car.speed
```
{% endcode %}

Don't read `linear_velocity`, `velocity` or `is_on_floor()` in the HUD itself. Godot answers there, not the match, so a moving ball can report a speed of zero. Where the build notices this, you get PGD0115.
{% endtab %}
{% tab title="Godot C#" %}
Copy the value into a field in simulated code:

{% code title="Car.cs" %}
```csharp
public partial class Car : SimulatedRigidBody3D
{
    public float Speed;

    [Simulate]
    void Measure() => Speed = LinearVelocity.Length();
}
```
{% endcode %}

Then read the field in the HUD:

{% code title="Speedometer.cs" %}
```csharp
public partial class Speedometer : Label
{
    [Export] public Car Car;

    public override void _Process(double delta) =>
        Text = $"{Car.Speed:0.0} m/s";
}
```
{% endcode %}

Don't read `LinearVelocity`, `Velocity` or `IsOnFloor()` in the HUD itself. Godot answers there, not the match, so a moving ball can report a speed of zero. Where the build notices this, you get PGC0010.
{% endtab %}
{% tab title="Three.js" %}
`@purrnet/three` already moves each model with its body. For a speed on a HUD, or anything else that only this machine shows, use a [view](../../simulated-code/views.md).
{% endtab %}
{% tab title="Unreal" %}
`Tick` can read an Actor's place and a [wheel](wheels.md#show-it-on-a-dashboard). Copy a body's speed into a `UPROPERTY` in simulated code, and show that:

{% code title="Ball.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Ball.generated.h"

UCLASS()
class ABall : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY(BlueprintReadOnly) float Speed = 0;

	SIMULATE() void Measure()
	{
		Speed = Body->GetPhysicsLinearVelocity().Size();
	}
};
```
{% endcode %}

A widget can then read `Speed`.

## Use Unreal's own collision

Your simulated Actors keep Unreal's own collision too. Your own `LineTraceSingleByChannel`, `OnClicked`, `OnComponentBeginOverlap` and a ragdoll still meet them.

Unreal moves that collision with every Actor, which costs time. If your game only asks the match, turn it off in **Project Settings > Plugins > PurrNet Cheetah > Unreal Collision**. The match stays the same. To keep the collision of one Actor, turn it on again in its `BeginPlay`:

```cpp
Mesh->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
```

**To find what is under the cursor,** use `Input::GetHitResultUnderCursor` in simulated code. It asks the match, so it needs no Unreal collision.
{% endtab %}
{% endtabs %}

## Next

* [Show the match on screen](../../simulated-code/views.md): everything that only this machine shows.
* [Differences from your engine](differences.md): where the match behaves differently.
