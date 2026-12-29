---
title: "Rollback netcode for Godot 4 (GDScript): PurrNet Cheetah"
description: Free rollback netcode for Godot 4 in GDScript. What Cheetah needs, what is special about it there, and a sample game.
---

# About Cheetah for Godot

PurrNet Cheetah is a free, MIT-licensed addon that adds rollback netcode to Godot 4.5 and newer. Every machine runs the same deterministic match. Your own input is predicted, and a wrong prediction is rolled back and replayed for you.

You write the match in GDScript, with scenes, nodes and the Inspector as usual. A script is part of the match when it extends `SimulatedIdentity` (or one of the simulated bodies) instead of `Node3D`.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

To write your game in C#, pick **Godot C#** in the engine picker and see [About Cheetah for Godot C#](../godot-csharp/README.md).

## What you need

Godot 4.5 or newer.

## Your scripts

* **A leading underscore means local.** A field whose name starts with `_` exists only on this machine. Every other typed field of a simulated script is part of the match ([Simulated scripts](../simulated-code/simulated-scripts.md)).
* **A mark above a function says when it runs.** `#@simulate` runs it every tick, a fixed step of the match's time. `#@on(damaged)` runs it when the signal `damaged` is emitted. To Godot, a mark is a comment. See [Marks](../simulated-code/simulated-scripts.md#run-code-every-tick).
* **`_process` is local.** Use it to show the match on this machine.

## In the editor

* **The Cheetah panel**, at the bottom, shows the progress of the `purr` download. It also lists mistakes in simulated scripts as you save them: double-click one to go to its line. At its top, you can sign in and [link a PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Project > Tools > Cheetah** can build, check, show the order your code runs in, and build a dedicated server.
* **The debugger's Cheetah tabs** show where each tick's time goes, and let you go back in time.
* **Settings** are in **Project Settings > Cheetah**. The tick rate is Godot's own physics ticks per second ([Match settings](../multiplayer/settings.md)).
* **Export** needs no setup. Your exported game brings its match along.

## Connecting players

Cheetah needs no other networking library. Players connect with a room code through PurrNet's free relay, on your own network or on a dedicated server ([Host, join and leave](../multiplayer/where-a-match-is-played.md)).

## Is it the right pick?

Cheetah suits games where players act on the same world and it has to feel responsive: fighting games, shooters, sports and physics games. Before you start, know that:

* only the code and objects that are part of the match are rolled back
* the match uses Cheetah's own physics, not Godot's ([Differences from your engine](../world/physics/differences.md))

[Is it right for your game?](../README.md#is-it-right-for-your-game) says more.

## A sample game

1. Download [Arena for Godot](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-godot-arena.zip). It includes Cheetah.
2. Extract it to a new folder.
3. Open `project.godot` and press Play.
