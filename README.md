---
description: PurrNet provides free, open-source multiplayer networking for Unity, Godot, Unreal Engine, Three.js, Phaser, PixiJS, Babylon.js and custom engines. Relay, voice chat and backend services are free in production.
---

# 🐈 Introduction

PurrNet provides free, open-source multiplayer networking under the [MIT license](https://github.com/PurrNet/PurrNet/blob/dev/LICENSE). You can ship commercial games with no license fees or revenue share. It has two networking libraries, which share the same relay and services:

* [PurrNet Cheetah](cheetah/README.md) runs your game as a deterministic match with prediction and rollback, in Unity, Godot, Unreal Engine, Three.js, [React Three Fiber](cheetah/three-js/react-three-fiber.md), [Babylon.js](cheetah/three-js/babylon-js.md), [Phaser](cheetah/three-js/phaser.md), [PixiJS](cheetah/three-js/pixijs.md) or [your own engine](cheetah/custom-engine.md).
* [PurrNet Lion](getting-started/README.md) syncs Unity game objects, and lets you choose which changes players share. Lion is the library long known simply as PurrNet: its package, menus and code still use that name.

[Cheetah and Lion](cheetah/README.md#cheetah-and-lion) compares the two.

[PurrRelay](systems-and-modules/transports/purr-transport.md), [PurrVoice](tools/purrvoice-voice-chat/README.md) and [PurrBackend](services/backend/README.md) are free in development and production. There are no per-player fees, usage charges or paid upgrades as your audience grows. [Explore Free Stuff Fridays](https://purrnet.dev/free).

Start with [your first game in Cheetah](cheetah/getting-started/your-first-game.md), [install Lion in Unity](getting-started/installation-setup.md) or compare [multiplayer bandwidth benchmarks](readme/performance/README.md).

[See our official website here](https://purrnet.dev/)

Check out the [ROADMAP](readme/roadmap.md) to see what we are currently planning to add.

[**Get PurrNet Lion on the Unity Asset Store**](https://assetstore.unity.com/packages/slug/297320)\
[**Get PurrNet Lion on GitHub**](https://github.com/PurrNet/PurrNet)

{% embed url="https://youtu.be/VxCPSFBTAms" %}

### Our mission

We built PurrNet Lion because we felt that existing networking solutions fight against Unity's natural workflow instead of embracing it. You shouldn't have to learn a completely different way of working just because your game is multiplayer. With Lion, if you know how to use Unity and C#, you already know most of what you need.

Read the [Unique to PurrNet Lion](readme/unique-to-purrnet.md) section to see what sets it apart!

Make sure to join our Discord here: [https://discord.gg/NP9tP9Qx9R](https://discord.gg/NP9tP9Qx9R)

{% hint style="info" %}
**Building a multiplayer game as a studio?** We offer hands-on project support, migration planning, architecture reviews, and custom feature development. Everything is tailored to what your team actually needs. [Learn more about our studio support](readme/for-studios.md) or [get in touch directly](https://purrnet.dev/studios).
{% endhint %}

### What makes PurrNet Lion different

There are a few things that we think really set Lion apart. Here's a quick taste, and you can find the full list on the [Unique to PurrNet Lion](readme/unique-to-purrnet.md) page.

**Spawning and despawning just works.** You call `Instantiate()` and `Destroy()` the same way you already do in Unity, and Lion handles the networking for you. No special spawn calls, no extra steps.

**You control the authority model.** Use [Network Rules](systems-and-modules/network-manager/network-rules.md) to decide who can spawn objects, despawn them and transfer ownership. Your server code checks whether a request makes sense for the current game state.

**Scene setup follows your Unity workflow.** You can nest prefabs and rearrange your hierarchy. Lion records the order of scene roots automatically. If you create scene objects in code, follow the [Network Rules setup guide](systems-and-modules/network-manager/network-rules.md#include-instantiated-scene-objects) so the server and clients assign matching identities.

**RPC innovations.** We support [Generic](systems-and-modules/remote-procedure-call-rpc/generic-rpc.md), [Static](systems-and-modules/remote-procedure-call-rpc/static-rpc.md), and [Awaitable](systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md) RPCs, giving you more flexibility in how you structure your networked code.

## Everyone vs Server Auth?

Throughout PurrNet Lion and its documentation, you'll see two terms come up a lot: [Server Auth](terminology/server-auth-safe.md) and [Everyone](terminology/client-auth-everyone-unsafe.md). These define who is allowed to perform a given action.

**Server Auth** reserves the configured action for the server. For example, a client can request a pickup. The server checks that the player is nearby and the item is still available before it grants the item and despawns it.

**Everyone** lets any connected client or the server perform the configured action. This can help you prototype with trusted players. For actions that affect scores, inventory or other players, have the server validate requests and apply the result.

## Persistent user data

PurrNet Lion has built-in support for persistent player data through its cookie system. If a player disconnects and later reconnects, the server still recognizes them as the same player and can restore their data. You can configure how persistent this is: scoped to the connection, the process, or the machine.
