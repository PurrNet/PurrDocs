---
description: Install the PurrNet Cheetah plugin in an Unreal Engine 5.8 project, from a ZIP or with git, and get it ready for C++, Play and release.
---

# Installation

{% hint style="info" %}
**Early access:** while Cheetah is in early access, its GitHub repositories are private, so the git and GitHub download links on this page won't work for you yet. Sign in and download it from [purrnet.dev/early-access](https://purrnet.dev/early-access) instead: it has every version, with the same install steps.
{% endhint %}

Cheetah for Unreal is a plugin you put in your project's `Plugins` folder. Unreal compiles it from source the first time you open the project, and the first Play downloads `purr`, the program that builds your match.

## What you need

* Unreal Engine 5.8.
* Its C++ build tools. On Windows, install **Game development with C++** in Visual Studio.

## Add the plugin

1. Close the editor. Next to your `.uproject`, create a `Plugins` folder if there isn't one.
2. Download the [Cheetah plugin ZIP](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip) and extract it into `Plugins`. Check that you now have `Plugins/Purr/Purr.uplugin`.
3. Open the project and accept the prompt to rebuild the modules.
4. Under **Edit > Plugins**, check that **PurrNet Cheetah** is enabled. Restart the editor if it asks you to.

The plugin turns on Unreal's **Enhanced Input** plugin too, which it reads the player's input actions with.

### With git

If you prefer git, run this from your project's folder in place of steps 1 and 2:

```sh
git clone --depth 1 https://github.com/PurrNet/Cheetah-Unreal.git Plugins/Purr
```

Then open the project as in step 3.

## Use it from your C++

For C++ code that uses Cheetah (anything that includes `Simulated.h` or `PurrMatch.h`), add the `Purr` module to your game module's `Build.cs`. Put this line inside its constructor:

```csharp
PublicDependencyModuleNames.Add("Purr");
```

Then rebuild. If your `Build.cs` already lists its modules with `AddRange`, add `"Purr"` to that list instead. The Arena sample's looks like this:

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

## The first Play

Press **Play** in a level that has a simulated Actor in it. The editor reads your project's C++ and Blueprints, builds the match from them and the level, and starts it. A level with nothing simulated in it plays as plain Unreal.

`purr` comes with no plugin download: each version of the plugin fetches the one that fits it, once a machine, as the editor opens. A notification, **Downloading purr, which builds the game**, shows its progress. If you press Play before it's there, Play waits for it. If the download fails, the Output Log says why and what to do.

If something in your simulated code can't run in the match, Play stops and the **Output Log** has the error, at the file and line of your C++.

### Using a purr of your own

To build with a `purr` you built yourself, or one a build machine keeps, set **Editor Preferences > Plugins > PurrNet Cheetah > Purr Path** to it, or set the `PURR` environment variable. Purr Path is your own setting, saved for you and not in the project. The editor uses Purr Path first, then `PURR`, then the plugin's own download.

A `purr` you name must be the plugin's version. If it isn't, Play doesn't run it, and the Output Log says which version the plugin needs. Clear Purr Path to go back to the plugin's own.

## The Arena sample

The Arena is a small game to play and read first: players run, shoot crates and hit targets, alone or with others.

1. Download [Arena for Unreal](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) and extract it into a new folder. It is a project of its own and includes Cheetah.
2. Open `PurrArena.uproject` and agree to rebuild the modules when prompted.
3. Press **Play**. Move with WASD or the arrow keys, and shoot with Space or the left mouse button.

To play with a friend, press **Open to others** in the panel and send them the room code. They paste it into their own copy of the Arena and press **Join**.

Its C++ is in `Source/PurrArena`:

| File | What it shows |
|---|---|
| `Hero` | A player: input, a body, firing, taking damage |
| `Bullet` | Something spawned that flies and hits |
| `Target` | Moving by code, and waiting three seconds with `co_await` |
| `Crate` | A body that is pushed |
| `Arena` | A hero for each player who joins, and a command from a button |
| `ArenaHud` | Opening, joining and leaving a match |

There's no Blueprint version of the Arena yet. [A whole small game: an arena shooter](../getting-started/arena-shooter.md) walks through it.

To use Cheetah in your own project from there, copy the sample's `Plugins/Purr` into your project's `Plugins` folder and add `"Purr"` to your `Build.cs` as above.

## Before you release

### Your project key

Until you set one, matches go through PurrNet's shared test relay, which isn't for a released game. Set your PurrNet project's key in **Project Settings > Plugins > PurrNet Cheetah > Project Key** before you release. The same page has the **Authenticator** that checks who may join ([Hosting and joining](playing-together.md#who-may-join)) and the **Desync Check** ([The desync check](../testing/desync-check.md)).

### Packaging the game

Package the project as you always do, for example with **Platforms > Windows > Package Project**, with the plugin on. There is nothing to set: as the cook ends, each level that has simulated Actors is built as a match of its own and packaged beside the game. A level with no simulated Actors has no match.

* A match that doesn't build is an error in the cook, and the package fails. The log says why.
* A level the cook leaves out has no match either. List it in **Project Settings > Packaging > List of maps to include in a packaged build**.
* Each level is a build of its own, so a game of ten levels builds ten matches the first time. Later packages build only what changed.
* Package for one platform at a time. Windows and Mac packages are made on their own system, Linux packages on any.
* In the packaged game, opening a level with simulated Actors starts its match. Opening another level ends that match and starts the new level's.

{% hint style="info" %}
Not available in Unreal yet: packaged games for Android, iOS and consoles, several platforms in one cook, DLC, and World Partition (only what's loaded with the level is read). Mac and Linux packages are written for but not yet tried.
{% endhint %}

## Next

* [Your first game](../getting-started/your-first-game.md): a runner for each player, Play, and a second player.
* [Cheetah for Unreal](README.md): what's built for Unreal so far, and how it maps onto Actors and Blueprints.
