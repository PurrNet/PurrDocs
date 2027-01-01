---
description: PurrNet provides free, open-source multiplayer networking for Unity, Godot, Unreal Engine, Three.js, Phaser, PixiJS, Babylon.js and custom engines. Relay, voice chat and backend services are free in production.
---

# 🐈 Introduction

PurrNet is free, open-source multiplayer networking under the [MIT license](https://github.com/PurrNet/PurrNet/blob/dev/LICENSE). You can ship commercial games with it, with no license fees and no revenue share.

{% embed url="https://youtu.be/VxCPSFBTAms" %}

## Two networking libraries

* **[PurrNet Cheetah](cheetah/README.md)** is for action. You write gameplay as if it were single-player, and it runs as one shared match with prediction and rollback. It works in Unity, Godot, Unreal Engine, Three.js, [React Three Fiber](cheetah/three-js/react-three-fiber.md), [Babylon.js](cheetah/three-js/babylon-js.md), [Phaser](cheetah/three-js/phaser.md), [PixiJS](cheetah/three-js/pixijs.md) and [your own engine](cheetah/custom-engine.md).
* **[PurrNet Lion](getting-started/README.md)** is for scope, in Unity. You keep your normal Unity code and choose what players share, which suits big worlds, survival, RPGs, co-op and social games.

[Cheetah or Lion?](cheetah/cheetah-or-lion.md) compares them side by side. In Unity you can use both in one game.

{% hint style="info" %}
Lion was simply called PurrNet for a long time, so its package, menus and code still say `PurrNet`.
{% endhint %}

## Start here

* **Cheetah:** [make your first game](cheetah/getting-started/your-first-game.md), with two players in one match.
* **Lion:** [install it in Unity](getting-started/installation-setup.md), then do the [minimal setup](getting-started/getting-started.md).
* **Moving from Mirror or FishNet?** See [Converting to PurrNet Lion](getting-started/converting-to-purrnet/README.md).

## What else you get

These are free in development and in production, with no per-player fees or usage charges. [Pricing](readme/pricing.md) explains how.

* [PurrRelay](systems-and-modules/transports/purr-transport.md) connects players without port forwarding.
* [PurrBackend](services/backend/README.md) has player accounts, cloud saves, inventory, leaderboards and cloud code.
* [PurrVoice](tools/purrvoice-voice-chat/README.md) adds voice chat to Lion games.
* [PurrLobby](tools/purrlobby/README.md) has ready-made lobby and matchmaking menus for Lion games.

## Get help

* Ask on [Discord](https://discord.gg/NP9tP9Qx9R).
* Report bugs on GitHub: [Lion](https://github.com/PurrNet/PurrNet/issues) or [Cheetah](https://github.com/PurrNet/Cheetah/issues).
* Studios can have our engineers work in their project: see [studio support](readme/for-studios.md).

## Next

* [What makes Lion different](readme/unique-to-purrnet.md): how it fits into Unity's own way of working.
* [Performance](readme/performance/README.md): bandwidth and server CPU, measured.
* [Roadmap](readme/roadmap.md): what we are building now.
