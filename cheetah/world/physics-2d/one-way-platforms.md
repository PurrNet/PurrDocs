---
description: Make 2D platforms that bodies jump up through from below and stand on from above.
---

# One-way platforms

Make a platform that players jump up through from below and land on from above.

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

## Make a one-way platform

{% tabs %}
{% tab title="Unity" %}
1. Add a `PlatformEffector2D` to the platform's object, as in any Unity project.
2. On the platform's collider, tick **Used By Effector**.

A collider beside it that isn't **Used By Effector** is solid from every side, as in Unity. The build points this out, in
case you didn't mean it.

## Drop down through a platform

Turn the platform's one-way side around with its **Rotational Offset**, as you do in Unity. Put this script on the platform:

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

- `DropThrough` and `Held` are events of your own. `[On<DropThrough>]` runs `Drop` when that event is sent.
- 180 makes the platform one-way from above, so what stands on it falls through on the next step.
- 0 makes it one-way from below again.

A platform can only turn its own effector. To turn another object's, call a method of its class.

## Effector settings

| In the Inspector | What it does in the match |
|---|---|
| **Surface Arc** | The directions, around the platform's up, from which a body stands on it |
| **Use One Way** | When off, the platform is solid from every side |
| **Rotational Offset** | Turns the platform's up counterclockwise. 90 is one-way from its left |
| **Use Side Friction**, **Use Side Bounce**, **Side Arc** | When friction and bounce are off (Unity's default), a body against a side within the **Side Arc** has none there. It slides down instead of clinging |
| **Use One Way Grouping**, **Collider Mask** | Not read. You get a warning where it would matter ([Limits](bodies-and-colliders.md#limits)) |

## Details

- **Reading the offset:** `rotationalOffset` gives the Inspector's value, or what your code set since. `+=` and the other
  operators work.
- **The build checks** that each object of a class like `Ledge` has a `PlatformEffector2D` that is on, and a collider that
  is **Used By Effector**.
- **The effector's other settings** can't be changed from code. They stay as the Inspector has them.
- **You hear one touch, on landing.** Unity also sends `OnCollisionEnter2D` with `collision.enabled` false as a body
  passes up through a platform. The match sends nothing there.
- **Only the touch's direction counts.** A body that lands tilted on a platform's corner can fall through, if the touch
  faces outside the **Surface Arc**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Tick **One Way Collision** on a `CollisionShape2D`, a `CollisionPolygon2D` or a tile's polygon.

The shape is solid from its node's -Y side, which is its top, as in Godot 4.7. Bodies pass through it from below and from
the sides. So do a [character's](character.md) moves and queries.
{% endtab %}
{% tab title="Three.js" %}
This section has no one-way platform for Three.js.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Details

- **One Way Collision Margin** isn't read. The match's physics keeps touches apart in its own way.
- On a `TileMapLayer`, one-way tiles that fill their whole square are merged along a row only.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
- A body that stops inside the platform falls back through it.
- The platform can move and turn with its body.
- A rollback in the middle of a jump replays it exactly the same way.
{% endtab %}
{% endtabs %}

## Next

- [Characters](character.md) for a platformer character that uses these platforms.
- [Layers](layers.md) to choose what meets what.
