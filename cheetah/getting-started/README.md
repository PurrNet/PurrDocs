---
description: Pick your engine, install Cheetah, and make your first multiplayer match.
---

# Getting started

These pages take you from an empty project to a match two people can play, and then to a whole small game.

## Pick your engine

Cheetah's docs show the code and the editor steps for one engine at a time. Choose yours with the engine picker in the page header: Unity, Godot (GDScript), Godot C#, Three.js or Unreal. The site remembers your choice, so every page after this one shows your engine.

{% hint style="info" %}
If a page shows code for an engine you don't use, check the engine picker at the top of the page.
{% endhint %}

## Install

Installing takes a few minutes and is different for each engine:

{% tabs %}
{% tab title="Unity" %}
[Installation for Unity](../unity/installation.md): the package from git, standalone or with PurrNet Lion.
{% endtab %}
{% tab title="Godot" %}
[Installation for Godot](../godot/installation.md): the addon, from the AssetLib tab or by hand.
{% endtab %}
{% tab title="Godot C#" %}
[Installation for Godot C#](../godot-csharp/installation.md): the addon, and one line in your `.csproj`.
{% endtab %}
{% tab title="Three.js" %}
[Installation for Three.js](../three-js/installation.md): `npm create purr`, or the packages in a Vite project you have.
{% endtab %}
{% tab title="Unreal" %}
[Installation for Unreal](../unreal/installation.md): the plugin in your project's `Plugins` folder.
{% endtab %}
{% endtabs %}

## Then

1. [Your first game](your-first-game.md): a cube for each player, moved with the keyboard, played by two people. Two scripts and about ten minutes.
2. [A whole small game: an arena shooter](arena-shooter.md): players who move and shoot, hits, a score, a HUD and effects.
3. [Send friends a link](../multiplayer/where-a-match-is-played/relay-rooms.md#send-friends-a-link): put a web build online with one command and no account, and play it together.
4. [Upgrading](upgrading.md): moving a project to a new version of Cheetah, and from PurrNet Simulation.

Before you write much code, [How Cheetah works](../how-it-works.md) explains the ideas the rest of the docs build on: the match, ticks, prediction and rollback.
