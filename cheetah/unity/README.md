---
description: What you need to use PurrNet Cheetah in Unity, what is specific to Unity, and where to start.
---

# Cheetah for Unity

In Unity, your game's C# runs as the match. You write Unity's C# as you know it, with prefabs, scenes and the Inspector as usual. A script is part of the match when its class derives from `SimulatedIdentity` instead of `MonoBehaviour`.

## What you need

* Unity 6000.0 or newer.
* [git](https://git-scm.com/downloads), which Unity uses to install the package.
* PurrNet 1.26 or newer, only if you want Cheetah to use your PurrNet `NetworkManager`.

## What's specific to Unity

* **With PurrNet or standalone.** Cheetah can use the connection of your scene's PurrNet `NetworkManager`, keeping your transport and lobby, and your `NetworkIdentity` objects, RPCs and SyncVars share it. With no manager in the scene, Cheetah handles the connection itself: relay rooms, your own network or a dedicated server ([Where a match is played](../multiplayer/where-a-match-is-played.md)).
* **Consensus.** With PurrTransport's **Consensus** hosting mode, every player is a client and the relay runs the clock, so the person who made the room can leave ([Playing together with Consensus](../multiplayer/consensus.md)).
* **Your existing scripts.** **Make Simulated** turns `MonoBehaviour`s into simulated classes, and shows every change before it writes anything ([Making your scripts simulated](making-scripts-simulated.md)).
* **The editor shows what the match takes.** An **S** on a component's header in the Inspector, and a dot in the Hierarchy, say which components are part of the match. In Play, the Inspector shows the match's values, and you can change them ([The simulation in the editor](simulation-in-the-editor.md)).
* **Unity's own API, in the match.** `SetActive`, `enabled`, `Instantiate`, coroutines, `ScriptableObject` assets and LINQ work in simulated code, the same on every machine.
* **Physics.** A body the match moves is a `PurrRigidbody` (or `PurrRigidbody2D`) in place of Unity's `Rigidbody`. Your colliders are the match's as you made them ([Physics](../world/physics/README.md)).
* **Settings** are one line of C#, `[assembly: Settings(...)]`, and **Project Settings > PurrNet Cheetah** ([A game's settings](../multiplayer/settings.md)).

## Samples

In **Window > Package Manager**, select **PurrNet Cheetah** and open **Samples**:

* **Arena**: a small arena shooter for up to four players, with walls and a host and join menu. WASD or the arrows move, Space shoots, three hits score a point. Its scripts are commented as a first game to read. Open `Arena.unity` and press Play.
* **Host and Join**: a menu with a Host button, an address field, a Join button and a Leave button, whose handlers are plain C# calling `Session.Open`, `Session.Join` and `Session.Leave`.
* **Consensus Sprint**: race a friend to ten steps through a Consensus room. Use a fresh project, because the sample sets the whole game to 60 Hz and two players. It needs a linked PurrServices project and PurrNet 1.27.0-beta.13 or newer.

All three use Unity UI. In a minimal Unity 6 project, install **Unity UI** (`com.unity.ugui` 2.0.0) by package name before importing them.

## In this chapter

* [Installation](installation.md): the package, with or without PurrNet, pinning a version, and what the first open writes.
* [Making your scripts simulated](making-scripts-simulated.md): **Make Simulated** and `purr port`.
* [The simulation in the editor](simulation-in-the-editor.md): the **S** on component headers, the Hierarchy dot, and values in Play.
* [Turning objects off](turning-objects-off.md): `SetActive(false)` and `enabled = false` in the match, pools and physics.
* [ScriptableObjects](scriptable-objects.md): read-only data assets read in simulated code.
* [LINQ](linq.md): LINQ over the match's collections.

## Start

1. [Install Cheetah](installation.md).
2. Make [your first game](../getting-started/your-first-game.md).
