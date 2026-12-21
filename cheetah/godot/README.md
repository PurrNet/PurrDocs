---
description: What you need to use PurrNet Cheetah with GDScript in Godot, what is specific to Godot, and where to start.
---

# Cheetah for Godot

In Godot, your game's GDScript runs as the match. You write GDScript as you know it, with scenes, nodes and the Inspector as usual. A script is part of the match when it extends `SimulatedIdentity` (or one of the simulated bodies) instead of `Node3D`.

This chapter is for GDScript. For C#, pick **Godot C#** in the engine picker and see [Cheetah for Godot C#](../godot-csharp/README.md).

## What you need

Godot 4.4 or newer.

## What's specific to Godot

* **A leading underscore means local.** A field whose name starts with `_` is this machine's own. Every other typed field of a simulated script is the match's ([Simulated scripts](../simulated-code/simulated-scripts.md)).
* **Simulated functions are connected in `_ready`.** `Simulated.on(tick, fn)` runs a function every tick, `Simulated.on(signal, fn)` runs it on an event, and `_process` is this machine's view of the match.
* **It connects players itself.** Cheetah needs no other networking library: rooms on PurrNet's relay, your own network, or a dedicated server ([Where a match is played](../multiplayer/where-a-match-is-played.md)).
* **Settings** are in **Project Settings > Cheetah**, and the tick rate is Godot's own physics ticks per second ([A game's settings](../multiplayer/settings.md)).

## What you get in the editor

* **The Cheetah panel**, at the bottom: the `purr` download's progress, and mistakes in simulated scripts as you save them, each a double-click away from its line. At its top, you can sign in and link a PurrNet project.
* **Project > Tools > Cheetah**: build, check, see the order your code runs in, and build a dedicated server.
* **The debugger's Cheetah tabs**: where each tick's time goes, and time travel.
* **Export**: your exported game brings its match along. There is nothing to set up.

## A sample game

[Download Arena for Godot](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-godot-arena.zip). Extract it to a new folder, open `project.godot` and press Play. The project includes Cheetah.

## In this chapter

* [Installation](installation.md): the addon, from the AssetLib tab or by hand, and pinning a version.

## Start

1. [Install Cheetah](installation.md).
2. Make [your first game](../getting-started/your-first-game.md).
