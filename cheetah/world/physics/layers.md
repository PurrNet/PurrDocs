---
description: Choose which 3D objects collide, and move an object to another layer while the game runs.
---

# Layers

Layers decide what collides and what passes through each other. They work as in your engine, and your code can change them during the match.

## Choose what collides

{% tabs %}
{% tab title="Unity" %}
1. Set each object's **Layer** at the top of the Inspector.
2. In **Project Settings > Physics**, tick which layers collide in the **Layer Collision Matrix**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set these on each body:

* **Collision Layer:** the layers it is on.
* **Collision Mask:** the layers it collides with.

Two rigid bodies collide if either one's mask has the other's layer. A character and an area only use their own mask.

The mask of a `StaticBody3D` or an `AnimatableBody3D` stops nobody. Put the floor's layer in the mask of the body that falls.
{% endtab %}
{% tab title="Three.js" %}
Set `layer` and `mask` on the body. Both are bits, so layer 1 is `1`, layer 2 is `2` and layer 3 is `4`. This spirit falls through the floor:

```ts
import { defineEntity, Physics3D, Vec3 } from "@purrnet/cheetah";

const SOLID = 1, SPIRIT = 2;

export const Ground = defineEntity({
    body: new Physics3D.Body({ type: "static", layer: SOLID, mask: SOLID }),
    box: new Physics3D.BoxCollider({ size: new Vec3(60, 1, 60) }),
});

export const Spirit = defineEntity({
    body: new Physics3D.Body({ layer: SPIRIT, mask: SPIRIT }),
    box: new Physics3D.BoxCollider(),
});
```

Two bodies collide if **each** one's mask has the other's layer. Without a mask, a body collides with every layer.
{% endtab %}
{% tab title="Unreal" %}
Use Collision Presets as you always do. A component's **Object Type** is its layer, and its **Collision Responses** say what it collides with. Two bodies stop each other if each blocks the other's type.

The first 16 object and trace channels that your project adds work too.
{% endtab %}
{% endtabs %}

## Change a layer during the match

{% tabs %}
{% tab title="Unity" %}
When this player's health runs out, they become a ghost that walks through the others:

```csharp
public class Ghost : SimulatedIdentity
{
    public int health = 3;

    [Simulate]
    void Die()
    {
        if (health <= 0)
            gameObject.layer = LayerMask.NameToLayer("Ghost");
    }
}
```

All colliders of the object move to the new layer. You can also set the layer of another object.
{% endtab %}
{% tab title="Godot" %}
When this player's health runs out, they become a ghost that passes through layer 1:

{% code title="ghost.gd" %}
```gdscript
class_name Ghost
extends SimulatedRigidBody3D

var health := 3


#@simulate
func _die(_delta: float) -> void:
	if health <= 0:
		collision_layer = 2
		set_collision_mask_value(1, false)
```
{% endcode %}

Change a body's layers in its own script, and write the numbers directly in the code. Any other way gives an error (`PGD0090`).
{% endtab %}
{% tab title="Godot C#" %}
When this player's health runs out, they become a ghost that passes through layer 1:

{% code title="Ghost.cs" %}
```csharp
public partial class Ghost : SimulatedRigidBody3D
{
    public int Health = 3;

    [Simulate]
    void Die()
    {
        if (Health > 0) return;
        CollisionLayer = 2;
        SetCollisionMaskValue(1, false);
    }
}
```
{% endcode %}

Change a body's layers in its own class, and write the numbers directly in the code. Any other way gives an error (`PGC0003`).
{% endtab %}
{% tab title="Three.js" %}
When this player's health runs out, they become a ghost that passes through the others:

```ts
import { Physics3D, simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class Ghost extends Simulated {
    health: i32 = 3;

    @simulate die(body: Physics3D.Body) {
        if (this.health <= 0) body.layer = 2;
    }
}
```

All colliders of the body move to the new layer.
{% endtab %}
{% tab title="Unreal" %}
When this player's health runs out, they become a ghost that walks through the others:

{% code title="Ghost.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Ghost.generated.h"

UCLASS()
class AGhost : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() int32 Health = 3;

	SIMULATE() void Die()
	{
		if (Health <= 0)
			Body->SetCollisionResponseToChannel(ECC_Pawn, ECR_Ignore);
	}
};
```
{% endcode %}

It changes all collision components of the Actor. `SetCollisionResponseToAllChannels` and `SetCollisionObjectType` work too.
{% endtab %}
{% endtabs %}

## Use a mask in a query

{% tabs %}
{% tab title="Unity" %}
Give your script a `LayerMask` field, pick the layers in the Inspector, and pass it to the query:

```csharp
public class Swimmer : SimulatedIdentity
{
    public LayerMask water;
    public bool swimming;

    [Simulate]
    void Look() =>
        swimming = Physics.CheckSphere(transform.position, 0.5f, water);
}
```

`LayerMask.GetMask("Ground", "Water")` makes a mask from names.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set the **Collision Mask** of a `RayCast3D`, or the `collision_mask` of a [query](queries.md).
{% endtab %}
{% tab title="Three.js" %}
Pass a `mask` as an option: `Physics3D.raycast(from, to, { mask: 1 })`. See [Raycasts and queries](queries.md).
{% endtab %}
{% tab title="Unreal" %}
Give the trace a channel, such as `ECC_Pawn`. See [Raycasts and queries](queries.md).
{% endtab %}
{% endtabs %}

## Good to know

* **A change counts from the next physics step.** A query before that step still finds the object on its old layer.
{% tabs %}
{% tab title="Unity" %}
* **Set a layer on its own line:** `gameObject.layer = ...`, not inside another expression.
* **Write layer names in the code,** or keep them in a `const string`. Names that your code puts together while the game runs don't work. For a layer you pick in the Inspector, use a `LayerMask`.
* **The Layer Collision Matrix can't change** during the match, so `Physics.IgnoreLayerCollision` isn't available. Move the object to another layer instead.
* **Include Layers and Exclude Layers** of a single collider aren't supported.
{% endtab %}
{% tab title="Godot C#" %}
* **Leave `CollideWithAreas` out of queries that only need solid bodies.** In a game where an area's mask is 0 or changes, writing it can make some contacts between solid bodies less exact.
{% endtab %}
{% tab title="Unreal" %}
* **A component set to Query Only** never stops a body, whatever its responses are.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): use a mask to choose what a query hits.
* [Collisions and triggers](touches.md): run code when bodies touch.
* [Bodies and colliders](bodies-and-colliders.md#change-a-collider-while-the-game-runs): turn a collider off.
