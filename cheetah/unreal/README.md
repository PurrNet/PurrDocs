---
title: "Rollback netcode for Unreal Engine 5: PurrNet Cheetah"
description: What Cheetah needs in Unreal, the platforms your game can run on, a sample game, and what works differently from Unreal.
---

# What Cheetah supports in Unreal

PurrNet Cheetah is free rollback netcode for Unreal Engine 5, with an MIT license. You write C++ or Blueprints, with levels, Actors and the Details panel, as in any Unreal game.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## What you need

* Unreal Engine 5.6 to 5.9. With 5.6 and 5.7, use a Cheetah newer than 0.58.0.
* Unreal's C++ build tools, even if you only use Blueprints. On Windows, that is **Game development with C++** in the Visual Studio Installer.

## Where your game can run

Windows and Linux, x64. See [Package your game](packaging.md).

## What you can use

These work in the match as you know them: `UPROPERTY` fields, Blueprint events, timers, Delay nodes and Timelines, [Enhanced Input](input.md), Landscapes, traces and overlaps, and `UDataAsset`s.

A few things have a version for the match:

| Instead of | Use |
|---|---|
| `AActor` | `ASimulatedActor`. See [Simulated scripts](../simulated-code/simulated-scripts.md) |
| `UActorComponent` | `USimulatedComponent` |
| `SpawnActor` | `Match::Spawn`. See [Spawning](../simulated-code/spawning.md) |
| **Event Tick**, to change the match | **Simulated Tick**, or `SIMULATE()` in C++. See [Blueprints](blueprints.md) |
| **Simulate Physics** | A **Purr Body** component. See [Physics in Unreal](physics.md) |
| `ACharacter` | A simulated Actor with **Purr Character Movement**, and your mesh and Animation Blueprint on it |
| An AI Controller's moves | **Purr Path Following**. See [Navigation](../world/navigation.md) |
| Unreal's animation, only if hits or movement depend on it | `PurrAnimator`. See [Animation](../world/animation.md) |

## Sample game

[The Arena sample](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) is a small arena shooter in C++, with Cheetah included. Extract it to a new folder, open `PurrArena.uproject` and press **Play**. See [what each file shows](../getting-started/arena-shooter.md#the-arena-sample).

## Good to know

* **Physics feels a little different.** The match has its own physics, so that every machine gets the same result. Play your game and adjust weights and friction. See [Differences from your engine](../world/physics/differences.md).
* **Agents walk through each other.** They find their way, but they don't avoid other agents.
* **Time can't run faster.** You can slow the match down or [pause it](../simulated-code/time-scale.md).
* **A room holds 2 to 64 players** if [nobody hosts](../multiplayer/consensus.md#what-a-room-can-hold).
* **For a 2D game, keep 3D bodies in a plane.** See [Make a side-scroller](physics/character-movement.md#make-a-side-scroller).
* **Characters walk, jump, fall and crouch.** They don't swim or fly.
* **Players join from a menu level,** or from the level that the match plays. See [Open a level from a menu](../world/scenes.md#open-a-level-from-a-menu).
* **A World Partition level is in the match as a whole.** Unreal can still stream what players see.
* **Each machine has one local player,** so there is no split screen.
* **Some C++ doesn't work in simulated code:** pointers to values, `TOptional`, `TFunction` and your own templates. You get an error on that line that says what to write instead.
* **Motion Matching and Linked Anim Layers** can't affect the match, but you can use them for looks.

## Next

* [Blueprints](blueprints.md): simulated events and their nodes.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): let friends join with a code.
* [Match settings](../multiplayer/settings.md): change the tick rate and the number of players.
