---
description: Download a finished multiplayer incremental game made with PurrNet Lion, and find out how each part works.
---

# 📈 Incremental Game Sample

{% embed url="https://youtu.be/aX1gUZgG3Ig" %}

A small, finished multiplayer game to play and take apart. You dash through trees to break them, suck up the wood, carry it to your base and buy upgrades until you can afford to win.

## Try it

1. Download the [GitHub repository](https://github.com/PurrNet/PurrNet-Incremental-Sample) and open it in Unity.
2. Open `Assets/Scenes/GameScene`.
3. Press Play. You can run around, break trees and bring the wood home.

For a second player, open a clone with [ParrelSync](https://github.com/VeriorPies/ParrelSync), which the project already includes.

## Where to find what

| To see how to | Look at |
| --- | --- |
| Spawn a player for everyone who joins | `PlayerSpawner` in the scene |
| Sync what a player is doing | The Player prefab with `PlayerMovement`, `PlayerDash` and `PlayerSuck` |
| Let players hit things with no delay | `BaseMineable`, `IMineable` |
| Pick things up | `Loot`, `PlayerSuck` |
| Share a score between all players | `Base` |
| Create an endless world | `ResourceSpawner` on the `GameManager` |
| Buy upgrades | `PlayerUpgrades` on the `GameManager` |
| Play a sound for everyone | `NetworkAudioHelper` |

## How it works

**The network setup** is the simplest there is: a [UDP transport](../systems-and-modules/transports/udp-transport.md) and the **Unsafe** [Network Rules](../systems-and-modules/network-manager/network-rules.md), because nobody minds a cheater in a game like this. To play over the internet, switch to the [PurrTransport](../systems-and-modules/transports/purr-transport.md).

**The player** uses a [Network State Machine](../plug-n-play-components/state-machine-auto-networked.md) with three states: moving, dashing and sucking. Everyone sees which one a player is in. Its [Network Transform](../plug-n-play-components/network-transform.md) uses [Owner Auth](../terminology/owner-auth.md), so your own player moves right away.

**Trees** have synced health. Whoever hits a tree becomes its owner and lowers its health directly, so the hit shows right away even for players far from the host. A broken tree drops loot, depending on your upgrades.

**Loot** works the same way: you become its owner when you suck it up. It then flies to you, waits in your inventory, and is destroyed when it reaches the base.

**The base** holds the wood count that every player sees in the corner of the screen.

**The world** has no edge. The `ResourceSpawner` creates trees around every player and removes those that nobody is near. It spawns only a few each frame, so the game doesn't stutter. Trees and loot are [pooled](../systems-and-modules/network-identity/pooling.md), which is one setting in the [Network Prefabs](../systems-and-modules/network-manager/network-prefabs.md).

## Make it your own

* **Add an upgrade.** Each one is a ScriptableObject, and the shop fills itself from the list on `PlayerUpgrades`.
* **Add a resource.** The `ResourceSpawner` works in layers, so stone or gold can have its own rules for where it appears and how rare it is.
* **Add a player ability.** Make a new state for the state machine.

The visuals are from [Kenney](https://kenney.nl). The project also uses Cinemachine and Unity's Input System.
