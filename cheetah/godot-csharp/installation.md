---
description: Install the PurrNet Cheetah addon in a Godot .NET project and add its line to your .csproj.
---

# Installation

{% hint style="info" %}
**Early access:** while Cheetah is in early access, its GitHub repositories are private, so the git and GitHub download links on this page won't work for you yet. Sign in and download it from [purrnet.dev/early-access](https://purrnet.dev/early-access) instead: it has every version, with the same install steps.
{% endhint %}

Cheetah for Godot C# is the same addon as for GDScript, `addons/purr`, plus one line in your project's `.csproj` that gives your C# scripts the simulation's types.

## What you need

* Godot's .NET build.
* The .NET SDK 8.0.400 or newer.

## Install the addon

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. In Godot, open the **AssetLib** tab at the top, press **Import...** and pick the zip. Tick **Ignore Asset Root**, then press **Install**. You now have `res://addons/purr/plugin.cfg`.
3. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.

The **Cheetah** panel appears at the bottom of the editor.

### By hand

Instead of the AssetLib tab, you can copy the zip's `addons/purr` folder into your project's `addons` folder, so that `res://addons/purr/plugin.cfg` exists. Then tick the plugin as in step 3.

Check there is only one copy. A folder one level too deep, such as `addons/purr/purr/` or `addons/addons/purr/`, makes Godot load the addon twice.

## Add the addon to your .csproj

If the project has no C# solution yet, make one: **Project > Tools > C# > Create C# solution**. Godot writes `<your project>.csproj`.

Add the `<Import ... />` line to it, just before `</Project>`, and keep what Godot wrote around it. The version numbers are your Godot's (4.7.2 here):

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

That line does three things:

* turns on the generic attributes your scripts use, such as `[On<T>]`;
* gives your scripts the simulation's types, as an assembly of their own;
* adds the analyzer that underlines a line simulated code can't run, as you type it.

Then build the C# project once (`dotnet build`, or Godot's own build) so the simulation's types are there.

## Without the editor

On a machine that never opens the editor (a CI runner):

1. Save the project above as `Game.csproj` beside `project.godot`.
2. In `project.godot`'s `[dotnet]` section, set `project/assembly_name="Game"`. Use the same name throughout.
3. If there's no solution yet, run these once in the project directory (on .NET 8 or 9, leave out `--format sln`):

```sh
dotnet new sln --name Game --format sln
dotnet sln Game.sln add Game.csproj
```

Once you have scripts and a main scene, copy the build script from [Testing your game](../testing/README.md). Run each step separately, and stop on the first failure:

```sh
dotnet build Game.csproj -warnaserror
godot --headless --path . --import
godot --headless --path . --script res://tests/build_game.gd
```

Build before importing, so Godot can load C# autoloads on a fresh checkout. After editing only C#, repeat the first and last steps: the bake reads the compiled assembly.

If `--build-solutions --quit` stalls or reports only a failed editor callback, exit that process before running these steps, so the two builds don't compete for the same files.

Read compiler warnings in the .NET output, and simulation errors in the last step.

## One language for the simulation

A game's simulation is written in one language. Simulated C# and simulated GDScript in one project is refused, naming both sets of files.

Plain scripts mix freely: a GDScript menu over a C# simulation, or a C# HUD over a GDScript one, is fine. A `.purr` library ([Sharing simulation libraries](../multiplayer/shared-libraries.md)) is reachable from both.

## Pinning a version

The zip above is the addon as it is on its main branch. To stay on one release until you choose to upgrade, copy the addon of its tag (`v0.3.0` here) into your project instead:

```
git clone --depth 1 --branch v0.3.0 https://github.com/PurrNet/Cheetah-Godot.git
cp -R Cheetah-Godot/addons/purr <your project>/addons/purr
```

## The purr download

`purr` is the program that builds your game. Each version of the addon fits one version of `purr`, so the addon fetches its own (about 70 MB) the first time it's needed. The **Cheetah** panel shows how far it is, and you can go on working meanwhile. Play waits until it is there, then starts by itself.

Your simulated C# is read by `purr-cs`, which comes with `purr`: the addon fetches both, and runs `purr-cs.dll` with your .NET SDK's `dotnet`.

Each version is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`), so projects on different versions don't get in each other's way.

## Using a purr of your own

A `purr` you built yourself, or a cache of your own on a build server, is named in **Editor Settings > Cheetah > Purr Path**, or with the `PURR` environment variable. It must match the addon's version. `PURR_TOOLCHAINS` names the folder the addon keeps its downloads in.

`purr-cs` is found beside `purr` or on `PATH`. To use another one, set **Editor Settings > Cheetah > Purr CS Path**, or the `PURR_CS` environment variable outside the editor, to its `purr-cs.dll`.

## What purr writes

The built game is in `.godot/purr`, inside Godot's own `.godot` folder. Nothing there is yours to edit.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, two scenes, Play, and a second player.
* [Upgrading](../getting-started/upgrading.md): moving to a new version, or from PurrNet Simulation.
