---
title: "Rollback netcode for Unity: PurrNet Cheetah"
description: Free rollback netcode for Unity in C#. What Cheetah needs, what is special about it there, and the samples that come with it.
---

# About Cheetah for Unity

PurrNet Cheetah is a free, MIT-licensed package that adds rollback netcode to Unity 2022.3 and newer. Every machine runs the same deterministic match. Your own input is predicted, and a wrong prediction is rolled back and replayed for you.

You write the match in C#, with prefabs, scenes and the Inspector as usual. A script is part of the match when its class derives from `SimulatedIdentity` instead of `MonoBehaviour`.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## What you need

* Unity 2022.3 or newer.
* [git](https://git-scm.com/downloads), which Unity uses to install the package.
* Optional: [PurrNet Lion](../README.md#cheetah-and-lion) 1.26 or newer (the **PurrNet** package), if you want its `NetworkManager` to connect the players.

## Your scripts and assets

* **Unity's own API works in the match.** You can use `SetActive`, `enabled`, `Instantiate`, coroutines, `ScriptableObject` assets and LINQ in simulated code. They do the same on every machine.
* **You can convert scripts you already have.** **Make Simulated** turns `MonoBehaviour`s into simulated classes. It shows every change before it writes anything ([Convert scripts you already have](making-scripts-simulated.md)).
* **Physics bodies are different.** To move a body in the match, use `PurrRigidbody` (or `PurrRigidbody2D`) in place of Unity's `Rigidbody`. Your colliders work as you made them ([Physics](../world/physics/README.md)).

## In the editor

* **You can see what is part of the match.** Look for an **S** on a component's header in the Inspector, and a dot in the Hierarchy. In Play, the Inspector shows the match's values, and you can change them ([Inspect the match in the editor](simulation-in-the-editor.md)).
* **Settings** are one line of C#, `[assembly: Settings(...)]`, and **Project Settings > PurrNet Cheetah** ([Match settings](../multiplayer/settings.md)).

## Connecting players

* **Standalone**: Cheetah connects the players itself, with a room code through PurrNet's free relay, on your own network or on a dedicated server.
* **With Lion**: when Lion's `NetworkManager` is in the scene, Cheetah uses its connection. You keep your transport and lobby. Your `NetworkIdentity` objects, RPCs and SyncVars share the connection.
* **Consensus**: with PurrTransport's **Consensus** hosting mode, every player is a client and the relay runs the clock. The person who made the room can leave ([Consensus rooms](../multiplayer/consensus.md)).

[Host, join and leave](../multiplayer/where-a-match-is-played.md) compares them.

## Is it the right pick?

Cheetah suits games where players act on the same world and it has to feel responsive: fighting games, shooters, sports and physics games. Before you start, know that:

* only the code and objects that are part of the match are rolled back
* the match uses Cheetah's own physics, not Unity's ([Differences from your engine](../world/physics/differences.md))
* if you would rather sync the objects and values you choose, [PurrNet Lion](../README.md#cheetah-and-lion) may be simpler

[Is it right for your game?](../README.md#is-it-right-for-your-game) says more.

## Samples

In **Window > Package Manager**, select **PurrNet Cheetah** and open **Samples**:

* **Arena**: a small arena shooter for up to four players, with walls and a host and join menu. Its scripts are commented, so it is a good first game to read. Open `Arena.unity` and press Play. Move with WASD or the arrows and shoot with Space. Three hits score a point.
* **Host and Join**: a menu with a Host button, an address field, a Join button and a Leave button. The handlers are plain C# that calls `Session.Open`, `Session.Join` and `Session.Leave`.
* **Consensus Sprint**: race a friend to ten steps through a Consensus room.
  * Use a fresh project, because the sample sets the whole game to 60 Hz and two players.
  * It needs a linked PurrServices project and Lion (the **PurrNet** package) 1.27.0-beta.13 or newer.

All three use Unity UI. In a minimal Unity 6 project, install **Unity UI** (`com.unity.ugui` 2.0.0) by package name before you import them.
