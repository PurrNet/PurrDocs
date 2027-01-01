---
icon: wifi
description: A transport connects the players of your PurrNet Lion game. Compare PurrNet's relay, UDP, WebSockets, Steam and Epic, and pick one.
---

# Transports

A transport is the component that connects players and sends the data. You can swap it at any time: your game code stays the same.

{% embed url="https://youtu.be/I-uCr3pIJvk?si=acGf9yY_qZzAjf42" %}

## Pick a transport

| Transport | How players connect | Use it for |
| --- | --- | --- |
| [Purr Transport](purr-transport.md) | Through PurrNet's free relay, by room name | Most games. A player hosts, with no port forwarding. Works in browsers too. |
| [UDP Transport](udp-transport.md) | To an IP address and a port | Dedicated servers, and games on a local network |
| [Web Transport](web-transport.md) | Over WebSockets, to an address and a port | Dedicated servers that browser players join |
| [Steam Transport](steam-transport.md) | Through Steam, by Steam ID | Games on Steam |
| [EOS Transport](eos-transport.md) | Through Epic Online Services | Games that use Epic's services |
| [Local Transport](local-transport.md) | Not at all | Single player and couch co-op, with the same code |
| [Composite Transport](composite-transport.md) | Several of these together | Players on different platforms in one game |

The community also made an [EOS transport](eos-transport-community.md) and [Purrnity](purrnity-transport-community.md), which uses Unity Transport and Unity Relay.

## Change the transport

A new Network Manager starts with a Purr Transport. To use another one:

1. Add its component to the Network Manager's object.
2. Drag it to **Transport** on the [Network Manager](../network-manager/README.md).

## Next

* [Purr Transport](purr-transport.md): host a game that friends can join
* [Simulating latency](simulating-latency.md): test with a bad connection
* [Test with friends](../../guides/test-with-friends/README.md): play with someone on another PC
