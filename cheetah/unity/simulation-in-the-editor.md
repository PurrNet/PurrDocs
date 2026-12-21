---
description: The S on a component's header and the dot in the Hierarchy show what the simulation takes of an object, and the Inspector shows the match's values in Play.
---

# The simulation in the editor

Not every component on a simulated object is part of the match. A Mesh Renderer only shows the object, a Unity `Rigidbody` stays in Unity's physics, and a collider with no mesh can't be used. The Unity editor tells you, for each object, which components the simulation takes and which it leaves out, so you don't have to guess.

## The S on a component's header

Select one GameObject and look beside each component's menu in the Inspector. The **S** stays visible when you collapse a component.

| Component header | Meaning |
|---|---|
| Blue **S** | The simulation uses this component. |
| Gray **S** | The simulation leaves something out. Hover over the Hierarchy dot in Edit mode for details. |
| No mark | Unity handles the component, or the simulation has no hint for it. |

For example, a crate with a `PurrRigidbody` has blue marks on its Transform, Box Collider and Purr Rigidbody. Its Mesh Filter and Mesh Renderer have no marks. A Mesh Collider with no mesh gets a gray mark.

## The dot in the Hierarchy

In Edit mode, the Hierarchy shows a dot beside each object that becomes an entity of the match. Blue means the object takes part, and amber means something was left out. Hover over it for details.

## Which components take part

* The simulation uses scripts derived from `SimulatedIdentity`, generated simulation components, and the Transform when the match places the object. A static floor can have a simulated Box Collider and an unmarked Transform.
* A Unity `Rigidbody` keeps its colliders in Unity's physics, including those on its children. The same applies to physics under `UnityOnlyPhysics`.
* The marks are the same in Edit mode and in Play.

## Values in Play

In Play, the Inspector shows the match's current values in your simulated scripts' fields, and in a `PurrRigidbody` or `PurrRigidbody2D`, whether or not your own code reads them. Change one there and the match goes on with it. A body's **Info** shows its speeds and whether it sleeps.

A component is gray where a change wouldn't reach the match:

* Your scripts and bodies, while another machine runs the match or a recording is showing.
* Colliders, joints and animators, always. They show what the game was built with: change them outside Play.

## Where the hints come from

While the compiler downloads, the Inspector uses the component types it already knows, and refreshes the marks when the compiler is ready.

The last build supplies the details, such as which body a collider belongs to and why a component was skipped. Unity reads those from `Library/Purr/objects.json`.

Some objects are answered by their components alone:

* An object you added or changed since the last build (a new object, or another component the build reads), until the next build. What only the build can say is left unsaid until then.
* An object that shares its name with a sibling, or sits under one that does, always.

## Turning the hints off

In **Project Settings > PurrNet Cheetah**, turn off **Hint in the Inspector** or **Mark in the Hierarchy**. Each is on by default.

They are this machine's own settings, kept in `UserSettings`, so turning one off changes nothing for anyone else on the project.

## From the command line

`purr unity --kinds` reads names of Unity components, one per line, and prints as JSON what the build does with each: simulated and what it becomes, left to Unity, or not taken, with why and what to do.

Ask for the package's bodies and joints by their class names (`PurrRigidbody`, `PurrHingeJoint`). Unity's own `Rigidbody` and joints are answered as Unity's, with what the match's equivalent is. The command reads no project and writes nothing:

```
echo WheelCollider | purr unity --kinds
```

## Read next

* [Physics](../world/physics/README.md): `PurrRigidbody`, colliders and joints in the match.
* [Turning objects off](turning-objects-off.md): `SetActive` and `enabled` in simulated code.
