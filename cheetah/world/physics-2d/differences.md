---
description: Every known way the match's 2D physics behaves differently from Unity's and Godot's.
---

# Differences from your engine

Look here when a body behaves differently from what you know. Cheetah's 2D physics is Box2D, set up to behave as your engine's does. These are the known differences.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% tab title="Three.js" %}
Three.js has no physics engine, so there is nothing to compare. The other pages in this section describe how the physics works.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## What isn't supported

* Changing tiles from code. [Use prefabs](bodies-and-colliders/details.md) for tiles that can break or appear.
* [Effectors](bodies-and-colliders/details.md#replace-an-effector) other than `PlatformEffector2D`.
* `TargetJoint2D`, `RelativeJoint2D`, `OnJointBreak2D`, and adding a joint from code. See [joint settings](joints/details.md#what-isnt-available).
* `Physics2D` queries with a `ContactFilter2D`. [Your own collider's queries](queries/details.md#filter-by-angle-layer-or-trigger) take one.
* Touch messages for a script that you add from code to a child collider's object.

## Timing and settings

| What | In Cheetah |
|---|---|
| The physics step | One per tick, at [the match's tick rate](../../multiplayer/settings.md#the-tick-rate), not at the **Fixed Timestep** |
| **Physics 2D** project settings | Only **Gravity**, **Bounce Threshold** and the **Layer Collision Matrix** are used |
| Sleep | A body sleeps after half a second below 5 centimeters per second. The sleep settings aren't used |

## Moving and turning

| What | In Unity | In Cheetah |
|---|---|---|
| `rotation` | Keeps counting past 360 | Always between -180 and 180 |
| The fastest turn, at 50 ticks a second | 4500 degrees per second | 2250 degrees per second |
| Damping | | Slows a body very slightly more |
| A fast Discrete body and a thin wall | Can pass through | The wall stops it. **Continuous** also stops it at other bodies |
| `MovePosition` of a Dynamic body into a wall | Can pass through | The wall stops it |
| `MoveRotation` of a Dynamic body | Up to 90 degrees per tick | Up to about 45 degrees per tick |
| `(int)rb.bodyType` | Dynamic is 0 | Static is 0. Compare by name |
| A sleeping body when `simulated` is on again | Stays asleep | Wakes up |
| Scenery that your code lifts under a box | The box rises straight | The box can tilt and creep. Use a kinematic body and `MovePosition` for lifts |

## Shapes and contacts

| What | In Unity | In Cheetah |
|---|---|---|
| The gap between resting shapes | **Default Contact Offset** | Box2D's gap. A body rests within 2 centimeters of where it rests in Unity |
| Where two segments of an `EdgeCollider2D` meet | Smooth | A fast body can catch there. Leave no point in the middle of a flat stretch |
| A box with an **Edge Radius** | Turns like a sharp box | Turns slightly more slowly |

## Touches

| What | In Unity | In Cheetah |
|---|---|---|
| A trigger inside another trigger | They touch | They never touch |
| The order of messages in a tick | The child collider's object first | The body's object first |
| Passing up through a one-way platform | Sends a message | Sends nothing |
| Overlapping layers that you let collide again | Touch one step later | Touch in the same tick |

## Queries

| What | In Unity | In Cheetah |
|---|---|---|
| A query without a `distance` | Endless | 10 kilometers |
| `OverlapCircle` that finds a collider on a child of a body | Gives the child | Gives the body's object. A ray gives the child, as in Unity |
| `OverlapCircle` when several colliders overlap | One of them, in Unity's order | One of them, the same on every machine. To choose, use the `All` form |
| `ClosestPoint` and `Distance` | Use your **Default Contact Offset** | Always use 0.01 |
| The `point` and `distance` of a cast | | Can be up to 1 centimeter off |
| `localPosition`, `localRotation` and `lossyScale` of scenery that a query found | The real values | 0, 0 and 1. Read `position` and `rotation` instead |
{% endtab %}
{% tab title="Godot / Godot C#" %}
| What | In Godot | In Cheetah |
|---|---|---|
| Friction between two shapes | The lower of the two | The square root of both multiplied |
| Bounce between two shapes | Both added, up to 1 | The higher of the two |
| Damping | | Slows a body very slightly less |
| Center of mass | **Auto** or **Custom** | Always Auto |
| The gap between a character and floors or walls | **Safe Margin** (0.08) | One pixel |
| A character that starts inside something | | Moves out the shortest way |
| Tiles of a `TileMapLayer` | Each its own shape | Tiles that fill their whole square join into one surface. All others are their own shape |
| The `hidden` signal of a simulated node | Sent when it is hidden or removed | Sent only when it is destroyed |

## Good to know

* **100 pixels are a meter.** The physics works best for bodies that are tens of pixels wide.
* **Does cargo fall through a lift?** A lift that moves far in one tick can pass its cargo. Make it thicker, or slower. **Continuous CD** on the cargo doesn't help.
* **The Remote tree shows each `RigidBody2D` frozen.** The match moves the node, not Godot's physics.
{% endtab %}
{% endtabs %}

## Next

* [2D physics](README.md): bodies that move the same on every machine.
* [Differences in 3D physics](../physics/differences.md): where the match behaves differently.
