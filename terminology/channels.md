---
description: The five ways PurrNet Lion can send a message, and which one to use for what.
---

# Channels

A channel decides what happens when a message gets lost or arrives late. Reliable channels send a lost message again. That costs bandwidth and can add a delay, so use an unreliable channel for values you send all the time, such as a position.

| Channel | Always arrives | In order | Use it for |
| --- | --- | --- | --- |
| `ReliableOrdered` (default) | Yes | Yes | Almost everything |
| `ReliableUnordered` | Yes | No | Events whose order doesn't matter |
| `ReliableSequenced` | Only the last one | Yes | A value where only the newest matters, but it must arrive |
| `UnreliableSequenced` | No | Yes, late ones are dropped | A value you send all the time |
| `Unreliable` | No | No | Effects nobody misses |

You pick one where you send something:

```csharp
[ObserversRpc(Channel.Unreliable)]
private void PlayFootstep(Vector3 position) { }
```

## Messages too big for one packet

A packet can hold only a limited amount of data, called the **MTU**. A bigger message on an unreliable channel is split into parts, and losing one part loses the whole message. Keep messages you send often small, or send big ones on a reliable channel.

The Network Manager's **MTU Exceeded Behaviour** setting can change this: see [Large unreliable messages](../systems-and-modules/network-manager/large-unreliable-messages.md).
