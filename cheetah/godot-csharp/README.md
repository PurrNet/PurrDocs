---
title: "Rollback netcode for Godot in C#: PurrNet Cheetah"
description: What Cheetah needs in Godot's .NET build, the platforms your game can run on, and what works differently from Godot.
---

# What Cheetah supports in Godot C#

PurrNet Cheetah is free rollback netcode for Godot, with an MIT license. You write C# with scenes, nodes and the Inspector, as in any Godot game.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

Do you write GDScript? See [What Cheetah supports in Godot](../godot/README.md).

## What you need

* Godot 4.5 or newer, the .NET build.
* The .NET SDK 8.0.400 or newer. Godot 4.8 needs version 10 or newer.
* Windows 10, Ubuntu 20.04 or macOS 14 on Apple silicon, or newer.

## Where your game can run

| Your game on | Oldest version | You can build it on |
|---|---|---|
| Windows, x64 | Windows 10 | Windows |
| Linux, x64 | Ubuntu 20.04, Debian 11 | Windows, Linux or macOS |
| macOS, Apple silicon and Intel | macOS 12 | A Mac with Apple silicon |
| Android, ARM64 and x64 | Android 10 | Windows, Linux or macOS |
| iOS | iOS 15 | Windows, Linux or macOS, then Xcode on a Mac |

Intel Macs are supported until the end of 2027.

**Consoles** are possible, but they need extra work, and access to the console maker's private SDK. If you have that access, [talk to us](../../readme/for-studios.md).

A [dedicated server](../multiplayer/where-a-match-is-played/dedicated-servers.md) runs on Windows, Linux or macOS.

Godot can't export a C# game to the web. For a web game, use [GDScript](../godot/README.md).

## What you can use

These work in [simulated scripts](../simulated-code/simulated-scripts.md) as you know them: `Input`, `Instantiate`, `await`, `MoveAndSlide()`, LINQ, exported fields and your collision shapes.

A few nodes have a version for the match:

| Instead of | Use |
|---|---|
| `CharacterBody3D`, `RigidBody3D`, `Area3D` and their 2D versions | The same name with `Simulated`: `SimulatedCharacterBody3D`. See [all of them](../simulated-code/simulated-scripts.md#pick-the-class-to-extend) |
| `VehicleBody3D` | `SimulatedVehicleBody3D`. See [Cars](../world/physics/cars.md) |
| `NavigationAgent3D` | `PurrNavigationAgent3D`. See [Navigation](../world/navigation.md) |
| `AnimationPlayer`, only if hits or movement depend on it | `PurrAnimator`. See [Animation](../world/animation.md) |

Already have a game? [Convert its scripts](making-scripts-simulated.md).

## In the editor

* **The Cheetah panel,** at the bottom, lists mistakes in your simulated scripts. Double-click one to go to its line.
* **Project > Tools > Cheetah** can build and check your game, and build a dedicated server.
* **The Cheetah tabs of the debugger** show how long each tick takes, and let you [go back in time](../testing/time-travel.md).

## Good to know

* **Write all simulated scripts in one language.** Your other scripts can be in C# or GDScript.
* **Physics feels a little different.** The match has its own physics, so that every machine gets the same result. Play your game and adjust weights and friction. See [Differences from your engine](../world/physics/differences.md).
* **Agents walk through each other.** They find their way, but they don't avoid other agents.
* **Time can't run faster.** You can slow the match down or [pause it](../simulated-code/time-scale.md).
* **A room holds 2 to 64 players** if [nobody hosts](../multiplayer/consensus.md#what-a-room-can-hold).
* **The match has one current scene.** To add another part of a level, instantiate its `PackedScene`. See [Scenes](../world/scenes.md).
* **For a floor, use a wide flat box.** `WorldBoundaryShape3D` and `SeparationRayShape3D` don't work in the match.
* **Concave and height map shapes** only work on a `StaticBody3D`.

## Next

* [Match settings](../multiplayer/settings.md): change the tick rate and the number of players.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): let friends join with a code.
