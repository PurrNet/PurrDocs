---
title: "Rollback netcode for Godot 4 (GDScript): PurrNet Cheetah"
description: What Cheetah needs in Godot, the platforms your game can run on, a sample game, and what works differently from Godot.
---

# What Cheetah supports in Godot

PurrNet Cheetah is free rollback netcode for Godot, with an MIT license. You write GDScript with scenes, nodes and the Inspector, as in any Godot game.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

Do you write C#? See [What Cheetah supports in Godot C#](../godot-csharp/README.md).

## What you need

* Godot 4.5 or newer.
* Windows 10, Ubuntu 20.04 or macOS 14 on Apple silicon, or newer.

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

These work in [simulated scripts](../simulated-code/simulated-scripts.md) as you know them: `Input`, signals, `instantiate()`, `await`, `move_and_slide()`, exported fields and your collision shapes.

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

## Sample game

[Arena for Godot](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-godot-arena.zip) is a small arena shooter, with Cheetah included. Extract it to a new folder, open `project.godot` and press Play.

## Good to know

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
