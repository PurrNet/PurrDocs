---
description: Keep a PurrNet Lion game running when the host leaves. Another player becomes the host, and everyone else reconnects.
icon: arrows-rotate
---

# Host Migration for PurrNet Lion

When the host of a game leaves or crashes, the game normally ends for everyone. With this package, another player becomes the host and the others reconnect to them. A host who wants to leave can also hand the game over first.

{% hint style="info" %}
This is for PurrNet Lion. Cheetah has [host migration built in](../../cheetah/multiplayer/where-a-match-is-played/when-the-host-leaves.md).
{% endhint %}

## Install it

You need PurrNet 1.27.0 or newer.

1. Open **Tools > PurrNet > PurrNet Packages** (`Ctrl+Shift+Alt+P`).
2. Find **Host Migration for PurrNet Lion**, pick a version and press **Install**.

Then follow [Getting started](getting-started.md).

## What stays and what is lost

The new host continues with the world as its own machine had it. The other players keep their world while they reconnect, then get it from the new host like someone who joins.

What the new host never received is lost:

* private scenes it wasn't in
* objects and values only their owner could see
* objects hidden from it by [visibility](../network-manager/network-visibility/README.md)
* anything your scripts kept only on the server

If your game needs those, save them yourself so that the new host can load them, or [choose a new host](choose-the-new-host.md) that has them.

[PurrDiction](../../client-side-prediction/README.md) works with host migration. The new host continues from what it predicted.

## Good to know

* **Transports.** It works right away with Purr Transport, UDP Transport and Steam Transport (peer-to-peer). For others, see [Transports](transport-adapters.md).
* **Kicked players** leave the game. They don't take part in a migration.

## Next

* [Getting started](getting-started.md): add it to your game and try it.
* [Hand over the host](graceful-handoff.md): let the host leave without anyone losing the game.
