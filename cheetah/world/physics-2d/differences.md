---
description: Every known way the match's 2D physics behaves differently from Unity's and Godot's, with measured numbers.
---

# Differences from your engine

Use this page to tell a bug from an expected difference. The match's 2D physics is built to behave like your engine's, but
it is Box2D underneath, so a few things differ. This page lists every known one, with numbers where they were measured.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% tab title="Three.js" %}
Three.js has no physics engine of its own, so there is nothing to compare. The other pages in this section describe how the
match's 2D physics behaves.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Not supported yet

- Turning a collider off when its object has another one. Put it on a child object.
- Changing a tilemap's colliders from code during a match. [Use prefabs](bodies-and-colliders.md#tilemaps-and-composites) for tiles that can break or appear.
- Effectors other than `PlatformEffector2D`. From code, only its `rotationalOffset` can change.
- `AddComponent<Purr*Joint2D>()`, and moving 2D joint anchors or a slider's angle from code.
- `OnJointBreak2D`, `TargetJoint2D` and `RelativeJoint2D`.
- `Physics2D` queries with a `ContactFilter2D`.
- Touch messages for a script that code adds to a child collider's object.

[Bodies and colliders](bodies-and-colliders.md#limits) says what to use instead for scene components.

## Differences from Unity

In these tables, a *tick* is a fixed step of the match's time.

### Timing and settings

| What | In Unity | In the match |
|---|---|---|
| The physics step | **Fixed Timestep** | [The match's tick rate](../../multiplayer/settings.md#the-tick-rate) |
| Solver settings: Velocity and Position Iterations, speed limits, Baumgarte and the rest of **Physics 2D** | Used | Not read. Only **Gravity**, **Bounce Threshold** and the **Layer Collision Matrix** are. The two query settings are taken as on |
| **Time To Sleep**, **Linear** and **Angular Sleep Tolerance** | Used | Not read. A body sleeps once it and all it touches have moved slower than 5 centimeters per second for half a second |

**When your code runs is the same as in Unity.** A method that changes its `PurrRigidbody2D` runs before the physics step,
as `FixedUpdate` does. After an `AddForce`, `rb.linearVelocity` in the same method is still the speed from before it. To
read what this tick's step made, mark the method `[Simulate, After(Stages.Physics)]`.

### Moving and turning

| What | In Unity | In the match |
|---|---|---|
| `rotation` | Keeps counting past 360 | Always between -180 and 180: a body turned 370 degrees reads 10 |
| The fastest turn | Twice the match's | An eighth of a turn per tick: 39.27 radians (2250 degrees) a second at 50 ticks a second. A harder push gives that speed |
| A body spinning fast | Turns slightly more per tick | 1% less at 30 radians a second |
| Damping | Slows a body slightly less each tick | Slows a body slightly more each tick: two thousandths of its speed more, at a damping of 4 and 50 ticks a second |
| A fast Discrete body and a thin static wall | Can pass through | Is stopped. **Continuous** also checks other bodies |

A rotation you set reads back within two thousandths of a degree: 22.5 reads 22.50004.

A Dynamic body sent with `MovePosition` or `MoveRotation`:

| What | In Unity | In the match |
|---|---|---|
| How far it falls in that step, at 50 ticks a second | 3.9 millimeters | 2.5 millimeters, 5/8 of Unity's |
| The most it turns in a tick | 90 degrees | About 45 degrees |
| A static wall in its way | A Discrete body goes through | The wall stops it |

### Mass and inertia

| What | In Unity | In the match |
|---|---|---|
| A body whose colliders are all triggers | Turns as if its inertia were 1 | Turns by its mass, spread over the triggers |
| A box with an **Edge Radius** | Turns as a sharp box | Weighs the same (the box without the radius), but turns slightly more slowly and reads that inertia |
| A **Use Auto Mass** body that code makes Kinematic | Reads the mass it last had in the Inspector | Reads its colliders' mass |
| A collider turned off | Mass and center are worked out again without it | It still weighs, and the center stays. Turning off a body's only collider, as a dying enemy does, doesn't change how it falls |

In the tick an object is made, `inertia` can differ by a millionth from what it reads the next tick. For a box a meter
across that weighs 4, it reads 0.666666687, then 0.666666746.

### Body types, parents and scenery

| What | In Unity | In the match |
|---|---|---|
| `(int)rb.bodyType` | The other way round | Static 0, Kinematic 1, Dynamic 2. Compare by name: `rb.bodyType == RigidbodyType2D.Dynamic` |
| Getting another object's Static body | Gives the `Rigidbody2D` | `null`, as for scenery. See below |
| `position` set while `simulated` is false | The body goes back to where its Transform is | The body and its object move there |
| A body that was asleep, when `simulated` is true again | Stays asleep | Comes back awake |
| Scenery that your code moves up into a box | The box goes straight up | A box free to turn tilts and creeps along: 10 centimeters over a meter, lifted at a meter a second, in the case tested |
| `lossyScale` of scenery a query met | The scale | Reads 1. See below |

- **Another object's Static body:** `other.GetComponent<PurrRigidbody2D>()` and a collider's
  `GetComponentInParent<PurrRigidbody2D>()` give `null` for one, whether the Inspector or code made it Static. If your
  code must reach it, make its **Body Type** Kinematic: nothing moves that either. A field you fill in the Inspector works
  with any type.
- **A body under a turned object:** it takes its turn from its `localRotation`, not from its turn in the world, and is
  shown that way. Its place is still its place in the world, as in Unity. Keep the objects above a body unturned about z.
- **Lifting a box:** a box with **Freeze Rotation** goes straight up. For a lift that carries what is on it, use a
  kinematic `PurrRigidbody2D` and `MovePosition`.
- **Scenery's Transform:** this is about an object with a 2D collider, no `PurrRigidbody2D` on it or above it, nothing
  under it and no script of your game. It never moves, so the match keeps no Transform for it. When a query meets it, read
  its world values (`hit.transform.position`, `rotation`, `up`): they are Unity's, with a z of 0. Its local values
  (`localPosition`, `localRotation`, `localScale`) read zero.

### Contacts and shapes

| What | In Unity | In the match |
|---|---|---|
| The gap between touching shapes | **Default Contact Offset**, a skin on every polygon and box | Box2D's own gap. A ball rests within a centimeter of where Unity rests it, and a box or a polygon on another within two |
| Where two segments of an `EdgeCollider2D` meet | Smoothed | Not smoothed: a body sliding fast can catch there. Leave no point in the middle of a flat stretch |
| `relativeVelocity` | How fast they met | The speed as the tick began. It differs by at most what gravity adds in a tick: 0.2 meters per second at 50 ticks a second |

A contact's `point` is midway between the two surfaces where they overlap, within millimeters of Unity's.

### Touches and triggers

| What | In Unity | In the match |
|---|---|---|
| A trigger inside another trigger | They touch (`IsTouching`) | They never touch. Triggers only see solid colliders |
| Overlapping colliders whose layers you set to meet again | Touch one step later | Touch in that tick's step |
| The order of messages in a tick | The child collider's object first | The body's object first |
| A script added with `AddComponent` to a child collider's object | Hears messages | Hears nothing. It must be in the scene or the prefab |
| Passing up through a one-way platform | Sends a message | Sends nothing |

- You set layers to meet again with `IgnoreLayerCollision(a, b, false)` or `SetLayerCollisionMask`.
- Only the touch's direction decides whether a one-way platform holds a body
  ([One-way platforms](one-way-platforms.md#details)).

### Queries

| What | In Unity | In the match |
|---|---|---|
| The skin of `ClosestPoint` and `Distance` | Your **Default Contact Offset** | Always 0.01, Unity's default |
| A query with no `distance` | Endless | Goes 10 kilometers |
| The collider an overlap finds on a child of a body | The child's | The body's object. A ray's or a cast's `hit.collider` is still the collider's own object |
| `OverlapCircle` and the other single overlaps, when several overlap | One, in Unity's order | The first in the match's order, the same on every machine. To choose, use the `All` form |
| A circle or capsule cast at a circle or capsule | Stops 1.5 cm into it | Goes 1 cm further |

`Distance` of two colliders in the same place may be measured along another axis than Unity's.

**Casts** here are `BoxCast`, `CircleCast`, `CapsuleCast` and a collider's or a body's `Cast`:

- **Their `point`** is the middle of where the two shapes meet, as in Unity. When a box's face runs past the end of
  another's (a box half over a ledge), Unity's middle is 1 cm nearer the box's middle.
- **Their `distance`** is Unity's. Both stop within 5 millimeters of the face: a box that far short of it, a circle or a
  capsule that far past it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Differences from Godot

### Bodies

| What | In Godot | In the match |
|---|---|---|
| Friction of two shapes | The lesser | The square root of the two multiplied |
| Bounce of two shapes | Added, up to 1 | The greater |
| Damping | `v (1 - c dt)` | `v / (1 + c dt)`, in four steps a tick |
| Center of mass | **Auto**, or custom | Where the shapes are, as with Godot's Auto |

100 pixels are a meter to the match's physics. Its small gap between shapes (half a pixel), resting speeds and top speed
are set for meters. Bodies tens of pixels wide suit it.

### Characters

| What | In Godot | In the match |
|---|---|---|
| The gap to floors and walls | **Safe Margin** (0.08) | One pixel |

- A character that starts out touching something is moved a pixel up first.
- A character moves by its own collision mask, as the build read it. This includes characters spawned from packed scenes.

### Lifts moved by position

Writing a lift's position places it at the next position each tick. Rigid cargo can slip through a thin lift that moves
farther in a tick than the physics can push the cargo out.

- Use a thicker platform, or move it less each tick.
- Continuous collision detection on the cargo doesn't help. It can't know the lift's path between two positions.
- Test the cargo separately from a character riding the lift.

### Tiles

A `TileMapLayer`'s tiles are merged only when a tile's one polygon is its whole square, in a square TileSet.

- Tiles of isometric and hexagonal sets are never merged.
- Whole-square one-way tiles are merged along a row only.

### Nodes

- A 2D node's `hidden` signal is sent when its entity goes, as with the 3D bases. Godot also sends it when the node is
  hidden.
- The runner freezes each `RigidBody2D` it shows, and sets each node's place from its body.
{% endtab %}
{% endtabs %}

## Next

- [2D physics](README.md)
- [Differences in 3D physics](../physics/differences.md)
