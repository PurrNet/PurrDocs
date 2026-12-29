---
description: See in the Unity editor which components are part of the match, and change the match's values and code in Play.
---

# Inspect the match in the editor

The Unity editor shows which objects and components are part of the match. In Play, you can also change the match's values in the Inspector, and its code in your scripts.

## See which components take part

Select one GameObject. In the Inspector, look for an **S** beside each component's menu. It stays visible when you collapse the component.

| Component header | Meaning |
|---|---|
| Blue **S** | The component is part of the match. |
| Gray **S** | Something was left out. In Edit mode, hover over the object's dot in the Hierarchy for details. |
| No mark | Unity handles the component, or Cheetah has no hint for it. |

For example, take a crate with a `PurrRigidbody`:

* Its Transform, Box Collider and Purr Rigidbody have blue marks.
* Its Mesh Filter and Mesh Renderer have none, because they only show the crate.
* A Mesh Collider with no mesh gets a gray mark, because it can't be used.

The marks are the same in Edit mode and in Play.

## See which objects take part

In Edit mode, the Hierarchy shows a dot beside each object that is in the match. Hover over it for details.

* **Blue**: the object takes part.
* **Amber**: something was left out.

## Read and change values in Play

Press Play and select an object. The Inspector shows the match's current values in your simulated scripts, and in a `PurrRigidbody` or `PurrRigidbody2D`. You see them whether or not your own code reads them.

Change a value there and the match goes on with it. Its `[OnChanged]` methods run too. A body's **Info** shows its speeds and whether it sleeps.

A component is gray where a change wouldn't reach the match:

* **Your scripts and bodies**, while another machine runs the match, in a Consensus room, or while a recording is showing.
* **Colliders, joints and animators**, always. They show what the game was built with, so change them outside Play.

A new project plays in a Consensus room. To change values there, first set **Project Settings > PurrNet Cheetah > Hosting mode** to **Single Player**.

## Change code in Play

Change the code inside a `[Simulate]` method while the game plays, and save. A moment later the match runs the new code. Nothing restarts: players, scores and positions stay as they are.

<figure><img src="../../.gitbook/assets/cheetah-change-code-in-play.gif" alt="A cube jumps low. The number 5 becomes 9 in its script, and it jumps higher, without leaving Play."><figcaption></figcaption></figure>

This works for all the code the match runs: `[Simulate]` and `[On<T>]` methods, commands, and the methods they call. You can add a new `[Simulate]` method too.

Everything else waits until you stop Play, and the Console tells you:

* A new field, command, class or script file.
* Code that isn't part of the match: `Update`, `[View]` and `[Local]` methods, and ordinary scripts.

Playing with others? They can take your changes too: see [Edit code during a shared match](../multiplayer/shared-play.md).

If you want all code to wait until you stop Play, turn off **Apply simulated C#** in **Project Settings > PurrNet Cheetah**.

## Turn the marks off

In **Project Settings > PurrNet Cheetah**, turn off **Hint in the Inspector** or **Mark in the Hierarchy**. Both are on by default.

These settings are only for this machine, in `UserSettings`. Nobody else on the project is affected.

## Details

### What gets a mark

* Scripts that derive from `SimulatedIdentity` and generated simulation components are part of the match.
* The Transform is part of it when the match places the object. A static floor can have a simulated Box Collider and an unmarked Transform.
* A Unity `Rigidbody` stays in Unity's physics, with its colliders and those on its children. So does physics under `UnityOnlyPhysics`.

### When the marks update

* While the compiler downloads, the Inspector uses the component types it already knows. It refreshes the marks when the compiler is ready.
* The details come from the last build, in `Library/Purr/objects.json`. They say which body a collider belongs to, and why a component was skipped.
* An object you added or changed since the last build is marked from its components alone. The rest of its details come with the next build.
* An object that shares its name with a sibling, or is under one that does, is always marked from its components alone.

### Ask from the command line

`purr unity --kinds` tells you what the build does with a Unity component. It reads component names, one per line, and prints JSON. It reads no project and writes nothing:

```
echo WheelCollider | purr unity --kinds
```

The answer is one of these, with why and what to do:

* simulated, and what it becomes;
* left to Unity;
* not taken.

For Cheetah's bodies and joints, use their class names (`PurrRigidbody`, `PurrHingeJoint`). For Unity's own `Rigidbody` and joints, the answer is that they are Unity's, and what to use in the match instead.

## Next

* [Physics](../world/physics/README.md): `PurrRigidbody`, colliders and joints in the match.
* [Record, replay and go back in time](../testing/time-travel.md): look at earlier ticks.
