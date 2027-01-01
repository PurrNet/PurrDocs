---
title: "Rollback netcode for Unity: PurrNet Cheetah"
description: What Cheetah needs in Unity, the platforms your game can run on, the samples, and what works differently from Unity.
---

# What Cheetah supports in Unity

PurrNet Cheetah is free rollback netcode for Unity, with an MIT license. You write C# with prefabs, scenes and the Inspector, as in any Unity game.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## What you need

* Unity 2022.3 or newer.
* Windows 10, Ubuntu 20.04 or macOS 14 on Apple silicon, or newer.
* [git](https://git-scm.com/downloads), because Unity uses it to install the package.

## Where your game can run

| Your game on | Oldest version | You can build it on |
|---|---|---|
| Windows, x64 | Windows 10 | Windows |
| Linux, x64 | Ubuntu 20.04, Debian 11 | Windows, Linux or macOS |
| macOS, Apple silicon and Intel | macOS 12 | A Mac with Apple silicon |
| Android, ARM64 and x64 | Android 10 | Windows, Linux or macOS |
| iOS | iOS 15 | Windows, Linux or macOS, then Xcode on a Mac |
| Web | Chrome, Edge, Firefox or Safari | Windows, Linux or macOS |

Intel Macs are supported until the end of 2027.

**Consoles** are possible, but they need extra work, and access to the console maker's private SDK. If you have that access, [talk to us](../../readme/for-studios.md).

A [dedicated server](../multiplayer/where-a-match-is-played/dedicated-servers.md) runs on Windows, Linux or macOS.

If you put a web build on your own server, send two HTTP headers with the page:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

On itch.io, turn on **SharedArrayBuffer support** instead.

## What you can use

These work in [simulated scripts](../simulated-code/simulated-scripts.md) as you know them: prefabs, `Instantiate`, `SetActive`, `Input`, coroutines, `ScriptableObject`s, LINQ, `CharacterController` and your colliders.

A few components have a version for the match:

| Instead of | Use |
|---|---|
| `Rigidbody`, `Rigidbody2D` | `PurrRigidbody`, `PurrRigidbody2D`. See [Physics](../world/physics/README.md) |
| A joint, such as `HingeJoint` | The same name with `Purr`: `PurrHingeJoint`. See [Joints](../world/physics/joints.md) |
| `WheelCollider` | `PurrWheelCollider`. See [Car wheels](../world/physics/wheels.md) |
| `NavMeshAgent` | `PurrNavMeshAgent`. See [Navigation](../world/navigation.md) |
| `Animator`, only if hits or movement depend on it | `PurrAnimator`. See [Animation](../world/animation.md) |

Already have a game? [Convert its scripts](making-scripts-simulated.md).

## Samples

In the Package Manager, select **PurrNet Cheetah** and open **Samples**:

* **Arena**: a small arena shooter for up to four players. Its code has comments, so it's a good first one to read. Move with WASD and shoot with Space.
* **Host and Join**: a menu with Host, Join and Leave buttons.
* **Consensus Sprint**: a race for two players. Import it into a new project, because it changes your match settings. It needs a linked project and [PurrNet Lion](../cheetah-or-lion.md) 1.27 or newer.

They all use Unity UI (`com.unity.ugui`).

## Good to know

* **Physics feels a little different.** The match has its own physics, so that every machine gets the same result. Play your game and adjust weights and friction. See [Differences from your engine](../world/physics/differences.md).
* **Agents walk through each other.** They find their way, but they don't avoid other agents.
* **Time can't run faster.** You can slow the match down or [pause it](../simulated-code/time-scale.md).
* **A room holds 2 to 64 players** if [nobody hosts](../multiplayer/consensus.md#what-a-room-can-hold).
* **Trees on a terrain have no colliders in the match.** Put the colliders on objects of their own.
* **Tiles that you change while the game runs** don't change a tilemap's colliders.
* **Keep the prefabs of simulated objects in `Assets`.** The match can't use one from an asset bundle or from Addressables.

## Next

* [Inspect the match in the editor](simulation-in-the-editor.md): see and change the match's values in Play.
* [Match settings](../multiplayer/settings.md): change the tick rate and the number of players.
* [Cheetah or Lion?](../cheetah-or-lion.md): see which one suits your game.
