---
description: What each 3D body, collider and material setting does in the match, and what isn't supported.
---

# Body and collider settings

A page to look things up. For a first body, start with [Bodies and colliders](../bodies-and-colliders.md).

{% tabs %}
{% tab title="Unity" %}
## Settings that work as in Unity

| Where | Settings |
|---|---|
| **Purr Rigidbody** | **Mass**, **Linear Damping**, **Angular Damping**, **Automatic Center Of Mass**, **Use Gravity**, **Is Kinematic**, **Collision Detection**, **Constraints** |
| **Colliders** | Box, sphere, capsule, mesh and terrain. **Center**, size and **Is Trigger** |
| **Physics Material** | **Dynamic Friction** and **Bounciness**. Two materials [mix differently](../differences.md) |
| **Project Settings > Physics** | **Gravity**, **Bounce Threshold** and the **Layer Collision Matrix** |

* Colliders on child objects belong to the `PurrRigidbody` above them, and they move and scale with their objects.
* If your code moves an object that has only a collider, the scenery moves with it.
* **Continuous Dynamic** stops a fast body from passing through another moving body. For static bodies, every fast body is checked already.

## What isn't supported

The build gives a warning for these, and the rest of the game still works.

| You have | What to do instead |
|---|---|
| A `MeshCollider` without **Convex** on a body that moves | Tick **Convex** |
| Terrain trees with colliders | Put the colliders on separate objects |
| A terrain with a **Heightmap Resolution** over 2049, or one on a `PurrRigidbody` | Split it, or leave it static |
| A `WheelCollider` | [Convert it](../bodies-and-colliders.md#convert-objects-that-use-unitys-physics) to a `PurrWheelCollider` |
| `ConstantForce` | Call `AddForce` each tick |
| `ArticulationBody` | Use bodies and [joints](../joints.md) |
| `Cloth` | Keep it for show. It isn't part of the match |
| A `BoxCollider` turned under a parent that is scaled unevenly | Scale the parent the same on every axis |
| A dynamic `PurrRigidbody` without a collider | Add one. Without it, nothing touches or turns the body |

* **A custom Inertia Tensor** isn't used. The colliders decide how a body turns, as with Unity's **Automatic Tensor**.
* **A Convex mesh keeps at most 128 corners, faces and edges.** The build says so if your mesh has more. A flat mesh is left out.
* **`MeshCollider.sharedMesh` can't change** while the game runs. Give the object two colliders, and turn one off.

## Collider rules

* **`GetComponent<Collider>()`** gives the first collider on the object, and `GetComponent<BoxCollider>()` the first box.
* **A collider that is off, or a trigger, weighs nothing.** The body keeps its **Mass**, and its center of mass follows the solid colliders.
* **Change a collider on its own line:** `door.enabled = false;`, not inside another expression.
* **Check another object's collider for `null` first.** It is `null` when nothing was set or its object was destroyed.
* **`transform.localScale`** set in simulated code resizes an object's colliders from the next step. A turned `MeshCollider` under an uneven scale is built again each time, so don't do that one every tick.
* **Resize your own collider where you can.** If your code resizes another object's, every collider in the game is kept ready for it, at a small cost each tick.

## A `Rigidbody` that is left over

An object with Unity's `Rigidbody` stays with Unity's physics. The build tells you where that is probably a mistake:

| You have | What to do |
|---|---|
| A `Rigidbody` and a `PurrRigidbody` on the same object | Remove one of them. With both, the object isn't in the match's physics |
| A `Rigidbody` on an object with a simulated script | [Convert it](../bodies-and-colliders.md#convert-objects-that-use-unitys-physics). For something you only show, tick **Is Kinematic** |
| A `Rigidbody` that another component requires, such as a script with `[RequireComponent(typeof(Rigidbody))]` | Change that component. The conversion leaves the `Rigidbody` until then |

To convert from an editor script, call `PurrBodies.MakeSimulated(gameObject)`. To convert a prefab, open it first.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Settings that work as in Godot

| Where | Settings |
|---|---|
| **Bodies** | **Mass**, a **Custom** center of mass, **Gravity Scale**, locked axes, **Freeze Mode**, **Can Sleep**, **Sleeping**, **Continuous CD**, **Linear** and **Angular Velocity**, **Linear** and **Angular Damp**, **Collision Layer** and **Mask** |
| **Shapes** | Box, sphere, capsule, cylinder and convex polygon, `CollisionPolygon3D`, and **Disabled** |
| **Shapes of a `StaticBody3D`** | Concave polygon and height map too |
| **Level tools** | CSG shapes with **Use Collision**, and `GridMap` |
| **Physics Material** | **Friction** and **Bounce**, 0.6 and 0 without a material. **Rough** and **Absorbent** do nothing. Two materials [mix differently](../differences.md) |
| **Project Settings** | **Default Gravity**, **Default Gravity Vector** and the default damping |

A cylinder is a hull with 16 points on each rim.

## What isn't supported

| You have | What to do instead |
|---|---|
| `WorldBoundaryShape3D`, `SeparationRayShape3D` | Use another shape. A wide flat box works as a floor |
| A concave polygon or a height map on a body that moves | Use a convex shape |
| A height map in a scene that your code instantiates | Put it in your main scene |
| Your own **Inertia** | Leave it on automatic |
| **Constant Force** and **Constant Torque** | Push the body in a simulated function |
| A `StaticBody3D`'s **Constant Linear** or **Angular Velocity** (a conveyor belt) | Push what is on it from an area |
| An `Area3D`'s **Gravity** or **Damp Space Override** | Push what is inside it from its script |
| `scale` of a body in code | Set the scale of a node it is under |
| A body that an `AnimationPlayer` moves | Move it in a simulated function |
| 2D and 3D bodies in the same game | Use one of them |

## Shapes your code changes

* **`set_deferred("disabled", true)`** does the same as setting `disabled`. The match has no physics callback to wait for.
* **You can only change a shape's size and position.** To swap a shape for another, give the body both and disable one.
* **A character moves with its first shape that isn't disabled.** If all are disabled, it moves through everything.
* **A disabled shape weighs nothing.** The body keeps its **Mass**, and its center of mass follows the other shapes.
{% endtab %}
{% tab title="Three.js" %}
## Body options

Set these in `new Physics3D.Body({ ... })`. You can also read and set them in simulated code.

| Option | What it does |
|---|---|
| `type` | `"dynamic"`, `"kinematic"` or `"static"` |
| `position`, `rotation` | Where it is and how it is turned |
| `velocity`, `angularVelocity` | How fast it moves and turns |
| `impulse`, `angularImpulse` | A push in this tick. Only in simulated code |
| `force`, `torque` | A push that lasts this whole tick. Only in simulated code |
| `mass` | In kilograms. With `0`, the colliders' `density` decides |
| `gravityScale` | `0` for no gravity |
| `linearDamping`, `angularDamping` | Slow it down over time |
| `lockPositionX` to `lockRotationZ` | It never moves or turns along that axis |
| `layer`, `mask`, `group` | What it touches. See [Layers](../layers.md) |
| `enabled` | `false` takes it out of the physics |
| `bullet` | For fast bodies: checks other moving bodies on its way too |
| `asleep`, `sleeping`, `sleepSpeed` | Whether it starts asleep, whether it can sleep, and below which speed it falls asleep |
| `rewind` | Keeps its history for [lag compensation](../hitting-what-a-player-saw.md) |

## Collider options

Every collider has `offset`, `friction`, `bounce` and `enabled`. All but `MeshCollider` have `density` and `trigger`. All but `SphereCollider` have `rotation`.

## Options of the whole world

Read and set these in simulated code:

| Option | What it does |
|---|---|
| `Physics3D.gravity` | `(0, -10, 0)` by default |
| `Physics3D.hitSpeed` | The slowest hit that sends a `Hit` event. 1 meter a second by default |
| `Physics3D.bounceSpeed` | The slowest hit that bounces. 1 meter a second by default |
| `Physics3D.substeps` | Solver steps per tick. 4 by default |
| `Physics3D.sleeping` | Whether resting bodies fall asleep |

## If you get an error

| Error | What to do |
|---|---|
| PTS0002 | Call `defineEntity` once, as a top-level `const` |
| PTS0004 | Use either `Physics3D` or `Physics2D` in a game |
| PTS0008 | Give an entity one `Physics3D.Body` |
{% endtab %}
{% tab title="Unreal" %}
## What the match takes from your level

| In your level | In the match |
|---|---|
| A simulated Actor with a Purr Body | A dynamic or kinematic body |
| A simulated Actor with collision and no Purr Body | A kinematic body, or a static one if its root isn't Movable |
| Any other Actor that blocks: meshes, instanced meshes, Blocking Volumes | Static scenery |
| Box, Sphere, Capsule and Convex shapes of simple collision | Used at the component's scale. `SetActorScale3D` resizes them |
| A mesh set to **Use Complex Collision As Simple** | Its triangles, on scenery and on a simulated Actor with no Purr Body |
| A Landscape | Its heights, holes and physical material |
| A Physical Material | Its Friction, Restitution and Density |
| Collision Presets | The same. Two shapes collide where each blocks the other |
| A Physics Constraint that holds a simulated Actor | A [joint](../joints.md) |

## If something falls through

Look in the Output Log. It warns you about:

* a mesh that blocks and has no simple collision. In the Static Mesh Editor, use **Collision > Add Box Simplified Collision**
* a Purr Body with no collision
* a Landscape whose heights weren't loaded

## What isn't supported

* **Complex collision on an Actor with a Purr Body.** Give the mesh simple collision.
* **The physical materials painted on a Landscape.**

## Components your code changes

* **`QueryOnly`** stops nothing, and traces and overlaps still find it. **`PhysicsOnly`** stops bodies, and no trace finds it.
* **A component that is off, or Query Only, weighs nothing.** Set the Purr Body's **Mass** if the Actor should keep its weight.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
## Positions in simulated C# code

* **`Position` of a body is a position in the world,** the same as `GlobalPosition`. On a node without a body, it is relative to the parent.
* **`Reparent` and `AddChild` don't work on a physics body,** or to put a node under one.
{% endtab %}
{% endtabs %}

## Next

* [Bodies and colliders](../bodies-and-colliders.md): add a body, and change its colliders.
* [Layers](../layers.md): choose which bodies touch each other.
* [Differences from your engine](../differences.md): where the match behaves differently.
