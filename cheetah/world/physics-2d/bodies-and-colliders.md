---
description: Add 2D bodies, choose their shape, and change a collider while the game runs.
---

# Bodies and colliders

A *body* is what physics moves. Its *colliders* give it a shape.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Choose a kind of body

| Kind | What moves it | Use it for |
|---|---|---|
| **Dynamic** | Gravity and pushes | Crates, balls |
| **Kinematic** | Only your code. It pushes dynamic bodies | Lifts, moving platforms |
| **Static** | Nothing | Ground, walls |

A collider can also be a **trigger**: bodies pass through it, and your code can react to that. Use one for a coin or a goal.

## Add a body

{% tabs %}
{% tab title="Unity" %}
1. Add a 2D collider to the object, such as a `BoxCollider2D`.
2. Choose **Add Component > PurrNet Cheetah > Purr Rigidbody 2D**.
3. Set its **Body Type**.

Ground and walls only need the collider.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Attach a script that extends one of these, and add `CollisionShape2D` or `CollisionPolygon2D` children:

| Extend | Use it for |
|---|---|
| `SimulatedRigidBody2D` | A dynamic body: crates, balls |
| `SimulatedAnimatableBody2D` | A kinematic body: lifts, moving platforms, a pinball flipper |
| `SimulatedCharacterBody2D` | A [character](character.md) |
| `SimulatedArea2D` | A trigger: coins, goals |

For ground and walls, use a `StaticBody2D` or a `TileMapLayer` without a script.
{% endtab %}
{% tab title="Three.js" %}
Give the object a `Physics2D.Body` and one or more colliders:

```ts
import { defineEntity, Physics2D, Vec2 } from "@purrnet/cheetah";

export const Ball = defineEntity({
    body: new Physics2D.Body({ type: "dynamic" }),
    circle: new Physics2D.CircleCollider({ radius: 0.5, bounce: 0.6 }),
});

export const Wall = defineEntity({
    body: new Physics2D.Body({ type: "static" }),
    box: new Physics2D.BoxCollider({ size: new Vec2(1, 4) }),
});
```

`type` can also be `"kinematic"`. For a trigger, set `trigger: true` on the collider.

| Collider | Its shape |
|---|---|
| `BoxCollider` | `size`, `offset` |
| `CircleCollider` | `radius`, `offset` |
| `CapsuleCollider` | `a` and `b`, the centers of its two circles, and `radius` |
| `PolygonCollider` | Convex `points`, and a `radius` that rounds the corners |
| `SegmentCollider` | A line from `a` to `b` |
| `ChainCollider` | A line through `points`. `loop` closes it |
| `TilemapCollider` | [A level of square tiles](bodies-and-colliders/details.md#make-a-level-from-tiles) |
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Convert objects that use Unity's physics

* **Many objects:** select them in the Hierarchy, right-click and choose **PurrNet Cheetah > Make Bodies Simulated**. It also converts everything under them.
* **One component:** right-click the `Rigidbody2D` or the joint in the Inspector, and choose **Make Simulated**.

Each `Rigidbody2D` and 2D joint becomes Cheetah's version of it, with the same values. Undo brings the old ones back.
{% endtab %}
{% endtabs %}

## Change a collider while the game runs

{% tabs %}
{% tab title="Unity" %}
This character crouches while its owner holds S:

```csharp
public class Croucher : SimulatedIdentity
{
    BoxCollider2D box;

    void Awake() => box = GetComponent<BoxCollider2D>();

    [Simulate]
    void Crouch()
    {
        bool down = Input.GetKey(KeyCode.S);
        box.size = new Vector2(1, down ? 1 : 2);
        box.offset = new Vector2(0, down ? -0.5f : 0);   // keep the feet in place
    }
}
```

| Write | What it does |
|---|---|
| `box.size`, `circle.radius`, `capsule.size` | Resizes it |
| `collider.offset` | Moves it on its body |
| `collider.enabled = false` | Turns it off. Nothing touches it, and no query finds it |
| `collider.isTrigger = true` | Lets bodies pass through it |
| `collider.sharedMaterial = ice` | Gives it another `PhysicsMaterial2D` |

They work on your own colliders and on another object's.
{% endtab %}
{% tab title="Godot" %}
This character crouches while its owner holds Down:

{% code title="croucher.gd" %}
```gdscript
class_name Croucher
extends SimulatedCharacterBody2D

@onready var box: CollisionShape2D = $Box   # a RectangleShape2D


#@simulate
func _crouch(_delta: float) -> void:
	var down := Input.is_action_pressed("ui_down")
	box.shape.size.y = 50.0 if down else 100.0
	box.position.y = 25.0 if down else 0.0   # keep the feet in place
```
{% endcode %}

| Write | What it does |
|---|---|
| `box.shape.size`, `circle.shape.radius` | Resizes it |
| `box.position` | Moves it on its body |
| `box.disabled = true` | Turns it off. Nothing touches it, and no query finds it |

To change another body's shape, drop its node on an exported field.

Nodes that share a shape resource are resized together, as always in Godot. For a shape per copy, tick **Resource > Local to Scene**.
{% endtab %}
{% tab title="Godot C#" %}
This character crouches while its owner holds Down:

{% code title="Croucher.cs" %}
```csharp
public partial class Croucher : SimulatedCharacterBody2D
{
    [Export] public CollisionShape2D Box;   // a RectangleShape2D

    [Simulate]
    void Crouch()
    {
        bool down = Input.IsActionPressed("ui_down");
        ((RectangleShape2D)Box.Shape).Size = new Vector2(50f, down ? 50f : 100f);
        Box.Position = new Vector2(0f, down ? 25f : 0f);   // keep the feet in place
    }
}
```
{% endcode %}

| Write | What it does |
|---|---|
| `Size` of a rectangle, `Radius` of a circle | Resizes it |
| `Box.Position` | Moves it on its body |
| `Box.Disabled = true` | Turns it off. Nothing touches it, and no query finds it |

To change another body's shape, drop its node on an exported field.

Nodes that share a shape resource are resized together, as always in Godot. For a shape per copy, tick **Resource > Local to Scene**.
{% endtab %}
{% tab title="Three.js" %}
Take the collider as a parameter. This character crouches while its owner holds a key:

```ts
import { Physics2D, simulate, Simulated, Vec2 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Croucher extends Simulated {
    @simulate crouch(box: Physics2D.BoxCollider, controls: Controls) {
        box.size = new Vec2(1, controls.down ? 1 : 2);
        box.offset = new Vec2(0, controls.down ? -0.5 : 0);   // keep the feet in place
    }
}
```

* **To turn a collider off,** set `box.enabled = false`. Nothing touches it, and no query finds it.
* **Set a `Vec2` as a whole:** `box.size = new Vec2(1, 2)`, not `box.size.y = 2`.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **A Unity `Rigidbody2D` isn't part of the match,** and neither is anything under it. Use one for debris or a ragdoll that each player sees differently.
* **The match reads a tilemap when you build.** Tiles that your code changes later have no effect on it. Make each tile that can break a prefab with a simulated script and a collider.
* **Does a box catch on tiles?** Add a `CompositeCollider2D` to the tilemap, or give the box a small **Edge Radius**.

{% version range="<=0.58.0" %}
* **Keep tilemap colliders in a scene.** In a prefab they are left out of the match, with a warning. A `CompositeCollider2D` needs a `Rigidbody2D` with **Body Type** Static.
{% endversion %}

{% version range=">0.58.0" %}
* **To move an object with a `CompositeCollider2D`,** [convert it](#convert-objects-that-use-unitys-physics) and leave Unity's `Rigidbody2D` on it. The composite needs one, and the match doesn't use it.
{% endversion %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **An `Area2D` without a script** is only part of the match if a field of a simulated script points to it.
* **Bodies follow the node they're under,** except a `RigidBody2D` or a `CharacterBody2D`, which move by themselves.
{% endtab %}
{% tab title="Three.js" %}
* **A body weighs what its colliders weigh:** their area times their `density`. Colliders that are off, and triggers, weigh nothing.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
* **Scripts on a `SimulatedRigidBody2D` can't read `mass`.** The physics does use the Inspector's **Mass**. If your code needs the number, export a field with the same value.
{% endtab %}
{% endtabs %}

## Next

* [Body and collider settings](bodies-and-colliders/details.md): what each setting does in the match, and what isn't supported.
* [Push and move bodies](moving-bodies.md): move what you set up.
* [Collisions and triggers](touches.md): run code when bodies touch.
* [Layers](layers.md): choose which bodies touch each other.
