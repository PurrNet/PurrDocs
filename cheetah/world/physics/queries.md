---
description: Cast rays and shapes in 3D, check for the ground, and find what is near, with the same answer on every machine.
---

# Raycasts and queries

Ask the physics what is where: is the player on the ground, what does this shot hit, who is near this bomb?

## Cast a ray

{% tabs %}
{% tab title="Unity" %}
Use `Physics` in a `[Simulate]` method as you always do. This character jumps only when there is ground below it:

```csharp
public class Jumper : SimulatedIdentity
{
    public LayerMask ground;
    PurrRigidbody rb;

    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void Jump()
    {
        if (!Input.GetKeyDown(KeyCode.Space)) return;
        if (Physics.Raycast(rb.position, Vector3.down, 1.1f, ground))
            rb.AddForce(Vector3.up * 5, ForceMode.Impulse);
    }
}
```

With an `out RaycastHit hit`, you also get `hit.point`, `hit.normal`, `hit.distance` and `hit.collider.GetComponent<Enemy>()`.
{% endtab %}
{% tab title="Godot" %}
Add a `RayCast3D` under the object, and export a field for it. This character jumps only when there is ground below it:

{% code title="jumper.gd" %}
```gdscript
class_name Jumper
extends SimulatedRigidBody3D

@export var ground_ray: RayCast3D


#@simulate
func _jump(_delta: float) -> void:
	if not Input.is_action_just_pressed("ui_accept"):
		return
	if ground_ray.is_colliding():
		apply_central_impulse(Vector3.UP * 5.0)
```
{% endcode %}

`get_collider()`, `get_collision_point()` and `get_collision_normal()` work too. The ray looks once after each tick's physics. If you moved the object since, call `force_raycast_update()` first.
{% endtab %}
{% tab title="Godot C#" %}
Add a `RayCast3D` under the object, and export a field for it. This character jumps only when there is ground below it:

{% code title="Jumper.cs" %}
```csharp
public partial class Jumper : SimulatedRigidBody3D
{
    [Export] public RayCast3D GroundRay;

    [Simulate]
    void Jump()
    {
        if (!Input.IsActionJustPressed("ui_accept")) return;
        if (GroundRay.IsColliding())
            ApplyCentralImpulse(Vector3.Up * 5f);
    }
}
```
{% endcode %}

`GetCollider()`, `GetCollisionPoint()` and `GetCollisionNormal()` work too. The ray looks once after each tick's physics. If you moved the object since, call `ForceRaycastUpdate()` first.
{% endtab %}
{% tab title="Three.js" %}
This character jumps only when there is ground below it:

```ts
import { Physics3D, simulate, Simulated, Vec3 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class JumperState extends Simulated {
    @simulate jump(body: Physics3D.Body, controls: Controls) {
        const from = body.position;
        const to = from.add(new Vec3(0, -1.1, 0));
        const hit = Physics3D.raycast(from, to, { ignore: this });
        if (hit !== null && controls.jump) body.velocity = new Vec3(0, 5, 0);
    }
}
```

`Controls` is your [input class](../input/README.md). `ignore: this` keeps the ray from hitting the character itself. A hit has `entity`, `point`, `normal` and `fraction`, how far along the ray it is. `raycast` gives `null` when it hits nothing.
{% endtab %}
{% tab title="Unreal" %}
Use `Match::LineTrace` in a `SIMULATE` method. This character jumps only when there is ground below it:

{% code title="Jumper.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrBody.h"
#include "Jumper.generated.h"

UCLASS()
class AJumper : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;

	SIMULATE(WithOwner) void Jump()
	{
		const FVector At = GetActorLocation();
		const FVector Below = At - FVector(0, 0, 110);
		FHitResult Hit;
		const bool bGrounded = Match::LineTrace(Hit, At, Below, this);
		if (bGrounded && Input::WasKeyJustPressed(EKeys::SpaceBar))
			Body->AddImpulse(FVector(0, 0, 500), true);
	}
};
```
{% endcode %}

The last argument leaves out an Actor. For several, write `{this, Shield}`. `Hit` has what Unreal's has, such as `ImpactPoint`, `ImpactNormal` and `Distance`. `Hit.GetActor()` is `nullptr` for scenery.
{% endtab %}
{% endtabs %}

## Find what is near

{% tabs %}
{% tab title="Unity" %}
This sensor counts the units within 2 meters:

```csharp
public class Sensor : SimulatedIdentity
{
    public LayerMask units;
    public int near;

    [Simulate]
    void Look()
    {
        near = 0;
        var here = transform.position;
        foreach (var unit in Physics.OverlapSphere(here, 2, units))
            if (unit.gameObject != gameObject) near += 1;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Make a shape in the function, and ask what it overlaps. This sensor counts the bodies on layer 3 within 2 meters:

{% code title="sensor.gd" %}
```gdscript
class_name Sensor
extends SimulatedRigidBody3D

var near := 0


#@simulate
func _look(_delta: float) -> void:
	var ball := SphereShape3D.new()
	ball.radius = 2.0
	var query := PhysicsShapeQueryParameters3D.new()
	query.shape = ball
	query.transform = global_transform
	query.collision_mask = 4
	query.exclude = [self]
	var found := get_world_3d().direct_space_state.intersect_shape(query)
	near = found.size()
```
{% endcode %}

The `collider` of each item is the node.
{% endtab %}
{% tab title="Godot C#" %}
Make a shape in the method, and ask what it overlaps. This sensor counts the bodies on layer 3 within 2 meters:

{% code title="Sensor.cs" %}
```csharp
public partial class Sensor : SimulatedRigidBody3D
{
    public int Near;

    [Simulate]
    void Look()
    {
        var space = GetWorld3D().DirectSpaceState;
        var query = new PhysicsShapeQueryParameters3D
        {
            Shape = new SphereShape3D { Radius = 2f },
            Transform = GlobalTransform,
            CollisionMask = 4,
            Exclude = new Godot.Collections.Array<Rid> { GetRid() },
        };
        Near = space.IntersectShape(query).Count;
    }
}
```
{% endcode %}

The `["collider"]` of each item is the node.
{% endtab %}
{% tab title="Three.js" %}
This sensor counts the entities within 2 meters:

```ts
import {
    Physics3D, simulate, Simulated, type i32,
} from "@purrnet/cheetah";

export class Sensor extends Simulated {
    near: i32 = 0;

    @simulate look(body: Physics3D.Body) {
        const ball = new Physics3D.SphereCollider({ radius: 2 });
        this.near = Physics3D.overlap(ball, body.position).length - 1;
    }
}
```

The `- 1` leaves out the sensor itself.
{% endtab %}
{% tab title="Unreal" %}
The type of the array decides what you find. This sensor counts the crates within 2 meters:

{% code title="Sensor.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Crate.h"
#include "Simulated.h"
#include "Sensor.generated.h"

UCLASS()
class ASensor : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Near = 0;

	SIMULATE() void Look()
	{
		TArray<ACrate*> Found;
		Match::SphereOverlapActors(Found, GetActorLocation(), 200, this);
		Near = Found.Num();
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Choose a query

{% tabs %}
{% tab title="Unity" %}
| You want to know | Use |
|---|---|
| What a line hits | `Raycast`, `Linecast` |
| What a moving shape hits | `SphereCast`, `BoxCast`, `CapsuleCast` |
| What is at a place | `OverlapSphere`, `OverlapBox`, `OverlapCapsule` |
| Whether anything is there | `CheckSphere`, `CheckBox`, `CheckCapsule` |
| What your own body would hit | `rb.SweepTest(direction, out hit, distance)` |

The first two rows also have an `All` form that gives you everything they hit, such as `RaycastAll`.
{% endtab %}
{% tab title="Godot" %}
| You want to know | Use |
|---|---|
| What a line hits | A `RayCast3D`, or `intersect_ray` with `PhysicsRayQueryParameters3D` |
| What a shape overlaps | `intersect_shape` with `PhysicsShapeQueryParameters3D` |
| How far a shape can move | `cast_motion`, with the query's `motion` set |
| Whether your own body would hit something | `test_move(global_transform, motion)` |
| What your own body would hit | `move_and_collide(motion, true)` |
{% endtab %}
{% tab title="Godot C#" %}
| You want to know | Use |
|---|---|
| What a line hits | A `RayCast3D`, or `IntersectRay` with `PhysicsRayQueryParameters3D` |
| What a shape overlaps | `IntersectShape` with `PhysicsShapeQueryParameters3D` |
| How far a shape can move | `CastMotion`, with the query's `Motion` set |
| Whether your own body would hit something | `TestMove(GlobalTransform, motion)` |
| What your own body would hit | `MoveAndCollide(motion, testOnly: true)` |
{% endtab %}
{% tab title="Three.js" %}
| You want to know | Use |
|---|---|
| What a line hits | `Physics3D.raycast(from, to)`, `raycastAll` |
| What a moving shape hits | `Physics3D.cast(shape, from, to)`, `castAll` |
| What a shape overlaps | `Physics3D.overlap(shape, at)` |
| What is in a trigger now | `Physics3D.inside(entity)` |
| What a body would hit on its way | `Physics3D.sweep(body, way)`, `sweepAll` |

A shape is a box, sphere or capsule collider. The last argument is for options: `mask` picks the layers, and `ignore` leaves out one entity.
{% endtab %}
{% tab title="Unreal" %}
| You want to know | Use |
|---|---|
| What a line hits | `Match::LineTrace` |
| What a moving shape hits | `Match::SphereTrace`, `BoxTrace`, `CapsuleTrace` |
| Which Actors a shape overlaps | `Match::SphereOverlapActors`, `BoxOverlapActors`, `CapsuleOverlapActors` |
| What your own Actor would hit | `Match::ActorSweep(Hit, this, Start, End)` |

* The `Multi` form of a trace gives you everything on the way. The `ForObjects` form looks for kinds of object instead of a channel.
* In a Blueprint, use the nodes under **Cheetah > Match > Traces**.
{% endtab %}
{% endtabs %}

## Good to know

* **A query sees the world as the last physics step left it.** What moves in this tick shows in the next one.
{% tabs %}
{% tab title="Unity" %}
* **Ask in simulated code.** In `Update` or a button's method, `Physics` asks Unity's own physics, which [doesn't know the match's bodies](plain-code.md).
* **Queries hit triggers.** To pass through them, add `QueryTriggerInteraction.Ignore` to the call.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Ask in simulated code.** Elsewhere, Godot answers with its own physics, which doesn't know the match's bodies.
* **A ray doesn't hit areas,** or what it starts in. The ray's **Collide With Areas** and **Hit From Inside** change that.
* **To skip a body,** put it on a layer that the ray's mask leaves out. `add_exception()` and `ShapeCast3D` aren't available.
* **Make a query in the function that uses it,** not in a field. It costs nothing extra. To set a ray up once, use a `RayCast3D`.
{% endtab %}
{% tab title="Three.js" %}
* **A query passes through triggers.** To hit them too, add `includeSensors: true`.
{% endtab %}
{% tab title="Unreal" %}
* **Traces use the Visibility channel** if you name none, and the **Pawn** preset ignores it. To hit characters, add `ECC_Pawn` as the last argument.
* **Unreal's own traces** don't know the match. Use the `Match::` functions in simulated code.
* **A trace that starts inside a shape** passes through that shape.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* [More queries](queries/details.md): sweep a body, query without garbage, and what isn't available.
{% endtab %}
{% endtabs %}
* [Layers](layers.md): choose which colliders a query hits.
* [Hit what a player saw](hitting-what-a-player-saw.md): make a shot hit what the shooter aimed at.
