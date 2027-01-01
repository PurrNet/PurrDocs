---
description: See which components are part of the match, and read and change the match's values in the Inspector.
---

# Inspect the match in the editor

The Unity editor shows which objects and components are part of the match. In Play, the Inspector shows the match's values, and you can change them.

## Read and change values in Play

Press Play and select an object. The Inspector shows the current values of your simulated scripts, and of a `PurrRigidbody` or `PurrRigidbody2D`. A body's **Info** also shows its speed, and whether it sleeps.

Change a value, and the match goes on with it. Its `[OnChanged]` methods run too.

You can't change a component that is gray:

* **Your scripts and bodies** are gray in a [Consensus](../multiplayer/consensus.md) room, when another player hosts, and in a replay. A new project plays in a Consensus room. Set **Project Settings > PurrNet Cheetah > Hosting mode** to **Single Player** to change values.
* **Colliders, joints and animators** are always gray. Change them outside Play.

To change code instead, see [Change the game while you play](../testing/while-you-play.md).

## See what is part of the match

Look for an **S** in the header of each component in the Inspector:

| Mark | What it means |
|---|---|
| Blue **S** | It's part of the match |
| Gray **S** | It can't be used, such as a Mesh Collider with no mesh |
| No mark | It stays Unity's, such as a Mesh Renderer |

Outside Play, the Hierarchy also has a dot beside each object in the match. It's blue when all is well, and amber when something was left out. Point at it to see what.

## Good to know

* **Unity's own `Rigidbody` isn't in the match**, and neither are its colliders. Use a [`PurrRigidbody`](../world/physics/README.md) for that.
* **A floor can have a blue collider and no mark on its Transform.** Nothing moves it, so the match doesn't need its Transform.
* **Details can be missing until the next build**, for an object that you just added or that shares its name with a neighbour.
* **Turn the marks off** in **Project Settings > PurrNet Cheetah**, with **Hint in the Inspector** and **Mark in the Hierarchy**. That's only for you, and not for your team.
* **Ask about a component from a command line:** `echo WheelCollider | purr unity --kinds` prints whether the match can use it, and what to use instead.

## Next

* [Change the game while you play](../testing/while-you-play.md): edit objects and values while the match runs.
* [Record, replay and go back in time](../testing/time-travel.md): play a match again, tick by tick.
