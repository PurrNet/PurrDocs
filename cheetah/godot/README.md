---
description: What Cheetah needs in Godot with GDScript, what is special about it there, and a sample game.
---

# About Cheetah for Godot

In Godot, you write the match in GDScript, with scenes, nodes and the Inspector as usual. A script is part of the match when it extends `SimulatedIdentity` (or one of the simulated bodies) instead of `Node3D`.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

To write your game in C#, pick **Godot C#** in the engine picker and see [About Cheetah for Godot C#](../godot-csharp/README.md).

## What you need

Godot 4.4 or newer.

## Your scripts

* **A leading underscore means local.** A field whose name starts with `_` exists only on this machine. Every other typed field of a simulated script is part of the match ([Simulated scripts](../simulated-code/simulated-scripts.md)).
* **You connect simulated functions in `_ready`.** `Simulated.on(tick, fn)` runs a function every tick, a fixed step of the match's time. `Simulated.on(signal, fn)` runs it on an event.
* **`_process` is local.** Use it to show the match on this machine.

## In the editor

* **The Cheetah panel**, at the bottom, shows the progress of the `purr` download. It also lists mistakes in simulated scripts as you save them: double-click one to go to its line. At its top, you can sign in and link a PurrNet project.
* **Project > Tools > Cheetah** can build, check, show the order your code runs in, and build a dedicated server.
* **The debugger's Cheetah tabs** show where each tick's time goes, and let you go back in time.
* **Settings** are in **Project Settings > Cheetah**. The tick rate is Godot's own physics ticks per second ([Match settings](../multiplayer/settings.md)).
* **Export** needs no setup. Your exported game brings its match along.

## Connecting players

Cheetah needs no other networking library. Players connect through rooms on PurrNet's relay, your own network, or a dedicated server ([Host, join and leave](../multiplayer/where-a-match-is-played.md)).

## A sample game

1. Download [Arena for Godot](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-godot-arena.zip). It includes Cheetah.
2. Extract it to a new folder.
3. Open `project.godot` and press Play.
