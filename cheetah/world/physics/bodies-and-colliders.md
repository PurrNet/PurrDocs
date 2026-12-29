---
description: Choose the kind of a 3D body, give it a shape with colliders, and see what the build takes from your scene.
---

# Bodies and colliders

A **body** is an object that takes part in the physics, such as a crate, a door or the floor. Its **colliders** give it a shape. This is how you choose a body and set one up.

## Choose a kind of body

| Kind | What moves it | Use it for |
|---|---|---|
| **Dynamic** | Gravity and pushes | A crate, a ball, a barrel |
| **Kinematic** | Only your code. It can push dynamic bodies out of its way | A moving platform, a door |
| **Static** | Nothing. It never moves | Floors, walls and other scenery |

## Add a body

{% tabs %}
{% tab title="Unity" %}
1. Give the object one of Unity's colliders, such as a `BoxCollider`.
2. For a body that moves, choose **Add Component > PurrNet Cheetah > Purr Rigidbody**. It is dynamic.
3. For a kinematic body, tick **Is Kinematic** on it.

For static scenery, skip steps 2 and 3. A collider with no `PurrRigidbody` on its object or above it is already a static body.

`PurrRigidbody` has the fields of Unity's `Rigidbody`: Mass, Linear and Angular Damping, Automatic Center Of Mass, Use Gravity, Is Kinematic, Collision Detection and Constraints. In code it has the same members. The object has no body in Unity's own physics.
{% endtab %}
{% tab title="Godot / Godot C#" %}
| Kind | Node | With a script, extend |
|---|---|---|
| Dynamic | `RigidBody3D` | `SimulatedRigidBody3D` |
| Kinematic | `AnimatableBody3D` | `SimulatedAnimatableBody3D` |
| Static | `StaticBody3D` | Needs no script |

1. Add the node to your main scene, or to a scene your code instantiates.
2. Add `CollisionShape3D` children for its shape, and set up the Inspector as usual.
3. If it needs code, attach a script that extends the simulated class. [Simulated scripts](../../simulated-code/simulated-scripts.md) lists them all.

A node with no script is part of the match too. For a player or an NPC that walks, use a [character](character.md) instead.

Move an animatable body, such as a gate, by setting its position and orientation each tick. A *tick* is a fixed step of the match's time. The gate can push a ball, but it has no velocity or impulse members.
{% endtab %}
{% tab title="Three.js" %}
Name each part of the object in `defineEntity({ ... })`:

* one `Physics3D.Body`, with its `type`: `"dynamic"` (the default), `"kinematic"` or `"static"`
* its colliders
* the state classes that move it and hear its touches

Then spawn it in simulated code. `spawn` takes the entity's place and any field to override, such as `crate: { hp: 50 }` or `body: { velocity: ... }`.

The [crate on the physics overview](README.md#make-a-crate-that-falls-and-lands) is a complete example.
{% endtab %}
{% tab title="Unreal" %}
1. Give a simulated Actor some collision.
2. Choose **Add > Purr Body**, or make a `UPurrBodyComponent` in the constructor.
3. Set its **Type**: **Dynamic** or **Kinematic**.

A simulated Actor with collision and no Purr Body is kinematic, or static where its root is Static.
{% endtab %}
{% endtabs %}

## Choose a shape

* **Any body** can use boxes, spheres, capsules and convex hulls.
* **Static scenery** can also use triangle meshes and height maps.

One body can have several colliders. Together they give the body its shape and, from their volume, how it turns.

{% tabs %}
{% tab title="Unity" %}
Put more colliders on the same object, or on child objects at any depth. They all become parts of the `PurrRigidbody`'s body. A `MeshCollider` on a `PurrRigidbody` must have **Convex** ticked.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Add more `CollisionShape3D` children to the body. A concave shape or a height map works only on a `StaticBody3D`.
{% endtab %}
{% tab title="Three.js" %}
The colliders are `BoxCollider`, `SphereCollider`, `CapsuleCollider` and `HullCollider`. A static body can also use `MeshCollider`. For a second collider, add one more part and place it with its `offset`.
{% endtab %}
{% tab title="Unreal" %}
Use Box, Sphere and Capsule Collision components, or a Static Mesh's simple collision.

A mesh set to **Use Complex Collision As Simple** collides by its triangles. That works on scenery, and on a simulated Actor with no Purr Body.
{% endtab %}
{% endtabs %}

## Let bodies pass through

A **trigger** is a collider that bodies pass through. It tells your code what comes in and what goes out. Use one for a coin pickup or a finish line. See [Collisions and triggers](touches.md).

{% tabs %}
{% tab title="Unity" %}
Tick **Is Trigger** on the collider.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Use an area with a script that extends `SimulatedArea3D`.
{% endtab %}
{% tab title="Three.js" %}
Set the collider's `trigger`.
{% endtab %}
{% tab title="Unreal" %}
A component that blocks no kind of object is a trigger. Set its **Collision Responses** to **Overlap**.
{% endtab %}
{% endtabs %}

## Move a body

Move a body through its own members: its position, its speed or a push. Don't write the object's transform. The physics writes it after each step, so your change is lost. [Push and move bodies](moving-bodies.md) shows how.

{% tabs %}
{% tab title="Unity" %}
To teleport or move a `PurrRigidbody` in simulated code, write `rb.position` or `rb.MovePosition(...)`, not `transform.position`. This is the same for dynamic and kinematic bodies.
{% endtab %}
{% tab title="Godot C#" %}
### World and local positions

In simulated C# code, `Position` and `GlobalPosition` on a physics body both read and write **world** coordinates. For example, a child body has local X = 2, and its parent is moved by 10 along X. Both read 12. Use `GlobalPosition` to make this clear in your code.

`Position` is relative to the parent in two other cases: on a node without a body, and in ordinary Godot view code, even on a body.

Don't use `Reparent` or `AddChild` to move a physics body node, or to put a node under one. It gives an error (PGC0007), because a body's place belongs to its body.
{% endtab %}
{% tab title="Unreal" %}
Call the Purr Body, never the component it moves. `SetActorLocation` works too:

* A **dynamic** body is put there at once.
* A **kinematic** body goes there over the physics step, and pushes what is in its way.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Converting objects made with Unity's own physics

If your scene already uses Unity's `Rigidbody` and joints, convert them with a right-click:

* **Several objects:** select them in the Hierarchy, right-click, and choose **PurrNet Cheetah > Make Bodies Simulated**. It converts them and everything under them. Unity's GameObject menu has it too.
* **One object:** right-click the `Rigidbody` or the joint in the Inspector, and choose **Make Simulated (PurrRigidbody)**.
* **From an editor script:** call `PurrBodies.MakeSimulated(gameObject)`.

Each `Rigidbody` and joint becomes the package's component of the same name, such as `PurrRigidbody` or `PurrHingeJoint`, with its values. The bodies a joint holds are converted too, so a whole rig is done at once. Undo brings them back.

The conversion works on objects. For a prefab, open it first, or convert it from an editor script.

Some things are left as they were. The Console reports each one, with what to do:

* **An object that `UnityOnlyPhysics` keeps.**
* **A `Rigidbody` that another component requires**, such as Unity's `ConstantForce` or a script with `[RequireComponent(typeof(Rigidbody))]`. It stays beside the `PurrRigidbody` until that component is gone or names the `PurrRigidbody`.
* **Script fields.** A `public Rigidbody target;` that named a converted body is left empty. Write it as `public PurrRigidbody target;` and set it again.

## Keep an object in Unity's own physics

Some objects are only for show, such as debris, a ragdoll after death or an effect's pieces. Give those a Unity `Rigidbody`. The object and everything under it then stay with Unity's physics. The match has no body for them and none of their colliders.

They land on the level's colliders with nothing to set up. See [Physics outside simulated code](plain-code.md). Unity's own joints hold Unity's own bodies, and the build doesn't read them.

To keep a collider out of the match where there is no Unity `Rigidbody`, use **Add Component > PurrNet Cheetah > Unity Only Physics**. It covers the object's colliders and those under it. Use it for a plane that a mouse ray clicks on, for example.
{% endtab %}
{% endtabs %}

## What the build takes from your scene

The build bakes your scene's bodies and colliders into the match's physics. Use these tables to look up what a part becomes.

{% tabs %}
{% tab title="Unity" %}
### Bodies

| In Unity | In the match |
|---|---|
| An object with a `PurrRigidbody` | A dynamic body, or a kinematic one with **Is Kinematic** |
| A Unity `Rigidbody`, its colliders and everything under it | Nothing. Unity's physics has them |
| A collider with no `PurrRigidbody` on or above it | A static body, in both the match and Unity. If your code moves its object (`transform.position += ...`), the body follows the Transform at each step |
| A collider on a child of a `PurrRigidbody`'s object | A part of that body, placed and turned as in the scene |
| **Mass** | The body's mass, whatever its colliders' sizes. The colliders decide how it turns, as Unity's **Automatic Tensor** does |
| **Automatic Center Of Mass** off, and its **Center Of Mass** | The same center, in the body's own axes |
| **Use Gravity** off | No gravity |
| **Linear Damping** and **Angular Damping** | The same damping |
| **Constraints** | The same axes locked, in world axes |
| **Collision Detection** Continuous Dynamic | The body is *swept* against everything: its whole path is checked, so it can't jump through. Every fast body is swept against what doesn't move, as Continuous asks |
| An inactive object or a disabled collider | Left out |
| An object with `UnityOnlyPhysics`, and everything under it | Left out. It stays Unity's |

### Colliders

| In Unity | In the match |
|---|---|
| `BoxCollider`, `SphereCollider`, `CapsuleCollider` (along X, Y or Z) | A box, a sphere or a capsule, with its **Center**, sized by the object's scale as in Unity (see below) |
| `MeshCollider` with **Convex** | A hull of the mesh's points, on any body or on scenery |
| `MeshCollider` without **Convex**, with no `PurrRigidbody` on or above it | Scenery, with the mesh's triangles, scaled, turned and placed as in Unity |
| `TerrainCollider`, with no `PurrRigidbody` on or above it | Scenery, with the terrain's heights and holes. It is neither turned nor scaled, as in Unity |
| Several colliders of one kind on an object, such as an L made of two boxes | All of them. The first in the Inspector is the object's, and each one after it is one more part of the body |
| **Is Trigger** | A trigger. Bodies pass through it, queries meet it, and it sends `OnTriggerEnter` and `OnTriggerExit` ([Collisions and triggers](touches.md)) |
| **Material** (a Physics Material) | Its **Dynamic Friction** and **Bounciness**. Without one, Unity's default: 0.6 and 0. Two materials mix differently than in Unity ([differences](differences.md)) |

How the object's scale sizes a shape:

* **Box:** by each axis.
* **Sphere:** by the largest axis.
* **Capsule:** its length by its own axis, and its width by the larger of the other two. A capsule no longer than it is wide is a sphere.

Limits on meshes and terrains:

* **Convex hulls** keep at most 128 corners, 128 faces and 128 edges, the furthest out. Unity's keep 255 faces. A mesh whose hull has more is reported. A flat mesh, with no inside, is left out.
* **Meshes without Convex** are left out and reported if they have no Mesh, are a trigger, or are on a `PurrRigidbody`. For a `PurrRigidbody`, tick **Convex**.
* **Terrains** can have up to 2049 by 2049 heights (a **Heightmap Resolution** of 2049). A larger one, a turned one, a trigger, or one on a `PurrRigidbody` is left out and reported.

The editor exports meshes and terrains as it builds the game. This includes a model's mesh, and one kept in the scene or prefab, such as ProBuilder's. When a mesh is new, the editor builds once more on its own.

### Project settings

| In Unity | In the match |
|---|---|
| **Gravity** and **Bounce Threshold** (Project Settings > Physics) | The same, set as the match starts |
| The object's **Layer**, and the **Layer Collision Matrix** (Project Settings > Physics) | The same: each collider meets the layers its row of the matrix meets ([Layers](layers.md)) |
| **Fixed Timestep** (Project Settings > Time) | Nothing. It only affects Unity's own physics. The match steps at [its tick rate](../../multiplayer/settings.md#the-tick-rate) |

### Not supported yet

The build shows a warning on the object for each of these. The rest of the game still builds and plays:

* A `MeshCollider` that isn't **Convex** on or under a `PurrRigidbody`.
* A terrain's trees, where they have colliders.
* `ArticulationBody`, `Cloth` and `ConstantForce`.
* `WheelCollider`. Use `PurrWheelCollider` instead ([Cars](cars.md)).
* A `BoxCollider` turned under an unevenly scaled object, such as a child turned 45 degrees under a parent scaled (2, 1, 1). It would no longer be a box. Scale the parent the same on every axis, or don't turn the child.
* A dynamic `PurrRigidbody` with no collider. It falls and can be pushed, but nothing turns it and nothing bumps into it.

A `PurrRigidbody` has no **Inertia Tensor** setting: its colliders decide how it turns. The right-click conversion reports a `Rigidbody` that had one.

## If the build reports a Unity `Rigidbody`

The build says nothing about a Unity `Rigidbody`, except in these cases:

| You have | The build gives | What to do |
|---|---|---|
| A `Rigidbody` and a `PurrRigidbody` on one object | A warning. Unity's physics moves the object, and the `PurrRigidbody` is left out of the match | Remove the `Rigidbody` to have the body in the match, or the `PurrRigidbody` to keep it Unity's |
| A `Rigidbody` that isn't **Is Kinematic**, on an object with a `PurrEntity` or a simulated class | A warning. Unity's physics and the match would both move it | [Convert it](#converting-objects-made-with-unitys-own-physics) to a `PurrRigidbody`. To keep the `Rigidbody` for something only shown, make it Is Kinematic |
| A simulated class whose code reaches its body, where that body (or one above it) is Unity's own | An error that names the object | [Convert it](#converting-objects-made-with-unitys-own-physics) |
{% endtab %}
{% tab title="Godot / Godot C#" %}
| In Godot | In the match |
|---|---|
| `RigidBody3D`, `AnimatableBody3D`, `StaticBody3D` (with a simulated script or none) | A dynamic, kinematic or static body. The node shows a body that moves |
| A `CharacterBody3D` that extends `SimulatedCharacterBody3D` | A character, moved by its own code ([Characters](character.md)) |
| Mass, Gravity Scale, Linear and Angular Damp, locked axes | The same |
| Collision Layer and Collision Mask | The same, with Godot's rule: two bodies meet where either one's mask has the other's layer ([Layers](layers.md)) |
| `BoxShape3D`, `SphereShape3D`, `CapsuleShape3D` | A box, a sphere, a capsule |
| `ConvexPolygonShape3D` | A convex hull |
| `CylinderShape3D` | A convex hull of its two rims, 16 points each |
| `ConcavePolygonShape3D` on a `StaticBody3D` | A triangle mesh |
| `HeightMapShape3D` on a `StaticBody3D` | A height field |
| A second shape of a kind | One more part of the body |
| The scale of the node and the shape | Baked into the shape. A box is sized by each axis, a sphere by the largest. A capsule's radius is sized by x and z, and its height by y |
| Bodies and joints under the root of a scene your code instantiates | The same, placed where the code puts the root |

## If you get an error

| Error | Cause | Fix |
|---|---|---|
| PGD0087 | A shape of another class, `WorldBoundaryShape3D` or `SeparationRayShape3D` | Use a supported shape. A wide flat box works as a floor |
| PGD0088 | A `ConcavePolygonShape3D` or `HeightMapShape3D` on a body that moves, or a height map in a scene your code instantiates | Use a convex shape on what moves |
| PGD0084 | More than 62 different collision layers and masks among the game's bodies. An `Area3D`'s are counted separately | Use fewer different combinations |
| PGD0091 (GDScript), PGC0002 (C#) | Both 2D and 3D physics in one game | Use only one of them |
{% endtab %}
{% tab title="Three.js" %}
Set these options in `defineEntity`. You can also read and set them in simulated code.

| On the body | Meaning |
|---|---|
| `type` | `"dynamic"` (the default), `"kinematic"` or `"static"` |
| `position`, `rotation`, `velocity`, `angularVelocity` | Where it is and how it moves |
| `impulse`, `angularImpulse`, `force`, `torque` | A push given in this tick's step |
| `mass`, `gravityScale`, `linearDamping`, `angularDamping` | How it falls and slows. With a `mass` of 0, its colliders' `density` decides what it weighs |
| `lockPositionX` ... `lockRotationZ` | Axes it doesn't move or turn along |
| `bullet` | Checks its whole path against every body, so it can't pass through a thin one |
| `layer`, `mask`, `group` | What it meets ([Layers](layers.md)) |
| `asleep` | Whether it starts asleep |
| `sleeping` | Whether it may sleep at all |
| `sleepSpeed` | The speed below which it sleeps |
| `enabled` | Whether it is in the physics at all |

A collider has these options:

* `size`: the whole width, height and depth, not half
* `radius` or `height`
* `offset` and `rotation`
* `density`, `friction` and `bounce`
* `trigger`

`Physics3D.gravity`, `substeps`, `hitSpeed`, `bounceSpeed` and `sleeping` set up the world. Read and write them in simulated code.

## If you get an error

| Error | Rule |
|---|---|
| PTS0002 | Call `defineEntity` once, as a top-level `const` |
| PTS0004 | A game has `Physics3D` or `Physics2D`, not both |
| PTS0008 | An entity has at most one `Physics3D.Body` |
{% endtab %}
{% tab title="Unreal" %}
| In the editor | In the match |
|---|---|
| A Purr Body, its **Type** Dynamic or Kinematic | The body, with its Mass (0: what its shapes weigh), Gravity Scale, damping, Use CCD and locks |
| A simulated Actor with collision and no Purr Body | A kinematic body, or a static one where its root is Static |
| Box, Sphere, Capsule and convex collision, at the component's scale | The same shapes |
| Collision Presets: the Object Type and what it blocks | What meets what (see [Layers](layers.md)) |
| A component that blocks no kind of object | A trigger |
| A Physical Material's Friction, Restitution and Density | The shape's |
| A mesh set to **Use Complex Collision As Simple** | Its triangles, on scenery and on a simulated Actor with no Purr Body |
| A Landscape | The ground its collision has, its holes too |

The build warns you about what would be fallen through:

* **A mesh that blocks and has no simple collision.** Add some in the Static Mesh Editor, with **Collision > Add Box Simplified Collision**.
* **A Purr Body with no collision.**
{% endtab %}
{% endtabs %}

## Next

* [Push and move bodies](moving-bodies.md): move what you set up.
* [Collisions and triggers](touches.md): react to what your bodies bump into.
* [Layers](layers.md): choose which bodies meet.
