---
description: Find what a 3D body would hit on its way, fill an array you keep, and see which queries aren't available.
---

# More 3D queries

{% tabs %}
{% tab title="Three.js / Unreal" %}
This page is about Unity and Godot. Everything for your engine is on [Raycasts and queries](../queries.md).
{% endtab %}
{% tab title="Unity" %}
## Find what your body would hit

`SweepTest` moves all colliders of a body along a direction, without moving the body. This measures how far there is room ahead:

```csharp
public class Dasher : SimulatedIdentity
{
    public float room;
    PurrRigidbody rb;

    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void Look()
    {
        var ahead = transform.forward;
        bool blocked = rb.SweepTest(ahead, out RaycastHit hit, 5);
        room = blocked ? hit.distance : 5;
    }
}
```

`SweepTestAll` gives you everything on the way, nearest first. Both follow the Layer Collision Matrix, and pass through what the body already touches.

## Fill an array you keep

`RaycastAll` and `OverlapSphere` make no garbage in simulated code, so you rarely need the `NonAlloc` forms. They work too:

```csharp
public class Crowd : SimulatedIdentity
{
    public LayerMask units;
    public int bosses;
    static readonly Collider[] found = new Collider[32];

    [Simulate]
    void Look()
    {
        bosses = 0;
        int count = Physics.OverlapSphereNonAlloc(
            transform.position, 2, found, units);
        for (int i = 0; i < count; i++)
            if (found[i].CompareTag("Boss")) bosses += 1;
    }
}
```

* **Read the array in the same method,** below the call, up to the count.
* **Give the array its length as a number,** and keep it `private`. Nothing stays in it between ticks.
* **A ray's or a cast's hits come nearest first,** so a short array keeps the nearest.

## What a hit gives you

| Type | Members |
|---|---|
| `RaycastHit` | `point`, `normal`, `distance`, `transform` (the body's object), `collider` |
| `Collider` | `CompareTag`, `GetComponent`, `transform`, `gameObject`, and [what you can change](../bodies-and-colliders.md#change-a-collider-while-the-game-runs) |

## What isn't available

| You want | Do this instead |
|---|---|
| `Physics.IgnoreCollision`, `IgnoreLayerCollision` | Put the objects on layers that don't meet, in the Layer Collision Matrix |
| `ClosestPoint`, `ComputePenetration` | `CheckSphere`, `CheckBox` or `CheckCapsule` tell you whether shapes overlap |
| `collider.Raycast` | `Physics.Raycast` with a layer mask |
| `hit.textureCoord`, `triangleIndex` and the like | `hit.point` and `hit.normal` |
| `Physics.queriesHitTriggers` | `QueryTriggerInteraction.Ignore`, written in the call |
| `Physics.Simulate`, `SyncTransforms` | Not needed. The match steps its physics every tick |
{% endtab %}
{% tab title="Godot" %}
## Find what your body would hit

`move_and_collide` with `true` moves the body's shapes along a motion, without moving the body. This measures how far there is room to the right:

{% code title="dasher.gd" %}
```gdscript
class_name Dasher
extends SimulatedRigidBody3D

var room := 5.0


#@simulate
func _look(_delta: float) -> void:
	room = 5.0
	var hit := move_and_collide(Vector3.RIGHT * 5.0, true)
	if hit:
		room = hit.get_travel().x
```
{% endcode %}

It hits what the body's own mask has, and never an area. It works on rigid bodies and characters.

## If a query gives an error

The build gives an error (`PGD0077`, `PGD0078`, `PGD0079` or `PGD0089`) for a query that the match can't make. Check these:

* **Make the query and its shape in the function that uses them,** and call it on `get_world_3d().direct_space_state`.
* **Use a box, sphere or capsule** as the shape.
* **Write the mask as a number,** and exclude only `self`.
* **From a ray's hit, read only** `position`, `normal` and `collider`.
{% endtab %}
{% tab title="Godot C#" %}
## Find what your body would hit

`MoveAndCollide` with `testOnly` moves the body's shapes along a motion, without moving the body. This measures how far there is room to the right:

{% code title="Dasher.cs" %}
```csharp
public partial class Dasher : SimulatedRigidBody3D
{
    public float Room;

    [Simulate]
    void Look()
    {
        Room = 5f;
        var hit = MoveAndCollide(Vector3.Right * 5f, testOnly: true);
        if (hit != null) Room = hit.GetTravel().X;
    }
}
```
{% endcode %}

It hits what the body's own mask has, and never an area. It works on rigid bodies and characters.

## Read a ray's hit

`IntersectRay` gives you a dictionary. Check `hit.Count > 0` first, then read:

* `hit["position"].AsVector3()`
* `hit["normal"].AsVector3()`
* `hit["collider"].As<Node3D>()`

## If a query gives an error

The build gives an error (`PGC0003`) for a query that the match can't make. Check these:

* **Make the query and its shape in the method that uses them,** and call it on `GetWorld3D().DirectSpaceState`.
* **Use a box, sphere or capsule** as the shape.
* **Write the mask as a number,** and exclude only this body.
{% endtab %}
{% endtabs %}

## Next

* [Layers](../layers.md): choose which colliders a query hits.
* [Collisions and triggers](../touches.md): run code when a touch starts or ends.
