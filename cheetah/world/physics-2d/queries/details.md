---
description: Measure the distance between 2D colliders, cast your own collider, and filter by angle, layer or trigger.
---

# More 2D queries

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
This page is about Unity's `Physics2D`. Everything for your engine is on [Raycasts and queries](../queries.md).
{% endtab %}
{% tab title="Unity" %}
## Measure a distance

`Distance` gives you the gap between two colliders. It is negative if they overlap:

```csharp
public class Magnet : SimulatedIdentity
{
    public Collider2D metal;
    public bool near;

    [Simulate]
    void Look()
    {
        var gap = GetComponent<Collider2D>().Distance(metal);
        near = gap.isValid && gap.distance < 0.5f;
    }
}
```

* `gap.pointA` and `gap.pointB` are the two nearest points.
* `collider.OverlapPoint(point)` tells you whether a point is inside.
* `collider.ClosestPoint(point)` gives you the point of the collider that is nearest.

## Cast your own collider

`Cast` tells you what a collider, or a whole body, would hit if it moved:

```csharp
public class Feeler : SimulatedIdentity
{
    public bool landing;
    RaycastHit2D[] hits = new RaycastHit2D[4];

    [Simulate]
    void Look()
    {
        var feet = GetComponent<Collider2D>();
        landing = feet.Cast(Vector2.down, hits, 0.1f) > 0;
    }
}
```

It returns how many hits there are, nearest first. It hits every layer, and triggers. `collider.Raycast` starts from the middle of the collider and passes through that collider.

## Filter by angle, layer or trigger

A `ContactFilter2D` keeps only some hits. This ground check counts only what is below the character. Set the filter in the Inspector: **Use Normal Angle**, from 45 to 135.

```csharp
public class Mover : SimulatedIdentity
{
    public ContactFilter2D ground;
    public bool grounded;

    [Simulate]
    void Look() =>
        grounded = GetComponent<PurrRigidbody2D>().IsTouching(ground);
}
```

You can pass a filter to `IsTouching`, `GetContacts`, `Overlap`, `Cast` and `collider.Raycast`. The queries that start with `Physics2D`, such as `Physics2D.Raycast`, take a layer mask instead.

## Read the touches

* **Pass an array or a list** to `GetContacts`, `Cast` or `Overlap`. An array is filled up to its length, and a list gets everything. Each call returns how many there are.
* **`GetContacts` with `ContactPoint2D`s** gives you the points of solid touches. With `Collider2D`s it gives you each collider once, triggers included.
* **`IsTouchingLayers` counts triggers too.** Something inside a trigger on the Water layer touches Water.

## What isn't available

| You want | Do this instead |
|---|---|
| `RaycastNonAlloc` and the other `NonAlloc` forms | `RaycastAll` and the other `All` forms |
| `Physics2D.Raycast` with a `ContactFilter2D` or a results list | A layer mask, and the `All` form |
| `minDepth`, `maxDepth` | Leave them out. The match's 2D bodies have no depth |
| `Overlap`, `Cast` or `Distance` from another place and angle | They start from where the collider is |
| `Physics2D.GetRayIntersection` | `Physics2D.OverlapPoint` at the point where the ray crosses z = 0 |
| `Physics2D.queriesHitTriggers`, `queriesStartInColliders` | Both are always on. Use a layer mask to leave something out |
| `Physics2D.Simulate`, `SyncTransforms` | Not needed. The match steps its physics every tick |
{% endtab %}
{% endtabs %}

## Next

* [Layers](../layers.md): choose which colliders a query hits.
* [Collisions and triggers](../touches.md): run code when a touch starts or ends.
