---
description: Make 2D platforms that bodies jump up through from below and stand on from above, with drop-through, the same on every machine.
---

# One-way platforms

A one-way platform lets a body jump up through it from below, and stands it on top when it comes down. A body that
stops while inside the platform falls back through it.

What a touch was let through belongs to the match, so a rollback in the middle of a jump plays it again exactly the
same way. The platform also moves and turns with its body.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A Platform Effector 2D

A `PlatformEffector2D` makes the colliders on its object that are **Used By Effector** a one-way platform in the match,
as in Unity. Its settings:

| In the Inspector | In the match |
|---|---|
| **Surface Arc** | The directions, about the platform's up, from which a body stands on it |
| **Use One Way** | Off, the platform is solid from every side |
| **Rotational Offset** | Turns the platform's up counterclockwise, as Unity does: 90 is one-way from its left |
| **Use Side Friction**, **Use Side Bounce**, **Side Arc** | Each off, as in Unity's default: a body against the platform's sides within the Side Arc has no friction or bounce there, so it slides down a side rather than clinging to it |
| **Use One Way Grouping**, **Collider Mask** | Not read, and reported where it would matter ([Bodies and colliders](bodies-and-colliders.md#not-carried-yet)) |

A collider beside the effector that isn't **Used By Effector** is solid from every side, in the match as in Unity. The
build points this out on the object, in case it was meant to be one-way.

## Dropping through

The platform's own class turns it by its **Rotational Offset**, which is how Unity does drop-through:

```csharp
public struct DropThrough : IEvent { }
public struct Held : IEvent { }

public class Ledge : SimulatedIdentity
{
    PlatformEffector2D effector;
    void Awake() { effector = GetComponent<PlatformEffector2D>(); }

    [On<DropThrough>] void Drop(DropThrough e) { effector.rotationalOffset = 180; } // what comes down on it falls through
    [On<Held>] void Hold(Held e) { effector.rotationalOffset = 0; }                 // one-way from below again
}
```

- Read, `rotationalOffset` gives what the Inspector set or what the code has set since. `+=` and the other operators
  work.
- Turning it wakes and resets contacts for bodies already resting on the platform, so they fall through on the next
  step.
- Only the object's own effector can be turned (its `GetComponent`, or a field it keeps that in). Turn another
  object's by calling a method of its class.
- The build checks that each object of the class has a `PlatformEffector2D` that's on, with its collider Used By
  Effector. The effector's other settings stay as the Inspector has them.

## Good to know

- **A touch a one-way platform lets through sends nothing.** Unity sends `OnCollisionEnter2D` with `collision.enabled`
  false as a body passes up through a platform. The match has no touch there, so a body that jumps up through a
  platform and lands hears `OnCollisionEnter2D` once, as it lands.
- **A one-way platform decides by the touch's direction alone.** A body coming down tilted onto a platform's corner,
  where the touch faces outside the Surface Arc, is let through.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## One Way Collision

Tick **One Way Collision** on a `CollisionShape2D`, a `CollisionPolygon2D` or a tile's polygon. The shape is solid from
its node's -Y (against its direction, as Godot 4.7 has it), and lets bodies through from below and from the sides.

A character's moves and queries pass through one-way shapes just as bodies do. **One Way Collision Margin** isn't read:
the match's physics keeps a touch apart in its own way.

On a `TileMapLayer`, whole-square one-way tiles are merged along a row only ([differences](differences.md)).
{% endtab %}
{% endtabs %}

## Next

- [Characters](character.md) for a platformer character that uses these platforms.
- [Layers](layers.md) for choosing what meets what.
