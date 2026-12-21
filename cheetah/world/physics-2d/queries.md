---
description: Ask the match's 2D physics what is where with rays, casts and overlaps, and ask what a body is touching, the same on every machine.
---

# Queries and raycasts

As in [3D](../physics/queries.md), simulated code can ask the match's 2D physics what is where: a ray, a cast of a shape
along a path, an overlap of a shape at a place. A query answers from the world as the last physics step left it, so it
gives the same answer on every machine. Ask in simulated code: what a plain script asks is answered by this machine's
own physics.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

## A ground check

This stomper casts a short ray down to see whether it is standing on something, and whether that something is a
jumper.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Stomper2D : SimulatedIdentity
{
    public LayerMask ground; // set in the Inspector
    public bool grounded, stomped;

    [Simulate]
    void Look()
    {
        var hit = Physics2D.Raycast(transform.position, Vector2.down, 1.1f, ground);
        grounded = hit;
        if (hit && hit.collider.GetComponent<Jumper>() != null)
            stomped = true;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
The ray is 110 pixels long, since 100 pixels are a meter.

{% code title="stomper_2d.gd" %}
```gdscript
class_name Stomper2D
extends SimulatedRigidBody2D

var grounded := false
var stomped := false


func _ready() -> void:
	Simulated.on(tick, _look)


func _look(_delta: float) -> void:
	var space := get_world_2d().direct_space_state
	var query := PhysicsRayQueryParameters2D.create(position, position + Vector2.DOWN * 110.0, 1)
	query.exclude = [self]
	var hit := space.intersect_ray(query)
	grounded = not hit.is_empty()
	if grounded and hit.collider is Jumper:
		stomped = true
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
The ray is 110 pixels long, since 100 pixels are a meter.

{% code title="Stomper2D.cs" %}
```csharp
public partial class Stomper2D : SimulatedRigidBody2D
{
    public bool Grounded;

    [Simulate]
    void Look()
    {
        var space = GetWorld2D().DirectSpaceState;
        var query = PhysicsRayQueryParameters2D.Create(Position, Position + Vector2.Down * 110f);
        var hit = space.IntersectRay(query);
        Grounded = hit.Count > 0;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { after, Physics2D, simulate, Simulated, Stages, Vec2 } from "@purrnet/cheetah";

export class Stomper extends Simulated {
    grounded = false;

    @simulate @after(Stages.Physics) look(body: Physics2D.Body) {
        const from = body.position;
        const hit = Physics2D.raycast(from, from.add(new Vec2(0, -1.1)), { ignore: this, mask: 1 });
        this.grounded = hit !== null;
    }
}
```
{% endtab %}
{% endtabs %}

## What you can ask

{% tabs %}
{% tab title="Unity" %}
In a `[Simulate]` method, `Physics2D` asks the match's 2D physics.

**Taken, in every overload with a layer mask or none:**

- `Raycast`, `Linecast`, `CircleCast`, `BoxCast`, `CapsuleCast` and their `All` forms.
- `OverlapPoint`, `OverlapCircle`, `OverlapBox`, `OverlapArea`, `OverlapCapsule` and their `All` forms.
- `Physics2D.AllLayers`, `DefaultRaycastLayers`, `IgnoreRaycastLayer`; `Physics2D.gravity` and
  `Physics2D.bounceThreshold`, read and set.
- A `RaycastHit2D` as a `bool` (`if (hit)`), and its `point`, `normal`, `centroid`, `distance`, `fraction`,
  `transform` (the object of the body it hit) and `collider` (the object of the collider it hit).
- A `Collider2D` a query gives is its object: `hit.collider.transform`, `hit.collider.gameObject`,
  `hit.collider.GetComponent<Enemy>()` and `found == null` work as in Unity.
- An array a query gives has its `Length`, its elements and `foreach`.

A query with no layer mask asks Unity's default: every layer but Ignore Raycast.

Every query meets triggers, and a ray or a cast that starts inside a collider meets it there, at a `distance` of 0,
with its `normal` against the direction it goes and a ray's `point` where it starts. That is Unity's behavior with
**Queries Hit Triggers** and **Queries Start In Colliders** on, their defaults. If your project turned either off, the
build tells you so where your simulated code asks.

**Refused (PCS0533), each with what to write instead:**

| You wrote | Write instead |
|---|---|
| `RaycastNonAlloc` and the other `NonAlloc` forms | The form that gives an array, `var found = Physics2D.RaycastAll(...);` then `found.Length`. It is made in the tick's own memory, so it costs no garbage |
| A `ContactFilter2D` given to `Physics2D`'s query, or a list or array of results the code keeps (Unity 6's forms) | The single form or the `All` form, with the layers as an `int` mask |
| `minDepth` or `maxDepth` | Leave them out: the match's 2D bodies have no depth, and every query meets colliders at every depth |
| A `CapsuleDirection2D` kept in a variable or a field | Say it in the call: `CapsuleDirection2D.Vertical` |
| `Physics2D.queriesHitTriggers`, `queriesStartInColliders` | Nothing: they are on, as Unity's are by default. Put what a query should pass by on a layer its mask leaves out |
| `collider.density` | Set it in the Inspector: purr bakes it into the shape. (`isTrigger`, `friction`, `bounciness`, `offset` and `sharedMaterial` are carried: see [Bodies and colliders](bodies-and-colliders.md#turning-a-collider-off-or-making-it-a-trigger)) |
| `collider.Overlap` from a place and an angle | `collider.Overlap(filter, results)`, from where it is ([Contact filters](#contact-filters)) |
| `collider.Cast` from a place and an angle | `Cast(direction, hits, distance, ignoreSiblingColliders)` from where it is, or with a filter ([Contact filters](#contact-filters)) |
| `Distance` with places and angles (of a collider somewhere else) | `Distance(collider)`, of where they are |
| `Physics2D.GetRayIntersection` and its forms | `Physics2D.OverlapPoint` of where the ray crosses z = 0 |
| `Physics2D.Simulate`, `SyncTransforms`, `autoSyncTransforms`, the solver settings | Nothing: the match steps its 2D physics every tick itself |

An operator or a constant initializer that asks `Physics2D` is refused (PCS0521): ask in a method of your simulated
class. A query in a property is refused too.

{% hint style="warning" %}
**Plain C# asks Unity's 2D physics, not the match's.** `Physics2D.Raycast` in `Update` or a button's method is Unity's
own. It meets the level's colliders (scenery), and a simulated body's only where the runner's **Physics Mirror** is
When Asked ([Physics outside simulated code](plain-code.md)). Use it for what only shows, such as aiming a cursor or a
hover outline. Anything that decides the game asks in a `[Simulate]` method.
{% endhint %}

## Asking what touches

The ground check from every platformer tutorial works in the match: `IsTouching`, `IsTouchingLayers` and `GetContacts`
of a `PurrRigidbody2D`, a `Collider2D` and `Physics2D` answer as Unity's 2D physics does, from the world the last
physics step left:

```csharp
public class Platformer : SimulatedIdentity
{
    public int groundLayers;   // an int mask: 1 << LayerMask.NameToLayer("Ground"), set in the Inspector
    public float jumpSpeed = 6;
    public bool jump, grounded;

    [Simulate]
    void FixedUpdate()
    {
        var rb = GetComponent<PurrRigidbody2D>();
        grounded = rb.IsTouchingLayers(groundLayers);
        if (jump && grounded)
            rb.AddForce(Vector2.up * jumpSpeed, ForceMode2D.Impulse);
    }
}
```

- **A trigger counts**, from both sides: a collider in a trigger touches it, and the trigger touches the collider, by
  the other's layer. A trigger on the Water layer makes what's in it `IsTouchingLayers` of Water.
- **`GetContacts` with `ContactPoint2D`s** gives where solids touch (a trigger's touch has no points). Each point's
  `collider` is the other's, `otherCollider` is yours, and its `normal` points into yours. **With `Collider2D`s**, it
  gives each touching collider once, triggers included.
- An array is filled up to its length, and a `List` is cleared and filled with all of them; each call returns how many
  it wrote. Make the array or list in the method, or keep it in a field: it is yours, filled where you call.
- A body's questions cover all its colliders; a collider's cover its own shapes. `Physics2D.IsTouching(a, b)` is
  `a.IsTouching(b)`.
- Nothing is kept for these: a game that never asks pays nothing.

## Points and distances

`OverlapPoint`, `ClosestPoint` and `Distance` of a `PurrRigidbody2D`, a `Collider2D` and `Physics2D` answer as Unity's
2D physics does, from the world the last physics step left:

```csharp
public class Reacher : SimulatedIdentity
{
    public Collider2D ground;   // the Inspector's, or one a query found
    public Vector2 target;
    public bool nearGround, reached;

    [Simulate]
    void FixedUpdate()
    {
        var feet = GetComponent<Collider2D>();
        var gap = feet.Distance(ground);
        nearGround = gap.isValid && gap.distance < 0.1f;
        if (feet.OverlapPoint(target)) reached = true;
    }
}
```

- **`OverlapPoint`** has no skin: a point on the edge is in, and one 5 mm out isn't.
- **`ClosestPoint`** gives the point of the collider (or of the body's colliders, the nearest) nearest the point, or the
  point itself where it's inside.
- **`Distance`** gives a `ColliderDistance2D`: `distance` between the nearest points (negative by how deep they overlap,
  with `isOverlapped`), `pointA` on the first and `pointB` on the second, and `normal` from pointB to pointA.
- `ClosestPoint` and `Distance` measure a box, a polygon or an edge with Unity's skin of 0.01 (its Default Contact
  Offset), and a circle with none, as Unity's do: two boxes 2 apart are 1.98.
- A body's questions cover all its colliders; a collider's cover its own shapes. `Physics2D.ClosestPoint(point,
  collider)` is `collider.ClosestPoint(point)`, and `Physics2D.Distance(a, b)` is `a.Distance(b)`.
- A `ColliderDistance2D` is what the physics found: copy it into a value of your own if you want to change it. Nothing
  is kept for these: a game that never asks pays nothing.

## Casts of a collider

`Cast` of a `Collider2D` and a `PurrRigidbody2D`, and `Raycast` of a `Collider2D`, answer as Unity's 2D physics does,
from the world the last physics step left:

```csharp
public class Feeler : SimulatedIdentity
{
    public int groundLayers;
    public Vector2 facing = Vector2.right, wallAt;
    public bool landing;
    RaycastHit2D[] hits = new RaycastHit2D[4];

    [Simulate]
    void FixedUpdate()
    {
        var feet = GetComponent<Collider2D>();
        landing = feet.Cast(Vector2.down, hits, 0.1f) > 0; // what the feet would meet going 10 cm down
        int ahead = feet.Raycast(facing, hits, 2, groundLayers); // a ray from the feet's middle
        if (ahead > 0) wallAt = hits[0].point;
    }
}
```

- **`Cast`** moves the collider's shapes (for a body, all its colliders) from where they are, and gives what they meet,
  nearest first. It meets every layer and triggers. A collider's cast passes over the other colliders of its body
  unless `ignoreSiblingColliders` is false. A hit is 5 mm short of a face, as Unity's is; its `point` is the middle of
  where the faces meet, and its `centroid` is the body's place moved along to it.
- **`Raycast`** of a collider starts at the middle of its bounds and passes over that collider alone. It meets all
  layers unless `layerMask` says otherwise.
- An array is filled up to its length, and a list is made what was found; each call returns how many. `fraction` is the
  distance's share of the one asked for, or with none (`Mathf.Infinity`) the distance itself, as Unity's.
- Nothing is kept for these: a game that never asks pays nothing.

## Contact filters

A `ContactFilter2D` chooses what a touch or a cast keeps, as the ground check and the kinematic controller of Unity's
tutorials use one:

```csharp
public class Mover2D : SimulatedIdentity
{
    public ContactFilter2D ground;   // the Inspector's: Use Normal Angle, 45 to 135, so only what is underneath
    public bool grounded;
    public int count;
    ContactFilter2D movement;
    RaycastHit2D[] hits = new RaycastHit2D[16];

    [Simulate]
    void FixedUpdate()
    {
        var rb = GetComponent<PurrRigidbody2D>();
        grounded = rb.IsTouching(ground);
        movement.useTriggers = false;
        movement.SetLayerMask(Physics2D.GetLayerCollisionMask(gameObject.layer));
        count = rb.Cast(Vector2.down, movement, hits, 0.1f);
    }
}
```

- **Taken:** `new ContactFilter2D()`, with its parts by name (`new ContactFilter2D { useTriggers = true }`), a field
  the Inspector sets, and `ContactFilter2D.noFilter`; `useTriggers`, `useLayerMask`, `layerMask`, `useNormalAngle`,
  `useOutsideNormalAngle`, `minNormalAngle`, `maxNormalAngle`, `SetLayerMask`, `ClearLayerMask`, `SetNormalAngle`,
  `ClearNormalAngle`, `NoFilter`, `isFiltering` and `IsFilteringNormalAngle`.
- **Where a filter goes:** `IsTouching` (with another collider or none), `GetContacts` (of points or of colliders),
  `Overlap` and `Cast` of a body or a collider, `Raycast` of a collider, and `Physics2D.IsTouching`, `GetContacts` and
  `OverlapCollider`.
- **`Overlap`** of a collider or a body (`OverlapCollider` before Unity 6), with a filter or none, gives the colliders
  it overlaps or touches where it is, into your array or list, and returns how many. A box's, a polygon's and an edge's
  outline count 0.01 out (Unity's Default Contact Offset), a circle's and a capsule's none, as Unity's do. Its own
  body's colliders are never included. A filter filters the others' triggers and layers, and checks no normal, as
  Unity's doesn't.
- **What a filter keeps is Unity's:** `new ContactFilter2D()` leaves triggers out, and `NoFilter()` keeps everything.
  `useLayerMask` keeps the layers of `layerMask`. `useNormalAngle` keeps a touch with a point whose normal is in the
  range (degrees, counter-clockwise from right), a trigger's touch whatever the range (it has no points), and a cast's
  hits by their normals. `useOutsideNormalAngle` keeps the rest instead. `SetNormalAngle` puts the range in 0 to 360,
  as Unity's does.
- **Refused (PCS0533):** a filter's depth (`useDepth`, `minDepth`, `maxDepth`, `SetDepth`, `IsFilteringDepth`): leave
  it out, since 2D bodies have no z. `IsFilteringTrigger` and `IsFilteringLayerMask`: write what each means
  (`!filter.useTriggers && collider.isTrigger`). `filter.NoFilter()` used as a value: write it on a line of its own, or
  `new ContactFilter2D().NoFilter()`. `Physics2D`'s queries with a filter: use the plain form with a layer mask (above).
{% endtab %}
{% tab title="Godot / Godot C#" %}
Rays and shape queries are 3D's ([Queries and raycasts](../physics/queries.md)) with 2D names:

- `get_world_2d().direct_space_state` (in C#, `GetWorld2D().DirectSpaceState`, `IntersectRay`, `IntersectShape`);
- `PhysicsRayQueryParameters2D`;
- `PhysicsShapeQueryParameters2D` with a `CircleShape2D`, `RectangleShape2D` or `CapsuleShape2D` made in the function,
  and a `transform` of `global_transform` or `Transform2D(angle, at)`;
- `cast_motion` (`CastMotion`) with a `motion` set.

A shape made with no size has Godot's default: a circle of radius 10, a rectangle 20 by 20, a capsule of radius 10 and
height 30.
{% endtab %}
{% tab title="Three.js" %}
`Physics2D.raycast`, `raycastAll`, `cast`, `castAll`, `overlap` and `inside` are 3D's ([Queries and
raycasts](../physics/queries.md)), with `Vec2`s. A cast's options add its `angle` and `skin`, and an overlap's its
`angle`. `Physics2D.overlapPoint(at)` gives every entity whose body holds the point.
{% endtab %}
{% endtabs %}

## Next

- [Layers](layers.md) to choose which colliders a query meets.
- [Hitting what a player saw](hitting-what-a-player-saw.md) to cast a shot against the world as the shooter saw it.
