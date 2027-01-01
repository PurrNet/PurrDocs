---
description: Four steps to a Godot C# project with Cheetah in it.
---

# Installation

Four steps, about five minutes. You need Godot's .NET build, 4.5 or newer, and the .NET SDK 8.0.400 or newer (10 or newer for Godot 4.8).

Writing GDScript instead? Use [Installation for Godot](../godot/installation.md).

## 1. Add the addon

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. In Godot, open the **AssetLib** tab at the top, press **Import...** and pick the zip.
3. Tick **Ignore Asset Root**, then press **Install**.

## 2. Turn it on

Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.

A **Cheetah** panel appears at the bottom of the editor. If it doesn't, the addon is off or in the wrong folder: `res://addons/purr/plugin.cfg` must exist.

## 3. Add one line to your .csproj

1. If your project has no C# solution yet, choose **Project > Tools > C# > Create C# solution**.
2. Open the `.csproj` Godot made, and add the `Import` line just before `</Project>`:

```xml
<Project Sdk="Godot.NET.Sdk/4.7.2">
  <!-- what Godot wrote stays as it is -->

  <Import Project="addons/purr/csharp/PurrNet.Cheetah.Godot.props" />
</Project>
```

This line gives your scripts Cheetah's types. Your IDE also underlines code that can't run in a match.

## 4. Build once

Build the C# project, with Godot's build button or `dotnet build`. If it builds, Cheetah is installed.

The first build of a game also downloads `purr`, the program that builds your match (about 70 MB). The **Cheetah** panel shows its progress, and you can keep working.

## Next

**[Make your first game](../getting-started/your-first-game.md)**: one script, two scenes, and a second player.

* **Already have a game?** [Convert its scripts](making-scripts-simulated.md).
* **Anything else?** [Upgrade, and other ways to install](install-options.md).
