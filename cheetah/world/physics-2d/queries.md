---
description: Cast rays and shapes in 2D, check for ground, and find what is near a point, with the same answer on every machine.
---

# Raycasts and queries

Ask the match's 2D physics what is where. Is the player on the ground? What does this shot hit? Who is near this point?

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Cast a ray

This stomper casts a short ray down, to check whether it is standing on something.

{% tabs %}
{% tab title="Unity" %}
It also checks whether that something is a `Jumper`:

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

`[Simulate]` runs `Look` once every *tick*, a fixed step of the match's time. `hit` is false when the ray meets nothing.
{% endtab %}
{% tab title="Godot" %}
It also checks whether that something is a `Jumper`. The ray is 110 pixels long.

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

`Simulated.on(tick, _look)` runs `_look` once every *tick*, a fixed step of the match's time.
{% endtab %}
{% tab title="Godot C#" %}
The ray is 110 pixels long.

{% code title="Stomper2D.cs" %}
```csharp
public partial class Stomper2D : SimulatedRigidBody2D
{
    public bool Grounded;

    [Simulate]
    void Look()
    {
        var space = GetWorld2D().DirectSpaceState;
        // The ground is on layer 1, and this body isn't
        var query = PhysicsRayQueryParameters2D.Create(Position, Position + Vector2.Down * 110f, 1);
        var hit = space.IntersectRay(query);
        Grounded = hit.Count > 0;
    }
}
```
{% endcode %}

`[Simulate]` runs `Look` once every *tick*, a fixed step of the match's time.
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

- `@simulate` runs `look` once every *tick*, a fixed step of the match's time.
- `ignore: this` keeps the ray from hitting the stomper itself.
- `raycast` gives `null` when it meets nothing.
{% endtab %}
{% endtabs %}

Ask in simulated code, which is part of the match. It gets the same answer on every machine. A plain script, such as a HUD,
gets its answer from this machine's own physics, which can be different.

{% tabs %}
{% tab title="Unity" %}
## Choose a query

In a `[Simulate]` method, use `Physics2D` as you do in Unity:

| You want to know | Use |
|---|---|
| What a straight line meets | `Raycast`, `Linecast` |
| What a moving shape meets | `CircleCast`, `BoxCast`, `CapsuleCast` |
| What is at a place | `OverlapPoint`, `OverlapCircle`, `OverlapBox`, `OverlapArea`, `OverlapCapsule` |

Each has an `All` form that gives everything it finds, in an array. Pass a layer mask to look at some layers only.

A hit is a `RaycastHit2D`. Write `if (hit)` to check it, then use `hit.point`, `hit.normal`, `hit.distance` or
`hit.collider.GetComponent<Enemy>()`.

## Check what a body touches

`IsTouchingLayers` is the ground check of most platformer tutorials. It works here too:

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

- `IsTouching(other)` checks one other collider. `Physics2D.IsTouching(a, b)` is the same as `a.IsTouching(b)`.
- `GetContacts` gives the touches themselves. Pass an array or list of `ContactPoint2D` for the points, or of
  `Collider2D` for the colliders.
- Ask a `PurrRigidbody2D` about all its colliders, or a `Collider2D` about itself only.
- Triggers count too.

## Measure a distance

Use `Distance` for the gap between two colliders, and `OverlapPoint` to check whether a point is inside one:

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

`ClosestPoint` gives the point of the collider that is nearest to a point you pass. If your point is inside, you get your
point back.

## Cast a body's own shape

Use `Cast` to check what a collider or a body would meet if it moved:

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

- Hits come nearest first. The call returns how many there are.
- `Raycast` on a collider starts from the middle of its bounds and ignores that collider.

## Filter by angle, layer or trigger

A `ContactFilter2D` keeps only some touches or hits. A common use is a ground check that counts only what is underneath:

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

| Setting | What it keeps |
|---|---|
| `useTriggers` | Triggers too. `new ContactFilter2D()` leaves them out |
| `useLayerMask`, `layerMask` | Only these layers |
| `useNormalAngle`, `minNormalAngle`, `maxNormalAngle` | Only touches and hits whose normal is in this range. Degrees, counter-clockwise from right |
| `useOutsideNormalAngle` | Only those outside the range |

You can set a filter field in the Inspector.

## Details

### Every query

- It answers from the world as the last physics step left it.
- With no layer mask, it asks every layer but Ignore Raycast, as in Unity.
- It meets triggers. A ray or cast that starts inside a collider meets it at a `distance` of 0. Its `normal` then points
  against the cast, and a ray's `point` is where it starts. This is Unity's default, with **Queries Hit Triggers** and
  **Queries Start In Colliders** on. If your project turned one off, the build tells you.
- A game that never uses touch, distance or cast questions pays nothing for them.

### What a query gives you

- **A `RaycastHit2D`** also has `centroid`, `fraction` and `transform`. `transform` is the object of the body it hit, and
  `collider` is the object of the collider it hit.
- **A `Collider2D`** stands for its object. `hit.collider.transform`, `hit.collider.gameObject` and `found == null` work
  as in Unity.
- **An array** has its `Length`, its elements and `foreach`.
- **An array you pass in** is filled up to its length. A `List` is cleared and gets everything. Each call returns how many
  it wrote. Make the array or list in the method, or keep it in a field.
- You can also use `Physics2D.AllLayers`, `DefaultRaycastLayers` and `IgnoreRaycastLayer`, and read and set
  `Physics2D.gravity` and `Physics2D.bounceThreshold`.

### Touches

- A trigger counts from both sides, by the other's layer. A trigger on the Water layer makes what is in it
  `IsTouchingLayers` of Water.
- `GetContacts` with `ContactPoint2D`s gives only solid touches, since a trigger's touch has no points. `collider` is the
  other's, `otherCollider` is yours, and `normal` points into yours.
- `GetContacts` with `Collider2D`s gives each touching collider once, triggers included.

### Distances

- `Distance` gives a `ColliderDistance2D`. Its `distance` is between the nearest points, and is negative by how deep the
  colliders overlap (`isOverlapped`). `pointA` is on the first, `pointB` on the second, and `normal` goes from `pointB`
  to `pointA`.
- To change a `ColliderDistance2D`, copy it into a value of your own first.
- `ClosestPoint` and `Distance` add Unity's skin of 0.01 (its Default Contact Offset) to a box, a polygon or an edge, but
  not to a circle. Two boxes 2 apart measure 1.98.
- `OverlapPoint` has no skin. A point on the edge is in, and one 5 mm out isn't.
- `Physics2D.ClosestPoint(point, collider)` is `collider.ClosestPoint(point)`, and `Physics2D.Distance(a, b)` is
  `a.Distance(b)`.

### Casts of a collider or a body

- `Cast` meets every layer, and triggers. `Raycast` on a collider meets every layer unless you pass a `layerMask`.
- A collider's `Cast` ignores the other colliders of its body, unless `ignoreSiblingColliders` is false.
- A hit is 5 mm short of a face, as in Unity. Its `point` is the middle of where the faces meet. Its `centroid` is where
  the body's place would be.
- `fraction` is the part of the distance you asked for. With no distance (`Mathf.Infinity`), it is the distance itself, as
  in Unity.

### Contact filters

- **Where you can pass one:**
  - `IsTouching`, with another collider or none;
  - `GetContacts`, of points or of colliders;
  - `Overlap` and `Cast` of a body or a collider;
  - `Raycast` of a collider;
  - `Physics2D.IsTouching`, `Physics2D.GetContacts` and `Physics2D.OverlapCollider`.
- **How to make one:** `new ContactFilter2D()`, `new ContactFilter2D { useTriggers = true }` or
  `ContactFilter2D.noFilter`. `NoFilter()` keeps everything.
- **Its methods:** `SetLayerMask`, `ClearLayerMask`, `SetNormalAngle` (puts the range in 0 to 360, as in Unity),
  `ClearNormalAngle`, `NoFilter`, `isFiltering` and `IsFilteringNormalAngle`.
- **Angles and triggers:** a trigger's touch has no points, so an angle range always keeps it. A cast's hits are checked
  by their normals.

### Overlap of a collider or a body

- `Overlap` (`OverlapCollider` before Unity 6) fills your array or list with the colliders it overlaps or touches where it
  is, and returns how many. Its own body's colliders are never included.
- With a filter, it checks triggers and layers but not normals, as in Unity.
- The outline of a box, a polygon or an edge counts 0.01 out (Unity's Default Contact Offset). A circle's and a capsule's
  don't.

### Queries in plain scripts

{% hint style="warning" %}
**`Physics2D.Raycast` in `Update` or a button's method asks Unity's 2D physics, not the match's.** It meets the level's
colliders. It meets a simulated body's only when the runner's **Physics Mirror** is When Asked ([Physics outside simulated
code](plain-code.md)).

Use it for what only shows, such as aiming a cursor or a hover outline. Anything that decides the game must ask in a
`[Simulate]` method.
{% endhint %}

## If you get an error

**PCS0521:** an operator or a constant initializer asks `Physics2D`. Ask in a method of your simulated class instead. A
query in a property gives an error too.

**PCS0533:** the match doesn't have this form of a query. Write one of these instead:

| You write | Write instead |
|---|---|
| `RaycastNonAlloc` and the other `NonAlloc` forms | The form that gives an array, `var found = Physics2D.RaycastAll(...);` then `found.Length`. It is made in the tick's own memory, so it costs no garbage |
| A `ContactFilter2D` given to `Physics2D`'s query, or a list or array of results the code keeps (Unity 6's forms) | The single form or the `All` form, with the layers as an `int` mask |
| `minDepth` or `maxDepth` | Leave them out: the match's 2D bodies have no depth, and every query meets colliders at every depth |
| A `CapsuleDirection2D` kept in a variable or a field | Say it in the call: `CapsuleDirection2D.Vertical` |
| `Physics2D.queriesHitTriggers`, `queriesStartInColliders` | Nothing: they are on, as Unity's are by default. Put what a query should pass by on a layer its mask leaves out |
| `collider.density` | Set it in the Inspector: the build puts it into the shape. (`isTrigger`, `friction`, `bounciness`, `offset` and `sharedMaterial` can be used from code: see [Bodies and colliders](bodies-and-colliders.md#turn-a-collider-off-or-make-it-a-trigger)) |
| `collider.Overlap` from a place and an angle | `collider.Overlap(filter, results)`, from where it is ([Contact filters](#contact-filters)) |
| `collider.Cast` from a place and an angle | `Cast(direction, hits, distance, ignoreSiblingColliders)` from where it is, or with a filter ([Contact filters](#contact-filters)) |
| `Distance` with places and angles (of a collider somewhere else) | `Distance(collider)`, of where they are |
| `Physics2D.GetRayIntersection` and its forms | `Physics2D.OverlapPoint` of where the ray crosses z = 0 |
| `Physics2D.Simulate`, `SyncTransforms`, `autoSyncTransforms`, the solver settings | Nothing: the match steps its 2D physics every tick itself |
| A filter's depth: `useDepth`, `minDepth`, `maxDepth`, `SetDepth`, `IsFilteringDepth` | Leave it out: 2D bodies have no z |
| `IsFilteringTrigger`, `IsFilteringLayerMask` | What each means: `!filter.useTriggers && collider.isTrigger` |
| `filter.NoFilter()` used as a value | A line of its own, or `new ContactFilter2D().NoFilter()` |
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Choose a query

Rays and shape queries work as [in 3D](../physics/queries.md), with 2D names:

| You want to know | Use |
|---|---|
| What a straight line meets | `intersect_ray` with `PhysicsRayQueryParameters2D` |
| What is inside a shape | `intersect_shape` with `PhysicsShapeQueryParameters2D` |
| How far a shape can move | `cast_motion`, with a `motion` set |

Call them on `get_world_2d().direct_space_state`. In C#, it is `GetWorld2D().DirectSpaceState`, with `IntersectRay`,
`IntersectShape` and `CastMotion`.

For a shape query, make a `CircleShape2D`, `RectangleShape2D` or `CapsuleShape2D` in the function. Set the query's
`transform` to `global_transform` or `Transform2D(angle, at)`.

## Details

- A query answers from the world as the last physics step left it.
- A shape made with no size has Godot's default: a circle of radius 10, a rectangle of 20 by 20, or a capsule of radius 10
  and height 30.
{% endtab %}
{% tab title="Three.js" %}
## Choose a query

These work as [in 3D](../physics/queries.md), with `Vec2`s:

| You want to know | Use |
|---|---|
| What a straight line meets | `Physics2D.raycast`, `raycastAll` |
| What a moving shape meets | `Physics2D.cast`, `castAll`. Options can also set an `angle` and a `skin` |
| What a shape overlaps | `Physics2D.overlap`. Options can also set an `angle` |
| Every entity in a trigger's shapes now | `Physics2D.inside` |
| Every entity whose body holds a point | `Physics2D.overlapPoint(at)` |

A query answers from the world as the last physics step left it.
{% endtab %}
{% endtabs %}

## Next

- [Layers](layers.md) to choose which colliders a query meets.
- [Lag compensation](hitting-what-a-player-saw.md) to make a shot hit what the shooter saw.
- [Collisions and triggers](touches.md) to know when a touch starts and stops.
