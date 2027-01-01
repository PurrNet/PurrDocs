---
description: Make 3D bodies that fall, collide and push each other, the same way on every machine.
---

# Physics

Use your engine's 3D bodies and colliders as you always do. Cheetah simulates them the same way on every machine, so you write no networking code for them.

Making a 2D game? Read [2D physics](../physics-2d/README.md) instead.

## Make a crate that falls

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/1JigD9rcuPI" when="available" %}

1. Create a floor: any object with a collider. A collider without a body is scenery, so it never falls.
2. Create a cube above it.
3. On the cube, choose **Add Component > PurrNet Cheetah > Purr Rigidbody**. It has the same fields and members as Unity's `Rigidbody`, but it is part of the match.
4. Press **Play**. The crate falls and lands on the floor.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In your main scene:

1. Add a `StaticBody3D` for the floor, with a `CollisionShape3D` child.
2. Add a `RigidBody3D` above it, also with a `CollisionShape3D` child.
3. Press **F5**. The crate falls and lands on the floor.
{% endtab %}
{% tab title="Three.js" %}
`defineEntity` puts a body and its colliders on an object. This makes a floor, and a crate that falls onto it:

{% code title="level.ts" %}
```ts
import {
    defineEntity, Events, on, Physics3D, Simulated, Vec3,
} from "@purrnet/cheetah";
import { CrateState } from "./crate.js";

export const Floor = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(40, 1, 40) }),
});

export const Crate = defineEntity({
    crate: CrateState,
    body: new Physics3D.Body({ mass: 1 }),
    box: new Physics3D.BoxCollider({ size: new Vec3(1, 1, 1) }),
});

export class Level extends Simulated {
    @on(Events.Started) static build() {
        Floor.spawn({ position: new Vec3(0, -0.5, 0) });
        Crate.spawn({ position: new Vec3(0, 4, 0) });
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
A **Purr Body** takes the place of **Simulate Physics**. The crate gets one in its constructor:

{% code title="Crate.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Components/BoxComponent.h"
#include "Crate.generated.h"

UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;

	ACrate()
	{
		auto* Box = CreateDefaultSubobject<UBoxComponent>(TEXT("Box"));
		Box->SetBoxExtent(FVector(50));
		Box->SetCollisionProfileName(TEXT("BlockAllDynamic"));
		RootComponent = Box;
		Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
	}

	SIMULATE() void Jump()
	{
		if (Input::WasKeyJustPressed(EKeys::SpaceBar))
			Body->AddImpulse(FVector(0, 0, 500), true);
	}
};
```
{% endcode %}

1. Make a Blueprint of it, and give it a mesh.
2. Put it above a floor in your level. Everything in the level that blocks is scenery.
3. Press **Play**. The crate falls and lands on the floor.

In a Blueprint class, use **Add > Purr Body** instead.
{% endtab %}
{% endtabs %}

## Make it jump

{% tabs %}
{% tab title="Unity" %}
Add this script to the crate. It jumps when its owner presses Space:

```csharp
public class Crate : SimulatedIdentity
{
    PurrRigidbody rb;

    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void Jump()
    {
        if (Input.GetKeyDown(KeyCode.Space))
            rb.AddForce(Vector3.up * 5, ForceMode.Impulse);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Attach this script to the `RigidBody3D`. It jumps when its owner presses Space:

{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedRigidBody3D


#@simulate
func _jump(_delta: float) -> void:
	if Input.is_action_just_pressed("ui_accept"):
		apply_central_impulse(Vector3.UP * 5.0)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to the `RigidBody3D`. It jumps when its owner presses Space:

{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedRigidBody3D
{
    [Simulate]
    void Jump()
    {
        if (Input.IsActionJustPressed("ui_accept"))
            ApplyCentralImpulse(Vector3.Up * 5);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
This is the `CrateState` of the crate above. It jumps when its owner presses Space:

{% code title="crate.ts" %}
```ts
import {
    Input, Physics3D, simulate, Simulated, Vec3, type Devices,
} from "@purrnet/cheetah";

export class Controls extends Input {
    jump = false;

    sample(devices: Devices) {
        this.jump = devices.keyboard.space.down;
    }
}

export class CrateState extends Simulated {
    @simulate jump(body: Physics3D.Body, controls: Controls) {
        if (controls.jump) body.impulse = new Vec3(0, 5, 0);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
The crate above already jumps when its owner presses Space. That is its `Jump` method. With `true`, the impulse is a change of speed, whatever the crate weighs.
{% endtab %}
{% endtabs %}

It also jumps in the air. To allow only one jump, [check for the ground](queries.md) first.

## Good to know

* **The match has its own physics.** Your engine's physics can give a different result on each machine, so Cheetah simulates your bodies with Box3D. Weight, friction and stacking feel close to your engine's, but not equal. See [Differences from your engine](differences.md).
{% tabs %}
{% tab title="Unity" %}
* **Keep your colliders and Physics Materials as they are.** For bodies and joints, use the ones under **PurrNet Cheetah**. You can [convert the ones you have](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click.
* **A Unity `Rigidbody` isn't part of the match.** Use one for things that only this player sees, such as debris.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **A script on a body extends its simulated version:** `SimulatedRigidBody3D`, `SimulatedAnimatableBody3D`, `SimulatedCharacterBody3D` or `SimulatedArea3D`.
* **Nodes without a script work too.** Every `StaticBody3D`, `AnimatableBody3D` and `RigidBody3D` in your main scene is part of the match.
* **A game has 3D physics or 2D physics,** not both.
{% endtab %}
{% tab title="Three.js" %}
* **Your renderer shows the bodies.** `@purrnet/three` moves each entity's model to its body every frame.
* **A game has `Physics3D` or `Physics2D`,** not both.
{% endtab %}
{% tab title="Unreal" %}
* **Leave Simulate Physics off** on the components of a simulated Actor.
* **The settings and functions of a Purr Body** are listed in [Physics in Unreal](../../unreal/physics.md).
{% endtab %}
{% endtabs %}

## Next

* [Push and move bodies](moving-bodies.md): forces, speeds and moving platforms.
* [Collisions and triggers](touches.md): react when things touch.
* [Raycasts and queries](queries.md): check for the ground, or find who is near.
* [Characters](character.md): make a player that walks and jumps.
