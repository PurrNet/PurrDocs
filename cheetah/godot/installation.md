---
description: Install the PurrNet Cheetah addon in a Godot project in a few steps.
---

# Installation

Cheetah for Godot is an addon: a folder, `addons/purr`, in your project.

This page is for GDScript. For C#, see [Installation for Godot C#](../godot-csharp/installation.md).

## Install with a coding agent

The steps below are clicks in the Godot editor, which an agent can't do. The same install as file edits and commands is at `https://purrnet.dev/api/mcp?engine=godot`. Read that page before installing.

It needs no account. The address is also an [MCP server](../../services/ai-assistants.md), for searching the docs.

## Install Cheetah

You need Godot 4.4 or newer.

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. Open your project in Godot, then open the **AssetLib** tab at the top.
3. Press **Import...** and pick the zip.
4. Tick **Ignore Asset Root**, then press **Install**. You now have `res://addons/purr/plugin.cfg`, and `res://addons/purrnet`, which [links your PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
5. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.
6. Check that the **Cheetah** panel is at the bottom of the editor. Cheetah is installed.

Next, make [your first game](../getting-started/your-first-game.md).

The rest of this page is for later. Read it when you need it.

## The purr download

`purr` is the program that builds your game. The addon downloads it (about 70 MB) the first time it's needed. The **Cheetah** panel shows the progress, and you can go on working. If you press Play too early, the game starts when the download is done.

Each version of the addon has its own matching `purr`. Each `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way.

## Install by hand

You can copy the addon in without the AssetLib tab:

1. Copy the zip's `addons/purr` and `addons/purrnet` folders into your project's `addons` folder, so that `res://addons/purr/plugin.cfg` exists.
2. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.

Check that there is only one copy. A folder one level too deep, such as `addons/purr/purr/` or `addons/addons/purr/`, makes Godot load the addon twice.

On a machine that never opens the editor, such as a CI runner, you set the plugin up in `project.godot`. See [Test your game](../testing/README.md).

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

## What purr writes

The built game is in `.godot/purr`, inside Godot's own `.godot` folder. Don't edit anything there.

## Use a purr of your own

You can use a `purr` you built yourself, or one from your own cache on a build server. Give its path in **Editor Settings > Cheetah > Purr Path**, or in the `PURR` environment variable. It must match the addon's version.

To change where the addon keeps its downloads, set the `PURR_TOOLCHAINS` environment variable to a folder.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, two scenes, Play, and a second player.
