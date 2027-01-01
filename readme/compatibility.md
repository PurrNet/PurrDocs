---
description: The platforms PurrNet Lion runs on, and which transport works on each of them.
---

# 💻 Compatibility

PurrNet Lion needs Unity 2022.3 or newer, and runs on every platform Unity builds for. What differs per platform is the [transport](../systems-and-modules/transports/README.md), which carries your game's traffic:

| Platform | Transports |
| --- | --- |
| Windows, Linux, macOS | [PurrTransport](../systems-and-modules/transports/purr-transport.md), [UDP](../systems-and-modules/transports/udp-transport.md), [Web](../systems-and-modules/transports/web-transport.md), [Steam](../systems-and-modules/transports/steam-transport.md), [EOS](../systems-and-modules/transports/eos-transport.md) |
| Android, iOS | PurrTransport, UDP, Web, EOS |
| Browser (WebGL) | PurrTransport, Web |
| Nintendo Switch, PlayStation, Xbox | One the platform allows, such as UDP to your own servers |
| Dedicated server | UDP, Web, Steam |

To let desktop and browser players into the same game, use the [Composite Transport](../systems-and-modules/transports/composite-transport.md), which runs several transports together.

For PurrNet Cheetah, see what it supports in [Unity](../cheetah/unity/README.md), [Godot](../cheetah/godot/README.md), [Three.js](../cheetah/three-js/README.md) and [Unreal](../cheetah/unreal/README.md).

## Consoles

Lion is plain C# and builds with IL2CPP like the rest of your game. You need the console's developer program and its SDK.

If you are bringing a game to a console, [studio support](for-studios.md) can help you set it up.
