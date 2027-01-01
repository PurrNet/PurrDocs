---
description: Upgrade Cheetah for Godot C#, stay on one version, or install it by hand, with a coding agent or on a build server.
---

# Upgrade, and other ways to install

You don't need this page to start. [Installation](installation.md) is the usual way.

## Upgrade

When a new version is out, the **Cheetah** panel says so. Press **Update**, then **Restart**.

To do it by hand:

1. Close Godot.
2. Delete `addons/purr` and `addons/purrnet`.
3. Copy the new version's two folders in their place, and open the project.

Don't copy the new folders over the old ones: old files would stay behind.

## Stay on one version

The zip on the Installation page is always the newest. For one release, copy the addon of its tag:

```
git clone --depth 1 --branch v0.58.0 https://github.com/PurrNet/Cheetah-Godot.git
cp -R Cheetah-Godot/addons/purr Cheetah-Godot/addons/purrnet <your project>/addons/
```

## Install by hand

1. Copy the zip's `addons/purr` and `addons/purrnet` folders into your project's `addons` folder.
2. Continue with [Turn it on](installation.md#2-turn-it-on).

Keep only one copy. A folder one level too deep, such as `addons/purr/purr/`, makes Godot load the addon twice.

## With a coding agent

Give your agent `https://purrnet.dev/api/mcp?engine=godot-csharp` and ask it to install Cheetah. That page has the same steps as commands and file edits. It needs no account.

The address is also an [MCP server](../../services/ai-assistants.md), so the agent can search these docs.

## On a build server

Set the project up once:

1. Save this as `Game.csproj` beside `project.godot`, with your own Godot's version in both places:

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

2. In the `[dotnet]` section of `project.godot`, set `project/assembly_name="Game"`.
3. If there's no solution yet, run these in the project's folder. On .NET 8 or 9, leave out `--format sln`:

```sh
dotnet new sln --name Game --format sln
dotnet sln Game.sln add Game.csproj
```

Then copy the build script from [Test your game](../testing/README.md), and build in this order. Stop at the first failure:

```sh
dotnet build Game.csproj -warnaserror
godot --headless --path . --import
godot --headless --path . --script res://tests/build_game.gd
```

* **Build before you import**, so Godot can load C# autoloads on a fresh checkout.
* **After you edit only C#**, repeat the first and last commands.
* **If `--build-solutions --quit` stalls**, end that process first. Otherwise two builds compete for the same files.

## Use your own purr

The addon downloads the `purr` that matches its version, and keeps it under your local application data (`PurrNet/Cheetah/purr/`). To use another one:

| What | In the editor | On a build server |
|---|---|---|
| `purr` | **Editor Settings > Cheetah > Purr Path** | `PURR` |
| `purr-cs.dll`, which reads your C# | **Editor Settings > Cheetah > Purr CS Path** | `PURR_CS` |
| The folder for downloads | | `PURR_TOOLCHAINS` |

It must match the addon's version.

The built game is in `.godot/purr`. Don't edit anything there.
