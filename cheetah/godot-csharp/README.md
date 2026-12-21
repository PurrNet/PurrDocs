---
description: What you need to use PurrNet Cheetah with C# in Godot's .NET build, what is specific to it, and where to start.
---

# Cheetah for Godot C#

In Godot's .NET build, your game's C# runs as the match. You write Godot C# as you know it, with scenes, nodes and the Inspector as usual. A class is part of the match when it derives from `SimulatedIdentity` (or one of the simulated Godot body base classes) instead of `Node3D`.

This chapter is for C#. For GDScript, pick **Godot** in the engine picker and see [Cheetah for Godot](../godot/README.md).

## What you need

* Godot's .NET build.
* The .NET SDK 8.0.400 or newer.

## What's specific to Godot C#

* **One line in your `.csproj`** gives your scripts the simulation's types, turns on generic attributes such as `[On<T>]`, and adds an analyzer that underlines a line simulated code can't run as you type it ([Installation](installation.md)).
* **Attributes mark the match's code**: `[Simulate]` for every tick, `[On<T>]` for an event, `[Command]` for a button's request, `[View]` and `[Local]` for this machine.
* **One language for the simulation.** A game's simulated code is all C# or all GDScript. Plain scripts of either language mix freely with it.
* **`purr-cs`** reads your simulated C#. It comes with `purr`, and runs with your .NET SDK's `dotnet`.
* **It connects players itself.** Cheetah needs no other networking library: rooms on PurrNet's relay, your own network, or a dedicated server ([Where a match is played](../multiplayer/where-a-match-is-played.md)).
* **Settings** are one line of C#, `[assembly: Settings(...)]`, or **Project Settings > Cheetah** ([A game's settings](../multiplayer/settings.md)).

## What you get in the editor

* **The Cheetah panel**, at the bottom: the `purr` download's progress, and mistakes in simulated scripts, each a double-click away from its line. At its top, you can sign in and link a PurrNet project.
* **Project > Tools > Cheetah**: build, check, see the order your code runs in, and build a dedicated server.
* **The debugger's Cheetah tabs**: where each tick's time goes, and time travel.
* **Export**: your exported game brings its match along. There is nothing to set up.

## In this chapter

* [Installation](installation.md): the addon, the `.csproj` line, building without the editor, and pinning a version.
* [LINQ](linq.md): LINQ over the match's collections.

## Start

1. [Install Cheetah](installation.md).
2. Make [your first game](../getting-started/your-first-game.md).
