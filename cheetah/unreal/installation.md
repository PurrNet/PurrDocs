---
description: Install the PurrNet Cheetah plugin in an Unreal Engine 5 project, from a ZIP or with git.
---

# Installation

Cheetah for Unreal is a plugin that goes in your project's `Plugins` folder.

## Install with a coding agent

The steps below are clicks in the Unreal editor, which an agent can't do. The same install as file edits and commands is at `https://purrnet.dev/api/mcp?engine=unreal`. Read that page before installing.

It needs no account. The address is also an [MCP server](../../services/ai-assistants.md), for searching the docs.

## What you need

* Unreal Engine 5.6, 5.7, 5.8 or 5.9. Unreal 5.6 and 5.7 need a Cheetah version newer than 0.58.0, and are tested on Linux only. 5.8 and 5.9 are tested on Windows and Linux.
* Its C++ build tools, even if you only write Blueprints. On Windows, install **Game development with C++** in Visual Studio.

## Install the plugin

1. Close the editor.
2. Next to your `.uproject`, create a `Plugins` folder if there isn't one.
3. Download the [Cheetah plugin ZIP](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip) and extract it into `Plugins`. You should now have `Plugins/Purr/Purr.uplugin`.
4. Open the project and accept the prompt to rebuild the modules. Unreal compiles the plugin from source this first time.
5. Under **Edit > Plugins**, check that **PurrNet Cheetah** is enabled. Restart the editor if it asks you to.
6. If you write C++, add the `Purr` module to your game module's `Build.cs`, inside its constructor. Then rebuild.

```csharp
PublicDependencyModuleNames.Add("Purr");
```

Cheetah is installed. Now make [your first game](../getting-started/your-first-game.md).

As the editor opens, a notification says **Downloading purr, which builds the game**. `purr` is the program that builds your match. You can keep working while it downloads. If you press Play too early, Play waits for it.

## Upgrade

1. Close the editor.
2. Delete `Plugins/Purr`.
3. Extract the [new ZIP](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip) into `Plugins`, and open the project.

Don't extract the new plugin over the old one: old files would stay behind.

If you installed it from **Tools > PurrNet > PurrNet Packages**, press **Update** there instead.

## Stay on one version

To stay on one release until you choose to upgrade, take the plugin of that release's tag instead of the ZIP. This example uses `v0.56.0`:

```sh
git clone --depth 1 --branch v0.56.0 https://github.com/PurrNet/Cheetah-Unreal.git Plugins/Purr
```

## Install with git instead

Run this in your project's folder, in place of steps 2 and 3:

```sh
git clone --depth 1 https://github.com/PurrNet/Cheetah-Unreal.git Plugins/Purr
```

Then open the project as in step 4.

## Play the Arena sample

The Arena is a small game to play and read. Players run, shoot crates and hit targets, alone or with others.

1. Download [Arena for Unreal](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) and extract it into a new folder. It is a separate project that includes Cheetah.
2. Open `PurrArena.uproject` and accept the prompt to rebuild the modules.
3. Press **Play**. Move with WASD or the arrow keys. Shoot with Space or the left mouse button.

To play with a friend, press **Open to others** in the panel and send them the room code. They paste it into their own copy of the Arena and press **Join**.

[Make a small arena shooter](../getting-started/arena-shooter.md) walks through its C++, which is in `Source/PurrArena`. There is no Blueprint version yet.

## Before you release

### Set your project key

A packaged game needs a free project key to open or join [Consensus](../multiplayer/consensus.md) rooms, which are the default. Set it in **Project Settings > Plugins > PurrNet Cheetah > Project Key**.

The same settings page has:

* the **Authenticator**, which checks who may join ([Choose who can join](playing-together.md#who-may-join)),
* the **Desync Check** ([Find a desync](../testing/desync-check.md)).

### Package the game

Package the project as you always do, for example with **Platforms > Windows > Package Project**. Keep the plugin enabled.

Each level with simulated Actors gets a match of its own, packaged beside the game. A level with no simulated Actors has no match.

* If a match doesn't build, the package fails. The log says why.
* A level the cook leaves out has no match. List it in **Project Settings > Packaging > List of maps to include in a packaged build**.
* A game of ten levels builds ten matches the first time. Later packages build only what changed.
* Package for one platform at a time. Make Windows and Mac packages on their own system. Linux packages can be made on any.
* If your game has a menu, [turn off the start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) before you package. Otherwise the packaged game starts a match by itself.

## Details

* **The first Play.** The editor reads your project's C++ and Blueprints, builds the match from them and the level, and starts it. A level with nothing simulated in it plays as plain Unreal.
* **Enhanced Input.** The plugin turns on Unreal's **Enhanced Input** plugin, which it uses to read the player's input actions.
* **The purr download.** Each version of the plugin downloads the `purr` that fits it, once per machine.
* **A Build.cs with a list.** If yours lists its modules with `AddRange`, add `"Purr"` to that list instead. This is the Arena sample's:

{% code title="PurrArena.Build.cs" %}
```csharp
using UnrealBuildTool;

public class PurrArena : ModuleRules
{
	public PurrArena(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
		PublicIncludePaths.Add(ModuleDirectory);
		PublicDependencyModuleNames.AddRange(new[] { "ApplicationCore", "Core", "CoreUObject", "Engine", "InputCore", "Purr", "Slate", "SlateCore" });
	}
}
```
{% endcode %}

### Use your own purr

You can build with a `purr` you built yourself, or one that a build machine keeps. Set **Editor Preferences > Plugins > PurrNet Cheetah > Purr Path** to it, or set the `PURR` environment variable.

The editor uses Purr Path first, then `PURR`, then its own download. Purr Path is saved for you, not in the project.

Your `purr` must be the same version as the plugin. If it isn't, Play doesn't run it, and the Output Log says which version you need. Clear Purr Path to go back to the plugin's own.

{% hint style="info" %}
Not available in Unreal yet:

* Packaged games for Android, iOS and consoles.
* Several platforms in one cook, and DLC.

Packages are for Windows and Linux, x64. Mac packages are written for but not yet tried.
{% endhint %}

## If something goes wrong

* **`purr` doesn't download.** The **Output Log** says why and what to do.
* **Play stops.** Something in your simulated code can't run in the match. The Output Log shows the error, at the file and line of your C++.

## Next

* [Your first game](../getting-started/your-first-game.md): a runner for each player, Play, and a second player.
* [About Cheetah for Unreal](README.md): what works so far, and how Cheetah maps onto Actors and Blueprints.
