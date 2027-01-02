---
description: Cast rays and shapes in 2D, check for the ground, and find what is near, with the same answer on every machine.
---

# Raycasts and queries

Ask the physics what is where: is the player on the ground, what does this shot hit, who is near?

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Cast a ray

{% tabs %}
{% tab title="Unity" %}
Use `Physics2D` in a `[Simulate]` method as you always do. This character jumps only when there is ground below it:

```csharp
public class Jumper : SimulatedIdentity
{
    public LayerMask ground;
    PurrRigidbody2D rb;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void Jump()
    {
        var hit = Physics2D.Raycast(rb.position, Vector2.down, 1.1f, ground);
        if (hit && Input.GetKeyDown(KeyCode.Space))
            rb.AddForce(Vector2.up * 5, ForceMode2D.Impulse);
    }
}
```

From a hit, use `hit.point`, `hit.normal`, `hit.distance` or `hit.collider.GetComponent<Enemy>()`.
{% endtab %}
{% tab title="Godot" %}
Add a `RayCast2D` under the object, and export a field for it. This character jumps only when there is ground below it:

{% code title="jumper.gd" %}
```gdscript
class_name Jumper
extends SimulatedRigidBody2D

@export var ground_ray: RayCast2D


#@simulate
func _jump(_delta: float) -> void:
	if not Input.is_action_just_pressed("ui_accept"):
		return
	if ground_ray.is_colliding():
		apply_central_impulse(Vector2.UP * 500.0)
```
{% endcode %}

`get_collider()`, `get_collision_point()` and `get_collision_normal()` work too. The ray looks once after each tick's physics. If you moved the object since, call `force_raycast_update()` first.
{% endtab %}
{% tab title="Godot C#" %}
Add a `RayCast2D` under the object, and export a field for it. This character jumps only when there is ground below it:

{% code title="Jumper.cs" %}
```csharp
public partial class Jumper : SimulatedRigidBody2D
{
    [Export] public RayCast2D GroundRay;

    [Simulate]
    void Jump()
    {
        if (!Input.IsActionJustPressed("ui_accept")) return;
        if (GroundRay.IsColliding())
            ApplyCentralImpulse(Vector2.Up * 500f);
    }
}
```
{% endcode %}

`GetCollider()`, `GetCollisionPoint()` and `GetCollisionNormal()` work too. The ray looks once after each tick's physics. If you moved the object since, call `ForceRaycastUpdate()` first.
{% endtab %}
{% tab title="Three.js" %}
This character jumps only when there is ground below it:

```ts
import { Physics2D, simulate, Simulated, Vec2 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class JumperState extends Simulated {
    @simulate jump(body: Physics2D.Body, controls: Controls) {
        const from = body.position;
        const to = from.add(new Vec2(0, -1.1));
        const hit = Physics2D.raycast(from, to, { ignore: this });
        if (hit !== null && controls.jump) body.velocity = new Vec2(0, 5);
    }
}
```

`Controls` is your [input class](../input/README.md). `ignore: this` keeps the ray from hitting the character itself. `raycast` gives `null` when it hits nothing.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Ask what a body touches

For the ground check, you can also ask the body itself:

```csharp
bool grounded = rb.IsTouchingLayers(ground);
```

`rb.IsTouching(other)` checks one collider, and `rb.GetContacts(...)` gives you the touches. All three also work on a `Collider2D`.

## Choose a query

| You want to know | Use |
|---|---|
| What a line hits | `Raycast`, `Linecast` |
| What a moving shape hits | `CircleCast`, `BoxCast`, `CapsuleCast` |
| What is at a place | `OverlapPoint`, `OverlapCircle`, `OverlapBox`, `OverlapArea`, `OverlapCapsule` |
| What your own collider or body would hit | `rb.Cast(direction, hits, distance)` |
| How far two colliders are apart | `a.Distance(b)` |

The first three rows also have an `All` form that gives you everything they find, such as `RaycastAll`.
{% endtab %}
{% tab title="Godot" %}
## Find what is near

Make a shape in the function, and ask what it overlaps. This sensor counts the bodies on layer 3 within 200 pixels:

{% code title="sensor.gd" %}
```gdscript
class_name Sensor
extends SimulatedRigidBody2D

var near := 0


#@simulate
func _look(_delta: float) -> void:
	var circle := CircleShape2D.new()
	circle.radius = 200.0
	var query := PhysicsShapeQueryParameters2D.new()
	query.shape = circle
	query.transform = global_transform
	query.collision_mask = 4
	query.exclude = [self]
	var found := get_world_2d().direct_space_state.intersect_shape(query)
	near = found.size()
```
{% endcode %}

The `collider` of each item is the node.

## Choose a query

| You want to know | Use |
|---|---|
| What a line hits | A `RayCast2D`, or `intersect_ray` with `PhysicsRayQueryParameters2D` |
| What a shape overlaps | `intersect_shape` with `PhysicsShapeQueryParameters2D` |
| How far a shape can move | `cast_motion`, with the query's `motion` set |
| Whether your own body would hit something | `test_move(global_transform, motion)` |
| What your own body would hit | `move_and_collide(motion, true)` |
{% endtab %}
{% tab title="Godot C#" %}
## Find what is near

Make a shape in the method, and ask what it overlaps. This sensor counts the bodies on layer 3 within 200 pixels:

{% code title="Sensor.cs" %}
```csharp
public partial class Sensor : SimulatedRigidBody2D
{
    public int Near;

    [Simulate]
    void Look()
    {
        var space = GetWorld2D().DirectSpaceState;
        var query = new PhysicsShapeQueryParameters2D
        {
            Shape = new CircleShape2D { Radius = 200f },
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

## Choose a query

| You want to know | Use |
|---|---|
| What a line hits | A `RayCast2D`, or `IntersectRay` with `PhysicsRayQueryParameters2D` |
| What a shape overlaps | `IntersectShape` with `PhysicsShapeQueryParameters2D` |
| How far a shape can move | `CastMotion`, with the query's `Motion` set |
| Whether your own body would hit something | `TestMove(GlobalTransform, motion)` |
| What your own body would hit | `MoveAndCollide(motion, testOnly: true)` |
{% endtab %}
{% tab title="Three.js" %}
## Choose a query

| You want to know | Use |
|---|---|
| What a line hits | `Physics2D.raycast(from, to)`, `raycastAll` |
| What a moving shape hits | `Physics2D.cast(shape, from, to)`, `castAll` |
| What a shape overlaps | `Physics2D.overlap(shape, at)` |
| What is at a point | `Physics2D.overlapPoint(at)` |
| What is in a trigger now | `Physics2D.inside(entity)` |
| What a body would hit on its way | `Physics2D.sweep(body, way)`, `sweepAll` |

A shape is a collider, such as `new Physics2D.CircleCollider({ radius: 2 })`. The last argument is for options: `mask` picks the layers, and `ignore` leaves out one entity.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Ask in simulated code.** In `Update` or a button's method, `Physics2D` asks Unity's own physics, which [doesn't know the match's bodies](plain-code.md).
* **Queries hit triggers,** and colliders they start in, as Unity's do by default. To leave something out, use a layer mask.
* **`RaycastNonAlloc` and its relatives aren't available.** Use `RaycastAll`, which makes no garbage in simulated code.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Ask in simulated code.** Elsewhere, Godot answers with its own physics, which doesn't know the match's bodies.
* **A ray doesn't hit areas,** or what it starts in. The ray's **Collide With Areas** and **Hit From Inside** change that.
* **To skip a body,** put it on a layer that the ray's mask leaves out. `add_exception()` and `ShapeCast2D` aren't available.
* **Make a query in the function that uses it,** not in a field. It costs nothing extra. To set a ray up once, use a `RayCast2D`.
{% endtab %}
{% tab title="Three.js" %}
* **A query passes through triggers.** To hit them too, add `includeSensors: true`.
{% endtab %}
{% endtabs %}

* **A query sees the world as the last physics step left it.** What moves in this tick shows in the next one.

## Next

{% tabs %}
{% tab title="Unity" %}
* [More queries](queries/details.md): distances, casts of your own collider, and contact filters.
{% endtab %}
{% endtabs %}

* [Layers](layers.md): choose which colliders a query hits.
* [Hit what a player saw](hitting-what-a-player-saw.md): make a shot hit what the shooter aimed at.
