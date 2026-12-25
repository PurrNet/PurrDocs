---
description: Choose which 2D objects collide with each other, and change it while the game runs.
---

# Layers

Use layers to choose what collides with what. For example, players can walk through each other but not through walls. A
[query](queries.md), such as a raycast, can also look at some layers only.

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

## Set what an object meets

{% tabs %}
{% tab title="Unity" %}
1. Set the object's **Layer**, as in any Unity project.
2. In **Project Settings > Physics 2D**, set which layers meet in the **Layer Collision Matrix**.

The build reads both. In simulated code (code that is part of the match and runs the same on every machine), you can use:

- `gameObject.layer`, to read and set, and `hit.collider.gameObject.layer`;
- `LayerMask` fields and `mask.value`;
- `LayerMask.NameToLayer` and `GetMask`, with the names written in the call.

A layer is a number and a mask is its bits, as in [3D](../physics/layers.md).

## Let layers pass through each other

Call `Physics2D.IgnoreLayerCollision(a, b)` in a `[Simulate]` method, which runs once every *tick*, a fixed step of the
match's time. This power-up lets the player walk through walls, but not the floor:

```csharp
public class PowerUp : SimulatedIdentity
{
    public bool ghost, wasGhost;

    [Simulate]
    void FixedUpdate()
    {
        if (ghost != wasGhost) // a power-up: walk through walls, but not the floor
        {
            Physics2D.IgnoreLayerCollision(LayerMask.NameToLayer("Player"), LayerMask.NameToLayer("Walls"), ghost);
            wasGhost = ghost;
        }
    }
}
```

- `IgnoreLayerCollision(a, b, false)` makes the two layers meet again.
- `Physics2D.SetLayerCollisionMask(layer, mask)` sets everything a layer meets at once.
- The change applies from this tick's physics step.

## Let two objects pass through each other

Call `Physics2D.IgnoreCollision(a, b)` with two colliders, in a `[Simulate]` method. This dropper falls through the
platform under it, and onto the next one:

```csharp
public class Dropper : SimulatedIdentity
{
    public bool dropping;

    [Simulate]
    void FixedUpdate()
    {
        if (dropping) // through the platform under it, and onto the next
        {
            var platform = Physics2D.OverlapPoint((Vector2)transform.position + Vector2.down);
            if (platform != null)
                Physics2D.IgnoreCollision(GetComponent<Collider2D>(), platform);
        }
    }
}
```

- `IgnoreCollision(a, b, false)` makes them meet again.
- `Physics2D.GetIgnoreCollision(a, b)` tells you if they ignore each other. The order doesn't matter.
- The change applies from this tick's physics step, and triggers are ignored too.

{% hint style="info" %}
**This covers all the colliders of both objects.** If an object has a box and a circle, both are ignored. Unity ignores
only the one you name. To ignore one collider alone, put it on a child object of its own, with no `PurrRigidbody2D`.
{% endhint %}

## Details

### Both ways of ignoring

- You can also call these from a method that a `[Simulate]` method calls.
- They are part of the match. After a rollback, and for a player who joins late, they are the same.
- Two colliders resting on each other part in that tick's step, and a sleeping body wakes, as in Unity.
- If they overlap when you make them meet again, they touch in the next step and are pushed apart. For layers, Unity's 2D
  physics touches one step later.

### Ignored colliders

- When two resting colliders part, each hears `OnCollisionExit2D` once.
- Queries still find an ignored collider, as in Unity.
- When a collider is destroyed, its pairs are forgotten.
- After you move a collider to a child object, `collision.collider`, `hit.collider` and the child's own
  `GetComponent<Collider2D>()` give the child's collider.

### The layer matrix

- It starts as your project's **Physics 2D** matrix, not 3D's.
- `Physics2D.GetIgnoreLayerCollision(a, b)` and `Physics2D.GetLayerCollisionMask(layer)` read it, with your code's
  changes.
- It is the same both ways round, as in Unity. `SetLayerCollisionMask(8, mask)` also changes layer 8's bit in every other
  layer's row.
- A layer outside 0 to 31 gives an error if you write it as a number in the call. If it is worked out while the game
  runs, the call changes nothing.

### If you get an error

When your code changes the matrix, code that reads it must be in a method. Reading it in a property or an operator gives
an error (PCS0521).

If your code is in several assemblies, read and change the matrix in the same one. The build tells you if you don't.

### Performance

- A project that uses only the Default layer, meeting every layer, pays nothing for layers. A game that never ignores
  colliders pays nothing for that either.
- If your code changes the matrix, every 2D collider checks it for each pair it may make. A changed row makes the
  colliders on its layer check again. Otherwise the matrix is read as constants.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set the body's **Collision Layer** and **Collision Mask** in the Inspector, as usual.

To change them while the game runs, use these in simulated code, which is part of the match and runs the same on every
machine:

- `collision_layer` and `collision_mask`;
- `set_collision_layer_value` and `set_collision_mask_value`.

In C#, they are `CollisionLayer` and so on. They work as in [3D](../physics/layers.md), which has a full example.
{% endtab %}
{% tab title="Three.js" %}
Set the `layer`, `mask` and `group` of the entity's `Physics2D.Body`. They work as in [3D](../physics/layers.md), which has
a full example.

To keep two bodies from touching, call `Physics2D.ignoreCollision(a, b)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
For one-sided contacts with layer changes while the game runs, see the
[Area query limits](../physics/layers.md#area-query-limits).
{% endtab %}
{% endtabs %}

## Next

- [Raycasts and queries](queries.md) to look at some layers only.
- [One-way platforms](one-way-platforms.md) for platforms that let bodies through from below.
