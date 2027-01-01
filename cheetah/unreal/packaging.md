---
description: Package an Unreal game that uses Cheetah - set its project key first, then package as usual.
---

# Package your game

Two steps: set your project key, then package the game as usual.

## 1. Set your project key

A packaged game needs a free project key to open or join [Consensus](../multiplayer/consensus.md) rooms, which are the default.

1. Copy the key from your project's page on [purrnet.dev](https://purrnet.dev).
2. Paste it in **Project Settings > Plugins > PurrNet Cheetah > Project Key**.

If your game has a menu, also [turn off the start flags](../multiplayer/where-a-match-is-played/start-without-a-menu.md#turn-it-off-when-you-have-a-menu). Otherwise the packaged game starts a match by itself.

## 2. Package

Package as usual, for example with **Platforms > Windows > Package Project**. Keep the plugin enabled.

Each level with simulated Actors gets its own match, packaged with the game. If a match doesn't build, the package fails, and the log says why.

## Good to know

* **A level is missing its match?** The cook left the level out. Add it in **Project Settings > Packaging > List of maps to include in a packaged build**.
* **The first package takes longest.** It builds every level's match. Later packages build only what changed.
* **Package for one platform at a time.** Make Windows packages on Windows and Mac packages on a Mac. Linux packages can be made on any.

{% hint style="info" %}
Packages are for Windows and Linux, x64. Mac packages are written for but not yet tried. Android, iOS, consoles, several platforms in one cook, and DLC aren't available yet.
{% endhint %}

## Next

* [Host, join and leave](../multiplayer/where-a-match-is-played.md): the menu your players use.
* [Choose who can join](../multiplayer/who-may-join.md): check accounts or a password.
