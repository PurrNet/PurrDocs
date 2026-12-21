---
description: The kinds of bodies the match's 3D physics has, the collider shapes they can use, and what the build takes from your scene.
---

# Bodies and colliders

A **body** is something the physics moves, or something it keeps still for others to bump into. Its **colliders** give
it a shape. This page covers the kinds of bodies, how you add them in your engine, and exactly what the build takes
from your scene when it bakes the match's physics. The crate on the [physics overview](README.md#a-crate-that-jumps)
is a complete example.

## Kinds of bodies

A body is one of three kinds:

- **Dynamic**: gravity and pushes move it. A crate, a ball, a barrel.
- **Kinematic**: only your code moves it, and it can push dynamic bodies out of its way. A moving platform, a door.
- **Static**: scenery. It never moves.

A body's colliders can be boxes, spheres, capsules and convex hulls. Scenery can also use triangle meshes and height
maps. The colliders give the body its shape and, from their volume, how it turns.

A collider can be a **trigger**: bodies pass through it, and it hears what comes in and goes out. A coin pickup or a
finish line is a trigger.

A body's speed and place belong to the match like any simulated field: a snapshot, a rollback and a player who joins
later all have them. That is also why you move a body through its own members (its place, its speed, a push) and
never through the object's transform. The physics writes the transform from the body after each step, so anything
you write there yourself is lost. [Pushing and moving bodies](moving-bodies.md) shows how.

## Adding a body

{% tabs %}
{% tab title="Unity" %}
### The match's body: `PurrRigidbody`

Add **Add Component > PurrNet Cheetah > Purr Rigidbody** beside Unity's colliders. In the Inspector it has the fields
of Unity's `Rigidbody` (Mass, Linear and Angular Damping, Automatic Center Of Mass, Use Gravity, Is Kinematic,
Collision Detection, Constraints), and in code it has the same members.

The object has no body in Unity's own physics. Nothing of Unity's moves it: the match's physics does, everywhere in
this section. To teleport or move an object that has a `PurrRigidbody` (dynamic or kinematic) in simulated code, write
`rb.position` or `rb.MovePosition(...)`, not `transform.position`, which Box3D overwrites from the body's pose after
each step. What you can and can't do with it in code is on [Pushing and moving bodies](moving-bodies.md).

### Converting objects made with Unity's own physics

If your scene already uses Unity's `Rigidbody` and joints, a right-click converts them:

- **On the object in the Hierarchy, PurrNet Cheetah > Make Bodies Simulated** (Unity's GameObject menu has it too)
  converts the selected objects and everything under them.
- **On the `Rigidbody` or the joint itself in the Inspector, Make Simulated (PurrRigidbody)** converts that object
  alone.

Each Unity `Rigidbody` and joint becomes the package's component of the same name (`PurrRigidbody`, `PurrHingeJoint`
and so on) with its values, and so do the bodies a joint holds, so a whole rig is converted at once. Undo brings them
back. From an editor script, call `PurrBodies.MakeSimulated(gameObject)`.

A few things are left as they were, each reported in the Console with what to do:

- An object that `UnityOnlyPhysics` keeps.
- A `Rigidbody` that another component on the object requires (Unity's `ConstantForce`, or a script with
  `[RequireComponent(typeof(Rigidbody))]`). It stays beside the `PurrRigidbody` until that component is gone or names
  the `PurrRigidbody`.
- Script fields. The conversion follows no field of a script, so a `public Rigidbody target;` that named a body it
  replaced is left empty. Write it as `public PurrRigidbody target;`.

The conversion works on objects, so open a prefab first, or convert it from an editor script.

### Unity's own `Rigidbody` stays Unity's

An object with a Unity `Rigidbody`, and everything under it, stays with Unity's physics. The match has no body for it
and none of its colliders, and Unity's physics moves it as in any Unity project. That is useful for things only this
machine shows, such as debris, a ragdoll after death, or an effect's pieces. They land on the level's colliders with
nothing set up (see [Physics outside simulated code](plain-code.md)). Unity's own joints hold Unity's own bodies, and
the build doesn't read them.

The build stays quiet about a Unity `Rigidbody`, except where it surely isn't meant:

| You have | The build says |
|---|---|
| A `Rigidbody` and a `PurrRigidbody` on one object | A warning: Unity's physics moves the `Rigidbody`, so the object's physics stays Unity's own and the `PurrRigidbody` is left out of the match. Remove the `Rigidbody` for the match to have the body, or the `PurrRigidbody` to keep it Unity's |
| A `Rigidbody` that isn't **Is Kinematic** on an object the match places (one with a `PurrEntity` or a simulated class) | A warning: Unity's physics and the match would both move it. Convert it to a `PurrRigidbody` (the right-click above), or, to keep the `Rigidbody` for something only shown, make it Is Kinematic |
| A simulated class whose code reaches its body, on an object whose body (or one above it) is Unity's own | An error, naming the object and the right-click above |

**Unity Only Physics** (Add Component > PurrNet Cheetah > Unity Only Physics) keeps an object's colliders, and those
under it, out of the match even where the object has no Unity `Rigidbody`. Use it for a collider only Unity should
have, such as a plane that a mouse ray clicks on.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Make a node a body by giving it a script that extends one of the simulated bodies
([which one](../../simulated-code/simulated-scripts.md)), then add `CollisionShape3D` children and set up the
Inspector as usual. Plain `StaticBody3D` nodes of your main scene are in the match by themselves, and so are
`RigidBody3D` and `AnimatableBody3D` nodes with no script.

Use a rigid body for an object that responds to impulses, such as a ball. Move an animatable body, such as a gate, by
setting its position and orientation each tick. It can push the ball, but it has no rigid body velocity or impulse
members. For a character, set its velocity and call `move_and_slide()` (`MoveAndSlide()` in C#); see
[Characters](character.md).
{% endtab %}
{% tab title="Three.js" %}
`defineEntity({ ... })` names each part of an entity: at most one `Physics3D.Body` (PTS0008), its colliders
(`BoxCollider`, `SphereCollider`, `CapsuleCollider`, `HullCollider`, and for a static body `MeshCollider`), and the
state classes that hear and move it. A second collider is one more part of the body, placed at its `offset`.

`spawn` takes the entity's place and any field to override (`crate: { hp: 50 }`, `body: { velocity: ... }`). Call
`defineEntity` once, as a top-level `const` (PTS0002), and spawn in simulated code.

A game has `Physics3D` or `Physics2D`, not both (PTS0004).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
### Positions of physics bodies

In simulated C# code, `Position` and `GlobalPosition` on a physics body both read and write world coordinates. For a
child body at local X = 2 under a parent translated by 10 along X, both read 12. Use `GlobalPosition` to make that
explicit. On a node without a body, `Position` is relative to the parent, and ordinary Godot view code also uses the
parent-relative `Position` on a body.

A body's place belongs to its body: `Reparent` or `AddChild` that moves a physics body node, or puts a node under one,
is refused (PGC0007).
{% endtab %}
{% endtabs %}

## What the build takes from your scene

When the game is built, your scene's bodies and colliders are baked into the match's physics. This is what each
engine's parts become.

{% tabs %}
{% tab title="Unity" %}
| In Unity | In the match |
|---|---|
| An object with a `PurrRigidbody` | An entity with a body: dynamic, or kinematic with **Is Kinematic** |
| A `Rigidbody` of Unity's own, its colliders and everything under it | Nothing: Unity's physics has them (above) |
| **Use Gravity** off | The body falls by no gravity |
| **Linear Damping** and **Angular Damping** | The same damping |
| **Collision Detection** Continuous Dynamic | A bullet: swept against everything. Every fast body is swept against what doesn't move, as Continuous asks |
| **Constraints** | The same axes locked, in world axes |
| **Mass** | The body's mass, whatever its colliders' sizes. Its colliders spread it through their volume and turn it by the inertia that gives, as Unity's **Automatic Tensor** does |
| **Automatic Center Of Mass** off, and its **Center Of Mass** | The same center, in the body's own axes |
| `BoxCollider`, `SphereCollider`, `CapsuleCollider` (along X, Y or Z) | A box, a sphere, a capsule, with its **Center**, sized by the object's scale as Unity sizes it: a box by each axis, a sphere by the largest axis, a capsule's length by its own axis and its width by the larger of the other two. A capsule no longer than it is wide is a sphere, as in Unity |
| `MeshCollider`, not **Convex**, with no `PurrRigidbody` on its object or above it | Scenery: a static body with the mesh's triangles, scaled, turned and placed as Unity has it. The editor exports the mesh for the match as it builds the game (a model's mesh or one kept in the scene or prefab itself, such as ProBuilder's), and builds once more by itself when a mesh is new. One with no Mesh, a trigger, or one on a `PurrRigidbody` is left out and reported: tick **Convex** for a `PurrRigidbody`'s |
| `MeshCollider` with **Convex** | A hull of the mesh's points, on any body, as a box is: a `PurrRigidbody`'s or scenery's. The match's hull keeps at most 128 corners, 128 faces and 128 edges, the furthest out, where Unity's keeps 255 faces. A mesh whose hull has more is reported, and a flat one (with no inside) is left out |
| A Terrain's `TerrainCollider`, with no `PurrRigidbody` on its object or above it | Scenery: the terrain's heights and holes, where Unity has the terrain, neither turned nor scaled (Unity's never is). The editor exports the terrain as it does a mesh. Up to 2049 by 2049 heights (a **Heightmap Resolution** of 2049). A larger one, a turned one, a trigger, or one on a `PurrRigidbody` is left out and reported. Its trees aren't carried: a terrain whose trees have colliders says so |
| Several colliders of one kind on an object (an L made of two boxes) | Each one: the first in the Inspector is the object's, and each one after it is one more part of the body |
| **Material** (a Physics Material) | Its **Dynamic Friction** and **Bounciness** become the collider's friction and bounce (without one, Unity's default: 0.6 and 0). How two of them mix differs from Unity's (see [differences](differences.md)) |
| **Is Trigger** | A sensor: bodies pass through it, queries meet it, and it sends `OnTriggerEnter` and `OnTriggerExit` ([Collisions and triggers](touches.md)) |
| A collider on a child of a `PurrRigidbody`'s object, at any depth | A part of that body, placed and turned as the child and the objects in between put it |
| A collider with no `PurrRigidbody` on or above it | Scenery: a static body, in both the match and Unity. Where your code moves its object (`transform.position += ...`), the body goes where the Transform is at each step, as Unity moves the collider |
| **Fixed Timestep** (Project Settings > Time) | The match rounds the reciprocal to whole ticks per second, so Unity's default of 0.02 seconds gives 50 Hz. `[assembly: Settings(tickRate = 60)]` overrides it for the match |
| **Gravity** and **Bounce Threshold** (Project Settings > Physics) | The same, set as the match starts |
| The object's **Layer**, and the **Layer Collision Matrix** (Project Settings > Physics) | Each of its colliders on that layer, meeting the layers its row of the matrix meets, as in Unity ([Layers](layers.md)) |

An inactive object or a disabled collider is left out. An object with `UnityOnlyPhysics` or a Unity `Rigidbody`, and
everything under it, stays Unity's.

**Not carried yet.** These are reported as a warning on the object when the game is built, and the rest of the game
still builds and plays:

- A `MeshCollider` that isn't **Convex** on or under a `PurrRigidbody`.
- A terrain's trees.
- `WheelCollider`, `ArticulationBody`, `Cloth` and `ConstantForce`.
- A `BoxCollider` turned under an object scaled unevenly (a parent scaled (2, 1, 1) with a child turned 45 degrees),
  which shears it out of being a box. Scale the parent the same on every axis, or don't turn the child.
- A dynamic `PurrRigidbody` with no collider. It falls and is pushed by its mass, but nothing turns it and nothing
  bumps into it.

A `PurrRigidbody` has no **Inertia Tensor** of its own: the body turns as its colliders make it, as Unity's
**Automatic Tensor** does, and the right-click conversion reports it for a `Rigidbody` that had one.
{% endtab %}
{% tab title="Godot / Godot C#" %}
| In Godot | In the match |
|---|---|
| `RigidBody3D`, `AnimatableBody3D`, `StaticBody3D` (with a simulated script or none) | A dynamic, kinematic or static body. One that moves is shown by its node |
| A `CharacterBody3D` that extends `SimulatedCharacterBody3D` | A character, moved by its own code ([Characters](character.md)) |
| The body's mass, Gravity Scale, Linear and Angular Damp, locked axes | The same |
| `CollisionShape3D` children: `BoxShape3D`, `SphereShape3D`, `CapsuleShape3D` | A box, a sphere, a capsule |
| `ConvexPolygonShape3D`; `CylinderShape3D` | A convex hull; a cylinder as a hull of its two rims, 16 points each |
| `ConcavePolygonShape3D`, `HeightMapShape3D` on a `StaticBody3D` | A triangle mesh; a height field |
| A second shape of a kind | One more part of the body |
| The node's scale and the shape's | Baked into the shape: a box's size by each axis, a sphere's radius by the largest, a capsule's radius by x and z and its height by y |
| Collision Layer and Collision Mask | The same, met by Godot's rule: two meet where either one's mask has the other's layer ([Layers](layers.md)) |
| Bodies and joints under the root of a scene your code instantiates | The same, placed where the code puts the root |

**Refused, each with what to do:**

- A shape of another class, `WorldBoundaryShape3D` or `SeparationRayShape3D` (PGD0087). A wide flat box does a
  floor's work.
- A `ConcavePolygonShape3D` or `HeightMapShape3D` on a body that moves, or a height map in a scene code instantiates
  (PGD0088). Use a convex shape on what moves.
- More than 62 different collision layers and masks among the game's bodies, with an `Area3D`'s counted separately
  (PGD0084).
- A game with both 2D and 3D physics (PGD0091 in GDScript, PGC0002 in C#). A game has one or the other.
{% endtab %}
{% tab title="Three.js" %}
These are the body's options, set in `defineEntity` and read and set in simulated code:

| On the body | Meaning |
|---|---|
| `type` | `"dynamic"` (the default), `"kinematic"` or `"static"` |
| `position`, `rotation`, `velocity`, `angularVelocity` | Where it is and how it moves: read and set in simulated code |
| `impulse`, `angularImpulse`, `force`, `torque` | A push given in this tick's step |
| `mass`, `gravityScale`, `linearDamping`, `angularDamping` | How it falls and slows. A `mass` of 0 means what its colliders weigh by their `density` |
| `lockPositionX` ... `lockRotationZ` | Axes it doesn't move or turn along |
| `bullet` | Swept against every body, so it can't pass through a thin one |
| `layer`, `mask`, `group` | What it meets ([Layers](layers.md)) |
| `asleep`, `sleeping`, `sleepSpeed`, `enabled` | Starts asleep; may sleep at all; below what speed it sleeps; in the physics at all |

A collider has its `size` (the whole width, height and depth, not half), `radius` or `height`, `offset`, `rotation`,
`density`, `friction`, `bounce` and `trigger`.

`Physics3D.gravity`, `substeps`, `hitSpeed`, `bounceSpeed` and `sleeping` set up the world, and are read and written in
simulated code.
{% endtab %}
{% endtabs %}

## Next

- [Pushing and moving bodies](moving-bodies.md) to move what you just set up.
- [Collisions and triggers](touches.md) to hear what your bodies bump into.
- [Layers](layers.md) to choose which bodies meet.
