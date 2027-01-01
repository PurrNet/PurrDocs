---
description: Add 3D bodies, choose their shape, and change a collider while the game runs.
---

# Bodies and colliders

A *body* is what physics moves. Its *colliders* give it a shape.

## Choose a kind of body

| Kind | What moves it | Use it for |
|---|---|---|
| **Dynamic** | Gravity and pushes | Crates, balls, barrels |
| **Kinematic** | Only your code. It pushes dynamic bodies | Lifts, moving platforms, doors |
| **Static** | Nothing | Floors, walls |

A collider can also be a **trigger**: bodies pass through it, and your code can [react to that](touches.md). Use one for a coin or a finish line.

## Add a body

{% tabs %}
{% tab title="Unity" %}
1. Add a collider to the object, such as a `BoxCollider`.
2. Choose **Add Component > PurrNet Cheetah > Purr Rigidbody**.
3. For a kinematic body, tick **Is Kinematic**.

Floors and walls only need the collider. A `MeshCollider` on a body that moves needs **Convex** ticked.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Attach a script that extends one of these, and add `CollisionShape3D` children:

| Extend | Use it for |
|---|---|
| `SimulatedRigidBody3D` | A dynamic body: crates, balls |
| `SimulatedAnimatableBody3D` | A kinematic body: lifts, moving platforms, doors |
| `SimulatedCharacterBody3D` | A [character](character.md) |
| `SimulatedArea3D` | A trigger: coins, goals |

For floors and walls, use a `StaticBody3D` without a script. Only a `StaticBody3D` can have a concave shape or a height map.
{% endtab %}
{% tab title="Three.js" %}
Give the object a `Physics3D.Body` and one or more colliders:

```ts
import { defineEntity, Physics3D, Vec3 } from "@purrnet/cheetah";

export const Ball = defineEntity({
    body: new Physics3D.Body({ type: "dynamic", mass: 1 }),
    sphere: new Physics3D.SphereCollider({ radius: 0.5, bounce: 0.6 }),
});

export const Wall = defineEntity({
    body: new Physics3D.Body({ type: "static" }),
    box: new Physics3D.BoxCollider({ size: new Vec3(10, 4, 0.5) }),
});
```

`type` can also be `"kinematic"`. For a trigger, set `trigger: true` on the collider.

| Collider | Its shape |
|---|---|
| `BoxCollider` | `size`: its whole width, height and depth |
| `SphereCollider` | `radius` |
| `CapsuleCollider` | `radius` and `height`. It stands along y |
| `HullCollider` | The convex hull around its `vertices` |
| `MeshCollider` | Triangles, from `vertices` and `indices`. Only for a static body |

Each has an `offset`, so you can build a body from several.
{% endtab %}
{% tab title="Unreal" %}
1. Give a simulated Actor some collision: a Box, Sphere or Capsule Collision, or a Static Mesh with simple collision.
2. Choose **Add > Purr Body**.
3. Set its **Type** to **Dynamic** or **Kinematic**.

Floors and walls need nothing: everything in the level that blocks is static. A component that only overlaps is a trigger.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Convert objects that use Unity's physics

* **Many objects:** select them in the Hierarchy, right-click and choose **PurrNet Cheetah > Make Bodies Simulated**. It also converts everything under them.
* **One component:** right-click the `Rigidbody`, the joint or the `WheelCollider` in the Inspector, and choose **Make Simulated**.

Each one becomes Cheetah's version of it, with the same values. Undo brings the old ones back. A script's `public Rigidbody target;` ends up empty: change it to `public PurrRigidbody target;` and set it again.
{% endtab %}
{% endtabs %}

## Change a collider while the game runs

{% tabs %}
{% tab title="Unity" %}
This character crouches while its owner holds C:

```csharp
public class Croucher : SimulatedIdentity
{
    CapsuleCollider body;

    void Awake() => body = GetComponent<CapsuleCollider>();

    [Simulate]
    void Crouch()
    {
        bool down = Input.GetKey(KeyCode.C);
        body.height = down ? 1 : 2;
        // Keep the feet in place
        body.center = new Vector3(0, down ? -0.5f : 0, 0);
    }
}
```

| Write | What it does |
|---|---|
| `box.size`, `sphere.radius`, `capsule.height` | Resizes it |
| `box.center` | Moves it on its body |
| `collider.enabled = false` | Turns it off. Nothing touches it, and no query finds it |
| `collider.isTrigger = true` | Lets bodies pass through it |
| `transform.localScale` | Resizes all colliders of the object |

They work on your own colliders and on another object's.
{% endtab %}
{% tab title="Godot" %}
This character crouches while its owner holds Down:

{% code title="croucher.gd" %}
```gdscript
class_name Croucher
extends SimulatedCharacterBody3D

@onready var body: CollisionShape3D = $Body   # a CapsuleShape3D


#@simulate
func _crouch(_delta: float) -> void:
	var down := Input.is_action_pressed("ui_down")
	body.shape.height = 1.0 if down else 2.0
	body.position.y = -0.5 if down else 0.0   # keep the feet in place
```
{% endcode %}

| Write | What it does |
|---|---|
| `box.shape.size`, `ball.shape.radius` | Resizes it |
| `box.position` | Moves it on its body |
| `box.disabled = true` | Turns it off. Nothing touches it, and no query finds it |

To change another body's shape, drop its node on an exported field.

Nodes that share a shape resource are resized together, as always in Godot. For a shape per copy, tick **Resource > Local to Scene**.
{% endtab %}
{% tab title="Godot C#" %}
This character crouches while its owner holds Down:

{% code title="Croucher.cs" %}
```csharp
public partial class Croucher : SimulatedCharacterBody3D
{
    [Export] public CollisionShape3D Body;   // a CapsuleShape3D

    [Simulate]
    void Crouch()
    {
        bool down = Input.IsActionPressed("ui_down");
        ((CapsuleShape3D)Body.Shape).Height = down ? 1f : 2f;
        // Keep the feet in place
        Body.Position = new Vector3(0f, down ? -0.5f : 0f, 0f);
    }
}
```
{% endcode %}

| Write | What it does |
|---|---|
| `Size` of a box, `Radius` of a sphere | Resizes it |
| `Body.Position` | Moves it on its body |
| `Body.Disabled = true` | Turns it off. Nothing touches it, and no query finds it |

To change another body's shape, drop its node on an exported field.

Nodes that share a shape resource are resized together, as always in Godot. For a shape per copy, tick **Resource > Local to Scene**.
{% endtab %}
{% tab title="Three.js" %}
Take the collider as a parameter. This character crouches while its owner holds C:

```ts
import {
    Input, Physics3D, simulate, Simulated, Vec3, type Devices,
} from "@purrnet/cheetah";

export class CrouchKey extends Input {
    down = false;

    sample(devices: Devices) {
        this.down = devices.keyboard.c.pressed;
    }
}

export class Croucher extends Simulated {
    @simulate crouch(body: Physics3D.CapsuleCollider, key: CrouchKey) {
        body.height = key.down ? 1 : 2;
        // Keep the feet in place
        body.offset = new Vec3(0, key.down ? -0.5 : 0, 0);
    }
}
```

* **To turn a collider off,** set `body.enabled = false`. Nothing touches it, and no query finds it.
* **Set a `Vec3` as a whole:** `box.size = new Vec3(1, 2, 1)`, not `box.size.y = 2`.
* **Another object's colliders** work too: `for (const vault of BankVault.findAll()) vault.door.enabled = false;`
{% endtab %}
{% tab title="Unreal" %}
Name the component in a `UPROPERTY`. This Actor crouches while its owner holds C:

{% code title="Croucher.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Components/CapsuleComponent.h"
#include "Croucher.generated.h"

UCLASS()
class ACroucher : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// Attached to the Actor's root
	UPROPERTY(VisibleAnywhere) TObjectPtr<UCapsuleComponent> Pill;

	SIMULATE(WithOwner) void Crouch()
	{
		const bool bDown = Input::IsKeyDown(EKeys::C);
		Pill->SetCapsuleHalfHeight(bDown ? 45 : 90);
		// Keep the feet in place
		Pill->SetRelativeLocation(FVector(0, 0, bDown ? -45 : 0));
	}
};
```
{% endcode %}

| Write | What it does |
|---|---|
| `SetBoxExtent`, `SetSphereRadius`, `SetCapsuleSize` | Resizes it |
| `SetRelativeLocation` | Moves it on its Actor |
| `SetCollisionEnabled(ECollisionEnabled::NoCollision)` | Turns it off. Nothing touches it, and no trace finds it |
| `SetActorEnableCollision(false)` | Turns the whole Actor's collision off |

A character with [Purr Character Movement](../../unreal/physics/character-movement.md) has its own `Crouch()`.
{% endtab %}
{% endtabs %}

## Good to know

* **Colliders on child objects are parts of the same body.** The body turns the way its solid colliders make it.
* **A collider that grows pushes the body out of what it touches.** Check for a ceiling before a character stands up. A [query](queries.md) does that.
{% tabs %}
{% tab title="Unity" %}
* **A Unity `Rigidbody` isn't part of the match,** and neither is anything under it. Use one for debris or a ragdoll that each player sees differently.
* **To keep a collider out of the match,** add **PurrNet Cheetah > Unity Only Physics** to its object. That is useful for a plane that only the mouse needs.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Bodies follow the node they're under,** except a `RigidBody3D` or a `CharacterBody3D`, which move by themselves. A wall under a pivot turns with it.
* **An `Area3D` without a script** is only part of the match if a field of a simulated script points to it.
{% endtab %}
{% tab title="Three.js" %}
* **Set a `mass`.** Without one, a body weighs what its colliders weigh, and their `density` is 1000: a 1 meter box weighs a ton.
{% endtab %}
{% tab title="Unreal" %}
* **A simulated Actor with collision and no Purr Body** is kinematic if its root is Movable, and static if it isn't.
{% endtab %}
{% endtabs %}

## Next

* [Body and collider settings](bodies-and-colliders/details.md): what each setting does in the match, and what isn't supported.
* [Push and move bodies](moving-bodies.md): move what you set up.
* [Collisions and triggers](touches.md): run code when bodies touch.
* [Layers](layers.md): choose which bodies touch each other.
