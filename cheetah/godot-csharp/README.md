---
title: "Rollback netcode for Godot in C#: PurrNet Cheetah"
description: Free rollback netcode for Godot in C#. What Cheetah needs in Godot's .NET build, and what is special about it there.
---

# About Cheetah for Godot C#

PurrNet Cheetah is a free, MIT-licensed addon that adds rollback netcode to Godot. Every machine runs the same deterministic match. Your own input is predicted, and a wrong prediction is rolled back and replayed for you.

You write the match in C#, in Godot's .NET build, with scenes, nodes and the Inspector as usual. A class is part of the match when it derives from `SimulatedIdentity` (or one of the simulated Godot body base classes) instead of `Node3D`.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

To write your game in GDScript, pick **Godot** in the engine picker and see [About Cheetah for Godot](../godot/README.md).

## What you need

* Godot's .NET build.
* The .NET SDK 8.0.400 or newer (10 or newer for Godot 4.8).

## Your scripts

* **Attributes mark what a method does.**
  * `[Simulate]` runs every tick, a fixed step of the match's time.
  * `[On<T>]` runs on an event.
  * `[Command]` is a request from a button or menu.
  * `[View]` and `[Local]` are for this machine only.
* **One line in your `.csproj` sets up C#.** It gives your scripts Cheetah's types and turns on generic attributes such as `[On<T>]`. It also underlines a line simulated code can't run, as you type it ([Installation](installation.md)).
* **Use one language for the simulated code.** It is all C# or all GDScript. Plain scripts of either language can be mixed with it.
* **`purr-cs` reads your simulated C#.** It comes with `purr`, and runs with your .NET SDK's `dotnet`.

## In the editor

* **The Cheetah panel**, at the bottom, shows the progress of the `purr` download. It also lists mistakes in simulated scripts: double-click one to go to its line. At its top, you can sign in and [link a PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Project > Tools > Cheetah** can build, check, show the order your code runs in, and build a dedicated server.
* **The debugger's Cheetah tabs** show where each tick's time goes, and let you go back in time.
* **Settings** are one line of C#, `[assembly: Settings(...)]`, or **Project Settings > Cheetah** ([Match settings](../multiplayer/settings.md)).
* **Export** needs no setup. Your exported game brings its match along.

## Connecting players

Cheetah needs no other networking library. Players connect with a room code through PurrNet's free relay, on your own network or on a dedicated server ([Host, join and leave](../multiplayer/where-a-match-is-played.md)).

## Is it the right pick?

Cheetah suits games where players act on the same world and it has to feel responsive: fighting games, shooters, sports and physics games. Before you start, know that:

* only the code and objects that are part of the match are rolled back
* the match uses Cheetah's own physics, not Godot's ([Differences from your engine](../world/physics/differences.md))

[Is it right for your game?](../README.md#is-it-right-for-your-game) says more.
