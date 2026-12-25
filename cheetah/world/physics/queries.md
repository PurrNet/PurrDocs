---
description: Find what is below, ahead or nearby with rays, shape casts and overlaps, with the same answer on every machine.
---

# Raycasts and queries

Ask the physics what is where: is there ground below me, what did my shot hit, who is near this bomb?

| Query | What it finds |
|---|---|
| **Ray** | The first thing along a line |
| **Cast** | What a shape meets as it moves along a path |
| **Overlap** | What touches a shape at a place |

Ask in *simulated* code, the code that runs as part of the match. Every machine then gets the same answer.

## Check the ground with a ray

{% tabs %}
{% tab title="Unity" %}
This script casts a short ray down. It checks whether something is there, and whether that is a `Crate`:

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

* The ray starts at the object and goes 1.1 meters down.
* `groundLayers` limits it to the layers you pick in the Inspector. See [Layers](layers.md).
* `hit` tells you what the ray met.
{% endtab %}
{% tab title="Godot" %}
This script casts a short ray down. It checks whether something is there, and whether that is a `Crate`:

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

* The ray goes from the body to 1.1 meters below it. The last `1` is the mask: the layers to look at.
* `query.exclude = [self]` skips this body.
* `hit` is empty if the ray met nothing. Otherwise it has `position`, `normal` and `collider`.

Make the query and cast it in the same function.
{% endtab %}
{% tab title="Godot C#" %}
This script casts a short ray down and checks whether something is there:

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

The ray goes from the body to 1.1 meters below it. `hit.Count > 0` means it met something. Check that first, then read the hit:

* `hit["position"].AsVector3()` for the point
* `hit["normal"].AsVector3()` for the normal
* `hit["collider"].As<Node3D>()` for the node
{% endtab %}
{% tab title="Three.js" %}
This class casts a short ray down and checks whether something is there:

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

* The ray goes from the body to 1.1 meters below it. `hit` is `null` if it met nothing.
* `ignore: this` skips the asking entity's own body.
* `mask: 1` looks only at layer 1. See [Layers](layers.md).
* `@after(Stages.Physics)` asks after the physics step, so it reads what this tick's step made.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Stomper.h" %}
```cpp
UCLASS()
class AStomper : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() bool bGrounded = false;
	UPROPERTY() bool bStomped = false;

	SIMULATE() void Look()
	{
		FHitResult Hit;
		const FVector At = GetActorLocation();
		bGrounded = Match::LineTrace(Hit, At, At - FVector(0, 0, 110), this, ECC_WorldStatic);
		if (bGrounded && Cast<ACrate>(Hit.GetActor()))
			bStomped = true;
	}
};
```
{% endcode %}

* `Match::LineTrace` stops at the first body that blocks the channel, and fills an `FHitResult`.
* `Hit.GetActor()` is null for scenery.
* The Actor you give is passed by. To pass by several, write `{this, Shield}` or give an array.
{% endtab %}
{% endtabs %}

## Find what is near

{% tabs %}
{% tab title="Unity" %}
`Physics.OverlapSphere` gives an array of what touches a sphere. The [blast example](moving-bodies.md#push-everything-in-a-blast) uses it.

In code that runs often, use the `NonAlloc` form. It fills an array your class keeps and returns how many it found:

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

Read the array in the same method, below the call, with a `for` loop up to `count`.

Use `OverlapBox` and `OverlapCapsule` for other shapes. If you only need yes or no, use `CheckSphere`, `CheckBox` or `CheckCapsule`.
{% endtab %}
{% tab title="Godot" %}
This sensor counts what is within 2 meters on layer 4, and measures how far a box could drop below it:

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

1. Make a `SphereShape3D`, `BoxShape3D` or `CapsuleShape3D` in the function.
2. Give it to a `PhysicsShapeQueryParameters3D`. Set its `transform` to `global_transform` or `Transform3D(Basis(), at)`.
3. Call `intersect_shape` for what the shape touches: a list whose items' `collider` is the node.
4. Or set a `motion` and call `cast_motion` for how far along it the shape can go. That is `[0]` of the result, a fraction of the motion.

You can also set a `collision_mask`, and `exclude = [self]` to skip this body.
{% endtab %}
{% tab title="Godot C#" %}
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

1. Make a `SphereShape3D`, `BoxShape3D` or `CapsuleShape3D` in the method.
2. Give it to a `PhysicsShapeQueryParameters3D`. Set its `Transform` to `GlobalTransform` or `new Transform3D(Basis.Identity, at)`.
3. Call `IntersectShape` for what the shape touches: an array whose items' `["collider"]` is the node.
4. Or set a `Motion` and call `CastMotion` for how far along it the shape can go. That is `[0]` of the result, a fraction of the motion.

You can also set a `CollisionMask`, and `Exclude = new Godot.Collections.Array<Rid> { GetRid() }` to skip this body.
{% endtab %}
{% tab title="Three.js" %}
* `overlap(shape, at)` gives every entity whose body the shape overlaps.
* `inside(sensor)` gives every entity in a trigger's shapes now.

The shape is a `BoxCollider`, a `SphereCollider` or a `CapsuleCollider`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Bomb.h" %}
```cpp
UCLASS()
class ABomb : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TArray<TObjectPtr<ACrate>> Near;

	SIMULATE() void Explode()
	{
		Match::SphereOverlapActors(Near, GetActorLocation(), 300, this);
		for (ACrate* Crate : Near)
			Crate->Body->AddImpulse((Crate->GetActorLocation() - GetActorLocation()).GetSafeNormal() * 800, true);
		Destroy();
	}
};
```
{% endcode %}

The type of the array decides what it finds: here, crates only. There are three of these: `SphereOverlapActors`, `BoxOverlapActors` and `CapsuleOverlapActors`.

## Sweep a shape

`Match::SphereTrace`, `BoxTrace` and `CapsuleTrace` move a shape along a path and give the first hit.

## Find everything along a path

Each trace has a `Multi` form, which also gives what only overlaps on the way. The `ForObjects` form looks for kinds of object instead of a channel. You can use both together.

## Choose what a trace meets

* The channel is `ECC_Visibility` if you name none. The **Pawn** preset ignores it. To hit characters, trace by `ECC_Pawn` or for the object.
* Write the channel out, as in `ECC_Pawn` or `ECC_GameTraceChannel1`. The build works out what blocks it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Sweep a shape

Use `SphereCast`, `BoxCast` or `CapsuleCast` to find what a shape meets along a path. They work as in Unity.

## Find everything along a path

Use `RaycastAll`, or the `All` form of a cast. You get each collider's first hit, nearest first.

## Skip triggers

Queries meet triggers too. To skip them, pass `QueryTriggerInteraction.Ignore` in the call.
{% endtab %}
{% tab title="Godot" %}
## Meet areas, or what the ray starts in

Set these on a ray's query:

* `collide_with_areas = true` to meet areas.
* `hit_from_inside = true` to meet what the ray starts inside of. The hit is at the start, with a normal of zero.
{% endtab %}
{% tab title="Godot C#" %}
## Meet areas, or what the ray starts in

Set these on a ray's query:

* `CollideWithAreas = true` to meet areas. Read [Area query limits](layers.md#area-query-limits) first.
* `HitFromInside = true` to meet what the ray starts inside of. The hit is at the start, with a normal of zero.
{% endtab %}
{% tab title="Three.js" %}
## Sweep a shape

`cast(shape, from, to)` moves a shape along a path and gives the first hit. `castAll` gives every hit.

## Find everything along a ray

`raycastAll(from, to)` gives every hit, nearest first. `raycast(from, to)` gives the first one, or `null`.

## Choose what a query meets

Each query takes `{ ignore, includeSensors, mask }`:

* `ignore` skips an entity's body. Use `ignore: this` for the asking entity's own.
* `includeSensors` is for meeting triggers.
* `mask` is the layers to look at.
{% endtab %}
{% endtabs %}

## Details

**A query sees the world as the last physics step left it.** That is why every machine gets the same answer.

{% tabs %}
{% tab title="Unity" %}
**Plain C# asks a different physics.** `Physics.Raycast` in `Update` or in a button's method asks Unity's own physics, not the match's. It meets the level's colliders. It meets a simulated body's colliders only when the runner's **Physics Mirror** is on. Use it for what only shows, such as a cursor or a hover outline. Ask in a `[Simulate]` method for anything that decides the game. See [Physics outside simulated code](plain-code.md#find-a-simulated-body-with-a-mouse-ray).

### What works in simulated code

Every overload of these works:

* **Rays:** `Raycast`, `RaycastAll`, `RaycastNonAlloc`, `Linecast`
* **Casts:** `SphereCast`, `BoxCast`, `CapsuleCast`, and their `All` and `NonAlloc` forms
* **Overlaps:** `OverlapSphere`, `OverlapBox`, `OverlapCapsule`, and their `NonAlloc` forms
* **Checks:** `CheckSphere`, `CheckBox`, `CheckCapsule`

You can also use:

* **Masks:** a `LayerMask` or an `int`, `Physics.AllLayers`, `DefaultRaycastLayers` and `IgnoreRaycastLayer`
* **World settings:** `Physics.gravity` and `Physics.bounceThreshold`, read and set
* **A `Ray`:** `origin`, `direction` and `GetPoint`
* **A `RaycastHit`:** `point`, `normal`, `distance`, `transform` (the object of the body it hit) and `collider` (the object of the collider it hit)
* **A `Collider` from a query:** it stands for its object. `hit.collider.transform`, `hit.collider.gameObject`, `hit.collider.GetComponent<Enemy>()` and `hit.collider == null` work as in Unity
* **An array from a query:** its `Length`, its elements and `foreach`

A second collider of one kind on an object, such as an L's second box, counts as its own collider. `hit.collider == other` tells the two apart. Its `gameObject`, `transform`, `GetComponent` and `CompareTag` are its object's.

### An array a NonAlloc query fills

* **Make it with its length as a number,** such as `new Collider[32]`. `buffer.Length` is that length.
* **Keep it out of the Inspector:** `private`, or `static readonly`. A field and a local work the same, because nothing is kept in it between ticks.
* **It keeps as many results as it is long.** The hits of a ray or a cast come nearest first, so a short array keeps the nearest. Unity doesn't document its order.
* **For only the count,** you can make the array in the call: `Physics.OverlapSphereNonAlloc(p, r, new Collider[1])`. The count is at most its length.
* **A collider whose object is off isn't found,** as in Unity.

## If you get an error

### A query or member that isn't supported (PCS0533)

| You wrote | Write instead |
|---|---|
| A `QueryTriggerInteraction` kept in a variable | Write it in the call: `QueryTriggerInteraction.Ignore` |
| `Physics.queriesHitTriggers` | `QueryTriggerInteraction.Ignore` in each query that should skip triggers |
| `hit.textureCoord`, `barycentricCoordinate`, `triangleIndex`, `lightmapCoord` | `hit.point` and `hit.normal` |
| Another object's `collider.enabled` set (`hit.collider.enabled = false`) | Turn it off in that object's own class ([Turn a collider off](layers.md#turn-a-collider-off)) |
| Another object's `collider.isTrigger`, read or set (`other.isTrigger`) | Set it in that object's own class. To tell triggers apart, use their layer: `other.gameObject.layer` |
| `ClosestPoint`, `ClosestPointOnBounds`, `collider.Raycast` | Not supported yet. `Physics.Raycast` meets the first of all colliders |
| `Physics.IgnoreCollision`, `IgnoreLayerCollision` | Put the objects on layers that don't meet in the Layer Collision Matrix (Project Settings > Physics) |
| `Physics.ClosestPoint`, `ComputePenetration` | `CheckSphere`, `CheckBox` or `CheckCapsule` to know whether shapes overlap |
| `Physics.Simulate`, `SyncTransforms`, `autoSimulation`, the solver settings | Remove it. The match steps its physics every tick |

### Mistakes with a NonAlloc array

| You wrote | Write instead |
|---|---|
| The array read in another method, or above the call | Call the query in that method, above the read. Or keep what you need of it (a count, a place, an entity) in a field |
| The call under an `if`, and the read outside that `if` | Put the read under the same `if`, or the call outside it |
| `foreach (var c in buffer)` | `for (int i = 0; i < count; i++)`. A `foreach` goes over the whole array, past what this call found |
| `buffer[0] = null`, or the array passed to a method | A local (`var hit = buffer[0];`), and pass on the element |
| A public array, or one whose length isn't a number | `private static readonly Collider[] buffer = new Collider[16];` |

### A query in an operator or an initializer (PCS0521)

An operator or a constant initializer can't ask `Physics`. Ask in a method or a property of your simulated class.
{% endtab %}
{% tab title="Godot" %}
* A ray meets the faces of a concave shape and a height map from both sides, as with Godot's default for `hit_back_faces`.
* You can read a hit as a key, `hit["position"]`, or as an attribute, `hit.position`.

## If you get an error

| Error | Cause | Fix |
|---|---|---|
| PGD0077, PGD0089 | The query is cast on something other than the world's space state, or is made in another function | Use `get_world_3d().direct_space_state`, and make the query in the function that casts it |
| PGD0078 | A mask that isn't a number written there, an `exclude` of another node, `collide_with_bodies = false`, `hit_back_faces = false`, or another query property | Write the mask as a number, exclude only `self`, and remove the other properties |
| PGD0079 | A hit's key other than `position`, `normal` and `collider`, or a hit written to | Read only those three, and don't change the hit |
| PGD0089 | A shape query's shape isn't a box, sphere or capsule made in the function | Make one of those shapes in the function |
| PGD0089 | `cast_motion` with no `motion`, or a `transform` in another form | Set `motion`, and use one of the two transforms above |
| PGD0089 | A result used for anything but `size()`, `is_empty()`, `if` and `for` | Use only those |
{% endtab %}
{% tab title="Godot C#" %}
* A ray meets the faces of a concave shape and a height map from both sides, as with Godot's default for `hit_back_faces`.

## If you get an error

A query in a form that isn't supported gives an error (PGC0003). Check these:

* **Where:** cast on `GetWorld3D().DirectSpaceState`, and make the query in the method that casts it.
* **Ray hits:** read only `position`, `normal` and `collider`, and don't change the hit.
* **Shapes:** use a box, sphere or capsule made in the method, with one of the two transforms above. `CastMotion` needs a `Motion`.
* **Query properties:** write the mask as a number, and exclude only this body. `CollideWithBodies = false` and `HitBackFaces = false` aren't supported.
{% endtab %}
{% tab title="Three.js" %}
A hit has these members:

* `entity`: what it met
* `part`: the collider it met, where the body has a second one
* `point` and `normal`
* `fraction`: how far along the way it is
{% endtab %}
{% tab title="Unreal" %}
**A trace that starts inside a shape** passes that shape by.

**In a Blueprint**, use the nodes under **Cheetah > Match > Traces**, such as **Match Line Trace By Channel** and **Match Sphere Overlap Actors**.

**Unreal's own traces ask a different world.** `LineTraceSingleByChannel` asks this machine's world, not the match's. Its nodes give an error in a simulated graph.
{% endtab %}
{% endtabs %}

## Next

* [Layers](layers.md): choose which colliders a query meets.
* [Lag compensation](hitting-what-a-player-saw.md): check a shot against the world as the shooter saw it.
* [Differences from your engine](differences.md): how far an endless query reaches, and the order of results.
