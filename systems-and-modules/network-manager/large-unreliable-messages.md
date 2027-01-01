---
description: Choose what PurrNet Lion does with an unreliable message that is too large for one packet, for the whole game or for one RPC.
---

# Large unreliable messages

A network packet has a maximum size, called the MTU. When a message on an `Unreliable` or `UnreliableSequenced` [channel](../../terminology/channels.md) is larger than that, **MTU Exceeded Behaviour** on the [Network Manager](README.md) decides what happens.

| Mode | What it does | Use it when |
| --- | --- | --- |
| **Fragment** (default) | Splits the message into several packets. If one is lost, the whole message is lost. | Losing a message now and then is fine. |
| **Upgrade To Reliable** | Sends the message as `ReliableOrdered` and logs a warning. | The message has to arrive, even if later. |
| **Drop** | Doesn't send the message and logs an error. | A message this large is a mistake in your game. |

To set it from code, do it before you connect:

```csharp
using PurrNet.Transports;

networkManager.mtuExceededBehaviour = MTUExceededBehaviour.Fragment;
```

## Choose it for one RPC

Set `mtuExceeded` on the RPC's attribute:

```csharp
[ObserversRpc(channel: Channel.Unreliable,
    mtuExceeded: MTUBehaviour.Fragment)]
private void SendSnapshot(SnapshotData data) { }
```

Without it, the RPC uses the Network Manager's setting. On `UnreliableSequenced` an RPC can't choose, and the build warns you if it tries.

## Good to know

* **Every extra packet is one more that can be lost.** Keep unreliable messages small. For large data that has to arrive, use a reliable channel or [SyncBigData](../network-modules/syncbigdata/README.md).
* **The limit isn't the same everywhere.** It depends on the transport, the channel, the connection and the platform, so don't build your game around one number.
* **The Bandwidth Profiler counts lost messages.** The [Bandwidth Profiler](../bandwidth-profiler.md) shows which messages didn't arrive complete, and why.

## Next

* [Channels](../../terminology/channels.md): reliable, unreliable and sequenced messages
* [SyncBigData](../network-modules/syncbigdata/README.md): send large data in the background
