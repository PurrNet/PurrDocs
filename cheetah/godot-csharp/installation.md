---
description: Install the PurrNet Cheetah addon in a Godot .NET project and add its line to your .csproj.
---

# Installation

Cheetah for Godot C# is an addon, `addons/purr`, plus one line in your project's `.csproj`.

This page is for C#. For GDScript, see [Installation for Godot](../godot/installation.md).

## Install with a coding agent

Read `https://purrnet.dev/api/mcp?engine=godot-csharp` first and follow it. It has this install as commands and file edits. The steps on this page are clicks in the Godot editor, which an agent can't do.

It needs no account. The address is also an [MCP server](../../services/ai-assistants.md), for searching the docs.

## Install Cheetah

You need Godot's .NET build and the .NET SDK 8.0.400 or newer (10 or newer for Godot 4.8).

### Add the addon

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. Open your project in Godot, then open the **AssetLib** tab at the top.
3. Press **Import...** and pick the zip.
4. Tick **Ignore Asset Root**, then press **Install**. You now have `res://addons/purr/plugin.cfg`, and `res://addons/purrnet`, which [links your PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
5. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**. The **Cheetah** panel appears at the bottom of the editor.

### Set up C#

1. If your project has no C# solution yet, choose **Project > Tools > C# > Create C# solution**. Godot writes `<your project>.csproj`.
2. Open that `.csproj` and add the `<Import ... />` line shown here, just before `</Project>`. Keep the rest as Godot wrote it. The version numbers are your Godot's (4.7.2 here):

```xml
<Project Sdk="Godot.NET.Sdk/4.7.2">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <GodotSharpVersion>4.7.2</GodotSharpVersion>
  </PropertyGroup>
  <Import Project="addons/purr/csharp/PurrNet.Cheetah.Godot.props" />
</Project>
```

3. Build the C# project once, with `dotnet build` or Godot's own build. Cheetah is installed.

Next, make [your first game](../getting-started/your-first-game.md).

The rest of this page is for later. Read it when you need it.

## What the .csproj line does

* It turns on the generic attributes your scripts use, such as `[On<T>]`.
* It gives your scripts Cheetah's types, as an assembly of their own. The first build puts them there.
* It adds an analyzer, which underlines a line simulated code can't run as you type it.

## Use one language for simulated code

Write all of a game's simulated code in C#, or all of it in GDScript. If one project has both, you get an error that names both sets of files.

Plain scripts can be in either language. You can use a GDScript menu with a C# simulation, or a C# HUD with a GDScript one. Both can also use a `.purr` library ([Share simulation code between games](../multiplayer/shared-libraries.md)).

## The purr download

`purr` is the program that builds your game. The addon downloads it (about 70 MB) the first time it's needed. The **Cheetah** panel shows the progress, and you can go on working. If you press Play too early, the game starts when the download is done.

`purr-cs` comes with it and reads your simulated C#. The addon runs `purr-cs.dll` with your .NET SDK's `dotnet`.

Each version of the addon has its own matching `purr`. Each `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way.

## Install by hand

You can copy the addon in without the AssetLib tab:

1. Copy the zip's `addons/purr` and `addons/purrnet` folders into your project's `addons` folder, so that `res://addons/purr/plugin.cfg` exists.
2. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.
3. [Set up C#](#set-up-c) as above.

Check that there is only one copy. A folder one level too deep, such as `addons/purr/purr/` or `addons/addons/purr/`, makes Godot load the addon twice.

## Upgrade

1. Close Godot.
2. Delete `addons/purr` and `addons/purrnet`.
3. Copy the new version's two folders in their place, and open the project.

Don't copy the new folders over the old ones: old files would stay behind.

## Stay on one version

The zip above is the newest addon, from its main branch. To stay on one release until you choose to upgrade, copy the addon of that release's tag instead. This example uses `v0.56.0`:

```
git clone --depth 1 --branch v0.56.0 https://github.com/PurrNet/Cheetah-Godot.git
cp -R Cheetah-Godot/addons/purr Cheetah-Godot/addons/purrnet <your project>/addons/
```

## Build without the editor

Do this on a machine that never opens the editor, such as a CI runner.

Set the project up once:

1. Save the project file from [Set up C#](#set-up-c) as `Game.csproj` beside `project.godot`.
2. In the `[dotnet]` section of `project.godot`, set `project/assembly_name="Game"`. Use the same name everywhere.
3. If there's no solution yet, run these once in the project's folder. On .NET 8 or 9, leave out `--format sln`:

```sh
dotnet new sln --name Game --format sln
dotnet sln Game.sln add Game.csproj
```

When you have scripts and a main scene, build the game:

1. Copy the build script from [Test your game](../testing/README.md).
2. Run these one at a time, in this order, and stop at the first failure:

```sh
dotnet build Game.csproj -warnaserror
godot --headless --path . --import
godot --headless --path . --script res://tests/build_game.gd
```

* **Order**: build before you import, so Godot can load C# autoloads on a fresh checkout.
* **After you edit only C#**: repeat the first and last commands. The last one reads the compiled assembly.
* **Where errors show**: compiler warnings are in the .NET output. Simulation errors are in the last command's output.
* **If `--build-solutions --quit` stalls**, or reports only a failed editor callback, exit that process before you run these commands. Otherwise two builds compete for the same files.

## What purr writes

The built game is in `.godot/purr`, inside Godot's own `.godot` folder. Don't edit anything there.

## Use a purr of your own

You can use a `purr` you built yourself, or one from your own cache on a build server. Give its path in **Editor Settings > Cheetah > Purr Path**, or in the `PURR` environment variable. It must match the addon's version.

The addon looks for `purr-cs` beside `purr` or on `PATH`. To use another one, give the path of its `purr-cs.dll` in **Editor Settings > Cheetah > Purr CS Path**. Outside the editor, use the `PURR_CS` environment variable.

To change where the addon keeps its downloads, set the `PURR_TOOLCHAINS` environment variable to a folder.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, two scenes, Play, and a second player.
