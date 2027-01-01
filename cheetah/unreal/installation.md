---
description: Three steps to an Unreal project with Cheetah in it.
---

# Installation

Three steps. The last one takes a while the first time, because Unreal compiles the plugin.

You need Unreal Engine 5.6 to 5.9 and its C++ build tools, even if you only use Blueprints. Unreal 5.6 and 5.7 need a Cheetah newer than 0.58.0. On Windows, that is **Game development with C++** in the Visual Studio Installer.

## 1. Add the plugin

1. Close the Unreal editor.
2. Download [the plugin's zip](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip).
3. Extract it into the `Plugins` folder beside your `.uproject`. If there's no such folder, make one.

You now have `Plugins/Purr/Purr.uplugin`.

## 2. If you write C++, add one line

Only use Blueprints? Go to step 3.

Open your game module's `Build.cs`, and add this line inside its constructor:

```csharp
PublicDependencyModuleNames.Add("Purr");
```

If your project has no `Source` folder yet, do step 3 first. Then choose **Tools > New C++ Class** in the editor, and come back to this step.

## 3. Open the project

Open your project, and press **Yes** when Unreal asks to rebuild the modules.

To check it, open **Edit > Plugins**: **PurrNet Cheetah** is ticked. Cheetah is installed.

The editor also downloads `purr`, the program that builds your match (about 70 MB). You can keep working. If you press Play before it finishes, the match starts once it has it.

## Next

**[Make your first game](../getting-started/your-first-game.md)**: a character for each player, and a second player.

* **Want to try a finished game first?** Open [the Arena sample](../getting-started/arena-shooter.md#the-arena-sample).
* **Anything else?** [Upgrade, and other ways to install](install-options.md).
