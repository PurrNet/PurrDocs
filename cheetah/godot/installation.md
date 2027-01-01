---
description: Two steps to a Godot project with Cheetah in it.
---

# Installation

Two steps, about five minutes. You need Godot 4.5 or newer.

Writing C# instead? Use [Installation for Godot C#](../godot-csharp/installation.md).

## 1. Add the addon

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. In Godot, open the **AssetLib** tab at the top, press **Import...** and pick the zip.
3. Tick **Ignore Asset Root**, then press **Install**.

## 2. Turn it on

Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.

A **Cheetah** panel appears at the bottom of the editor. Cheetah is installed.

If there's no panel, the addon is off or in the wrong folder: `res://addons/purr/plugin.cfg` must exist.

The first build of a game also downloads `purr`, the program that builds your match (about 70 MB). The **Cheetah** panel shows its progress, and you can keep working.

## Next

**[Make your first game](../getting-started/your-first-game.md)**: one script, two scenes, and a second player.

* **Already have a game?** [Convert its scripts](making-scripts-simulated.md).
* **Anything else?** [Upgrade, and other ways to install](install-options.md).
