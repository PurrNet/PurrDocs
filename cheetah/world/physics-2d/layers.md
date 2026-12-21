---
description: Choose which 2D colliders meet with layers and masks, make two colliders ignore each other, and change the collision matrix as the game runs.
---

# Layers

As in [3D](../physics/layers.md), layers decide what meets what: each collider is on a layer and meets the layers it is
set to meet, and a query meets the layers its mask has.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Each 2D collider is on its object's **Layer**, and meets what Physics 2D's **Layer Collision Matrix** (Project Settings
> Physics 2D) has its layer meet, as in Unity. purr reads both when it builds the game. A collider on Default, where
Default meets every layer, is baked as before, so a project that doesn't use layers pays nothing for them.

In simulated code a layer is its number and a mask its bits, as in [3D](../physics/layers.md):

- `LayerMask` fields and `mask.value`;
- `LayerMask.NameToLayer` and `GetMask` with names written in the call;
- `gameObject.layer`, read and set (`hit.collider.gameObject.layer`);
- `Physics2D.GetIgnoreLayerCollision(a, b)` and `Physics2D.GetLayerCollisionMask(layer)`, which read the project's
  Physics 2D matrix (not 3D's), or the game's own where its code changes it ([below](#the-matrix-changed-from-code)).

## Colliders that never touch

`Physics2D.IgnoreCollision(a, b)` in a `[Simulate]` method (or a method it calls) makes two colliders pass through each
other from this tick's physics step, sensors included. `IgnoreCollision(a, b, false)` makes them meet again, and
`Physics2D.GetIgnoreCollision(a, b)` asks, either way round.

This dropper falls through the platform under it, and onto the next one:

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

- Two colliders resting on each other part in that tick's step, each hearing `OnCollisionExit2D` once, and a sleeping
  body wakes, as in Unity. Told to meet again while they overlap, they touch in the next step and are pushed apart.
- **A pair is two objects' colliders, all of them.** In the match's code a collider is its object's, so an object with
  a box and a circle ignores both with the other's, where Unity ignores only the one you named. To ignore one collider
  alone, put it on a child object of its own (with no `PurrRigidbody2D`): `collision.collider`, `hit.collider` and the
  child's own `GetComponent<Collider2D>()` are that child's.
- Queries still meet an ignored collider, as Unity's do.
- The pairs belong to the match: a snapshot, a rollback and a player who joins late all have them. A pair whose
  collider is destroyed goes away.
- A game that never calls these pays nothing for them.

## The matrix changed from code

`Physics2D.IgnoreLayerCollision(a, b)` in a `[Simulate]` method (or a method it calls) sets two layers apart in Physics
2D's Layer Collision Matrix from this tick's physics step. `IgnoreLayerCollision(a, b, false)` sets them to meet again,
and `Physics2D.SetLayerCollisionMask(layer, mask)` sets a layer's whole row. `GetIgnoreLayerCollision` and
`GetLayerCollisionMask` read the matrix as the code has left it.

This power-up lets the player walk through walls, but not the floor:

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

- The matrix starts as your project's (Project Settings > Physics 2D), and is the same both ways round, as Unity's is:
  `SetLayerCollisionMask(8, mask)` sets layer 8's bit in every other layer's row as `mask` has that layer.
- Two colliders resting on each other part in that tick's step, and a sleeping body wakes, as in Unity. **Layers set to
  meet again while their colliders overlap touch in the next step** and are pushed apart; Unity's 2D physics touches a
  step later.
- A layer outside 0 to 31 is an error where it's a number in the call, as Unity's throws. Worked out while the game
  runs, it changes nothing.
- The matrix belongs to the match: a snapshot, a rollback and a player who joins late all have it.
- In a game whose code changes the matrix, code that reads it must be in a method: a property or an operator that
  reads it is refused (PCS0521). With your code in several assemblies, read and change it in the same one: purr tells
  you so when it builds the game.
- **What it costs:** a game whose code changes the matrix has every 2D collider check it for each pair it may make,
  and a changed row has the colliders on its layer checked again. A game that never calls these has none of that, and
  reads the project's matrix as constants.
{% endtab %}
{% tab title="Godot / Godot C#" %}
A 2D body's **Collision Layer** and **Collision Mask** are read and set as in [3D](../physics/layers.md):
`collision_layer`, `collision_mask`, `set_collision_layer_value` and `set_collision_mask_value` (in C#,
`CollisionLayer` and the others).
{% endtab %}
{% tab title="Three.js" %}
A body's `layer`, `mask` and `group` work as in [3D](../physics/layers.md). `Physics2D.ignoreCollision(a, b)` keeps two
bodies from touching ([Joints](joints.md)).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
For one-sided contacts with layer changes at runtime, see the [Area query limits](../physics/layers.md#area-query-limits).
{% endtab %}
{% endtabs %}

## Next

- [Queries and raycasts](queries.md) to use masks in your queries.
- [One-way platforms](one-way-platforms.md) for platforms that let bodies through from below.
