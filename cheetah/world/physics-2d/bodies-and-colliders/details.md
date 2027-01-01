---
description: What each 2D body, collider and material setting does in the match, and what isn't supported.
---

# Body and collider settings

A page to look things up. For a first body, start with [Bodies and colliders](../bodies-and-colliders.md).

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](../README.md) instead.
{% endtab %}
{% tab title="Unity" %}
## Settings that work as in Unity

| Where | Settings |
|---|---|
| **Purr Rigidbody 2D** | **Body Type**, **Material**, **Simulated**, **Use Auto Mass**, **Mass**, **Linear Damping**, **Angular Damping**, **Gravity Scale**, **Collision Detection**, **Sleeping Mode**, **Constraints** |
| **2D colliders** | Box, circle, capsule, polygon, edge, tilemap and composite. **Offset**, size, **Edge Radius**, **Density**, **Is Trigger**, **Used By Effector** |
| **Physics Material 2D** | **Friction** and **Bounciness** |
| **Project Settings > Physics 2D** | **Gravity**, **Bounce Threshold** and the **Layer Collision Matrix** |

Colliders on child objects belong to the body above them, and they scale, turn and mirror with their objects.

## What isn't supported

The build gives a warning for these, and the rest of the game still works.

| You have | What to do instead |
|---|---|
| **Layer Overrides** on a collider or a body | Use the Layer Collision Matrix |
| **Use Full Kinematic Contacts** | Turn it off. A kinematic body only touches dynamic bodies |
| `CustomCollider2D` | Use one of the other colliders |
| **Friction Combine** other than Mean, **Bounce Combine** other than Maximum | Set them to Mean and Maximum. The match always mixes them that way |
| An `EdgeCollider2D` with **Use Adjacent Start Point** or **End Point** | Turn them off |
| A `PolygonCollider2D` whose path crosses itself or another path, or that is thinner than a centimeter | Draw a path that doesn't cross, with some room inside |
| A body turned around X or Y | Flip the sprite or a child object, not the body |
| `SurfaceEffector2D`, `AreaEffector2D`, `BuoyancyEffector2D`, `PointEffector2D` | [Push the bodies yourself](#replace-an-effector) |

To keep an object's physics in Unity only, add `UnityOnlyPhysics` to it.

{% version range="<=0.58.0" %}
**A dynamic body without a collider, or with only `EdgeCollider2D`s, doesn't fall,** because it has no mass. Give it another collider, such as a trigger, or make it Kinematic.
{% endversion %}

## Replace an effector

This wind zone pushes everything inside its trigger, as an `AreaEffector2D` would:

```csharp
public class Wind : SimulatedIdentity
{
    public Vector2 force = new Vector2(10, 0);
    public List<GameObject> inside = new();

    [On<Events.Touched2D>]
    void OnTriggerEnter2D(Collider2D other) => inside.Add(other.gameObject);

    [On<Events.Parted2D>]
    void OnTriggerExit2D(Collider2D other) => inside.Remove(other.gameObject);

    [Simulate]
    void Blow()
    {
        foreach (var go in inside)
        {
            var rb = go.GetComponent<PurrRigidbody2D>();
            if (rb != null) rb.AddForce(force);
        }
    }
}
```

## Materials

A `PhysicsMaterial2D` field holds the friction and bounciness of the material you pick in the Inspector. Give one to a collider, or create a new one:

```csharp
public class Skater : SimulatedIdentity
{
    public PhysicsMaterial2D ice;

    public void Land(bool onIce)
    {
        var own = GetComponent<Collider2D>();
        own.sharedMaterial = onIce
            ? ice
            : new PhysicsMaterial2D { friction = 1 };
    }
}
```

* **`collider.sharedMaterial = null`** gives the collider its body's material again.
* **Without any material,** the friction is 0.4 and nothing bounces, as in Unity.
* **You can't change a material itself** (`ice.friction = 0`), because that would change every collider that uses it. Give the collider a new one.

## Collider rules

* **`GetComponent<Collider2D>()`** gives the first collider on the object, and `GetComponent<BoxCollider2D>()` the first box. It is `null` if there is none.
* **While a collider is off,** its touches end with an `OnCollisionExit2D`, and a body that sleeps on it wakes up.
* **A collider that is off, or a trigger, weighs nothing.** With **Use Auto Mass**, the body gets lighter.
* **When a trigger becomes solid,** it pushes out what is inside it.
* **The points of a polygon or an edge can't change** while the game runs. Give the object two colliders, and turn one off.
* **Resize your own collider where you can.** If your code resizes another object's, every collider in the game is kept ready for it, at a small cost each tick.

## A `Rigidbody2D` that is left over

An object with Unity's `Rigidbody2D` stays with Unity's physics. The build warns you where that is probably a mistake:

| You have | What to do |
|---|---|
| A `Rigidbody2D` and a `PurrRigidbody2D` on the same object | Remove one of them. With both, the object isn't in the match's physics |
| A Dynamic `Rigidbody2D` on an object with a simulated script | [Convert it](../bodies-and-colliders.md#convert-objects-that-use-unitys-physics). For something you only show, set it to Kinematic |

## Add a body from an editor script

Adding a simulated script can add the body for you. Look for it first:

```csharp
// go is the GameObject you prepare
var body = go.GetComponent<PurrRigidbody2D>();
if (body == null) body = go.AddComponent<PurrRigidbody2D>();
body.gravityScale = 0f;
```
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Settings that work as in Godot

| Where | Settings |
|---|---|
| **Bodies** | **Mass**, **Gravity Scale**, **Lock Rotation**, **Freeze Mode**, **Can Sleep**, **Sleeping**, **Continuous CD**, **Linear** and **Angular Velocity**, **Linear** and **Angular Damp**, **Collision Layer** and **Mask** |
| **Shapes** | Rectangle, circle, capsule, segment, convex and concave polygon, and `CollisionPolygon2D`. **Disabled** and **One Way Collision** |
| **Physics Material** | **Friction** and **Bounce** |
| **`TileMapLayer`** | The physics layers of its TileSet |

## Tiles

Tiles that are a full square join into one surface, so nothing catches between them. Other tiles, such as slopes and those of isometric or hexagonal sets, each keep their own shape.

## What isn't supported

| You have | What to do instead |
|---|---|
| `WorldBoundaryShape2D`, `SeparationRayShape2D` | Use another shape, such as a floor as wide as the level |
| A **Custom** center of mass, or your own **Inertia** | Leave both on automatic |
| **Constant Force** and **Constant Torque** | Push the body in a simulated function |
| A `StaticBody2D`'s **Constant Linear** or **Angular Velocity** (a conveyor belt) | [Push the bodies yourself](#push-the-bodies-in-an-area) |
| An `Area2D`'s **Gravity** or **Damp Space Override** | [Push the bodies yourself](#push-the-bodies-in-an-area) |
| `rotation_degrees`, `transform` or `scale` of a body in code | Set `position` and `rotation` |
| A body that an `AnimationPlayer` moves | Move it in a simulated function |
| 2D and 3D bodies in the same game | Use one of them |
{% endtab %}
{% tab title="Three.js" %}
## Body options

Set these in `new Physics2D.Body({ ... })`. You can also read and set them in simulated code.

| Option | What it does |
|---|---|
| `type` | `"dynamic"`, `"kinematic"` or `"static"` |
| `position`, `angle` | Where it is, with the angle in radians |
| `velocity`, `spin` | How fast it moves and turns |
| `impulse`, `turn` | A push, and a push that turns it, in this tick |
| `gravityScale` | `0` for no gravity |
| `linearDamping`, `angularDamping` | Slow it down over time |
| `fixedRotation` | It never turns |
| `lockPositionX`, `lockPositionY` | It never moves along that axis |
| `layer`, `mask`, `group` | What it touches. See [Layers](../layers.md) |
| `paused` | Takes it out of the physics |
| `bullet` | For fast bodies: checks other moving bodies on its way too |
| `asleep`, `sleepSpeed` | Whether it starts asleep, and below which speed it falls asleep |
| `rewind` | Keeps its history for [lag compensation](../hitting-what-a-player-saw.md) |

## Collider options

Every collider has `friction`, `bounce` and `enabled`. All but `ChainCollider` have `trigger`. A box, a circle, a capsule and a polygon also have `density`.

## Make a level from tiles

`Physics2D.TilemapCollider` is a grid of square tiles:

```ts
new Physics2D.TilemapCollider({
    columns: 4, rows: 2,
    tileSize: new Vec2(1, 1), offset: new Vec2(-2, -2),
    solid: [
        1, 1, 1, 1,   // the lowest row
        1, 0, 0, 1,
    ],
})
```

* The cell in column `col` of row `row` is `solid[row * columns + col]`.
* `offset` is the lowest corner of the grid.
* Solid tiles next to each other join into one surface, so nothing catches between them.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Push the bodies in an area

This wind zone pushes every rigid body inside it:

{% code title="wind.gd" %}
```gdscript
class_name Wind
extends SimulatedArea2D

@export var force := Vector2(500.0, 0.0)
var inside: Array[RigidBody2D] = []


#@on(body_entered)
func _entered(body: Node2D) -> void:
	if body is RigidBody2D:
		inside.append(body)


#@on(body_exited)
func _exited(body: Node2D) -> void:
	if body is RigidBody2D:
		inside.erase(body)


#@simulate
func _blow(_delta: float) -> void:
	for body in inside:
		body.apply_central_force(force)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
## Push the bodies in an area

This wind zone pushes every rigid body inside it:

{% code title="Wind.cs" %}
```csharp
public partial class Wind : SimulatedArea2D
{
    [Export] public Vector2 Force = new(500f, 0f);
    public List<RigidBody2D> Inside = new();

    [On<Events.Touched2D>]
    void Entered(Events.Touched2D t)
    {
        if (t.Other is RigidBody2D body) Inside.Add(body);
    }

    [On<Events.Parted2D>]
    void Exited(Events.Parted2D t)
    {
        if (t.Other is RigidBody2D body) Inside.Remove(body);
    }

    [Simulate]
    void Blow()
    {
        foreach (var body in Inside) body.ApplyCentralForce(Force);
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Next

* [Differences from your engine](../differences.md): how the match's physics behaves differently.
* [Joints](../joints.md): hold bodies together.
