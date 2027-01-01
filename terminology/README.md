---
description: What the words in the PurrNet Lion docs mean, such as host, owner, controller and PlayerID.
---

# 🤓 Terminology

| Word | What it means |
| --- | --- |
| [Channel](channels.md) | How a message is sent: whether it can get lost, and whether order matters. |
| [Client Auth / Everyone](client-auth-everyone-unsafe.md) | Every player may do this. |
| [Controller](controller.md) | Whoever is in charge of an object right now: its owner, or the server. |
| [Early access](early-access.md) | A service you can try before it is open to everyone. |
| [Host](host.md) | A player who is also the server. |
| [Owner Auth](owner-auth.md) | The player who owns an object may change it. |
| [PlayerID](playerid-client-connection.md) | The number that identifies each player. |
| [Server Auth](server-auth-safe.md) | Only the server may do this. |

You will also see these, which have a page elsewhere:

| Word | What it means |
| --- | --- |
| [Network Identity](../systems-and-modules/network-identity/README.md) | A script that exists on the network, so others can see it and call its RPCs. |
| [Network Rules](../systems-and-modules/network-manager/network-rules.md) | The asset that says who may spawn, destroy, own and call what. |
| [Observer](../systems-and-modules/network-manager/network-visibility/README.md) | A player who can see an object and gets its updates. |
| [RPC](../systems-and-modules/remote-procedure-call-rpc/README.md) | A method you call here that runs on another machine. |
| [Transport](../systems-and-modules/transports/README.md) | The part that carries messages between machines, such as UDP or Steam. |
