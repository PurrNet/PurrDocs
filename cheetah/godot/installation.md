---
description: Install the PurrNet Cheetah addon in a Godot project, from the AssetLib tab or by hand.
---

# Installation

{% hint style="info" %}
**Early access:** while Cheetah is in early access, its GitHub repositories are private, so the git and GitHub download links on this page won't work for you yet. Sign in and download it from [purrnet.dev/early-access](https://purrnet.dev/early-access) instead: it has every version, with the same install steps.
{% endhint %}

Cheetah for Godot is an addon: a folder, `addons/purr`, in your project. You can install it from Godot's AssetLib tab or copy it in by hand. The same addon serves GDScript and C#; this page is for GDScript. For C#, see [Installation for Godot C#](../godot-csharp/installation.md).

## What you need

Godot 4.4 or newer.

## Install the addon

1. Download [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip).
2. In Godot, open the **AssetLib** tab at the top, press **Import...** and pick the zip. Tick **Ignore Asset Root**, then press **Install**. You now have `res://addons/purr/plugin.cfg`.
3. Open **Project > Project Settings > Plugins** and tick **PurrNet Cheetah**.

The **Cheetah** panel appears at the bottom of the editor.

### By hand

Instead of the AssetLib tab, you can copy the zip's `addons/purr` folder into your project's `addons` folder, so that `res://addons/purr/plugin.cfg` exists. Then tick the plugin as in step 3.

Check there is only one copy. A folder one level too deep, such as `addons/purr/purr/` or `addons/addons/purr/`, makes Godot load the addon twice.

### Without the editor

On a machine that never opens the editor (a CI runner), you set the plugin up in `project.godot` yourself. See [Testing your game](../testing/README.md).

## Pinning a version

The zip above is the addon as it is on its main branch. To stay on one release until you choose to upgrade, copy the addon of its tag (`v0.3.0` here) into your project instead:

```
git clone --depth 1 --branch v0.3.0 https://github.com/PurrNet/Cheetah-Godot.git
cp -R Cheetah-Godot/addons/purr <your project>/addons/purr
```

## The purr download

`purr` is the program that builds your game. Each version of the addon fits one version of `purr`, so the addon fetches its own (about 70 MB) the first time it's needed. The **Cheetah** panel shows how far it is, and you can go on working meanwhile. Play waits until it is there, then starts by itself.

Each version is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`), so projects on different versions don't get in each other's way.

## Using a purr of your own

A `purr` you built yourself, or a cache of your own on a build server, is named in **Editor Settings > Cheetah > Purr Path**, or with the `PURR` environment variable. It must match the addon's version.

`PURR_TOOLCHAINS` names the folder the addon keeps its downloads in.

## What purr writes

The built game is in `.godot/purr`, inside Godot's own `.godot` folder. Nothing there is yours to edit.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, two scenes, Play, and a second player.
* [Upgrading](../getting-started/upgrading.md): moving to a new version, or from PurrNet Simulation.
