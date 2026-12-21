---
description: Ask the match's 3D physics what is where with rays, shape casts and overlaps, the same on every machine.
---

# Queries and raycasts

Simulated code can ask the match's physics what is where:

- a **ray**, which finds the first thing along a line,
- a **cast**, which sweeps a shape along a path,
- an **overlap**, which finds what a shape at a place touches.

A query answers from the world as the last physics step left it, so it gives the same answer on every machine. Ask
in simulated code: what a plain script asks is answered by this machine's own physics, not the match's.

## A ground check

This stomper casts a short ray down to see whether it is standing on something, and whether that something is a crate.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Stomper : SimulatedIdentity
{
    public LayerMask groundLayers;
    public bool grounded, stomped;

    [Simulate]
    void Look()
    {
        grounded = Physics.Raycast(transform.position, Vector3.down, out RaycastHit hit, 1.1f, groundLayers);
        if (grounded && hit.collider.GetComponent<Crate>() != null)
            stomped = true;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="stomper.gd" %}
```gdscript
class_name Stomper
extends SimulatedRigidBody3D

var grounded := false
var stomped := false


func _ready() -> void:
	Simulated.on(tick, _look)


func _look(_delta: float) -> void:
	var space := get_world_3d().direct_space_state
	var query := PhysicsRayQueryParameters3D.create(position, position + Vector3.DOWN * 1.1, 1)
	query.exclude = [self]
	var hit := space.intersect_ray(query)
	grounded = not hit.is_empty()
	if grounded and hit.collider is Crate:
		stomped = true
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Stomper.cs" %}
```csharp
public partial class Stomper : SimulatedRigidBody3D
{
    public bool Grounded;

    [Simulate]
    void Look()
    {
        var space = GetWorld3D().DirectSpaceState;
        var query = PhysicsRayQueryParameters3D.Create(Position, Position + Vector3.Down * 1.1f);
        var hit = space.IntersectRay(query);
        Grounded = hit.Count > 0;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { after, Physics3D, simulate, Simulated, Stages, Vec3 } from "@purrnet/cheetah";

export class Stomper extends Simulated {
    grounded = false;

    @simulate @after(Stages.Physics) look(body: Physics3D.Body) {
        const from = body.position;
        const hit = Physics3D.raycast(from, from.add(new Vec3(0, -1.1, 0)), { ignore: this, mask: 1 });
        this.grounded = hit !== null;
    }
}
```
{% endtab %}
{% endtabs %}

## What you can ask

{% tabs %}
{% tab title="Unity" %}
In a `[Simulate]` method, `Physics` asks the match's physics.

**Taken, in every overload:**

- `Raycast`, `RaycastAll`, `Linecast`, `SphereCast`, `BoxCast`, `CapsuleCast`, and their `All` and `NonAlloc` forms
  ([below](#an-array-a-nonalloc-query-fills)).
- `OverlapSphere`, `OverlapBox`, `OverlapCapsule` and their `NonAlloc` forms; `CheckSphere`, `CheckBox`,
  `CheckCapsule`.
- A layer mask as a `LayerMask` or an `int` ([Layers](layers.md)); `QueryTriggerInteraction`; `Physics.AllLayers`,
  `DefaultRaycastLayers`, `IgnoreRaycastLayer`.
- `Physics.gravity` and `Physics.bounceThreshold`, read and set.
- A `RaycastHit`'s `point`, `normal`, `distance`, `transform` (the object of the body it hit) and `collider` (the
  object of the collider it hit). A `Ray`'s `origin`, `direction` and `GetPoint`.
- A `Collider` a query gives you is its object: `hit.collider.transform`, `hit.collider.gameObject`,
  `hit.collider.GetComponent<Enemy>()` and `hit.collider == null` work as in Unity.
- An array a query gives you (`RaycastHit[]`, `Collider[]`) has its `Length`, its elements and `foreach`.

**A second collider of one kind on an object** (an L's second box) is a collider of its own, as in Unity:
`hit.collider == other` tells the two apart, and its `gameObject`, `transform`, `GetComponent` and `CompareTag` are its
object's.

**Refused (PCS0533), each with what to write instead:**

| You wrote | Write instead |
|---|---|
| A `QueryTriggerInteraction` kept in a variable | Say it in the call: `QueryTriggerInteraction.Ignore` |
| `Physics.queriesHitTriggers` | `QueryTriggerInteraction.Ignore` in each query that should pass triggers by |
| `hit.textureCoord`, `barycentricCoordinate`, `triangleIndex`, `lightmapCoord` | `hit.point` and `hit.normal` |
| Another object's `collider.enabled` set (`hit.collider.enabled = false`) | Turn it off in that object's own class ([Turning a collider off](layers.md#turning-a-collider-off)) |
| Another object's `collider.isTrigger`, read or set (`other.isTrigger`) | Its own class makes it one; tell triggers apart by their layer: `other.gameObject.layer` |
| `ClosestPoint`, `ClosestPointOnBounds`, `collider.Raycast` | Not carried yet: `Physics.Raycast` meets the first collider of all |
| `Physics.IgnoreCollision`, `IgnoreLayerCollision` | Put the objects on layers that don't meet in the Layer Collision Matrix (Project Settings > Physics) |
| `Physics.ClosestPoint`, `ComputePenetration` | `CheckSphere`, `CheckBox`, `CheckCapsule` say whether shapes overlap |
| `Physics.Simulate`, `SyncTransforms`, `autoSimulation`, the solver settings | Nothing: the match steps its physics every tick itself |

An operator or a constant initializer that asks `Physics` is refused (PCS0521): ask in a method or property of your
simulated class.

{% hint style="warning" %}
**Plain C# asks Unity's physics, not the match's.** `Physics.Raycast` in `Update` or a button's method is Unity's own.
It meets the level's colliders (scenery), and a simulated body's only where the runner's **Physics Mirror** is When
Asked ([Physics outside simulated code](plain-code.md)). Use it for what only shows, such as aiming a cursor or a hover
outline. Anything that decides the game asks in a `[Simulate]` method.
{% endhint %}

### An array a NonAlloc query fills

A query's `NonAlloc` form fills an array your class keeps and returns how many it found. Read the array below the
call, in the same method, up to that count:

```csharp
public class Separation : SimulatedIdentity
{
    public float radius = 1.2f;
    public LayerMask unitLayer;
    public int near;
    static readonly Collider[] buffer = new Collider[32];

    [Simulate]
    void FixedUpdate()
    {
        near = 0;
        int count = Physics.OverlapSphereNonAlloc(transform.position, radius, buffer, unitLayer);
        for (int i = 0; i < count; i++)
        {
            Collider c = buffer[i];
            if (c.gameObject == gameObject) continue;
            near++;   // ...or push away from c.transform.position
        }
    }
}
```

- Every `NonAlloc` form of `Physics` is taken: `OverlapSphereNonAlloc`, `OverlapBoxNonAlloc`,
  `OverlapCapsuleNonAlloc`, and `RaycastNonAlloc`, `SphereCastNonAlloc`, `BoxCastNonAlloc`, `CapsuleCastNonAlloc` into
  a `RaycastHit[]`.
- The array holds what this call found, and nothing is kept in it between ticks, so a field (static or not) and a
  local work the same. Make it with its length as a number (`new Collider[32]`), and keep it out of the Inspector
  (`private`, or `static readonly`).
- It keeps as many results as it is long, as Unity's does. A ray's and a cast's hits come nearest first, so a short
  array keeps the nearest. (Unity's order is PhysX's, which it doesn't document.)
- `buffer.Length` is the length it was made with.
- An array made in the call (`Physics.OverlapSphereNonAlloc(p, r, new Collider[1])`) works too, where only the count is
  read: the count is at most its length.
- A collider whose object is off isn't found, as in Unity.

| You wrote | Write instead |
|---|---|
| The array read in another method, or above the call | Call the query in that method, above the read; or keep what you need of it (a count, a place, an entity) in a field of its own |
| The array read below a call made under an `if` the read isn't under | The read under the same `if`, or the call outside it |
| `foreach (var c in buffer)` | `for (int i = 0; i < count; i++)`: Unity's `foreach` goes over the whole array, past what this call found to what earlier calls left |
| `buffer[0] = null`, or the array handed to a method | A local of its own (`var hit = buffer[0];`); hand on the element |
| A public array, or one made with a length that isn't a number | `private static readonly Collider[] buffer = new Collider[16];` |
{% endtab %}
{% tab title="Godot / Godot C#" %}
### Rays

A ray is Godot's: `PhysicsRayQueryParameters3D.create(from, to[, mask])`, cast by the world's
`direct_space_state.intersect_ray`, in the same function that makes it. Its hit reads `position`, `normal` and
`collider` (as a key, `hit["position"]`, or an attribute), and is empty where it met nothing.

On the query, set `exclude = [self]` to skip this body, `collide_with_areas = true` to meet areas, and
`hit_from_inside = true` to meet what the ray starts in, there, with a normal of zero. A concave shape's and a height
map's faces are met from both sides, as Godot's `hit_back_faces` default has it.
{% endtab %}
{% tab title="Three.js" %}
- `Physics3D.raycast(from, to)` gives the first hit or `null`, and `raycastAll` every hit, nearest first.
- `cast(shape, from, to)` and `castAll` sweep a `BoxCollider`, `SphereCollider` or `CapsuleCollider` along the way.
- `overlap(shape, at)` gives every entity whose body the shape overlaps.
- `inside(sensor)` gives every entity in a trigger's shapes now.

A hit has its `entity`, the `part` it met (a second collider's), `point`, `normal` and `fraction` of the way. Each query
takes `{ ignore, includeSensors, mask }`: `ignore: this` skips the asking entity's own body.

Ask in a method after the physics step (`@after(Stages.Physics)`) to read what this tick's step made.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
In simulated C#, check `hit.Count > 0` before reading the result of `space.IntersectRay(query)`. Use
`hit["position"].AsVector3()` for the point, `hit["normal"].AsVector3()` for the normal and
`hit["collider"].As<Node3D>()` for the node.

### Shape queries

The calls are `GetWorld3D().DirectSpaceState`, `PhysicsRayQueryParameters3D.Create`, `IntersectRay` (a dictionary:
`hit.Count > 0` where it met something), and for a whole shape `IntersectShape` (what it overlaps: an array whose
items' `["collider"]` is the node) and, with a `Motion`, `CastMotion` (how far along it the shape goes, `[0]`).

Make the shape (`BoxShape3D`, `SphereShape3D` or `CapsuleShape3D`) and the `PhysicsShapeQueryParameters3D` in the
method, with a `Transform` of `GlobalTransform` or `new Transform3D(Basis.Identity, at)`. Each takes a
`CollisionMask`, and `Exclude = new Godot.Collections.Array<Rid> { GetRid() }` to skip this body.

This sensor counts what is within 2 meters on layer 4, and measures how far a box could drop below it:

{% code title="Sensor.cs" %}
```csharp
public partial class Sensor : SimulatedRigidBody3D
{
    public int Near;
    public float Drop;

    [Simulate]
    void Probe()
    {
        var space = GetWorld3D().DirectSpaceState;
        var around = new PhysicsShapeQueryParameters3D
        {
            Shape = new SphereShape3D { Radius = 2f },
            Transform = GlobalTransform,
            CollisionMask = 4,
            Exclude = new Godot.Collections.Array<Rid> { GetRid() },
        };
        var crowd = space.IntersectShape(around);
        Near = crowd.Count;
        var fall = new PhysicsShapeQueryParameters3D
        {
            Shape = new BoxShape3D(),
            Transform = new Transform3D(Basis.Identity, Position),
            Motion = Vector3.Down * 4f,
            Exclude = new Godot.Collections.Array<Rid> { GetRid() },
        };
        var moved = space.CastMotion(fall);
        Drop = moved[0] * 4f;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
### Shape queries

For a whole shape, make a `BoxShape3D`, `SphereShape3D` or `CapsuleShape3D` in the function, give it to a
`PhysicsShapeQueryParameters3D` with its `transform` (`global_transform`, or `Transform3D(Basis(), at)`), and ask:

- `intersect_shape` for what it overlaps: a list whose items' `collider` is the node;
- or, with a `motion`, `cast_motion` for how far along it the shape goes (`[0]`).

Each takes a `collision_mask` and `exclude = [self]`. This sensor counts what is within 2 meters on layer 4, and
measures how far a box could drop below it:

{% code title="sensor.gd" %}
```gdscript
class_name Sensor
extends SimulatedRigidBody3D

var near := 0
var drop := 0.0


func _ready() -> void:
	Simulated.on(tick, _probe)


func _probe(_delta: float) -> void:
	var space := get_world_3d().direct_space_state
	var ball := SphereShape3D.new()
	ball.radius = 2.0
	var around := PhysicsShapeQueryParameters3D.new()
	around.shape = ball
	around.transform = global_transform
	around.collision_mask = 4
	around.exclude = [self]
	var crowd := space.intersect_shape(around)
	near = crowd.size()
	var fall := PhysicsShapeQueryParameters3D.new()
	fall.shape = BoxShape3D.new()
	fall.transform = Transform3D(Basis(), position)
	fall.motion = Vector3.DOWN * 4.0
	fall.exclude = [self]
	var moved := space.cast_motion(fall)
	drop = moved[0] * 4.0
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
### What is refused

Each with what to write instead:

- A ray or shape query cast on anything but the world's space state, or with its query made elsewhere (PGD0077,
  PGD0089): make the query in the function that casts it.
- A mask that isn't a number written there, an `exclude` of another node, `collide_with_bodies = false`,
  `hit_back_faces = false`, or another query property (PGD0078).
- A hit's key other than `position`, `normal` and `collider`, or a hit written to (PGD0079).
- A shape query whose shape isn't a box, sphere or capsule made in the function, `cast_motion` with no `motion`,
  another transform, or a result used for anything but `size()`, `is_empty()`, `if` and `for` (PGD0089).
- In C#, a query of another form is refused with PGC0003.
{% endtab %}
{% endtabs %}

## Next

- [Layers](layers.md) to choose which colliders a query meets.
- [Hitting what a player saw](hitting-what-a-player-saw.md) to cast a shot against the world as the shooter saw it.
- [Where it differs from your engine](differences.md) for how far an endless query reaches and the order of results.
